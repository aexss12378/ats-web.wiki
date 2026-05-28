# Nginx 設定演進史

本文檔追溯 nginx.conf 從「單純的 CORS 反向代理設定」到現在這個樣子的過程，說明每個設定是為了解決什麼問題而加入的。

---

## 最初：在 GCP Cloud Run，entrypoint.sh 動態產生整個 nginx.conf

**背景**：專案一開始就在 GCP。Docker image 跑在 Cloud Run 上。

**為什麼要動態產生 nginx.conf**：

GCP Cloud Run 的後端服務有 IAM 驗證，每個 request 都要帶 `Authorization: Bearer <token>`。而這個 token 每小時過期，所以 container 啟動時要去抓 token，寫進 nginx.conf，而且每 45 分鐘要更新一次。

**當時的 entrypoint.sh**：

```bash
# 1. 用 gcloud auth 抓 identity token
JOB_TOKEN=$(gcloud auth print-identity-token --audiences=...)

# 2. 動態寫入整個 nginx.conf（不是 template，是完整檔案）
cat > /etc/nginx/nginx.conf <<EOF
...幾百行的 nginx 設定...
proxy_set_header Authorization "Bearer $JOB_TOKEN";
...
EOF

# 3. 啟動 nginx
nginx -g 'daemon off;'

# 4. 背景執行：每 45 分鐘抓新 token、reload nginx
while true; do
    sleep 2700
    # 重新抓 token、重寫 nginx.conf、reload
    nginx -s reload
done
```

**當時的 nginx.conf**：

不存在！或者說，container 裡的 `/etc/nginx/nginx.conf` 是在啟動時由 entrypoint.sh 動態寫入的，不是從 Dockerfile COPY 進去的。

proxy_pass 直接寫死 GCP URL，每個 request 都帶 `Authorization: Bearer <token>`。

---

## 第一次改動：抽掉 GCP token，改為靜態 nginx.conf

**問題**：專案離開 GCP，不再需要 `gcloud auth print-identity-token`。後端變成 Docker 容器名稱（如 `job-service`），不再需要 Bearer token。

**改動**：

1. **entrypoint.sh**：從「動態產生整個 nginx.conf」簡化成「用 `envsubst` 替換環境變數」
2. **nginx.conf**：從「不存在，由 entrypoint.sh 動態寫入」變成「靜態 template 檔案」

```sh
# 原本：cat > /etc/nginx/nginx.conf <<EOF（動態寫入幾百行）
# 改成：envsubst < nginx.conf.template > nginx.conf（只替換變數）
```

**Docker 容器通訊的新問題**：

Nginx 用 `proxy_pass http://job-service:8080`，但解析不到 `job-service` 這個名稱。容器間通訊要用 Docker 內部 DNS。

```nginx
resolver 127.0.0.11;  # Docker 內部 DNS
```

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

從 GCP 那種「entrypoint.sh 動態產生幾百行 nginx.conf」變成現在的「靜態 template + envsubst」，然後在 Azure 加了 workaround。

```
最初（GCP）：
  entrypoint.sh 抓 token → 動態寫入 nginx.conf → nginx
       ↓
第一次改動（離開 GCP）：
  拿掉 gcloud auth → envsubst 替換變數 → 加 Docker resolver
       ↓
第二次改動（搬到 Azure）：
  resolver 改為環境變數 → 加 header buffer → 關 SSL 驗證 → 修 Host header
```

---

## 結論

| 類別 | 來源 | 說明 |
|------|------|------|
| **核心邏輯** | 一開始就有 | SPA 路由、反向代理、CORS，30 行就能搞定 |
| **envsubst + template** | 離開 GCP 時加 | 取代動態產生 nginx.conf，更乾淨 |
| **resolver** | Docker 時期加 | 解析容器名稱，後來改為環境變數支援 Azure |
| **Azure workaround** | 搬到 Azure 時加 | Header buffer、SSL verify off、error_log stderr，平台補丁 |

如果你有一天離開 Azure，核心邏輯那 30 行帶走就好，其他都是平台特定的補丁。