# 階段 1：Windows 手動 PoC 操作清單

對應規格書 v0.9。分為 **1A**（第 0 至 7 節：中央 CA 與 B 組）與 **1B**（第 8 節：共用 Proxy）；1A 通過後才做 1B。指令均以**系統管理員 Windows PowerShell 5.1** 執行。指令尚未在 Windows 實測，遇到差異請記下實際指令與訊息。

## 0. 環境與紀錄

| 代號 | 主機 | 範例 IP |
| --- | --- | --- |
| R | 離線 Root（測試用） | 不需網路 |
| C | 中央 CA，Windows Server，`ca.dev.example.com` | 192.168.10.10 |
| G | Gitea，`gitea.dev.example.com` | 192.168.10.21 |

- 網域與 IP 請換成實際值。**不可使用正式 Root 私鑰。**
- R、C、G 安裝 Git for Windows；C、G 開始前建立快照。
- C、G 沒有內部 DNS 時，在 `C:\Windows\System32\drivers\etc\hosts` 加入兩筆名稱。

每個新的 PowerShell 視窗先設定：

```powershell
$ssl = "C:\Program Files\Git\usr\bin\openssl.exe"
```

- [ ] 0.1 記錄版本（C、G）

```powershell
(Get-CimInstance Win32_OperatingSystem).Caption
$PSVersionTable.PSVersion
& $ssl version
```

結果：

- [ ] 0.2 時間偏差（C、G）。記錄完整輸出格式與系統語系。

```powershell
w32tm /stripchart /computer:time.windows.com /samples:5 /dataonly
(Get-Culture).Name
```

預期：偏差小於 60 秒。結果：

## 1. 安裝 Caddy（C、G）

- [ ] 1.1 下載、驗證、解壓

```powershell
New-Item -ItemType Directory -Force C:\caddy\data, C:\caddy\logs\caddy, C:\caddy\pki, C:\caddy\certs
Set-Location C:\caddy
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$base = "https://github.com/caddyserver/caddy/releases/download/v2.11.9"
$zip = "caddy_2.11.9_windows_amd64.zip"
Invoke-WebRequest "$base/$zip" -OutFile $zip -UseBasicParsing
Invoke-WebRequest "$base/caddy_2.11.9_checksums.txt" -OutFile checksums.txt -UseBasicParsing
(Get-FileHash $zip -Algorithm SHA512).Hash.ToLower()
Select-String -Path checksums.txt -SimpleMatch $zip
Expand-Archive $zip -DestinationPath C:\caddy -Force
.\caddy.exe version
```

預期：雜湊一致，版本為 2.11.9。結果：

- [ ] 1.2 限制目錄權限

```powershell
icacls C:\caddy /inheritance:r /grant:r "*S-1-5-18:(OI)(CI)F" "*S-1-5-32-544:(OI)(CI)F"
```

結果：

## 2. 測試 Root 與 Intermediate

- [ ] 2.1 建立測試 Root（R，在空資料夾執行）

```powershell
@"
[req]
distinguished_name = dn
prompt = no
x509_extensions = v3_ca
[dn]
CN = PoC Test Root CA
[v3_ca]
basicConstraints = critical,CA:TRUE
keyUsage = critical,keyCertSign,cRLSign
subjectKeyIdentifier = hash
"@ | Set-Content root.cnf -Encoding ascii
& $ssl req -x509 -new -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes -keyout root.key -out root.crt -days 9131 -sha256 -config root.cnf
```

- [ ] 2.2 產生 Intermediate 金鑰與 CSR（C）

```powershell
New-Item -ItemType Directory C:\caddy\pki\v1
Set-Location C:\caddy\pki\v1
& $ssl ecparam -name prime256v1 -genkey -noout -out intermediate.key
& $ssl req -new -key intermediate.key -subj "/CN=Dev CI Intermediate CA" -out intermediate.csr
```

- [ ] 2.3 簽署（R；先把 `intermediate.csr` 帶過來）

