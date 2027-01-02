# 內部 CA 與 Gitea HTTPS 腳本規格書（v0.9.1）

日期：2027-01-02

狀態：Windows 手動 PoC 階段 1 完成（第 10 節）；腳本尚未開發

## v0.9.1 修訂摘要

- C 組支援多後端、主動健康檢查與主機名稱後端。
- 依現有 Root 工具改為支援 Intermediate CRL（3.4）。
- 網站憑證監控門檻改按效期比例。
- 記錄 Windows PoC 結果。

## v0.9 修訂摘要

- 新增 C 組共用 Reverse Proxy（7C）與 CA 端診斷 A-05。
- ACME 用戶端改用 `cert_issuer`，停用 TLS-ALPN-01；各主機停用 HTTP/3。
- 回滾前驗證舊憑證鏈；B-04 新增每日排程。
- 調整服務帳號授權方式、Root 更換順序與驗收標準。

## v0.8.1 修訂摘要

- 新增憑證指紋規則、腳本完整性檢查、時間偏差量測方式（3）。
- A-03 與 A-04 互斥；到期監控新增「已過期」狀態與事件 ID（6）。
- B-01 核對 Root 指紋並新增 `-RootOnly`；B-05 新增 `-Emergency`；B-03 設定受信任代理（7）。
- 修訂 Root 更換步驟（11）與驗收標準（9）。
- 明定 Intermediate 效期天數的換算與簽署方式（6）。

## v0.8 修訂摘要

- 全域加入 `skip_install_trust`、`persist_config off`，並固定中央 CA 的 Caddyfile 核心設定（3.3）。
- 新增 Intermediate 到期監控與每日排程（6.2）。
- 新增 Root 更換 Runbook（第 11 節）。
- 加入原子寫入、時間同步檢查、憑證快取操作防護。
- `CaddyVersion` 固定為 `2.11.9`。
- 未採納：`intermediate_lifetime`、`renewal_window_ratio`（PKI CA 層級）。本架構使用外部簽署的 Intermediate，實際效期由離線 Root CA 簽署時決定，Caddy 不負責產生或輪替。效期與簽發安全由 A-03 檢查與 6.2 監控負責。相關行為以 `CaddyVersion` 實測為準。

## 1. 範圍

| 包含 | 不包含 |
| --- | --- |
| 中央 CA（A 組） | 離線 Root CA 的建置與簽署操作 |
| Gitea 本機部署（B 組） | 後端應用（IIS、Web API 等）的安裝 |
| 共用 Reverse Proxy（C 組） | URI 路徑分流、TCP／SSH 轉送、SNI passthrough |
| 各主機 Root 信任、Windows 服務與防火牆 | OPNsense 與 DNS 的實際設定（僅列提示） |
| 憑證到期監控排程 | 高可用、郵件或即時通訊通知整合 |

B、C 為兩種部署模式，同一主機只能擇一；C 組不得與中央 CA 同機。

## 2. 架構

| 層級 | 位置 | 效期 | 更新方式 |
| --- | --- | --- | --- |
| Root CA | 離線 OpenSSL 主機 | 25 年 | 手動 |
| Intermediate CA | `ca.{domain}` | 3 年 | 手動重簽 |
| 網站憑證 | Gitea 上的 Caddy | 168 小時（7 天） | ACME 自動 |

「網站憑證自動續約」與「Intermediate 人工更新」是兩個獨立的生命週期。

連線需求：

- Gitea → 中央 CA：TCP 443
- 中央 CA → Gitea：TCP 80 或 443（ACME 驗證）
- 兩台都能解析 `ca.{domain}` 與 `gitea.{domain}`
- 辦公室端的 `gitea.{domain}` 指向 OPNsense WAN `192.168.4.250`
- LAN 內（含中央 CA）的 `gitea.{domain}` 必須解析為 Gitea **內部 IP**，ACME 驗證不經 NAT

使用 C 組時：

```
用戶端 ──HTTPS──► 共用 Proxy ──HTTP／HTTPS──► 後端主機
                      └─ ACME ──► 中央 CA
```

Proxy 只持有網站憑證，不得持有 Intermediate 私鑰。

## 3. 共通規則

- **外部指令：** 逐一檢查 `$LASTEXITCODE`，不只依賴 `$ErrorActionPreference`。
- **參數檢查：** 檢查效期、IP／網段、FQDN、路徑格式；重複定義以 Key 判斷。
- **備份命名：** 含時間戳，並記錄檔案 SHA-256。
- **時間比對：** 憑證效期一律用 UTC。
- **時間同步：** 以 `w32tm /stripchart /computer:{TimeSource} /samples:5 /dataonly` 取樣，取偏差絕對值的中位數，與 `MaxClockSkewSeconds` 比較。A-01、B-01、A-03 在來源無法取得或超過上限時停止；A-04、B-04 只警告。使用 Hyper-V 時間同步的 VM 以相同方式量測。
- **資料目錄：** Caddyfile 以 `storage file_system` 指定 `{InstallDir}\data`（檔內用正斜線，如 `C:/caddy/data`），不依賴任何帳號的 `%AppData%` 或 HOME。
- **啟動方式：** 全域設 `persist_config off`，不使用 `--resume`；服務的執行指令明確指定 Caddyfile 完整路徑。手動執行 `caddy` 時也指定同一份 Caddyfile。
- **日誌輪替：** 單檔 10 MB、保留 10 份且不超過 90 天（可調）；`01` 檢查磁碟可用空間。
- **設定驗證：** 以 `caddy adapt` 檢視轉換結果，`caddy validate` 在服務停止時執行（運作中的資料庫會被鎖住），驗證後重新套用目錄權限。C-02 例外：以暫存 `storage` 路徑的副本驗證，縮短中斷時間。
- **執行環境：** Windows PowerShell 5.1 以上，以系統管理員執行。
- **作業系統：** 中央 CA 使用 Windows Server。
- **編碼：** PS1、PSD1 用 UTF-8 with BOM；Caddyfile、`app.ini` 寫入時不加 BOM。PowerShell 產生或修改的文字檔一律經 `00-Common.ps1` 的寫檔函式，依檔案類型套用編碼，各腳本不自行寫檔；OpenSSL 等外部工具直接產生的檔案依工具原生方式建立，完成後由共用函式檢查存在性、權限與雜湊。無 BOM 使用 `[System.IO.File]::WriteAllText` 搭配 `New-Object System.Text.UTF8Encoding($false)`；Windows PowerShell 5.1 的 `-Encoding UTF8` 會加 BOM，不使用。
- **原始檔編碼檢查：** PS1、PSD1 本身的 BOM 在交付打包時檢查；各腳本載入參數檔前再檢查一次。
- **錯誤處理：** 任一檢查失敗即停止，顯示原因與建議處理方式。
- **可重複執行：** 覆寫設定檔前先備份，私鑰一律不覆蓋。
- **服務託管：** Caddy 原生支援 Windows 服務，以 `sc.exe create`、`sc.exe failure`、`sc.exe start` 建立、設定失敗重啟及啟動。啟動類型為自動。
- **服務帳號：** 使用虛擬帳號 `NT SERVICE\caddy`，不用 LocalSystem。
- **Admin API：** Caddyfile 設 `admin off`。變更設定後以重啟服務套用，不使用 `caddy reload`。
- **日誌內容：** 不記錄私鑰、ACME 帳戶金鑰與權杖。保留除錯所需路徑，紀錄檔只允許管理者與寫入者存取。
- **憑證信任：** 信任存放區只由本套腳本管理：只匯入 `LocalMachine\Root`，各主機的 Caddyfile 全域都設 `skip_install_trust`，**不設定 `SSL_CERT_FILE`**。各組 `01` 與 `04` 檢查系統及使用者層級是否殘留 `SSL_CERT_FILE` 或 `SSL_CERT_DIR`，有則警告，不自動刪除。
- **紀錄：** 腳本紀錄寫入 `logs\script`，Caddy 服務紀錄寫入 `logs\caddy`；`data` 與 `logs` 分別設定權限。
- **下載：** A-01、B-01 呼叫 `00-Common.ps1` 的同一個下載函式。版本只取自 `shared.psd1`，以官方 SHA-512 檔驗證，安裝後比對 `caddy.exe version`。
- **憑證指紋：** 跨腳本傳遞與比對一律用憑證 DER 內容的 SHA-256；信任存放區操作（含 `certutil -delstore`）使用 SHA-1 Thumbprint。`active-ca.json` 與腳本輸出兩者都記錄。
- **HTTP 版本：** 各主機 Caddyfile 全域設 `servers { protocols h1 h2 }`，不提供 HTTP/3，Caddy 不得監聽 UDP 443。
- **信任鏈驗證：** 以 `X509Chain` 判定；網站憑證沒有 CRL／OCSP 資訊，`RevocationMode` 設 `NoCheck`，Intermediate 的撤銷狀態另依 3.4 檢查。OpenSSL 只用於取得伺服器送出的鏈，其輸出不代表信任成立。`OpenSslPath` 須為絕對路徑；B-01、C-01 記錄版本與 SHA-256，之後不符即停止，升級後須明確更新紀錄。
- **回滾前檢查：** 啟動舊版前驗證網站憑證、Intermediate、Root 的效期與信任，任一不符即維持停止並寫入 Error。A-03 由生效版本重簽 `ca.{domain}` 憑證時，檢查 Intermediate 與 Root。
- **腳本完整性：** 見 3.7。

