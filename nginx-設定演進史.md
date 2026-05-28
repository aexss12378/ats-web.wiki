# Nginx 設定演進史

本文檔追溯 nginx.conf 從「單純的 CORS 反向代理設定」到現在這個樣子的過程，說明每個設定是為了解決什麼問題而加入的。

---

## 最初：GCP Cloud Run + IAM Token

### 背景：為什麼需要 IAM Token

專案一開始就在 GCP Cloud Run，前後端都是 Cloud Run 服務。GCP 的後端預設啟用 IAM 驗證，沒帶 token 的 request 會被拒絕。所以 Nginx 代理到後端時，每個 request 都要帶 `Authorization: Bearer <token>`。

這個 token 每 **60 分鐘過期**，必須持續更新。

### 當時的架構選擇

| 方案 | 角色 | 靜態檔案 | IAM Token | 監控/限流 | 費用 | 遷移彈性 |
|------|------|---------|-----------|-----------|------|----------|
| **Nginx（當初選的）** | 自己兼任 | 自己 serve | entrypoint.sh 抓 token、寫入設定 | 沒有 | 免費（Cloud Run container 成本） | 高（平台無關） |
| **GCP Cloud Endpoints** | 專職 Gateway | 需要另外放 Storage/CDN | 內建處理 | 有 | 有費用 | 低（綁定 GCP） |

**當初為什麼選 Nginx**（不是最佳，但理由充分）：

1. **免費**：跑在 Cloud Run container 裡，不需要額外付 Gateway 費用
2. **熟悉**：團隊已經會用 Nginx，不需要學 Cloud Endpoints
3. **彈性**：設定完全自己掌控，想怎麼改就怎麼改
4. **後來證明選對了**：專案後來離開 GCP 搬到 Azure，Cloud Endpoints 是 GCP 專屬搬不走，Nginx 是平台無關的

### 當時的 entrypoint.sh（515 行）

entrypoint.sh 在 container 啟動時「現場組裝」整個 nginx.conf。核心邏輯分四段：

**Step 1: 認證初始化**
```bash
# 嘗試三種方式取得 GCP 認證：
# 1. 掛載的 service account key 檔案
# 2. GOOGLE_APPLICATION_CREDENTIALS 環境變數
# 3. Cloud Run metadata service（預設）
if [ -f "/var/run/secrets/cloud.google.com/service-account/key.json" ]; then
    gcloud auth activate-service-account --key-file=$GOOGLE_APPLICATION_CREDENTIALS
elif [ ! -z "$GOOGLE_APPLICATION_CREDENTIALS" ]; then
    gcloud auth activate-service-account --key-file=$GOOGLE_APPLICATION_CREDENTIALS
else
    # 在 Cloud Run 中會自動使用 metadata service
fi
```

**Step 2: update_token_and_nginx() 函數**
```bash
update_token_and_nginx() {
    # 為每個後端服務抓專用的 ID token（audience 不同）
    JOB_TOKEN=$(gcloud auth print-identity-token \
        --audiences=https://job-service-xxx.asia-east1.run.app)
    APPLICANT_TOKEN=$(gcloud auth print-identity-token \
        --audiences=https://applicant-service-xxx.asia-east1.run.app)
    # ...共 4 個服務
}
```

**Step 3: 動態生成 nginx.conf**

這是問題最大的部分：entrypoint.sh 用 `cat > /etc/nginx/nginx.conf <<EOF` 把整個 345 行的 nginx.conf 現場組裝出來。token 被寫死在 `proxy_set_header Authorization` 裡：

```bash
# 有 token 就寫入 Authorization header，沒有就跳過這段
if [ ! -z "$JOB_TOKEN" ]; then
    cat >> /etc/nginx/nginx.conf <<EOF
            proxy_set_header Authorization "Bearer $JOB_TOKEN";
EOF
fi
```

**Step 4: 啟動與背景刷新**
```bash
# 初始化
cd update_token_and_nginx

# 啟動 nginx（daemon off 讓它佔住 foreground）
nginx -g 'daemon off;' &
NGINX_PID=$!

# 背景任務：每 45 分鐘抓新 token、重寫 nginx.conf、reload nginx
(
    while true; do
        sleep 2700  # 45 分鐘（token 1 小時過期）
        update_token_and_nginx
    done
) &

wait $NGINX_PID
```

### 當時的 nginx.conf（345 行）

由 entrypoint.sh 動態生成，有幾個特點：

**1. 後端 URL 寫死在 `set` 變數和 proxy_pass 裡**

這是當時最大的不一致：token 動態刷新，但 URL 完全硬編碼。如果後端服務遷移或換域名，必須重新 build Docker image。

