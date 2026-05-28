# Nginx 設定與用途

## 為什麼需要 Nginx

Angular 專案經過 `ng build` 產出的是靜態檔案（HTML、CSS、JS）。這些檔案需要一個 HTTP server 來傳給瀏覽器，而 Nginx 是這個角色的最佳選擇。

### Nginx 在這個專案中的四個核心任務

| 任務 | 說明 |
|------|------|
| **靜態檔案服務** | 高效能地傳送 HTML、CSS、JS、圖片等靜態資源 |
| **SPA 路由處理** | Angular 是 Single Page Application，所有路由都應導向 `index.html`，由前端 router 接手 |
| **反向代理** | 前端呼叫 `/api/*` 時，Nginx 把請求轉發到後端微服務，解決跨域問題 |
| **安全性與效能** | 壓縮、快取控制、安全標頭、CORS 統一處理 |

> 在 Dockerfile 中，Nginx 是 production 的唯一直接對外服務。Node.js 只出現在 build 階段，runtime 完全不需要。


本文檔追溯 nginx.conf 從「單純的 CORS 反向代理設定」到現在這個樣子的過程，說明每個設定是為了解決什麼問題而加入的。

---

## 歷史：這個設定是怎麼變成現在這樣的

**最初的動機很單純**：前端呼叫後端 API 時遇到 CORS 錯誤，想用 Nginx 反向代理解決。

但後來從 GCP Cloud Run 遷移到 Azure Container Apps，每部署一次就遇到一個新問題，然後加一個設定。現在的 `nginx.conf` 是這樣長出來的：

| 時間 | 遇到的問題 | 加進來的設定 | 現在還需要嗎 |
|------|----------|-------------|-------------|
| 最初 | CORS + 需要反向代理 | `proxy_pass`、`CORS 標頭`、`try_files` | ✅ 核心需求 |
| 遷移到 Docker | 容器裡 Nginx 無法解析後端服務名稱 | `resolver 127.0.0.11` | ✅ 需要，但改為環境變數 |
| 遷移到 Azure | Azure 的 DNS 不同，容器名稱解析不到 | `resolver` 改為 `${NGINX_RESOLVER}` | ✅ 需要 |
| 遷移到 Azure | Azure Container Apps 給的 HTTP header 太大 | `large_client_header_buffers` | ✅ 需要 |
| 遷移到 Azure | 後端是 HTTPS，Nginx 驗證 SSL 憑證失敗 | `proxy_ssl_server_name on`、`proxy_ssl_verify off` | ⚠️ 有安全隱患 |
| 遷移到 Azure | 錯誤的 Host header 導致代理失敗 | 移除 `proxy_set_header Host` | ✅ 修好了 |

> **結論**：現在的設定裡，有些是「核心需求」（CORS、反向代理、SPA 路由），有些是「Azure workaround」（SSL 驗證、header buffer）。如果你換平台，有些設定可以拿掉。

---