### 3.1 目錄權限

| 目標 | SYSTEM、Administrators | `NT SERVICE\caddy` |
| --- | --- | --- |
| 程式、Caddyfile、憑證 | 完全控制 | 讀取 |
| 套件目錄（腳本、manifest） | 完全控制 | 無權限 |
| Intermediate 私鑰 | 完全控制 | 讀取 |
| `data`（ACME 帳戶金鑰、資料庫、網站私鑰） | 完全控制 | 修改 |
| `logs\caddy`（服務紀錄） | 完全控制 | 修改 |
| `logs\script`（腳本紀錄） | 完全控制 | 無權限 |
| 其他帳號 | 無權限 |  |

服務帳號的權限在服務註冊後授予（A-03、B-02、C-01）。只逐項授予上表需要的目錄與檔案，**不得在 `InstallDir` 根目錄授予可繼承權限**。服務註冊後執行 `sc.exe sidtype caddy unrestricted`、`sc.exe failureflag caddy 1`，並以 `qc`、`queryex`、`qsidtype`、`qfailure`、`qfailureflag` 查核執行指令、服務帳號、啟動類型、PID、Service SID 與失敗重啟設定。

失敗重啟：5、10、60 秒，失敗計數 86400 秒後重置。實際間隔須實測，不能只以指令回傳成功認定。

`state` 目錄（生效版本紀錄、雜湊值）只允許 SYSTEM 與 Administrators。

Intermediate 私鑰只存在中央 CA，Gitea 主機不得存放。

### 3.2 PKI 與簽發政策

- Caddy PKI（`ca {CaId}`）使用離線 Root 憑證、外部 Intermediate 憑證及其私鑰。**Root 只給憑證，不給 `key`，也不以其他金鑰代填。**
- `tls` 與 `acme_server` 都指定同一個 `CaId`，不得使用 Caddy 自動產生的 CA 簽發。
- 外部 Intermediate 不由 Caddy 輪替，生命週期由 A-02、離線簽署、A-03 管理。
- Caddy 不會阻止網站憑證的到期日超過 Intermediate，需靠 A-03 事前檢查與 6.2 監控。
- Name Constraints 限定 `{domain}` 子樹（信任邊界）；單層限制由 ACME `allow` 政策負責，兩者分開驗證。
- 不簽發 wildcard 與 IP SAN；不啟用 `allow_wildcard_names`。
- Challenge 只啟用 HTTP-01（`challenges http-01`）。
- 不使用 EAB，列為已接受風險（3.5）。

### 3.3 中央 CA 的 Caddyfile 核心設定

以下由 A-03 產生，`{...}` 由參數與選定版本帶入。服務日誌設定另加。

```
{
    admin off
    persist_config off
    skip_install_trust
    storage file_system {
        root C:/caddy/data
    }
    servers {
        protocols h1 h2
    }
    pki {
        ca {CaId} {
            root {
                cert {VersionDir}/root.crt
            }
            intermediate {
                cert {VersionDir}/intermediate.crt
                key {VersionDir}/intermediate.key
            }
        }
    }
}

{CaFqdn} {
    tls {
        issuer internal {
            ca {CaId}
        }
    }
    acme_server {
        ca {CaId}
        lifetime {LeafLifetime}
        challenges http-01
        allow {
            domains {AllowedDomains}
        }
    }
}
```

- `{VersionDir}` 是實際的版本資料夾路徑，不使用固定的 `active` 目錄。
- Caddy 的時間長度不支援 `y`（年）。

### 3.4 撤銷政策

- 離線 Root 工具簽出的 Intermediate 含 CRL Distribution Point（`CA_CRL_URL`），可撤銷 Intermediate。網站憑證不含 CDP，無法個別撤銷。不提供 OCSP。
- CRL 網址須讓所有用戶端持續可連；CRL 到期前由離線 Root 重新產生並發布，即使沒有撤銷任何憑證。
- A-03、A-04 由 Intermediate 的 CDP 下載 CRL，以 Root 驗章，檢查 `nextUpdate` 與 Intermediate 是否被撤銷。
- 部分用戶端不檢查 CRL。私鑰疑似外洩時，撤銷 Intermediate 之外，仍依第 11 節更換 Root。

- 更換 Root 不會讓舊 Intermediate 自動失效；必須在**所有**用戶端移除舊 Root。
- 必須重簽所有仍在使用的網站憑證。
- 不能只等憑證到期。

### 3.5 已接受風險：不使用 EAB

以防火牆與網域政策限制。來源 IP 限制不等於身分驗證：允許的主機一旦遭控制，攻擊者可申請政策範圍內的憑證。

- ACME 帳戶金鑰受 NTFS ACL 保護，不放入一般備份、不寫入日誌。
- 保留簽發成功與失敗的申請紀錄，供查核異常。
- 新增 reverse proxy 時重新評估 EAB 或其他身分驗證方式。

### 3.6 `shared.psd1` 一致性

- A-01 顯示 SHA-256。
- B-01、C-01 以參數輸入中央 CA 的雜湊值，**不一致即停止**。
- 各主機記錄該值；後續腳本發現檔案已變更即停止，需重跑 `01` 確認。

### 3.7 腳本完整性