```nginx
# 前半段用 set 變數（寫死）
set $job_backend_url "https://job-service-532457043033.asia-east1.run.app";
set $applicant_backend_url "https://applicant-service-532457043033.asia-east1.run.app";

location /api/jobs {
    proxy_pass $job_backend_url;          # ← 用變數，但值是硬編碼
}

# 後半段直接寫在 proxy_pass 裡（更硬）
location /api/feedbacks {
    proxy_pass https://interview-service-532457043033.asia-east1.run.app;
}
```

**不一致在哪裡**：
- Token：動態抓、會過期、會刷新 → 所以 entrypoint.sh 幾百行在處理它
- URL：寫死、不會變、也沒打算讓它變 → 但卻和 token 混在一起組裝

這就像「每小時換鑰匙，但門的地址刻在門牌上拿不下來」。token 換了，後端 URL 卻是死的，兩者生命週期完全不同，卻被同一個 entrypoint.sh 管理。

**2. 每個 location 都有獨立 CORS 設定（重複 7 次）**
```nginx
location /api/jobs {
    if ($request_method = 'OPTIONS') {
        add_header 'Access-Control-Allow-Origin' '*' always;
        add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, DELETE, PATCH, OPTIONS' always;
        add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range,Authorization,X-Forwarded-For,X-Real-IP' always;
        add_header 'Access-Control-Max-Age' 86400 always;
        return 204;
    }
    proxy_pass https://job-service-532457043033.asia-east1.run.app;
    proxy_set_header Host job-service-532457043033.asia-east1.run.app;
    # ...
}
```

**3. proxy_set_header Host 明確指向後端域名**
```nginx
proxy_set_header Host interview-service-532457043033.asia-east1.run.app;
```
這在 GCP 時期是必要的，因為後端需要知道自己的域名來做 routing。

**4. 詳細的 access log 格式**
```nginx
log_format detailed '$remote_addr - $remote_user [$time_local] '
                   '"$request_method $uri$is_args$args $server_protocol" '
                   '$status $body_bytes_sent '
                   '"$http_referer" "$http_user_agent" '
                   'upstream: $upstream_addr '
                   'upstream_response_time: $upstream_response_time '
                   'request_time: $request_time';
access_log /var/log/nginx/access.log detailed;
error_log /var/log/nginx/error.log debug;
```

### 評價

| 面向 | 結論 | 說明 |
|------|------|------|
| 功能 | [OK] | GCP 官方文件有這個 pattern，確實能帶上有效 token |
| 維護 | [WARNING] | entrypoint.sh 515 行，nginx.conf 345 行，全部混在一起。改一個 CORS header 要改 7 個地方 |
| 穩定 | [WARNING] | reload 瞬間可能丟 request；token 抓失敗會載入舊設定 |
| 除錯 | [WARNING] | shell 字串拼接 nginx 設定，語法錯誤要到 runtime 才發現 |

> **比喻**：這就像每次開車前都要現場組裝方向盤和引擎。方向盤和引擎本身沒變，但 token（鑰匙）每小時換一把，所以每次出發前都要把整台車重新組裝一次。功能上能開，但非常累贅。

### 為什麼不讓前端直接呼叫後端 URL

當初所有後端 Cloud Run 都有獨立的公網 URL，但前端程式碼**從未直接使用這些 URL**。證據：

```typescript
// environment.ts / environment.prod.ts
export const environment = {
  apiUrl: '/api',  // 前端只用這個
  microserviceUrls: {
    jobService: 'https://job-service-532457043033.asia-east1.run.app',
    // ... 這些只存在於設定檔註解，從未被 service import
  }
};

// job.service.ts
private apiUrl = environment.apiUrl;  // = '/api'
getJobs() {
  return this.http.get(`${this.apiUrl}/jobs`);  // 實際打 /api/jobs
}
```

所有 Angular service 都只使用 `environment.apiUrl`（`/api`），後端真實域名**理論上**只該寫在 Nginx 設定裡。

> [WARNING] **但這裡有個矛盾**。
>
> `environment.ts` 裡確實也寫了 `microserviceUrls`，雖然沒被任何 service import，但它存在於前端程式碼倉庫裡。換句話說：**「後端 URL 只寫在 Nginx」這個原則並沒有被嚴格執行**，Nginx 的 entrypoint.sh 和前端 environment.ts 各自有一份副本。
>
> 這是「做一半」的另一個證據：前端 service 不知道 URL，但前端倉庫知道。真正的隔離應該是後端 URL **完全不該出現在前端 repo** 裡。

**這樣設計的原因**（以及為什麼不該讓前端直接打後端）：