```powershell
@"
basicConstraints = critical,CA:TRUE,pathlen:0
keyUsage = critical,keyCertSign,cRLSign
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always
nameConstraints = critical,permitted;DNS:dev.example.com
"@ | Set-Content intermediate.ext -Encoding ascii
$days = ((Get-Date).AddYears(3) - (Get-Date)).Days
& $ssl x509 -req -in intermediate.csr -CA root.crt -CAkey root.key -CAcreateserial -days $days -sha256 -extfile intermediate.ext -out intermediate.crt
& $ssl verify -CAfile root.crt intermediate.crt
& $ssl x509 -in intermediate.crt -noout -text -fingerprint -sha256
```

預期：驗證 OK，擴充欄位與 `.ext` 相符。將 `intermediate.crt`、`root.crt` 帶回 C 的 `v1`，`root.crt` 另放到 G 的 `C:\caddy\certs`。

天數／指紋：

- [ ] 2.4 匯入 Root（C、G，路徑依主機調整）

```powershell
Import-Certificate -FilePath C:\caddy\certs\root.crt -CertStoreLocation Cert:\LocalMachine\Root
```

C 上請先將 `v1\root.crt` 複製到 `C:\caddy\certs`。Thumbprint：

## 3. 中央 CA 服務（C）

- [x] 3.1 寫入 Caddyfile（不含 BOM）

```powershell
$cfg = @"
{
    admin off
    persist_config off
    skip_install_trust
    storage file_system {
        root C:/caddy/data
    }
    log {
        output file C:/caddy/logs/caddy/caddy.log
    }
    servers {
        protocols h1 h2
    }
    pki {
        ca corp {
            root {
                cert C:/caddy/pki/v1/root.crt
            }
            intermediate {
                cert C:/caddy/pki/v1/intermediate.crt
                key C:/caddy/pki/v1/intermediate.key
            }
        }
    }
}
ca.dev.example.com {
    tls {
        issuer internal {
            ca corp
        }
    }
    acme_server {
        ca corp
        lifetime 168h
        challenges http-01
        allow {
            domains *.dev.example.com
        }
    }
}
"@
[IO.File]::WriteAllText("C:\caddy\Caddyfile", $cfg, (New-Object Text.UTF8Encoding($false)))
C:\caddy\caddy.exe adapt --config C:\caddy\Caddyfile --adapter caddyfile --pretty
C:\caddy\caddy.exe validate --config C:\caddy\Caddyfile
```

預期：驗證通過。`validate` 須在服務停止時執行。結果：

- [x] 3.2 註冊服務、授權、啟動

```powershell
sc.exe create caddy start= auto obj= "NT SERVICE\caddy" binPath= "C:\caddy\caddy.exe run --config C:\caddy\Caddyfile"
sc.exe sidtype caddy unrestricted
sc.exe failure caddy reset= 86400 actions= restart/5000/restart/10000/restart/60000
sc.exe failureflag caddy 1
icacls C:\caddy /grant "NT SERVICE\caddy:(RX)"
icacls C:\caddy\caddy.exe /grant "NT SERVICE\caddy:(RX)"
icacls C:\caddy\Caddyfile /grant "NT SERVICE\caddy:(R)"
icacls C:\caddy\certs /grant "NT SERVICE\caddy:(OI)(CI)RX"
if (Test-Path C:\caddy\pki) { icacls C:\caddy\pki /grant "NT SERVICE\caddy:(OI)(CI)RX" }
icacls C:\caddy\data /grant "NT SERVICE\caddy:(OI)(CI)M"
icacls C:\caddy\logs\caddy /grant "NT SERVICE\caddy:(OI)(CI)M"
New-NetFirewallRule -DisplayName "PoC Caddy 443" -Direction Inbound -Protocol TCP -LocalPort 443 -RemoteAddress 192.168.10.21 -Action Allow
sc.exe start caddy
sc.exe query caddy
```

預期：`RUNNING`。結果（含錯誤碼）：

- [x] 3.3 檢查查詢結果、監聽 port 與資料位置