- 套件目錄只允許 Administrators、SYSTEM 修改。
- 打包時產生 `manifest.sha256`，涵蓋 `00-Common.ps1` 與所有 A、B、C 腳本。
- A-01、B-01、C-01 以參數輸入 manifest 的預期 SHA-256（由套件目錄以外的管道取得），並記錄於 `state`。
- 各腳本在**載入 `00-Common.ps1` 之前**核對 manifest 與檔案雜湊，不符即停止。
- 此檢查無法防範已取得管理員權限的攻擊者。

## 4. 檔案結構

| 資料夾 | 檔案 |
| --- | --- |
| `Common` | `00-Common.ps1`、`shared.psd1` |
| `A-CA` | `config.psd1`、`01` 至 `05` |
| `B-Gitea` | `config.psd1`、`01` 至 `05` |
| `C-Proxy` | `config.psd1`、`sites.psd1`、`01` 至 `04` |

| B 組腳本 | 職責 |
| --- | --- |
| B-01 | 安裝與 Root 信任（`-RootOnly` 只匯入 Root） |
| B-02 | Caddy reverse proxy 設定 |
| B-03 | Gitea 切換 |
| B-04 | 一般驗證 |
| B-05 | Intermediate 更換後重新申請網站憑證（`-Emergency` 不放回舊憑證）；不重跑 B-03、不修改 `app.ini` |

- 各主機都複製**整份套件**，只執行自己那一組。
- `00-Common.ps1` 是共用函式（讀參數、替換 `{domain}`、寫檔、下載、紀錄、檢查），不需單獨執行。
- 共用參數只寫在 `shared.psd1`，`config.psd1` 不得重複定義，重複時停止。
- 各腳本啟動時檢查 `shared.psd1` 雜湊值（見 3.6）。

## 5. 參數檔

### 5.1 `shared.psd1`（各主機相同）

| 參數 | 預設值 | 說明 |
| --- | --- | --- |
| `Domain` | `dev.foo.bar.tw` | 客戶主要修改項 |
| `CaFqdn` | `ca.{domain}` | 中央 CA 名稱 |
| `CaId` | `corp` | 決定 ACME 網址路徑 |
| `CaddyVersion` | `2.11.9` | 變更版本須重做第 10 節實測 |
| `InstallDir` | `C:\caddy` |  |
| `MaxClockSkewSeconds` | 60 | 時間誤差上限 |
| `TimeSource` | `time.windows.com` | NTP 主機（FQDN 或 IP）；可改為內部 NTP |

### 5.2 中央 CA

| 參數 | 預設值 | 說明 |
| --- | --- | --- |
| `AllowedDomains` | `@('*.{domain}')` | 僅允許單層子網域，拒絕裸網域與兩層以上 |
| `NameConstraint` | `{domain}` |  |
| `IntermediateYears` | 3 | 期望效期；天數換算見 A-02 |
| `RenewBeforeMonths` | 6 | 開始警告的門檻 |
| `LeafLifetime` | `168h` | 可依需求縮短；短於 24 小時時顯示警告 |
| `LeafMarginDays` | 7 | Intermediate 剩餘效期的緩衝天數 |
| `StopOnCriticalExpiry` | `$false` | 進入危急狀態時是否自動停止中央 CA |
| `MonitorTime` | `08:00` | 每日檢查時間 |
| `IntermediateCN` | `Dev CI Intermediate CA` |  |
| `OpenSslPath` | Git for Windows 內附的 `openssl.exe` |  |
| `AcmeClientAddresses` | Gitea 主機 IP | 允許連 443 的來源，日後加入其他 reverse proxy |

### 5.3 Gitea

| 參數 | 預設值 |
| --- | --- |
| `GiteaFqdn` | `gitea.{domain}` |
| `AcmeDirectory` | `https://{CaFqdn}/acme/{CaId}/directory` |
| `RootCertPath` | `C:\caddy\certs\root.crt` |
| `GiteaHttpPort` | 3000 |
| `AppIniPath` | `C:\gitea\custom\conf\app.ini`（依實際安裝修改） |
| `GiteaServiceName` | `gitea` |
| `CaAddress` | 中央 CA IP |
| `RunnerAddresses` | Runner IP |
| `OfficeSubnets` | `192.168.4.0/24` |
| `OpenSslPath` | Git for Windows 內附的 `openssl.exe` |
| `MonitorTime` | `08:00`（主機本地時間，`HH:mm`） |

## 6. A 組：中央 CA

### A-01 安裝

- **動作：** 檢查腳本完整性、權限、參數與時間同步；檢查殘留的憑證環境變數；下載、驗證、解壓 Caddy；建立目錄。
- **權限：** 安裝目錄先限定 SYSTEM 與 Administrators。
- **雜湊值：** 顯示並記錄 `shared.psd1` 的 SHA-256；記錄 manifest 的預期雜湊值。
- **停止條件：** 雜湊值不符；時間未同步或誤差過大；`AllowedDomains` 超出 `NameConstraint` 或包含多層子網域規則；找不到 OpenSSL。

### A-02 產生金鑰與 CSR

- **動作：** 在以時間命名的新資料夾產生 ECDSA P-256 私鑰與 CSR。
- **輸出：** `intermediate.csr`、`intermediate.ext`、簽署指令說明檔。
- **擴充欄位：** `CA:TRUE, pathlen:0`、`keyCertSign, cRLSign`、SKI、AKI、`nameConstraints`。
- **效期天數：** 「簽署日加 `IntermediateYears` 年」的實際天數（例如 2026-12-30 簽 3 年為 1096 天）。說明檔列出天數、假定簽署日與指令；簽署日不同時須重新計算。
- **私鑰：** 不加密碼，以檔案權限保護；除 8.1 的加密備份外不離開本機。

### 手動：Root CA 簽署

1. 將 CSR 與 `.ext` 帶到離線主機。
2. 由離線 OpenSSL Root CA 依說明檔簽署。效期在此步驟決定，CSR 與 `.ext` 的擴充欄位都不決定效期。使用 `openssl x509 -req` 時範例如下（`.ext` 含區段名稱時加 `-extensions`）；使用 `openssl ca` 時以 `-days` 或 `-enddate` 指定。

   ```
   openssl x509 -req -in intermediate.csr -CA root.crt -CAkey root.key -CAcreateserial -days {Days} -sha256 -extfile intermediate.ext -out intermediate.crt
   openssl x509 -in intermediate.crt -noout -startdate -enddate
   ```
3. 只把 `intermediate.crt`、`root.crt` 帶回，放到指定的 `inbox` 資料夾。A-03 將兩者複製到該版本資料夾，Caddyfile 指向版本資料夾內的檔案。

### A-03 啟用或更換 Intermediate

- **版本認定：** 目前生效版本以 `state\active-ca.json` 為準，不以資料夾時間判斷。待啟用版本取最新資料夾，列出路徑並經使用者確認。
- **`active-ca.json` 內容：** 版本資料夾、Intermediate 與 Root 指紋、啟用時間、上次驗證成功時間。
- **互斥：** 全程（含回滾）持有 Named Mutex `Global\InternalCA-Maintenance`。內部呼叫 A-04 驗證時在同一程序、同一執行緒執行。
- **事件來源：** 註冊 Windows 事件來源 `InternalCA`。
- **事前檢查：** 時間同步；憑證鏈；憑證與私鑰公鑰相符；Basic Constraints、Key Usage、SKI、AKI、Name Constraints；`NotBefore`／`NotAfter`；實際效期與參數相符（容許差 1 天）；效期未超過 Root；`NotAfter - UtcNow > LeafLifetime + LeafMarginDays`。CRL 可下載、未過期且此 Intermediate 未被撤銷；允許 CRL Distribution Point 擴充欄位。
- **切換順序：**
  1. 匯入 `root.crt`（先記錄指紋是否已存在），備份 Caddyfile。
  2. 停止服務，確認 Caddy 程序已完全結束。
  3. 依 7.2 將 `ca.{domain}` 站台憑證快取移到備份區。
  4. 產生 Caddyfile（3.3），執行 `caddy validate`。
  5. 註冊服務（首次）、授予權限、設定防火牆、啟動服務。
  6. 確認站台憑證由新 Intermediate 簽發。
  7. 成功後才更新 `active-ca.json`。
  8. 建立或更新監控排程（6.2）。
