# Caddy Internal CA & HTTPS Toolkit for Windows

Intermediate CA、Reverse Proxy 與 ACME 網站憑證自動更新的部署工具（含 Gitea for Windows 部署工具）。

> **專案狀態：開發中。** 目前為規格 v0.8.1。部分 PKI 行為已在 Linux 完成 PoC，**Windows 尚未驗證**，請勿用於正式環境。

## 這個專案做什麼

在沒有公開憑證的內部網路，用 Caddy 建立 ACME 憑證服務，讓內部網站自動取得與續約 HTTPS 憑證。

```
離線 Root CA（OpenSSL）
      │ 手動簽署
      ▼
中央 CA：ca.{domain}（Caddy，Intermediate CA + ACME Server）
      │ ACME（HTTP-01）
      ▼
應用主機：Caddy Reverse Proxy ──► 本機服務（Gitea）
```

| 層級 | 效期 | 更新方式 |
| --- | --- | --- |
| Root CA | 25 年 | 手動 |
| Intermediate CA | 3 年 | **手動重簽** |
| 網站憑證 | 7 天 | ACME 自動 |

只有網站憑證會自動更新。Intermediate CA 必須在到期前手動重簽，工具會每日檢查並寫入 Windows 事件記錄。

## 支援範圍

| 項目 | 狀態 |
| --- | --- |
| 中央 CA | 開發中 |
| Gitea for Windows | 開發中 |
| IIS 網站／Web API | 規劃中 |

使用 Windows 整合式驗證（尤其 NTLM）的 IIS 站台，經 reverse proxy 轉送通常會登入失敗。這類站台建議直接以 ACME 用戶端向中央 CA 申請憑證。

## 需求

- 中央 CA：Windows Server
- 應用主機：Windows，已安裝要保護的服務
- 兩台皆需 Windows PowerShell 5.1 以上與系統管理員權限
- Caddy for Windows 2.11.9（由腳本下載並驗證）
- 中央 CA 上有 OpenSSL（預設使用 Git for Windows 內附版本）
- 一台離線的 OpenSSL Root CA 主機（建置不在本工具範圍）
- 內部 DNS 可解析 `ca.{domain}` 與 `gitea.{domain}`
- 兩台可連到 NTP 主機（預設 `time.windows.com`，UDP 123）

| 連線方向 | TCP Port | 用途 |
| --- | --- | --- |
| 應用主機 → 中央 CA | 443 | 申請與續約 |
| 中央 CA → 應用主機 | 80、443 | ACME 驗證 |

兩台安裝時也需能下載 Caddy。

## 資料夾結構

```
├─ docs/          規格書、Root 更換 Runbook、實測紀錄
├─ src/
│  ├─ Common/     共用函式與共用參數
│  ├─ A-CA/       中央 CA（01 至 04）
│  └─ B-Gitea/    Gitea 主機（01 至 05）
├─ tools/         打包工具（產生 manifest）
└─ tests/
```

## 部署流程

先將整個 `src` 資料夾複製到兩台主機，各自只執行自己那一組腳本。

### 1. 設定參數

將 `shared.example.psd1` 複製為 `shared.psd1`，`config.example.psd1` 複製為 `config.psd1`，再依環境修改。兩台的 `shared.psd1` 必須相同。

| 參數 | 範例 | 說明 |
| --- | --- | --- |
| `Domain` | `dev.example.com` | 內部網域 |
| `TimeSource` | `time.windows.com` | NTP 主機（FQDN 或 IP） |
| `AcmeClientAddresses` | `@('192.168.10.21')` | 允許申請憑證的來源（IP 或 CIDR） |

完整參數見[規格書](docs/spec.md)第 5 節。

### 2. 中央 CA

| 順序 | 步驟 | 內容 |
| --- | --- | --- |
| 1 | A-01 | 安裝 Caddy |
| 2 | A-02 | 產生 Intermediate 私鑰與 CSR |
| 3 | 手動 | 在離線 Root CA 主機簽署，帶回 `intermediate.crt`、`root.crt` |
| 4 | A-03 | 啟用 Intermediate，建立監控排程 |
| 5 | A-04 | 驗證 |

### 3. Gitea 主機

先將 `root.crt` 放到 `RootCertPath`。

| 順序 | 步驟 | 內容 |
| --- | --- | --- |
| 1 | B-01 | 安裝 Caddy，核對指紋並匯入 Root |
| 2 | B-02 | 設定 reverse proxy |
| 3 | B-03 | 切換 Gitea 為 HTTPS |
| 4 | B-04 | 驗證 |

更換 Intermediate 後，需在應用主機執行 B-05 重新申請網站憑證。

### 4. 用戶端

開發機、Runner 等用戶端需另行匯入 Root CA 憑證。

## 安全注意事項

- Root CA 私鑰只留在離線主機。
- Intermediate 私鑰只存在中央 CA。
- 不要將 `*.key`、`data/`、實際使用的 `shared.psd1` 與 `config.psd1` 提交到版控。
- **不提供 CRL／OCSP。** 私鑰疑似外洩時，需更換 Root 並從所有用戶端移除舊 Root。
- **不使用 EAB（External Account Binding）。** 以來源限制與網域政策控管，`AcmeClientAddresses` 應盡量列單一 IP。

## 文件

- [規格書](docs/spec.md)
- [Root 更換 Runbook](docs/root-replacement.md)
- [實測紀錄](docs/test-records.md)

## Roadmap

- [ ] Windows PoC
- [ ] 中央 CA 與 Gitea 部署腳本
- [ ] IIS 網站／Web API 安裝設定腳本

## 授權

Copyright (C) 2026 Roy Hu<royhutw@gmail.com>

本專案採用 [GNU General Public License v3.0](LICENSE)（`GPL-3.0-only`）授權。
本專案依「現狀」提供，不附任何擔保，詳見授權條款全文。

Caddy、OpenSSL、Gitea 等第三方軟體各依其原授權條款，不屬於本專案的授權範圍。