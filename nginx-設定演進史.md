# Nginx 設定演進史

本文檔追溯 nginx.conf 從「單純的 CORS 反向代理設定」到現在這個樣子的過程，說明每個設定是為了解決什麼問題而加入的。

---

## 為什麼需要反向代理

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

---

### 延伸：為什麼不直接在後端設 CORS allow

如果後端直接寫 `@CrossOrigin(origins = "*")` 或 `Access-Control-Allow-Origin: *`，瀏覽器確實不會攔截，但會產生更多問題：

| 風險 | 說明 |
|------|------|
| **後端 URL 暴露** | 瀏覽器 Network tab 直接看到 `https://job-service-xxx.run.app`，任何人都能知道後端在哪裡 |
| **IAM 驗證失效** | GCP 後端需要 ID token，瀏覽器拿不出來。設 CORS allow 不解決「沒有 token 被後端拒絕」的問題 |
| **安全設定散落** | CORS 標頭、安全標頭、限流規則要設在 N 個後端。某個後端忘記設 `X-Frame-Options` 或設錯 `Allow-Credentials` 就暴露 |
| **統一控管消失** | 驗證、授權、限流、監控無法在一個點處理，每個後端各自為政 |
| **已知漏洞** | `Access-Control-Allow-Origin: *` + `Allow-Credentials: true` 是標準的安全漏洞，任何網站都可以帶著使用者的 cookie 打你的 API |

**結論**：CORS allow 只解決「瀏覽器不攔截」，不解決架構安全。反向代理的真正價值是讓後端藏在內網，只接受來自「被信任的代理層」的呼叫。

---

## 最初：GCP Cloud Run + IAM Token

### 原意：Nginx 應該做什麼

當初的架構設計其實是正確的。選 Nginx 作為前端容器裡的反向代理，是因為它剛好能同時滿足三個**架構層面的強制要求**：

1. **統一入口，隱藏後端**：企業系統不該讓瀏覽器直接知道後端 URL。Nginx 作為唯一出口，讓瀏覽器只知道 `/api/jobs`。
2. **處理 CORS**：瀏覽器打同域 `/api/*`，Nginx 轉發到不同域的後端，跨域問題在代理層解決。
3. **身份認證代理**：後端要求 IAM 驗證，瀏覽器沒有 Google Identity Token，所以代理層必須代勞。具體怎麼做見下方「正確修正」。

---

### 錯誤使用：entrypoint.sh 做了什麼

實際上的做法，**抓 token 這件事是必要的**，因為純 open-source Nginx 沒有內建機制呼叫 GCP metadata server。錯誤不在「需要 entrypoint.sh」，而是在「**怎麼做**」。

**問題 1：靜態設定和動態 token 混在一起組裝**

entrypoint.sh 用 `cat > /etc/nginx/nginx.conf <<EOF` 把整個 345 行的 nginx.conf 現場組裝出來。nginx 設定本身是靜態的，但卻和每小時要換的 token 放在同一個字串拼接流程裡。

```bash
# 有 token 就寫入，沒有就跳過
if [ ! -z "$JOB_TOKEN" ]; then
    cat >> /etc/nginx/nginx.conf <<EOF
            proxy_set_header Authorization "Bearer $JOB_TOKEN";
EOF
fi
```

**錯誤點**：不是「需要抓 token」，是「**把 token 和靜態 nginx 設定混在一起**」。正確做法應該拆出 `token.conf`，entrypoint.sh 只重寫那個 1 行檔案。

**問題 2：後端 URL 完全硬編碼**

```nginx
set $job_backend_url "https://job-service-532457043033.asia-east1.run.app";
```

這個 URL 寫死在 entrypoint.sh 的 heredoc 裡。如果 GCP 專案換掉（例如重建 Cloud Run 服務，域名變了），必須重新 build Docker image 才能更新。

**問題 3：前端倉庫也有一份後端 URL**

```typescript
// environment.ts
microserviceUrls: {
  jobService: 'https://job-service-532457043033.asia-east1.run.app',
}
```

雖然沒被任何 service import，但它存在於前端 repo 裡。真正的隔離應該是後端 URL 完全不該出現在這裡。

---

### 當時的 entrypoint.sh（515 行）

實際上的做法（錯誤示範）：

**Step 1: 認證初始化**
```bash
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
    JOB_TOKEN=$(gcloud auth print-identity-token \
        --audiences=https://job-service-xxx.asia-east1.run.app)
    APPLICANT_TOKEN=$(gcloud auth print-identity-token \
        --audiences=https://applicant-service-xxx.asia-east1.run.app)
    # ...共 4 個服務
}
```