- **`active-ca.json` 寫入：** 先寫同一磁碟區的 `active-ca.json.tmp`，重新讀取並驗證 JSON、指紋與版本資料夾；已有正式檔時以 `[System.IO.File]::Replace` 替換，首次建立時以 `Move` 改名。失敗時保留原檔。
- **輸出：** Root 與 Intermediate 指紋（SHA-256 與 Thumbprint）、到期日、建議重簽日期。
- **失敗處理：** 依 6.1 回滾；首次安裝失敗則停止服務。
- **注意：** 更換期間 ACME 服務短暫中斷，應在網站憑證剩餘效期充足時執行。完成後需在各 reverse proxy 主機執行 B-05。

### A-04 驗證與監控

- 服務為執行中（`sc.exe query caddy`）。
- ACME directory 網址可連線。
- 伺服器送出的憑證鏈包含目前的 Intermediate，SAN 含 `ca.{domain}`。
- 實際簽發的網站憑證 `NotAfter` 不晚於 Intermediate 的 `NotAfter`。
- 資料位於 `{InstallDir}\data`，服務帳號與管理者的 `%AppData%` 沒有第二套正式資料。
- 手動模式同樣取得 Mutex；取不到時顯示「作業進行中」後結束。
- 顯示 Intermediate 剩餘天數，依 6.2 判定狀態。
- 解析 `gitea.{domain}` 得到內部 IP。
- 檢查時間同步與殘留的憑證環境變數。

### A-05 CA 端診斷

在中央 CA 執行，部署新站台前由管理者使用。

- **輸入：** FQDN 清單與預期 IP。
- **檢查：** 以中央 CA 實際的解析結果（含 `hosts`）比對 A、AAAA，不得有指向他處的位址；Proxy 已啟動時再測 TCP 80。
- 只讀取，不變更設定。通過不代表簽發必定成功，仍以實際簽發為最後判定。

**新增 ACME 用戶端：** 管理者更新 `AcmeClientAddresses`（填中央 CA 實際看到的來源 IP），再以現行版本執行 A-03。

### 6.1 A-03 回滾範圍

| 項目 | 處理 |
| --- | --- |
| 基準版本 | `active-ca.json` 記錄的版本（失敗時不更新） |
| Caddyfile | 還原備份，指回生效版本 |
| Intermediate 新舊資料夾 | 全部保留，不覆蓋、不刪除 |
| `ca.{domain}` 站台憑證快取 | 隔離新版快取，還原舊快取或由生效版本重簽 |
| `LocalMachine\Root` | 預設保留；僅移除本次新增者（見下） |
| 各版本的 `root.crt` | 隨 Intermediate 版本資料夾保存，不覆蓋 |
| ACME 帳戶與資料庫 | 不變動 |

**Root 移除條件：** A-03 匯入前以指紋（Thumbprint）檢查信任存放區並記錄結果。只有「執行前不存在、由本次匯入」的憑證，回滾時才移除。沿用同一張 Root 的一般重簽不會移除任何憑證；更換 Root 失敗時只移除新 Root，舊 Root 保留（Root 洩漏情境除外，見第 11 節）。

回滾時先停止服務，還原後依第 3 節「回滾前檢查」驗證，通過才啟動，再執行 A-04。若已有主機執行過 B-05，需以舊指紋再執行一次。

### 6.2 Intermediate 到期監控

**CRL 檢查**（A-04 手動與排程模式）

| 狀況 | 事件類型／ID | 處理 |
| --- | --- | --- |
| CRL 距 `nextUpdate` 少於 30 天 | Warning／2002 | 重新產生並發布 |
| CRL 無法下載、驗章失敗或已過期 | Error／3004 | 立即修復 |
| Intermediate 已撤銷 | Error／3005 | 停止中央 CA |


A-03 建立 Windows 工作排程器工作，執行 A-04 的排程模式。

**排程條件**

- 觸發：每日 `MonitorTime`，以及開機後延遲 5 分鐘。
- 以 SYSTEM 非互動執行，指定 `powershell.exe` 與腳本完整路徑、工作目錄，使用 `-NoProfile -NonInteractive`。
- 執行原則須允許本套件腳本。不依賴使用者 Profile 或環境變數。
- 最長執行 10 分鐘，保留上次結果與結束代碼。
- 取不到 Mutex 時記錄「作業進行中，略過」（Information／1001），不視為故障。取得遭遺棄（abandoned）的 Mutex 時視為已取得，並寫入腳本紀錄。

**狀態判定**（符合多項時取較嚴重者）

| 狀態 | 條件（Intermediate 剩餘效期） | 事件類型／ID | 處理 |
| --- | --- | --- | --- |
| 正常 | 多於 `RenewBeforeMonths` | 僅寫腳本紀錄 | 無 |
| 警告 | `RenewBeforeMonths` 以內 | Warning／2001 | 安排重簽 |
| 危急 | 不超過 `LeafLifetime` 加 `LeafMarginDays` | Error／3001 | `StopOnCriticalExpiry` 為 `$true` 時停止中央 CA |
| 已過期 | `UtcNow >= NotAfter` | Error／3002 | 一律停止中央 CA |

- 服務未執行、憑證鏈不符等其他檢查失敗，寫入 Error／3003。
- `StopOnCriticalExpiry` 為 `$false` 時，不代表已簽發的憑證在 Intermediate 到期後仍可使用。
- 停止簽發無法避免中斷：Intermediate 到期後整條鏈即失效。監控的目的是提早完成重簽。
- 恢復簽發需以 A-03 成功啟用新 Intermediate。
- 事件記錄需有人查看或由既有監控系統收集（見第 12 節）。

**到期測試：** 手動模式接受 `-SimulatedUtcNow`，依模擬時間判定並執行上表處理，紀錄與事件註明「測試」；排程模式禁用此參數。測試後需手動啟動服務。

## 7. B 組：Gitea 主機

事前需將 `root.crt` 放到 `RootCertPath`。

Gitea 主機的 Caddyfile 全域同樣設定 `admin off`、`persist_config off`、`skip_install_trust` 與 `storage file_system`，並加入：

```
cert_issuer acme {
    dir https://{CaFqdn}/acme/{CaId}/directory
    disable_tlsalpn_challenge
}
servers {
    protocols h1 h2
}
```

上列內容與其他全域選項放在同一個全域區塊，不使用 `acme_ca`。

### B-01 安裝