1. **後端不應該直接暴露在公網** — 企業系統的安全原則，所有 API 流量應該經過統一的入口（Gateway 或前端代理）
2. **隱藏後端實作** — 前端只需要知道 `/api/jobs`，後端服務怎麼部署、有幾個、在哪裡，前端不應該知道
3. **統一控管** — 驗證、授權、限流、監控都在一個點（Nginx 或 Gateway）處理

所以反向代理不只是為了 CORS，更是為了**架構安全**。當初需要 Nginx（或任何 API Gateway）是必然的，只是選了 Nginx 來兼任這個角色。

### 當初可以怎麼做更好（實作層面）

即使選了 Nginx，entrypoint.sh 的實作方式也可以更好。

**核心原則**：靜態的 nginx 設定不應該和動態的 token 混在一起組裝。

| 情況 | 推薦做法 |
|------|----------|
| 選了 Nginx + 可以用 Workload Identity | **方案 C**：綁定 GCP Service Account，GCP 自動處理認證。nginx.conf 完全靜態，不需要抓 token、不需要 reload |
| 選了 Nginx + 不能用 Workload Identity（legacy 環境） | **方案 A**：拆出 `token.conf`，entrypoint.sh 只重寫這個檔案。nginx.conf 主體保持靜態 |
| 不想用 Nginx 管 token | **方案 B**：部署 GCP Cloud Endpoints 當 Gateway，靜態檔案放 Cloud Storage + CDN。**不需要 Nginx** |

---

## 第一次改動：離開 GCP，簡化為靜態 template

**改動原因**：不再需要 gcloud token，後端變成 Docker 容器名稱（如 `http://job-service:8080`），不再需要 Bearer token。

**改的兩個東西**：

| 檔案 | 從 | 改成 |
|------|------|------|
| **entrypoint.sh** | 動態 `cat > nginx.conf` 組裝幾百行 | `envsubst` 只替換 `${PORT}` 等變數 |
| **nginx.conf** | 不存在，由 entrypoint.sh 在啟動時產生 | 靜態 template 檔案，從 Dockerfile COPY 進去 |

```sh
# 原本（GCP 時期）：
cat > /etc/nginx/nginx.conf <<EOF
...幾百行的 nginx 設定...
proxy_set_header Authorization "Bearer $JOB_TOKEN";
...
EOF

# 改成（現在）：
envsubst '${PORT} ${JOB_SERVICE_URL}...' < nginx.conf.template > nginx.conf
```

**變乾淨的原因**：nginx 設定本身是靜態的，只有 URL 和 port 這種「部署時才知道的值」需要替換。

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

> [WARNING] **這個有安全隱患**。關掉驗證表示任何人都可以假扮後端。但在 Azure Container Apps 內部網路，暫時只能這樣。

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

### 選 Nginx 是對的，但用法錯了

**選 Nginx 是好事**：

- **平台無關**：後來從 GCP 搬到 Azure，Nginx 直接跟著走。如果當初選 Cloud Endpoints，搬不走。
- **免費**：跑在 container 裡，不需要額外付 Gateway 費用。
- **彈性**：設定完全自己掌控，不綁特定雲平台。

**但用法錯了**：

| 應該做的 | 當初實際做的 |
|---------|-----------|
| nginx.conf 靜態，token 動態拆出來 | 515 行 entrypoint.sh 把兩者混在一起組裝 |
| 後端 URL 用環境變數，部署時注入 | 硬編碼在 shell heredoc 裡，改 URL 要重 build image |
| 後端 URL 完全不該出現在前端 repo | `environment.ts` 寫了 `microserviceUrls`，雖然沒人用 |
| reload 只該換 token | 整個 345 行 nginx.conf 被重寫，語法錯誤到 runtime 才發現 |

簡單說：**不是 Nginx 不好，是拿來當槌子砸釘子**。工具選對了，但 entrypoint.sh 的實作方式讓它變成一把生鏽的瑞士刀——功能都有，但維護很痛苦。

### 設定來源總結

| 類別 | 來源 | 說明 |
|------|------|------|
| **核心邏輯** | 一開始就有 | SPA 路由、反向代理、CORS，30 行就能搞定 |
| **envsubst + template** | 離開 GCP 時加 | 取代動態產生 nginx.conf，更乾淨 |
| **resolver** | Docker 時期加 | 解析容器名稱，後來改為環境變數支援 Azure |
| **Azure workaround** | 搬到 Azure 時加 | Header buffer、SSL verify off、error_log stderr，平台補丁 |

如果你有一天離開 Azure，核心邏輯那 30 行帶走就好，其他都是平台特定的補丁。