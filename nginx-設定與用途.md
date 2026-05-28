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

---

---

## 總結：哪些設定必要、哪些是 Azure  workaround

| 設定段落 | 類別 | 不在 Azure 可以刪嗎 |
|----------|------|-------------------|
| events | ✅ 必要 | 不要動 |
| http（mime.types、gzip） | ✅ 必要 | 不要動 |
| Header Buffer | ⚠️ Azure 特有 | ✅ 可以刪 |
| server（靜態檔案根目錄、安全標頭） | ✅ 必要 | 不要動 |
| SPA 路由（try_files） | ✅ 必要 | 不要動 |
| 快取策略 | ✅ 必要 | 不要動 |
| 反向代理 + CORS | ✅ 必要 | 不要動 |
| SSL verify/resolver | ⚠️ Azure 特有 | ✅ 應該刪（更安全） |
| Health Check | ✅ 必要 | 不要動 |
| error_log stderr | ⚠️ 容器特有 | 在 VM 可以刪 |

## nginx.conf 逐段說明

下面的設定分兩類：

| 類別 | 段落 | 說明 |
|------|------|------|
| **任何平台都必要** | events、mime types、gzip、靜態檔案、SPA 路由、反向代理、CORS、安全標頭、health check | 放 AWS、GCP、自己家 VM 也需要 |
| **⚠️ Azure 特有 workaround** | Header Buffer、SSL verify/resolver、環境變數 `${PORT}`、error_log stderr | 因為 Azure Container Apps 行為和標準 Nginx 假設不同 |

---

### events 區塊（必要）

```nginx
events {
    worker_connections 1024;
}
```

- `worker_connections`：每個 Nginx worker process 最多同時處理 1024 個連線。
- 這是 Nginx 效能的基本參數，對於這個專案的規模足夠。

### http 全域設定（必要）

```nginx
http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
```

- `mime.types`：讓 Nginx 根據副檔名正確設定 `Content-Type`（例如 `.js` 是 `application/javascript`，`.css` 是 `text/css`）。
- 沒有這個，瀏覽器可能會誤解檔案類型，導致腳本或樣式無法載入。

#### Gzip 壓縮

```nginx
gzip on;
gzip_vary on;
gzip_min_length 1024;
gzip_types text/plain text/css application/json application/javascript text/xml application/xml text/javascript;
```

| 設定 | 用途 |
|------|------|
| `gzip on` | 啟用壓縮 |
| `gzip_vary on` | 在回應標頭加上 `Vary: Accept-Encoding`，讓 CDN 知道這個回應有壓縮版本 |
| `gzip_min_length 1024` | 只對超過 1KB 的檔案壓縮，太小的檔案壓縮反而浪費 CPU |
| `gzip_types` | 指定哪些 MIME type 要壓縮 |

> **為什麼需要**：Angular bundle 通常是大型 JS/CSS 檔案，gzip 可以減少 60-80% 傳輸量，直接加快首次載入速度。

#### Header Buffer（⚠️ Azure 特有）

```nginx
large_client_header_buffers 4 32k;
client_header_buffer_size 4k;
```

- 控制 Nginx 接收 HTTP request header 的緩衝區大小。
- 當 URL 很長（例如帶大量 query parameter）或 Cookie 很大時，預設緩衝區可能不夠，會回傳 `414 Request-URI Too Large` 或 `400 Bad Request`。
- **為什麼 Azure 需要**：Azure Container Apps 給的 HTTP header 比較大，預設 buffer 會爆。如果不在 Azure，通常不需要這個設定。

---

### server 區塊：靜態檔案服務（必要）

```nginx
server {
    listen ${PORT};
    server_name localhost;
```

- `${PORT}` 是環境變數，在 runtime 被 `envsubst` 替換成實際值（預設 8080）。
- 使用變數而不是寫死，是為了相容不同部署環境（Azure Container Apps 可能動態分配 port）。

#### 靜態檔案根目錄

```nginx
root /usr/share/nginx/html;
index index.html;
```