- **動作：** 同 A-01 的完整性、時間同步與環境變數檢查、下載與權限設定；**先比對 `shared.psd1` 雜湊值，再**核對並匯入 `root.crt` 至 `LocalMachine\Root`（記錄指紋與匯入前狀態）。
- **指紋核對：** 必填參數 `-ExpectedRootSha256`，不符即停止、不匯入；匯入後從 `LocalMachine\Root` 讀回再核對。
- **`-RootOnly`：** 保留上述檢查與匯入，不下載、不替換 `caddy.exe`、不重設目錄權限。
- **停止條件：** 找不到 `root.crt`、它不是自簽的 CA 憑證，或指紋不符。

### B-02 設定 Caddy

- **動作：** 產生 ACME reverse proxy 的 Caddyfile；驗證；以服務帳號註冊並設定失敗重啟；授予目錄權限（3.1）；設定防火牆（7.1）。
- **注意：** 此步不啟動服務，避免與 Gitea 目前占用的 port 衝突。

### B-03 切換 Gitea

- **動作順序：**
  1. 備份 `app.ini`，修改 `[server]`，重啟 Gitea。
  2. 在逾時時間內確認 `127.0.0.1:{GiteaHttpPort}` 已監聽、屬於 Gitea 程序、`http://127.0.0.1:{GiteaHttpPort}/api/healthz` 正常，且該 port 未監聽其他位址。
  3. 確認 80、443 沒有任何監聽程序。
  4. 啟動 Caddy，確認 80、443 由 Caddy 監聽。
- **port 被占用時：** 印出 port、PID、程序名稱，**不停止任何占用程序**；還原 `app.ini`、重啟 Gitea 後結束，由人員處理。
- **設定：** `PROTOCOL = http`、`DOMAIN`、`HTTP_ADDR = 127.0.0.1`、`HTTP_PORT`、`ROOT_URL = https://{GiteaFqdn}/`。
- **受信任代理：** `[security]` 設定 `REVERSE_PROXY_LIMIT = 1`、`REVERSE_PROXY_TRUSTED_PROXIES = 127.0.0.1/32`。
- **移除或註解：** `ENABLE_ACME`、`ACME_*`、`REDIRECT_OTHER_PORT`、`PORT_TO_REDIRECT`、`CERT_FILE`、`KEY_FILE`。
- **其他失敗：** 停止 Caddy、還原 `app.ini`、重啟 Gitea。

### B-04 驗證

- 兩個服務皆執行中，中央 CA 可連線。
- `https://{GiteaFqdn}/api/healthz` 回應正常。
- 憑證由目前的 Intermediate 簽發，剩餘效期合理，且到期日不晚於 Intermediate。
- `[security]` 的受信任代理設定與 B-03 一致。
- 資料位於 `{InstallDir}\data`，服務帳號與管理者的 `%AppData%` 沒有第二套正式資料。
- 檢查時間同步與殘留的憑證環境變數。

**排程模式：** B-03 完成後建立每日工作（條件同 6.2 的排程條件），事件來源 `InternalCA-Gitea`（B-02 註冊）。與 B-05 以 `Global\InternalCA-Gitea` 互斥。門檻與事件 ID 同 C-03。

### B-05 Intermediate 更換後重新申請憑證

Caddy 不會因 Intermediate 更換或重啟就換掉既有網站憑證，需執行本步驟。

- **輸入：** A-03 輸出的新 Intermediate 指紋。
- **前置：** A-04 已通過。
- **動作：** 依 7.2 停止 Caddy、只將 `gitea.{domain}` 的憑證快取移到備份區，再啟動 Caddy。
- **驗證：** 新憑證的序號已改變、伺服器送出的 Intermediate SHA-256 符合輸入值、憑證鏈完整。
- **紀錄：** 新舊憑證的序號與 SHA-256。
- **失敗處理：** 停止服務、隔離並保留新憑證資產、放回舊憑證，通過「回滾前檢查」後才啟動。
- **`-Emergency`：** 失敗時隔離新憑證資產，Caddy 維持停止，**不得放回舊憑證**。

### B-04、B-05 共同檢查

- 伺服器送出的 Intermediate 指紋、SAN、完整憑證鏈、`ROOT_URL`。
- 本機 HTTP 會轉向 HTTPS。
- `127.0.0.1:{GiteaHttpPort}` 可連線，`{Gitea 內部 IP}:{GiteaHttpPort}` 無法連線。
- 健康檢查除 HTTP 200 外，一併核對回應內容與監聽程序 PID。

### 7.1 防火牆

**Windows 防火牆（腳本建立）**

| 主機 | Port（TCP） | 允許來源 | 用途 |
| --- | --- | --- | --- |
| 中央 CA | 443 | `AcmeClientAddresses` | ACME |
| Gitea | 443 | `OfficeSubnets`、`RunnerAddresses`、`CaAddress` | 網頁、Git、ACME 驗證 |
| Gitea | 80 | `CaAddress` | ACME 驗證 |

- 只管理腳本自己建立的規則（固定群組名稱），重跑時更新，不重複新增。
- 檢查規則的 Profile、Direction、RemoteAddress、LocalPort，並區分本機與 GPO 規則。
- 發現更寬鬆的既有規則，或防火牆未啟用時，只警告，不自動變更。
- 若主機防火牆由 GPO 或資安單位管理，改為只列提示。

**OPNsense（手動設定，僅提示）**

- Destination NAT：`192.168.4.250:443` 轉到 Gitea 443，來源限辦公室網段。
- 中央 CA 不做 NAT。
- 同網段流量不經過 OPNsense，限制以 Windows 防火牆為準。
- NAT 若有改寫來源 IP，需調整 Gitea 的允許來源。

### 7.2 憑證快取操作防護（A-03、B-05 共用）

1. 停止服務，確認 Caddy 程序已完全結束。
2. 記錄原憑證序號與快取檔案的 SHA-256。
3. 只移動指定 FQDN 的憑證資產到備份區，目標路徑不明確時停止。
4. 不修改 ACME 帳戶、帳戶金鑰與 ACME Server 資料庫。
5. 禁止清空 `data` 目錄。

快取的目錄結構屬於 Caddy 實作細節，以 `2.11.9` 實測結果為準，換版需重新確認。

## 7C. C 組：共用 Reverse Proxy

獨立的 Windows Server 主機，代多個內部網站／Web API 終結 TLS，以主機名稱分流。一個站台對應一個 FQDN（`{name}.{domain}`）與一張憑證。下載、權限、時間同步、指紋、寫檔、完整性沿用第 3 節。

| 編號 | 用途 |
| --- | --- |
| C-01 | 安裝與 Root 信任（`-RootOnly`） |
| C-02 | 依 `sites.psd1` 套用站台（部署、新增、修改、移除） |
| C-03 | 驗證與每日監控 |
| C-04 | Intermediate 更換後重新申請憑證（`-Emergency`） |

### C.1 參數

`config.psd1`：

| 參數 | 預設 | 說明 |
| --- | --- | --- |
| `ProxyIPAddress` | （必填） | 站台 DNS 應指向的位址 |
| `CaServerAddresses` | （必填） | 中央 CA 的 IP，用於防火牆與後端排除清單 |
| `AllowedClientRanges` | （必填） | 允許連入 80、443 的 IP／CIDR |
| `AllowedUpstreamRanges` | （必填） | 允許的後端 IP／CIDR，正規化後比對 |
| `RootCertPath` | `{InstallDir}\certs\root.crt` | Root 憑證 |
| `OpenSslPath` | Git for Windows 內附 | 取得伺服器憑證鏈 |
| `MonitorTime` | `08:00` | 主機本地時間 |

