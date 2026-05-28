# Nginx 設定演進史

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