- `root`：靜態檔案的根目錄，對應 Dockerfile 中 `COPY --from=build` 的目標路徑。
- `index`：預設首頁檔案。

#### 安全標頭

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
```

| 標頭 | 用途 |
|------|------|
| `X-Frame-Options: SAMEORIGIN` | 防止網站被嵌入到別人的 `<iframe>` 中（clickjacking 攻擊） |
| `X-Content-Type-Options: nosniff` | 禁止瀏覽器「猜測」檔案類型，強制依照 `Content-Type` 處理 |

---

### SPA 路由處理

```nginx
location / {
    try_files $uri $uri/ /index.html;
```

> **這是 SPA 最核心的設定。**

Angular 是 Single Page Application，URL 像 `/dashboard`、`/jobs/123` 都是前端 router 處理的，不是真的有 `dashboard.html` 或 `jobs/123.html` 這些檔案。

- `try_files $uri $uri/ /index.html` 的邏輯：
  1. 先看有沒有這個檔案（`$uri`）→ 有就直接回傳
  2. 再看有沒有這個目錄（`$uri/`）→ 有就回傳目錄內容
  3. 都找不到 → 回傳 `index.html`

- 結果：任何前端路由都會拿到 `index.html`，Angular router 在瀏覽器端解析 URL，顯示對應頁面。
- **如果沒有這行**：直接訪問 `/dashboard` 會回傳 404，因為 server 上根本沒有 `dashboard.html`。

#### 快取策略

```nginx
location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}
location ~* \.html$ {
    add_header Cache-Control "no-cache, no-store, must-revalidate";
}
```

| 檔案類型 | 快取策略 | 原因 |
|----------|----------|------|
| JS / CSS / 圖片 / 字型 | `public, immutable` + `expires 1y` | 這些檔案有 hash 在檔名中（如 `main.a3f2b1c.js`），內容改變檔名就變，可以永久快取 |
| HTML | `no-cache, no-store, must-revalidate` | `index.html` 沒有 hash，必須每次都確認是否更新，否則使用者可能載入舊版 bundle |

> Angular build 會在 JS/CSS 檔名中嵌入 content hash。檔案內容不變，hash 不變，瀏覽器可以安心用快取；內容一改，hash 變了，HTML 中引用的路徑也變了，自然載入新檔案。

---

### 反向代理：前端呼叫後端 API

```nginx
location /api/jobs {
    proxy_pass ${JOB_SERVICE_URL};
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_connect_timeout 30s;
    proxy_read_timeout 60s;
    proxy_buffering off;
}
```

#### 為什麼需要反向代理

| 問題 | 說明 |
|------|------|
| **跨域（CORS）** | 前端在 `https://ats-web.azurecontainerapps.io`，後端在 `https://ats-api.azurecontainerapps.io`，瀏覽器會攔截跨域請求 |
| **URL 統一** | 前端只需要知道 `/api/jobs`，不用知道後端實際部署在哪個域名 |
| **未來彈性** | 後端服務遷移或拆分時，前端不需要改任何程式碼 |

> Nginx 把 `/api/jobs` 轉發到 `${JOB_SERVICE_URL}`，對瀏覽器來說請求是「同一個 origin」，CORS 問題自然消失。

#### CORS 預檢請求（OPTIONS）

```nginx
if ($request_method = 'OPTIONS') {
    add_header 'Access-Control-Allow-Origin' '*' always;
    add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, DELETE, PATCH, OPTIONS' always;
    add_header 'Access-Control-Allow-Headers' '*' always;
    add_header 'Access-Control-Max-Age' 86400 always;
    return 204;
}
```

- 瀏覽器在「複雜請求」（如 PUT、DELETE、帶自訂 header）之前，會先發一個 `OPTIONS` 預檢請求問 server：「你允許這種請求嗎？」
- Nginx 直接在這裡回傳 `204 No Content`，附帶 CORS 標頭，讓瀏覽器放行後續真正的請求。
- `Access-Control-Max-Age 86400`：瀏覽器可以快取這個預檢結果 24 小時，不用每次都問。