`sites.psd1`：

```powershell
@{
    Sites = @(
        @{ Name = 'api1'; Upstreams = @('http://192.168.1.11:80') }
        @{ Name = 'app'
           Upstreams = @('https://app-be1.dev.foo.bar.tw:443', 'https://app-be2.dev.foo.bar.tw:443')
           HealthPath = '/'; HostHeader = 'upstream'; LoadBalance = 'round_robin' }
    )
}
```

- `Name`：小寫單一 DNS 標籤，不可重複，不可為 `ca`。
- `Upstreams`：一個以上的 `http(s)://主機:port`，主機為 IP 或 FQDN。同一站台須同一 scheme，且全為 IP 或全為 FQDN。
- 後端 IP（FQDN 則解析出的所有 A、AAAA）須在 `AllowedUpstreamRanges` 內；排除 loopback、link-local、IPv4-mapped IPv6、Proxy 所有介面及 `CaServerAddresses`。
- 後端 FQDN 不得與本 Proxy 任何站台 FQDN 相同，否則會形成迴圈。
- FQDN 後端在執行期由 Caddy 重新解析，範圍檢查只在 C-02、C-03 進行，DNS 須由受控人員管理。
- `HealthPath`：多後端時必填，單一後端選填；以 `/` 開頭，不含空白、大括號、查詢字串。
- `HealthInterval`（選填）：預設 `10s`。
- `LoadBalance`（選填）：`round_robin`（預設）、`least_conn`、`ip_hash`、`cookie`、`first`。有狀態的應用用 `cookie`。
- `HostHeader`（選填）：未設定時保留用戶端原始 Host；`upstream` 表示使用後端主機名稱與 port；其他值為固定名稱。
- `TlsServerName`（選填，僅 HTTPS）：控制 SNI 與憑證名稱驗證。IP 後端預設 `{name}.{domain}`；FQDN 後端未設定時，以各後端名稱驗證。設定後套用到該站台所有後端，每台憑證都須包含此名稱。
- 所有欄位通過格式檢查後才寫入 Caddyfile。

### C.2 C-01 安裝

- 載入共用函式前核對 manifest；比對 `shared.psd1` 雜湊值與 `-ExpectedRootSha256`。
- 服務 `caddy` 已存在且非 C 組所建、80／443 被占用、本機已部署 B 組時停止。
- 安裝、匯入 Root、依 3.1 授權、註冊服務與防火牆，不啟動。
- 確認可連到 ACME directory，否則停止並提示檢查 `AcmeClientAddresses`。
- `-RootOnly`：只做檢查與 Root 匯入，不替換程式、不改權限。

### C.3 C-02 套用站台

**輸入：** 目前 Intermediate 的 SHA-256。

**事前檢查**（任一失敗即不變更現況）

- 參數格式與後端限制。
- 本機解析的 A 記錄指向 `ProxyIPAddress`，不得有指向他處的 AAAA。中央 CA 端由 A-05 檢查。
- 所有後端 TCP 可連線並通過健康檢查；有後端失敗時停止，除非指定 `-AllowDegraded`（至少一台須健康）。
- 每台 HTTPS 後端的憑證受本機信任且名稱相符。
- ACME directory 可連線。
- 顯示新增、修改、移除的差異並確認；移除須加 `-AllowRemove`。

**Caddyfile**（由腳本產生，不手動編輯；路徑轉為正斜線，不得殘留未替換的變數）

```
{
    admin off
    persist_config off
    skip_install_trust
    storage file_system {
        root C:/caddy/data
    }
    cert_issuer acme {
        dir https://ca.{domain}/acme/{CaId}/directory
        disable_tlsalpn_challenge
    }
    servers {
        protocols h1 h2
    }
}
api1.{domain} {
    reverse_proxy http://192.168.1.11:80
}
app.{domain} {
    reverse_proxy https://app-be1.{domain}:443 https://app-be2.{domain}:443 {
        header_up Host {upstream_hostport}
        lb_policy round_robin
        lb_try_duration 5s
        health_uri /
        health_interval 10s
        health_timeout 5s
        health_status 2xx
        transport http
    }
}
```

- `header_up Host`：HTTPS 後端一律產生（`{host}`、`{upstream_hostport}` 或固定值）；HTTP 後端只在設定 `HostHeader` 時產生。
- 固定 `HostHeader` 或保留原始 Host 時，健康檢查以 `health_headers` 帶相同的 `Host`（後者填站台 FQDN）。健康檢查的 Host 與 SNI 行為須實測。
- 有 `TlsServerName` 時在 `transport http` 區塊加入 `tls_server_name`。
- 後端憑證須由受信任的 CA 簽發，禁止 `tls_insecure_skip_verify`。

**套用流程**

1. 產生設定並驗證（第 3 節）。
2. 備份現行 Caddyfile，原子替換，重啟服務。所有站台會短暫中斷。
3. 逐站以正確 SNI 連線，驗證 SAN、Intermediate 指紋、憑證鏈、效期。每站逾時 120 秒，分別記錄。
4. 任一失敗即還原上一版設定，通過「回滾前檢查」後啟動並再驗證。首次部署失敗則停止服務。
5. 成功後建立或更新每日排程。

**回滾與憑證資產**

| 資產 | 處理 |
| --- | --- |
| 原有站台憑證、ACME 帳戶金鑰 | 不移動、不刪除 |
| 新增站台的憑證資料 | 隔離保留 |
| 只修改後端的站台 | 不重新申請 |
| 移除站台的憑證資料 | 新設定驗證成功後才移至備份 |

### C.4 C-03 驗證與監控

- 逐站檢查 DNS、HTTP 轉 HTTPS、憑證鏈、SAN、Intermediate 指紋、到期日不晚於 Intermediate、後端健康。
- 另檢查服務、開機自啟、防火牆、UDP 443 未監聽、時間同步。單一站台失敗仍檢查其餘站台，最後以非零代碼結束。
- **健康檢查：** 逐台後端執行。GET，逾時 5 秒（可調），只有 2xx 成功，不跟隨轉向；Host 與 SNI 規則同 Caddyfile，HTTPS 驗證憑證鏈與名稱。部分失敗為 Warning／2103，全部失敗為 Error／3103。PowerShell 5.1 以 `SslStream` 實作 HTTPS 檢查。
- **排程模式：** SYSTEM 執行，事件來源 `InternalCA-Proxy`（C-01 註冊）。效期取自實際憑證；短於 48 小時時每 15 分鐘執行，否則每日執行。B-04 相同。
- **短效期限制：** 網站憑證在剩約三分之一時續約；中央 CA 停機超過剩餘時間即有站台過期（4 小時效期約 80 分鐘）。

| 狀況 | 事件類型／ID |
| --- | --- |
| 網站憑證剩餘少於效期的 1/4 | Warning／2101 |
| 剩餘少於效期的 1/8 或已過期 | Error／3101 |
| 部分後端不健康 | Warning／2103 |
| 服務、憑證鏈或後端檢查失敗 | Error／3103 |

### C.5 C-04 重新申請憑證

- **輸入：** 新 Intermediate 的 SHA-256。
- **動作：** 停止服務，依 7.2 將各站台憑證移至備份，啟動，逐站驗證；不動 ACME 帳戶金鑰。
- **任一站台失敗即整批處理：**
  - 一般模式：停止服務、隔離新憑證、還原全部舊憑證，通過「回滾前檢查」後啟動並驗證。
  - `-Emergency`：停止服務、隔離新舊憑證，維持停止。