```powershell
sc.exe qc caddy
sc.exe qsidtype caddy
sc.exe qfailure caddy
$p = (Get-CimInstance Win32_Service -Filter "Name='caddy'").ProcessId
Get-NetTCPConnection -State Listen -OwningProcess $p | Select-Object LocalAddress, LocalPort
Get-NetUDPEndpoint -OwningProcess $p -ErrorAction SilentlyContinue | Select-Object LocalAddress, LocalPort
icacls C:\caddy; icacls C:\caddy\Caddyfile; icacls C:\caddy\data; icacls C:\caddy\logs\caddy
Get-ChildItem C:\caddy\data -Recurse | Select-Object FullName
Test-Path "$env:APPDATA\Caddy"
Test-Path "C:\Windows\ServiceProfiles\caddy\AppData\Roaming\Caddy"
```

預期：沒有 UDP 443。另在資料夾「進階安全性」的「有效存取權」確認 `NT SERVICE\caddy` 無法寫入 `Caddyfile`。

記錄：是否監聽 80、憑證快取路徑、是否產生第二套資料。

- [x] 3.4 從 G 連 ACME directory

```powershell
Invoke-RestMethod https://ca.dev.example.com/acme/corp/directory
```

結果：通過（回報日期 2027-01-01）。第 3 節完成。

```
newNonce   : https://ca.dev.example.com/acme/corp/new-nonce
newAccount : https://ca.dev.example.com/acme/corp/new-account
newOrder   : https://ca.dev.example.com/acme/corp/new-order
revokeCert : https://ca.dev.example.com/acme/corp/revoke-cert
keyChange  : https://ca.dev.example.com/acme/corp/key-change
```

## 4. Gitea 切換（G）

- [ ] 4.1 備份 `app.ini`，修改後重啟（路徑依實際安裝）

```ini
[server]
PROTOCOL = http
DOMAIN = gitea.dev.example.com
HTTP_ADDR = 127.0.0.1
HTTP_PORT = 3000
ROOT_URL = https://gitea.dev.example.com/

[security]
REVERSE_PROXY_LIMIT = 1
REVERSE_PROXY_TRUSTED_PROXIES = 127.0.0.1/32
```

同時移除或註解 `ENABLE_ACME`、`ACME_*`、`REDIRECT_OTHER_PORT`、`PORT_TO_REDIRECT`、`CERT_FILE`、`KEY_FILE`。

```powershell
Restart-Service gitea
Invoke-RestMethod http://127.0.0.1:3000/api/healthz
Get-NetTCPConnection -State Listen | Where-Object LocalPort -in 80,443,3000
```

預期：健康檢查正常，3000 只聽 127.0.0.1，80、443 沒有被占用。結果：

- [ ] 4.2 寫入 G 的 Caddyfile（**阻斷性測試**：`cert_issuer` 簽發未通過前，不做 1B，也不寫相依腳本）

```powershell
$cfg = @"
{
    admin off
    persist_config off
    skip_install_trust
    storage file_system {
        root C:/caddy/data
    }
    log {
        output file C:/caddy/logs/caddy/caddy.log
    }
    cert_issuer acme {
        dir https://ca.dev.example.com/acme/corp/directory
        disable_tlsalpn_challenge
    }
    servers {
        protocols h1 h2
    }
}
gitea.dev.example.com {
    reverse_proxy 127.0.0.1:3000
}
"@
[IO.File]::WriteAllText("C:\caddy\Caddyfile", $cfg, (New-Object Text.UTF8Encoding($false)))
C:\caddy\caddy.exe adapt --config C:\caddy\Caddyfile --adapter caddyfile --pretty
C:\caddy\caddy.exe validate --config C:\caddy\Caddyfile
```

- [ ] 4.3 防火牆與服務。重複 3.2 的服務與權限指令，防火牆改為：

```powershell
New-NetFirewallRule -DisplayName "PoC Caddy 80" -Direction Inbound -Protocol TCP -LocalPort 80 -RemoteAddress 192.168.10.10 -Action Allow
New-NetFirewallRule -DisplayName "PoC Caddy 443" -Direction Inbound -Protocol TCP -LocalPort 443 -RemoteAddress 192.168.10.0/24 -Action Allow
```

- [ ] 4.4 查看實際送出的憑證鏈（G）。此函式後面會重複使用。

