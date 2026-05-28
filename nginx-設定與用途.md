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

## 開發（Development）vs Runtime（Production）：Node.js 在哪裡

這個區分是理解 Nginx 角色的前提。很多人誤以為 Angular 是「Node.js 應用程式」，所以伺服器上要跑 Node.js。**這是錯的。**

### 開發時：你在寫程式，需要 Node.js

這時候你的本機上有：
- `src/app/dashboard/dashboard.component.ts` 等原始碼
- `node_modules/`（幾千個依賴）
- Angular CLI（`ng` 指令）
- `ng serve` 開發伺服器

你在 TypeScript 檔案寫程式，存檔，瀏覽器自動刷新。這個過程**需要 Node.js**，因為：
- TypeScript 要編譯成 JavaScript
- 檔案變動要偵測、重新編譯
- 開發伺服器要處理路由、模組熱更新

### `ng build` 之後：產出靜態檔案

執行 `ng build`，Angular CLI 做一堆事：
1. 把 TypeScript 編譯成 JavaScript
2. 把 Component template 編譯成可執行碼
3. 把 CSS 壓縮
4. 在 JS/CSS 檔名加 content hash（`main.a3f2b1c.js`）
5. 產生最終的 `index.html`

最後產出的是：
```
dist/my-angular-app/browser/
├── index.html          ← 純 HTML
├── main.a3f2b1c.js     ← 純 JavaScript
├── styles.d4e5f6.css   ← 純 CSS
└── ...
```

**這些檔案已經不需要 Node.js 了。** 它們和你在網路上看到的任何網頁沒有區別——就是 HTML、CSS、JavaScript 檔案。

### Runtime：瀏覽器下載檔案自己執行

部署到伺服器後的流程：

```
使用者瀏覽器 ──HTTP──▶ Nginx
                              │
                              ▼
                    回傳 index.html + main.js + styles.css
                              │
                              ▼
                    瀏覽器下載後自己執行
```

| 角色 | 做什麼 |
|------|--------|
| **Nginx** | 從硬碟讀檔案，透過 HTTP 傳給瀏覽器。就這樣。 |
| **瀏覽器** | 收到 `main.js` 後，自己執行裡面的 JavaScript（Angular 框架就在裡面） |

### 類比

| 階段 | 比喻 |
|------|------|
| **開發** | 你在廚房做菜，需要瓦斯爐、冰箱、鍋子（Node.js、Angular CLI、編譯器） |
| **`ng build`** | 把菜裝進便當盒，抽真空包裝（產出靜態檔案） |
| **Runtime** | 客人打開便當盒直接吃，不需要廚房（瀏覽器執行靜態檔案，不需要 Node.js） |

Nginx 只是「便當外送員」，負責把便當送到客人手上。

### 為什麼這很重要

如果你理解這個區分，就會知道：
- Angular build 完成後，可以放到任何靜態 hosting（GitHub Pages、AWS S3、Netlify、傳統虛擬主機），全部都可以
- 這個專案用 Nginx，不是因為「Angular 需要 Nginx」，而是因為「靜態檔案需要一個 HTTP server，而我們剛好也需要反向代理解決 CORS」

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

## Docker 部署流程：三個檔案的運作順序

這個專案用 Docker 把 Angular 打包成可以部署的容器。裡面有三個關鍵檔案，按照這個順序運作：

```
Dockerfile          ← 定義「容器裡有什麼、怎麼 build」
    │
    ▼
entrypoint.sh       ← 容器啟動時「準備設定檔、啟動 Nginx」
    │
    ▼
nginx.conf          ← Nginx 啟動後「決定每個請求怎麼處理」
```

---

### 1. Dockerfile：定義容器裡有什麼

```dockerfile
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
RUN apk add --no-cache gettext
RUN rm -f /etc/nginx/conf.d/default.conf /etc/nginx/nginx.conf
COPY nginx.conf /etc/nginx/nginx.conf.template
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh
COPY --from=build /app/dist/my-angular-app/browser /usr/share/nginx/html
ENV PORT=8080
EXPOSE 8080
CMD ["/entrypoint.sh"]
```

這是「多階段 build」，分兩段：

**第一段（build）：把原始碼變成靜態檔案**

| 步驟 | 作用 |
|------|------|
| `FROM node:18-alpine AS build` | 用 Node.js image，這階段叫 `build` |
| `COPY package*.json` + `npm ci` | 安裝依賴 |
| `COPY . .` + `npm run build` | 把原始碼放進去，執行 Angular build |

跑完之後，`/app/dist/my-angular-app/browser/` 裡面就是 `index.html`、`main.xxx.js`、`styles.xxx.css` 等靜態檔案。

**第二段（runtime）：只留 Nginx 和靜態檔案**