### C.6 互斥

C-02、C-03、C-04 共用 `Global\InternalCA-Proxy`，SYSTEM 與 Administrators 可使用；結束或例外都要釋放。手動執行等候 30 秒仍取不到即停止，排程取不到則略過（Information／1001）。取得 abandoned mutex 時，先確認服務、Caddyfile 與紀錄一致才繼續。

### C.7 主機與網路

| 項目 | 設定 |
| --- | --- |
| Proxy 入站 TCP 443 | `AllowedClientRanges` |
| Proxy 入站 TCP 80 | `AllowedClientRanges`、`CaServerAddresses` |
| 中央 CA 入站 TCP 443 | `AcmeClientAddresses` 含 Proxy |
| 後端入站 | 只允許 Proxy |
| 後端應用 | 只信任 Proxy 傳入的 `X-Forwarded-*` |

僅供內部開發測試，不對網際網路開放。

### C.8 備份

備份 `data`、Caddyfile、`config.psd1`、`sites.psd1`、`shared.psd1`；含網站私鑰，限制存取。

### C.9 Gitea 集中（選用，不寫腳本）

在 `sites.psd1` 加入 `gitea`，手動將 `HTTP_ADDR` 改為 LAN IP、`REVERSE_PROXY_TRUSTED_PROXIES` 改為 Proxy IP，port 3000 只允許 Proxy，並停用該主機的 B 組服務。Git over SSH 不經 Proxy。

## 8. 維運

| 事件 | 處理 |
| --- | --- |
| Intermediate 進入警告期（到期前 6 個月） | 先備份，再重跑 A-02、手動簽署、A-03、A-04、B-05；失敗依 6.1 回滾 |
| Intermediate 進入危急狀態 | 立即完成重簽 |
| Intermediate 已過期 | 服務停止，視為中斷；完成重簽並以 A-03 啟用後恢復 |
| Intermediate 私鑰疑似外洩 | 立即停止中央 CA 服務，依第 11 節緊急更換 Root |
| 網站私鑰外洩 | 清除該主機的私鑰與憑證快取後重新申請；舊憑證在到期前仍受信任 |
| 更換 Root | 依第 11 節 |
| 更換網域 | 改 `shared.psd1` 並複製到各主機；A-02 起重做並重簽；重跑 B-02 至 B-04；更新 DNS |
| Intermediate 私鑰遺失 | 回 Root CA 重簽 |

### 8.1 備份與還原

| 備份內容 | 類別 | 還原目的 |
| --- | --- | --- |
| Caddyfile、參數檔 | 一般 | 還原服務設定 |
| `root.crt`、`intermediate.crt` | 一般 | 還原信任鏈設定 |
| Intermediate 私鑰 | 敏感 | 還原簽發能力 |
| `data`（帳戶金鑰、資料庫、網站私鑰） | 敏感 | 還原 ACME 帳戶與憑證管理狀態 |

- Intermediate 私鑰與 `data` 分開加密、分開存放。
- 備份清單記錄各檔案的 SHA-256。
- 敏感備份的讀取權限與一般管理作業分開。
- 上線前實際還原測試 `data` 與 Intermediate 私鑰各一次。

## 9. 驗收標準

1. 用戶端只匯入 Root CA，即可正常開啟 Gitea 網頁。
2. 暫時將 `LeafLifetime` 調短，重新申請憑證後確認會自動續約，測完改回 `168h`。
3. 申請 `{domain}` 以外的名稱、裸網域或兩層以上子網域會被拒絕。
4. 重開機後兩台服務自動恢復。
5. 兩台的 `caddy.exe version` 相同，且符合 `CaddyVersion`。
6. 產生的 Caddyfile、`app.ini` 開頭沒有 BOM。
7. 非管理者帳號無法讀取 Intermediate 私鑰。
8. 非允許來源無法連線到受限的 port。
9. `shared.psd1` 不一致時，B-01 停止。
10. 沿用同一 Root 時刻意讓 A-03 失敗，回滾後 Root 仍受信任，服務恢復正常。
11. Root、Intermediate 指紋與選定版本一致。
12. 網站憑證的簽發者是外部 Intermediate。
13. wildcard 申請被拒絕。
14. IP SAN 申請被拒絕。
15. 多層子網域申請被拒絕。
16. 中央 CA 將 Gitea FQDN 解析為內部 IP。
17. 辦公室與 Runner 無法直接連 Gitea 的 port 3000。
18. 指定目錄只有 Service SID 與管理者可依 3.1 存取。
19. 服務重啟後 `data` 路徑與內容一致。
20. 更換設定的流程不發生資料庫鎖定。
21. 更換 Intermediate 並執行 B-05 後，新憑證使用新 Intermediate。
22. 回滾後舊 Intermediate 恢復簽發。
23. 服務異常終止後依策略重啟（正常停止與關機分開測試）。
24. 回滾不移除原本已存在的 Root。
25. 用 OpenSSL 以測試用憑證驗證 Name Constraints：網域外名稱驗證失敗，與 ACME 政策分開測試。
26. 啟動 Caddy 並經過至少一個 PKI 維護週期（預設 10 分鐘）後，外部 Intermediate 檔案未被修改，`data` 內未產生另一套 Intermediate。
27. 暫時調高 `RenewBeforeMonths`、`LeafMarginDays`，監控正確進入警告與危急狀態並寫入事件；啟用 `StopOnCriticalExpiry` 時服務停止。測完改回原值。
28. Intermediate 剩餘效期不足時，A-03 拒絕啟用。
29. 時間誤差超過上限時，A-01、B-01、A-03 停止。
30. 中斷 `active-ca.json` 寫入後，原檔仍完整可讀。
31. B-05 前後 ACME 帳戶金鑰的雜湊值不變。
32. 管理者帳號與服務都未在 `%AppData%` 產生另一套正式資料。
33. Root 指紋錯誤時，B-01 停止且不匯入。
34. A-03 執行期間，A-04 排程略過檢查。
35. 用戶端偽造 `X-Forwarded-For` 時，Gitea 仍記錄實際來源。
36. 腳本或共用函式雜湊不符時停止。
37. 排程在無人登入時以 SYSTEM 正常執行。
38. 計畫性更換期間，新舊 Root 鏈都可驗證。
39. 緊急更換後，舊 Root 不再受信任。
40. `B-01 -RootOnly` 不改變 `caddy.exe` 與目錄權限。
41. `B-05 -Emergency` 失敗時服務維持停止。
42. 以 `-SimulatedUtcNow` 模擬過期，寫入事件並停止服務。
43. 由 `sites.psd1` 部署兩個站台，皆取得憑證並可連線。
44. 新增第三個站台不改變既有站台的憑證序號。
45. DNS 未指向 Proxy 時，C-02 停止且不變更現況。
46. 套用失敗時還原上一版設定，原站台恢復服務。
47. 未加 `-AllowRemove` 時不移除站台。
48. 後端憑證不受信任時連線失敗。
49. 重開機後 Proxy 服務自動啟動，各站台正常。
50. 站台憑證自動續約成功。
51. 非允許來源無法連到 Proxy。
52. C-04 成功改用新 Intermediate。
53. ACME 只使用 HTTP-01。
54. 中央 CA 端解析錯誤時，部署失敗，原有站台與憑證不受影響。
55. 有指向他處的 AAAA 記錄時停止部署。
56. 未授權的後端位址被拒絕。
57. HTTPS 後端名稱不符時連線失敗。
58. HTTPS 後端的 Root 不受信任時連線失敗。
59. 新增站台失敗後，原有憑證與帳戶金鑰不變。
60. C-04 部分失敗時，一般與 Emergency 模式處理正確。
61. UDP 443 未監聽；非允許來源無法連 TCP 443。
62. 服務帳號無法修改 Caddyfile、腳本與 manifest，無法讀取 `state`。
63. 排程能偵測即將過期與檢查失敗。
64. `HostHeader` 不影響 TLS SNI。
65. `TlsServerName` 與後端 SAN 不符時停止部署。
66. 舊憑證鏈失效時，回滾不啟動服務。
67. Mutex 阻止 C-02、C-03、C-04 並行。
68. 健康檢查遇 3xx、4xx、5xx 判為失敗。
69. OpenSSL 雜湊不符時停止檢查。
70. 一台後端停止時，站台仍可使用並產生 Warning；全部停止時回 503 並產生 Error。
71. 後端 FQDN 解析到允許範圍外，或與站台 FQDN 相同時，C-02 停止。
72. `HostHeader` 三種模式（原始、`upstream`、固定值）送出的 Host 正確。
73. CRL 過期、無法下載或 Intermediate 已撤銷時，A-04 產生對應事件。
74. 短效期憑證的監控頻率與比例門檻正確。

