# Nginx 設定演進史

本文檔追溯 nginx.conf 從「單純的 CORS 反向代理設定」到現在這個樣子的過程，說明每個設定是為了解決什麼問題而加入的。

---

## 最初：在 GCP Cloud Run，只為了解決 CORS

**問題**：前端呼叫後端 API 時瀏覽器攔截，報 CORS 錯誤。

**解法**：用 Nginx 反向代理。前端統一呼叫 `/api/*`，Nginx 幫忙轉發到後端。

**當時的 nginx.conf**：

```nginx
server {
    listen 8080;
    root /usr/share/nginx/html;
    
    location / {
        try_files $uri $uri/ /index.html;  # SPA 路由
    }
    
    location /api/jobs {
        proxy_pass https://job-service-xxx.run.app;  # 直接指到 GCP URL
        proxy_set_header Host job-service-xxx.run.app;
        # CORS 標頭...
    }
}
```

就這樣，單純的 SPA 路由 + 反向代理 + CORS。proxy_pass 直接寫死 GCP URL。大概 30 行。

---

## 第一次膨脹：抽掉 GCP，改為 Docker

**問題**：專案要從 GCP 遷出，不能再寫死 GCP URL。需要支援不同環境的後端位址。

**解法**：
1. 把後端 URL 從「寫死」改成「環境變數」
2. 但 Nginx 不支援直接在 `proxy_pass` 裡用變數，所以要用 `set` 先設到變數

```nginx
# 原本：
# proxy_pass https://job-service-xxx.run.app;

# 改成：
set $job_backend_url "${JOB_SERVICE_URL}";
proxy_pass $job_backend_url;
```

**新的問題**：Docker 容器裡 Nginx 解析不到 `job-service` 這種名稱。容器間通訊要用 Docker 內部 DNS。

```nginx
resolver 127.0.0.11;  # Docker 內部 DNS
```

設定開始變長，但還算合理。

---

## 第二次膨脹：搬到 Azure Container Apps

到了 Azure Container Apps，發現 Docker 那套不完全管用，開始踩坑。

### 坑 1：Azure 的 DNS 和 Docker 不一樣

**問題**：`resolver 127.0.0.11` 在 Azure 解析不到後端。Azure 有自己的 DNS 架構。

**解法**：把 resolver 抽出來變環境變數。

```nginx
# 本地 Docker：resolver 127.0.0.11
# Azure：resolver 168.63.129.16（Azure DNS）
resolver ${NGINX_RESOLVER};
```

### 坑 2：Azure 給的 HTTP Header 太大

**問題**：Container Apps 在前面加了一層 proxy，導致轉發過來的 HTTP header 變超大。Nginx 預設 buffer 只有 1KB，直接報 `400 Request Header Too Large`。

**解法**：加大 buffer。

```nginx
large_client_header_buffers 4 32k;
client_header_buffer_size 4k;
```

### 坑 3：Azure 內部後端是 HTTPS，但憑證驗證失敗

**問題**：後端服務之間通訊用 HTTPS，但 Azure 內部用的是 self-signed 憑證。Nginx 預設會驗證 SSL，結果連不上。

**解法**：關掉 SSL 驗證。

```nginx
proxy_ssl_server_name on;
proxy_ssl_verify off;
```

> ⚠️ **這個有安全隱患**。關掉驗證表示任何人都可以假扮後端。但在 Azure Container Apps 內部網路，暫時只能這樣。

### 坑 4：Host header 導致 Azure 路由失敗

**問題**：Nginx 代理到後端時，帶了前端的 Host header（`ats-web.azurecontainerapps.io`），但 Azure 後端期待的是自己的 Host。結果 Azure 找不到後端服務。

**解法**：移除 `proxy_set_header Host`，讓 Nginx 自動用後端正確的 hostname。

```nginx
# 原本有這行：
# proxy_set_header Host $host;
# 拿掉後，Nginx 自動用 proxy_pass URL 的 hostname
```

---

## 現在的樣子

從 30 行變成 180+ 行，但核心邏輯還是一樣：

```
30 行：SPA 路由 + 反向代理 + CORS
      +
150 行：Azure workaround（DNS、header、SSL、log）
      =
180 行：現在的 nginx.conf
```

---

## 結論

| 類別 | 行數估計 | 說明 |
|------|---------|------|
| **核心需求** | ~30 行 | SPA 路由、反向代理、CORS，任何平台都要 |
| **容器環境** | ~10 行 | Health check、error_log stderr，跑 container 就要 |
| **Azure workaround** | ~50 行 | Header buffer、SSL verify、resolver、Host header |

如果你有一天離開 Azure，核心那 30 行帶走就好，其他都是平台特定的補丁。