```powershell
function Show-Chain($fqdn) {
    $out = ("" | & $ssl s_client -connect "${fqdn}:443" -servername $fqdn -showcerts 2>$null) -join "`n"
    $i = 0
    [regex]::Matches($out, '-----BEGIN CERTIFICATE-----[\s\S]+?-----END CERTIFICATE-----') | ForEach-Object {
        $f = "$env:TEMP\chain$i.pem"
        Set-Content $f $_.Value -Encoding ascii
        "--- [$i]"
        & $ssl x509 -in $f -noout -subject -issuer -serial -startdate -enddate -fingerprint -sha256
        $i++
    }
}
Show-Chain gitea.dev.example.com
```

預期：`[1]` 的指紋等於 2.3 的 Intermediate；`caddy.log` 中只出現 `http-01`，沒有 `tls-alpn-01`；依 3.3 的指令確認沒有 UDP 443。序號／到期日／指紋：

- [ ] 4.5 用戶端匯入 Root 後，開啟網頁並執行 `git clone`、`git push`。

結果（記錄 Git 是否需要另外設定信任）：

## 5. 政策、續約、重啟

- [ ] 5.1 拒絕測試。在 G 的 Caddyfile 暫加 `a.b.dev.example.com` 站台（內容 `respond "test"`），C 的 hosts 指向 G，重啟後查看日誌。測完移除。裸網域、網域外名稱以相同方式各測一次。

預期：三者皆被拒絕。wildcard 與 IP SAN 需另用 ACME 測試工具。結果：

- [ ] 5.2 自動續約。C 的 `lifetime` 改為 `1h` 並重啟；G 依 6.2 的方式清除快取後重啟。約 40 至 50 分鐘後再執行 `Show-Chain`。測完改回 `168h`，再清一次快取。

續約前後序號與時間：

- [ ] 5.3 異常終止與重開機（C、G）

```powershell
$p = (Get-CimInstance Win32_Service -Filter "Name='caddy'").ProcessId
Stop-Process -Id $p -Force
Start-Sleep 10
sc.exe query caddy
```

另外重開機一次。記錄實際重啟間隔與開機後狀態：

- [ ] 5.4 服務運作中執行 `caddy validate`。預期因資料庫鎖定失敗（Linux PoC 行為）。結果：

## 6. 更換 Intermediate 與回滾

- [ ] 6.1 記錄 ACME 帳戶金鑰雜湊（G）

```powershell
Get-ChildItem C:\caddy\data\acme -Recurse -Filter *.key | Get-FileHash | Format-List
```

- [ ] 6.2 依 2.2、2.3 建立 `v2`。先在 G 只重啟服務，再清快取。

```powershell
# C：把 Caddyfile 的 v1 改為 v2 後
Restart-Service caddy
# G：只重啟，觀察是否仍為舊憑證
Restart-Service caddy
Show-Chain gitea.dev.example.com
```

清除快取（C 清 `ca.` 的資料夾，G 清 `gitea.` 的資料夾；以 3.3 記下的實際路徑為準）：

```powershell
Stop-Service caddy
Get-ChildItem C:\caddy\data\certificates -Recurse -Directory
New-Item -ItemType Directory -Force C:\caddy\backup
# 只移動指定 FQDN 的憑證資料夾；不得移動 data\acme 下的帳戶資料
Move-Item "<確認過的單一 FQDN 資料夾>" C:\caddy\backup\
Start-Service caddy
```

預期：清除後改由 `v2` 簽發。移動前後各執行一次 6.1，雜湊不變。結果：

- [ ] 6.3 回滾：先確認 `v1` 的 Intermediate 與 Root 仍在效期內且受信任，再將 C 指回 `v1`，重啟，兩邊清快取。任一失效則不啟動。

預期：恢復由 `v1` 簽發。結果：

- [ ] 6.4 短效期風險。建立 `v3`（2.3 改為 `-days 1`），啟用並清快取。

記錄：網站憑證到期日是否晚於 Intermediate。測完回到 `v1`。

- [ ] 6.5 外部 Intermediate 未被改寫。啟動超過 15 分鐘後比對：

```powershell
Get-FileHash C:\caddy\pki\v1\intermediate.crt, C:\caddy\pki\v1\intermediate.key
Get-ChildItem C:\caddy\data -Recurse -Filter intermediate.*
```

結果：

## 7. 事件記錄（C）

- [ ] 7.1

```powershell
New-EventLog -LogName Application -Source InternalCA
Write-EventLog -LogName Application -Source InternalCA -EntryType Error -EventId 3001 -Message "PoC test"
Get-EventLog -LogName Application -Source InternalCA -Newest 1
```

G 上以來源 `InternalCA-Gitea`、P 上以 `InternalCA-Proxy` 重複一次（Event ID 3101）。

結果：

## 8. 階段 1B：共用 Reverse Proxy（手動）

只測 Caddy 行為。後端位址限制、排程、Mutex、自動回滾與 `-Emergency` 待腳本開發後測試。

| 代號 | 主機 | 範例 IP |
| --- | --- | --- |
| P | 共用 Proxy（獨立 Windows Server） | 192.168.10.30 |
| S1 | HTTP 測試後端 | 192.168.10.41 |
| S2 | HTTPS 測試後端 | 192.168.10.43 |

- [ ] 8.1 環境：`api1`、`api2`、`app.dev.example.com` 指向 P（C 與用戶端都要能解析）。在 C 開放 P 連 443：

```powershell
New-NetFirewallRule -DisplayName "PoC Caddy 443 P" -Direction Inbound -Protocol TCP -LocalPort 443 -RemoteAddress 192.168.10.30 -Action Allow
```

- [ ] 8.2 P 依 1.1、1.2、2.4 安裝並匯入 Root。

- [ ] 8.3 HTTP 後端（S1，先依 1.1 安裝 Caddy，前景執行即可；S2 相同）。建立 `C:\t\Caddyfile`：

```
{
    admin off
}
http://:8080 {
    respond "host={hostport} xff={header.X-Forwarded-For}"
}
```

```powershell
C:\caddy\caddy.exe run --config C:\t\Caddyfile --adapter caddyfile
```

S1、S2 的防火牆只允許 P 連入測試 port。

- [ ] 8.4 HTTPS 後端憑證（R），完成後將 `app.crt`、`app.key` 放到 S2 的 `C:\t`：

```powershell
& $ssl req -new -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes -keyout app.key -subj "/CN=app.dev.example.com" -out app.csr
@"
basicConstraints = CA:FALSE
keyUsage = critical,digitalSignature
extendedKeyUsage = serverAuth
subjectAltName = DNS:app.dev.example.com
"@ | Set-Content app.ext -Encoding ascii
& $ssl x509 -req -in app.csr -CA root.crt -CAkey root.key -CAcreateserial -days 30 -sha256 -extfile app.ext -out app.crt
```

S2 的 `C:\t\Caddyfile`（啟動指令同 8.3）：

```
{
    admin off
    auto_https disable_redirects
}
app.dev.example.com:8443 {
    tls C:/t/app.crt C:/t/app.key
    respond "host={hostport} sni={http.request.tls.server_name}"
}
```

- [ ] 8.5 P 的 Caddyfile。寫入後依 3.2 註冊服務與授權。

```powershell
$cfg = @'
{
    admin off
    persist_config off
    skip_install_trust
    storage file_system {
        root C:/caddy/data
    }
    log {
        output file C:/caddy/logs/caddy/caddy.log
    }
    cert_issuer acme {
        dir https://ca.dev.example.com/acme/corp/directory
        disable_tlsalpn_challenge
    }
    servers {
        protocols h1 h2
    }
}
api1.dev.example.com {
    reverse_proxy http://192.168.10.41:8080
}
api2.dev.example.com {
    reverse_proxy http://192.168.10.41:8080
}
app.dev.example.com {
    reverse_proxy https://192.168.10.43:8443 {
        header_up Host {host}
        transport http {
            tls_server_name app.dev.example.com
        }
    }
}
'@
[IO.File]::WriteAllText("C:\caddy\Caddyfile", $cfg, (New-Object Text.UTF8Encoding($false)))
```

防火牆開放 80（C 與用戶端）、443（用戶端）。

- [ ] 8.6 多站台簽發與轉送：逐站執行 4.4 的 `Show-Chain`，並以瀏覽器開啟三個網址。

預期：三張憑證都由目前 Intermediate 簽發；回應的 `host` 為用戶端使用的名稱，`app` 的 `sni` 為 `app.dev.example.com`。結果：

- [ ] 8.7 Host 與 SNI 分離：`header_up Host` 改為 `backend.test`，重啟。

預期：`sni` 不變。`host` 是否被後端接受請照實記錄。測完改回。

- [ ] 8.8 後端驗證失敗。分別測試：(a) `tls_server_name` 改為 `wrong.dev.example.com`；(b) S2 換成自簽憑證。

```powershell
& $ssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes -keyout app.key -out app.crt -days 30 -subj "/CN=app.dev.example.com" -addext "subjectAltName=DNS:app.dev.example.com"
```

預期：兩者都回 502，日誌顯示憑證錯誤。測完還原 `tls_server_name` 與 8.4 的憑證。結果：

- [ ] 8.9 單站簽發失敗：加入 `api3.dev.example.com`，但 C 上讓它解析到錯誤 IP。重啟 P。

預期：`api3` 失敗；其他站台的序號與帳戶金鑰雜湊（6.1）不變。結果：

- [ ] 8.10 更換 Intermediate：C 依 6.2 換版；P 停服務後只移動三個站台的憑證資料夾，再啟動。

預期：三站改用新 Intermediate，帳戶金鑰雜湊不變。結果：

- [ ] 8.11 依 3.3 的指令確認 P 沒有監聽 UDP 443。結果：

## 結果彙整

| 項目 | 通過／失敗 | 與規格的差異 | 執行者／日期 |
| --- | --- | --- | --- |
| 服務帳號與開機自啟 | | | |
| ACME 簽發與拒絕政策 | | | |
| 自動續約 | | | |
| Gitea HTTPS 與 Git | | | |
| 更換與回滾 | | | |
| 快取路徑與帳戶金鑰 | | | |
| 時間檢查輸出格式 | | | |
| 取得伺服器憑證鏈 | | | |
| `cert_issuer` 與僅 HTTP-01（1A 阻斷項） | | | |
| 服務帳號權限、UDP 443 | | | |
| Proxy 多站台與 HTTPS 後端（1B） | | | |

**進入階段 2 前：** 服務、簽發、更換與回滾三項需通過。任何失敗先保留指令輸出與 `caddy.log`，不要直接改到通過而沒留紀錄。

## 階段 1 回報紀錄（2027-01-02）

環境：Windows Server 2022 Standard，PowerShell 5.1.20348.5622，Caddy 2.11.9，系統語系 en-US。依使用者回報整理，未附完整輸出者僅記結論。

| 項目 | 結果 |
| --- | --- |
| 時間偏差（time.windows.com，5 次） | -0.008 至 -0.021 秒 |
| 輸出格式 | `12:49:26, -00.0076311s` |
| 中央 CA、Gitea、ACME 簽發、Git 操作 | 通過 |
| 政策拒絕、自動續約、重啟與開機自啟 | 通過 |
| `validate`（服務運作中） | 通過，未發生資料庫鎖定 |
| 更換、撤銷重簽、回滾（air-gapped Root 工具） | 通過 |
| 帳戶金鑰 | 回報可依實際狀況變更；未附雜湊比對 |
| 網站憑證效期 | 回報依客戶需求最短 4 小時 |
| 後端驗證失敗、單站簽發失敗、換 Intermediate | 通過 |
| 多站台、多後端、健康檢查（1B） | 通過 |
| 事件記錄（中央 CA） | 通過 |
| 憑證快取路徑 | `C:\caddy\data\certificates` |

尚無紀錄：UDP 443 與有效存取權、中央 CA 是否監聽 80、Intermediate 檔案雜湊比對、短效 Intermediate 測試、G 與 P 的事件記錄。