續約紀錄需含：首次簽發時間、`NotBefore`／`NotAfter`、續約時間、新序號、新舊簽發者、服務狀態。第 13、14 項需另備可指定識別名稱的 ACME 測試工具。

## 10. 實測項目

### 已完成的 PoC（Linux，Caddy 2.11.9，臨時 CA，非 Windows）

| 項目 | 結果 |
| --- | --- |
| 只給 Root 憑證、不給 Root 私鑰 | 外部 Intermediate 簽發正常 |
| `allow` 設為 `*.dev.test` | 單層通過；裸網域、兩層、其他網域被拒 |
| `challenges http-01`、168 小時效期 | 簽發正常 |
| 服務運作中執行 `validate` | 因資料庫鎖定而失敗 |
| 更換 Intermediate 後僅重啟 | 兩端仍使用舊憑證 |
| 清除兩端憑證快取後重啟 | 改由新 Intermediate 簽發 |
| `intermediate_lifetime 3y` | 設定載入失敗（不支援 `y`） |
| `ca` 區塊內寫 `install_trust false` | 設定載入失敗（無此選項） |
| Intermediate 剩 1 天時申請 168h 憑證 | **仍簽發成功**，網站憑證到期日晚於 Intermediate |
| 使用外部 Intermediate 啟動（短時間觀察） | `data` 內未產生另一套 Intermediate |

### 已完成的 PoC（Windows Server 2022，PowerShell 5.1，Caddy 2.11.9，手動）

2027-01-02 由使用者執行回報。

| 項目 | 結果 |
| --- | --- |
| 中央 CA 服務、ACME directory | 通過 |
| 離線 Root 工具簽署、撤銷、重簽 Intermediate | 通過 |
| Gitea 以 `cert_issuer` 取得憑證、網頁與 Git 操作 | 通過 |
| 政策拒絕（裸網域、兩層、其他網域） | 通過 |
| 自動續約（1 小時效期） | 通過 |
| 異常終止後重啟、重開機自啟 | 通過 |
| 回滾、後端驗證失敗、單站簽發失敗、換 Intermediate | 通過 |
| 多後端與健康檢查（C 組手動設定） | 通過 |
| 服務運作中執行 `validate` | 通過（與 Linux 不同） |
| 事件記錄寫入（中央 CA） | 通過 |
| 憑證快取路徑 | `C:\caddy\data\certificates` |

### Windows 待驗證

- 服務帳號的有效存取權（無法寫入 Caddyfile、無法讀取 `state`）。
- 各主機 UDP 443 未監聽；中央 CA 是否監聽 TCP 80。
- 防火牆來源限制（PoC 的 Gitea 規則未限制來源）。
- Intermediate 檔案雜湊比對、短效 Intermediate 的簽發行為。
- CRL 下載與各用戶端的撤銷檢查行為。
- 健康檢查的 Host 與 SNI。
- 監控排程、Named Mutex、`-RootOnly`、`-Emergency`。

## 11. Root 更換 Runbook

### 11.1 受信任 Root 的用戶端清單

更換前先盤點。凡匯入過舊 Root 的系統都必須列入。清單同時記錄新舊 Root 的 SHA-256 與 Thumbprint。舊 `root.crt` 以含指紋的檔名另存，確認全部用戶端完成更換前不得刪除。

| 用戶端 | 信任存放區 | 負責人 | 新 Root 已部署 | 舊 Root 已移除 |
| --- | --- | --- | --- | --- |
| 中央 CA | Windows `LocalMachine\Root` |  |  |  |
| Gitea 主機 | Windows `LocalMachine\Root` |  |  |  |
| 共用 Proxy | Windows `LocalMachine\Root` |  |  |  |
| HTTPS 後端主機 | 依作業系統與服務 |  |  |  |
| Runner | 依作業系統與工具 |  |  |  |
| 開發機 | Windows、Git、Java、Firefox 等 |  |  |  |

開發機與 Runner 的部署、移除屬本套腳本範圍外的人工作業。

### 11.2 計畫性更換

1. 離線建立新 Root。
2. 將新 Root 部署到清單內所有用戶端，新舊並存。Gitea 用 `B-01 -RootOnly`，Proxy 用 `C-01 -RootOnly`。
3. 中央 CA 執行 A-02、新 Root 簽署、A-03。
4. 執行 B-05、C-04；HTTPS 後端重新簽發自身憑證。只有 Caddyfile、ACME URL、CA ID 或代理設定變更時才重跑 B-02。
5. 驗證所有用戶端可正常連線。
6. 確認 Proxy 的所有 HTTPS 後端都不再使用舊鏈後，從所有用戶端移除舊 Root。

### 11.3 Root 或 Intermediate 私鑰疑似外洩

不為了平順過渡而保留舊 Root，接受服務中斷。

1. 停止中央 CA 服務。
2. 立即通知清單內負責人，從所有用戶端移除舊 Root。
3. 離線建立新 Root。
4. 將新 Root 部署到所有用戶端。
5. 執行 A-02、簽署、A-03（不得沿用舊私鑰）。
6. 重簽所有網站憑證（`B-01 -RootOnly`、`B-05 -Emergency`；`C-01 -RootOnly`、`C-04 -Emergency`；HTTPS 後端各自重簽）。
7. 驗證舊憑證鏈在各用戶端不再受信任。

- 移除舊 Root 由各主機管理者人工執行，例如以系統管理員執行 `certutil -delstore Root <舊 Thumbprint>`，之後確認存放區內已無該指紋。
- 緊急情境下 A-03 失敗時，回滾**不得**指回外洩的版本，服務維持停止。

## 12. 待決定事項

| 事項 | 目前預設 | 需決定 |
| --- | --- | --- |
| 到期警告通知管道 | 只寫 Windows 事件記錄 | 是否接入郵件或既有監控系統，以及由誰查看 |
| 危急時是否自動停止簽發 | 不停止 | 是否改為停止 |
| 用戶端清單與負責人 | 空白 | 填寫 11.1 |