**Step 3: 動態生成 nginx.conf**

entrypoint.sh 用 `cat > /etc/nginx/nginx.conf <<EOF` 把整個 345 行的 nginx.conf 現場組裝出來。token 被寫死在 `proxy_set_header Authorization` 裡：

```bash
if [ ! -z "$JOB_TOKEN" ]; then
    cat >> /etc/nginx/nginx.conf <<EOF
            proxy_set_header Authorization "Bearer $JOB_TOKEN";
EOF
fi
```

**Step 4: 啟動與背景刷新**
```bash
update_token_and_nginx
nginx -g 'daemon off;' &
NGINX_PID=$!
(
    while true; do
        sleep 2700
        update_token_and_nginx
    done
) &
wait $NGINX_PID
```

---

### 當時的 nginx.conf（345 行）

由 entrypoint.sh 動態生成，有幾個特點：

**1. 後端 URL 寫死在 `set` 變數和 proxy_pass 裡**

這是當時最大的不一致：token 動態刷新，但 URL 完全硬編碼。如果後端服務遷移或換域名，必須重新 build Docker image。

```nginx
set $job_backend_url "https://job-service-532457043033.asia-east1.run.app";
set $applicant_backend_url "https://applicant-service-532457043033.asia-east1.run.app";

location /api/jobs {
    proxy_pass $job_backend_url;
}

location /api/feedbacks {
    proxy_pass https://interview-service-532457043033.asia-east1.run.app;
}
```

**不一致在哪裡**：
- Token：動態抓、會過期、會刷新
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

---

### 評價

| 面向 | 結論 | 說明 |
|------|------|------|
| 功能 | [OK] | GCP 官方文件有這個 pattern，確實能帶上有效 token |
| 維護 | [WARNING] | entrypoint.sh 515 行，nginx.conf 345 行，全部混在一起。改一個 CORS header 要改 7 個地方 |
| 穩定 | [WARNING] | reload 瞬間可能丟 request；token 抓失敗會載入舊設定 |
| 除錯 | [WARNING] | shell 字串拼接 nginx 設定，語法錯誤要到 runtime 才發現 |
| 架構 | [WARNING] | token（動態）和 URL（靜態）混在一起管理，生命週期錯配 |

> **比喻**：這就像每次開車前都要現場組裝方向盤和引擎。**鑰匙每小時換一把確實是必要**（後端強制驗證），但錯誤在於「每次換鑰匙都把整台車拆開重組」，而不是「把鑰匙插進鑰匙孔就好」。

---

### 正確修正：四種方案

這四件事的生命週期完全不同，混在一起管理是當初最大的錯誤：

| 項目 | 性質 | 多久變一次 | 正確處理方式 |
|------|------|----------|-------------|
| nginx.conf 靜態設定 | 不變 | 幾個月才改一次 | image 內建或啟動時產生 |
| 後端 URL | 半動態 | 服務遷移時才改 | 環境變數注入。Nginx：envsubst 套入 `nginx.conf` template；BFF：程式碼直接讀取 `os.environ` |
| IAM ID token | 動態 | 約 60 分鐘過期 | 代理層定期取得/快取/更新 |
| Service Account 權限 | 靜態治理 | 權限調整時才改 | frontend proxy SA 需要 backend 的 `roles/run.invoker` |

**正確的設計應該是**：三項職責分給不同的人管——

- **nginx.conf**：只負責 routing、static files。靜態，不變。
- **後端 URL**：環境變數注入，啟動時套入 template。半動態。
- **IAM token**：代理層（BFF 或 sidecar）主動抓取。動態，定時刷新。

---

**方案一：代理與認證分開**

這是推薦的架構方向：Nginx 只管靜態檔案，proxy 和身份認證交給專職的服務。

| 方案 | 定位 | 說明 | 核心差異 |
|------|------|------|----------|
| **D（推薦）** | 架構分離 | **BFF / API Proxy**：部署專職 proxy 服務（輕量 Python/Node.js） | **BFF 綁定 SA** 負責抓 token，Nginx 完全不需要認證權限 |
| **B** | 全託管 | **Cloud Endpoints**：不想自己管任何 proxy | Google 托管 Gateway，Nginx 和認證都外包 |

**優點**：