| 步驟 | 作用 |
|------|------|
| `FROM nginx:alpine` | 換成 Nginx image，第一段的所有東西（Node.js、原始碼）都丟掉 |
| `apk add gettext` | 安裝 `envsubst`，用來把環境變數塞進設定檔 |
| `rm -f /etc/nginx/...` | 刪掉 Nginx 預設設定 |
| `COPY nginx.conf ...template` | 把你的設定放進去，但副檔名是 `.template`（還沒有環境變數） |
| `COPY entrypoint.sh` | 放啟動腳本 |
| `COPY --from=build ...` | 把第一段 build 好的靜態檔案，複製到 Nginx 預設的根目錄 |
| `CMD ["/entrypoint.sh"]` | 容器啟動時，執行這個腳本 |

> **關鍵認知**：開發 Angular 時（`ng serve`）確實需要 Node.js，但 `ng build` 產出的是靜態檔案。在 Dockerfile 中，第一段（build）用 Node.js 把原始碼變成靜態檔案，第二段（runtime）換成 Nginx image，第一段的所有東西（Node.js、原始碼）都丟掉了。最後的 image 裡**只有 Nginx + 靜態檔案**，這就是為什麼 production runtime 不需要 Node.js。

---

### 2. entrypoint.sh：容器啟動時的準備工作

```sh
#!/bin/sh
set -e

: "${PORT:=8080}"
: "${NGINX_RESOLVER:=127.0.0.11}"
: "${JOB_SERVICE_URL:=http://job-service:8080}"
: "${APPLICANT_SERVICE_URL:=http://applicant-service:8080}"
: "${TRACKED_APPLICANT_SERVICE_URL:=http://tracked-applicant-service:8080}"
: "${INTERVIEW_SERVICE_URL:=http://interview-service:8080}"

export PORT NGINX_RESOLVER JOB_SERVICE_URL APPLICANT_SERVICE_URL TRACKED_APPLICANT_SERVICE_URL INTERVIEW_SERVICE_URL

envsubst '${PORT} ${NGINX_RESOLVER} ${JOB_SERVICE_URL} ${APPLICANT_SERVICE_URL} ${TRACKED_APPLICANT_SERVICE_URL} ${INTERVIEW_SERVICE_URL}' \
  < /etc/nginx/nginx.conf.template \
  > /etc/nginx/nginx.conf

exec nginx -g 'daemon off;'
```

這個腳本做三件事：

**Step 1：設定預設值**

`: "${PORT:=8080}"` 的意思是：如果環境沒給 `PORT`，就用 `8080`。其他變數同理。

這讓你在本地開發時可以直接跑 container，不用設定一堆環境變數。

**Step 2：把變數塞進設定檔**

```sh
envsubst '...' < nginx.conf.template > nginx.conf
```

- `nginx.conf.template` 裡面有 `${PORT}`、`${JOB_SERVICE_URL}` 等佔位符
- `envsubst` 把它們換成實際的值
- 產生真正的 `nginx.conf`

**Step 3：啟動 Nginx**

```sh
exec nginx -g 'daemon off;'
```

- `exec`：用 Nginx 取代目前的 shell process，這樣 container 結束時會正確回傳 Nginx 的結束碼
- `daemon off`：Nginx 不要背景執行，保持在前台——這是 Docker container 的標準做法

> **沒有這個腳本**：Nginx 啟動時會讀到 `${PORT}` 而不是 `8080`，直接啟動失敗。

---

### 3. nginx.conf：請求進來時的處理規則

這個檔案在 container 啟動時被 `envsubst` 處理過，所有 `${...}` 都已經變成實際值。Nginx 啟動後，按照這裡的規則處理每個 HTTP 請求。

下面的章節會逐段解釋這個設定檔。

---

## nginx.conf 逐段說明

### events 區塊

```nginx
events {
    worker_connections 1024;
}
```

- `worker_connections`：每個 Nginx worker process 最多同時處理 1024 個連線。
- 這是 Nginx 效能的基本參數，對於這個專案的規模足夠。

### http 全域設定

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

#### Header Buffer

```nginx
large_client_header_buffers 4 32k;
client_header_buffer_size 4k;
```

- 控制 Nginx 接收 HTTP request header 的緩衝區大小。
- 當 URL 很長（例如帶大量 query parameter）或 Cookie 很大時，預設緩衝區可能不夠，會回傳 `414 Request-URI Too Large` 或 `400 Bad Request`。
- 這個設定讓 Nginx 能處理更大的 header，避免 Azure Container Apps 等環境中因 header 過長導致的奇怪錯誤。

---

### server 區塊：靜態檔案服務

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

#### SSL 相關

```nginx
proxy_ssl_server_name on;
proxy_ssl_verify off;
```

- `proxy_ssl_server_name on`：啟用 SNI（Server Name Indication），讓 Nginx 在 TLS handshake 時告訴後端要連哪個域名。這在後端使用共享 IP 的多域名 SSL 憑證時必要。
- `proxy_ssl_verify off`：不驗證後端 SSL 憑證。在開發或內部網路環境中，後端可能使用 self-signed 憑證，驗證會失敗。Production 環境若後端有正式憑證，可以考慮開啟。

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