#### Proxy 標頭設定

| 設定 | 用途 |
|------|------|
| `proxy_set_header X-Real-IP $remote_addr` | 把原始 client IP 傳給後端，後端記錄 log 時知道真正的請求來源 |
| `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for` | 當有多層 proxy 時，保留完整的轉發鏈，避免 IP 被上一層覆蓋 |
| `proxy_hide_header 'Access-Control-Allow-Origin'` | 移除後端回傳的 CORS 標頭，避免與 Nginx 自己加的衝突 |
| `proxy_connect_timeout 30s` | 連線後端的超時時間 |
| `proxy_read_timeout 60s` | 等待後端回應的超時時間 |
| `proxy_buffering off` | 即時把後端回應傳給前端，不先緩存在 Nginx 記憶體中 |

#### SSL 相關（⚠️ Azure 特有）

```nginx
proxy_ssl_server_name on;
proxy_ssl_verify off;
```

- `proxy_ssl_server_name on`：啟用 SNI（Server Name Indication），讓 Nginx 在 TLS handshake 時告訴後端要連哪個域名。
- `proxy_ssl_verify off`：**不驗證後端 SSL 憑證**。

**為什麼 Azure 需要**：Azure Container Apps 內部後端通訊使用 self-signed 憑證，Nginx 預設會驗證失敗，導致代理連不上。關掉驗證讓代理能通，但**有安全隱患**（中間人攻擊風險）。

**如果不在 Azure**：後端若有正式憑證，這兩行可以拿掉，讓 Nginx 預設驗證 SSL，更安全。

---

### API 路由對應表

| 前端路徑 | 後端服務 | 環境變數 |
|----------|----------|----------|
| `/api/jobs` | job-service | `JOB_SERVICE_URL` |
| `/api/applicants` | applicant-service | `APPLICANT_SERVICE_URL` |
| `/api/trackedApplicants` | tracked-applicant-service | `TRACKED_APPLICANT_SERVICE_URL` |
| `/api/interviewers` | interview-service | `INTERVIEW_SERVICE_URL` |
| `/api/interviewSessions` | interview-service | `INTERVIEW_SERVICE_URL` |
| `/api/feedbacks` | interview-service | `INTERVIEW_SERVICE_URL` |
| `/api/supervisor-comments` | interview-service | `INTERVIEW_SERVICE_URL` |
| `/api/supervisor-decisions` | interview-service | `INTERVIEW_SERVICE_URL` |

---

### Health Check

```nginx
location /health {
    access_log off;
    return 200 "healthy\n";
    add_header Content-Type text/plain;
}
```

- 給容器編排平台（如 Azure Container Apps、Kubernetes）用的存活檢查端點。
- `access_log off`：健康檢查請求很頻繁，不需要記錄 log。
- 回傳 `200 OK` + `healthy`，平台就知道這個 container 還活著。

### 其他安全設定

```nginx
location ~ /\. {
    deny all;
}
```

- 禁止存取隱藏檔案和目錄（以 `.` 開頭的，如 `.git`、`.env`）。
- 防止不小心把設定檔或版本控制資訊暴露出去。

---

## 總結：Nginx 在這個架構中的位置

```
瀏覽器 ── HTTPS ──▶ Azure Container Apps
                          │
                          ▼
                    ┌─────────────┐
                    │   Nginx     │  ◄── 靜態檔案、SPA 路由、安全標頭
                    │  (本設定)   │      反向代理、CORS、壓縮、快取
                    └─────────────┘
                          │
            ┌─────────────┼─────────────┐
            ▼             ▼             ▼
      /usr/share/nginx/html   /api/jobs    /api/applicants ...
      (Angular 靜態檔案)       │              │
                               ▼              ▼
                         job-service     applicant-service
                         (Azure)         (Azure)
```

Nginx 是這個專案 production 部署的「前門」：所有流量都經過它，它決定哪些請求直接回傳靜態檔案、哪些請求轉發到後端、怎麼壓縮、怎麼快取、怎麼保護安全。

---