- **職責分離清楚**：Nginx 做它擅長的（serve 靜態檔案、SPA routing），BFF 做它擅長的（proxy、token 管理、快取）
- **token 可測試**：BFF 的 token 管理寫在程式碼裡，可以單元測試、可以正確快取與提前刷新
- **Nginx 完全靜態**：設定檔不需要 reload，container 啟動後就不再動
- **減少攻擊面**：Nginx **不持有能打後端的憑證**。即使 Nginx 被入侵，攻擊者最多打到 BFF 這一層。BFF 可以設 ingress 為 `internal`（只有 Cloud Run 內部網路能打到），Nginx 則必須暴露在外網（因為要 serve 靜態檔案給瀏覽器）。這是**架構位置決定的**，不是 BFF 比 Nginx 安全。

**缺點**：

- **多一個服務**：需要額外部署 BFF Cloud Run（方案 D）或付 Cloud Endpoints 費用（方案 B）
- **多一次 network hop**：Browser → Nginx → BFF → Backend，延遲增加一層
- **複雜度**：需要維護 BFF 程式碼（方案 D）或學習 Cloud Endpoints 設定（方案 B）

**方案二：Nginx 兼任代理與認證**

如果堅持只用 Nginx，這兩個方案在單一容器內解決問題：

| 方案 | 定位 | 說明 | 核心差異 |
|------|------|------|----------|
| **C** | GCP 原生 | Nginx 容器綁定 SA，用 Workload Identity 從 metadata server 抓 token | 平台提供身份，但**仍需自行抓取並附加 token** |
| **A** | 最小改動 | 必須用純 Nginx 時的折衷 | 拆出 `token.conf`，entrypoint.sh 只重寫這個檔案，nginx.conf 主體保持靜態 |

**優點**：

- **單一容器**：Nginx 兼任所有角色，不需要額外部署 BFF 或 Cloud Endpoints
- **架構簡單**：Browser → Nginx → Backend，network hop 最少
- **費用低**：不需要額外的 Cloud Run instance 或 Cloud Endpoints 計費
- **部署快**：一個 Dockerfile、一個 container image 就搞定

**缺點**：

- **token 管理脆弱**：寫在 shell script 裡（或 sidecar 裡），不容易測試、不容易除錯、reload 瞬間可能丟 request
- **職責混亂**：Nginx 同時管靜態檔案、proxy、身份認證，一個改動可能影響全部
- **綁定平台**：方案 C 的 Workload Identity 是 GCP 專屬，搬到 Azure 或 AWS 要重寫整套機制
- **攻擊面較大**：前端 container 必須綁定 SA、可以打 metadata server、持有有效 token

> [!IMPORTANT]
> **方案 D 補充**：方案 D 是實務上最乾淨的做法。Nginx 回歸本業（serve 靜態檔案 + SPA routing），BFF 負責 proxy 和身份認證。
>
> BFF 架構：
> ```
> Browser
>   ↓ /api/*
> Angular / Nginx（只 serve 靜態）
>   ↓
> BFF Cloud Run（綁定 bff-sa，去 metadata server 抓 token）
>   ↓ 帶 ID token
> Backend Cloud Run（只允許 bff-sa invoke）
> ```
>
> 權限設計：`backend-service` 把 `roles/run.invoker` 授予給 `bff-sa`。BFF 程式碼打 `169.254.169.254` 取得 audience 為 backend URL 的 ID token，附加到 outbound request。
>
> 這樣 token 管理寫在程式碼裡（可以單元測試），不是 shell script 拼字串。

> [!NOTE]
> **方案 C 補充**：方案 C 才是 GCP 原生的最佳實踐（如果你堅持只用 Nginx）。Cloud Run 預設啟用 Workload Identity，metadata server 會提供 service account 身份。
>
> 但即使綁定 SA，**Nginx 仍需負責抓 token 並加進 header**。常見進階做法是 sidecar：一個小容器專門抓 token、刷新、寫入 shared volume，Nginx 只讀 token 檔案，保持純粹。
>
> 當初的 entrypoint.sh 幾百行在做「取得 token → 寫入 nginx.conf → reload」這個循環，**方向對了，但做法錯了**：該拆出 `token.conf`，而不是重寫整個 nginx.conf。

**方案 A 的具體做法**（當初的 entrypoint.sh 應該這樣寫）：

```nginx
# nginx.conf（靜態，不變）
location /api/jobs {
    proxy_pass https://job-service-xxx.run.app;
    include /etc/nginx/token.conf;  # ← 只這一行是動態的
}
```

```bash
# entrypoint.sh（只替換 token）
echo 'proxy_set_header Authorization "Bearer '${JOB_TOKEN}'";' > /etc/nginx/token.conf
```

這樣 nginx.conf 永遠不用動，token 過期只重寫一個 1 行的檔案，reload 也不會影響靜態設定。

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