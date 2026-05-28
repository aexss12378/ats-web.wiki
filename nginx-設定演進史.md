# Nginx 設定演進史

本文檔追溯 nginx.conf 從「單純的 CORS 反向代理設定」到現在這個樣子的過程，說明每個設定是為了解決什麼問題而加入的。

---

## 最初：GCP Cloud Run + IAM Token

專案一開始就在 GCP Cloud Run，前後端都是 Cloud Run 服務。GCP 的後端預設啟用 IAM 驗證，沒帶 token 的 request 會被拒絕。所以 Nginx 代理到後端時，每個 request 都要帶 `Authorization: Bearer <token>`。

這個 token 每 **60 分鐘過期**，必須持續更新。

### 當時的做法

entrypoint.sh 在 container 啟動時「現場組裝」整個 nginx.conf：

1. 用 gcloud CLI 抓 identity token
2. 把 token 寫進 nginx.conf
3. 啟動 Nginx
4. 背景執行：每 45 分鐘抓新 token、重寫設定檔、reload nginx

```bash
# Step 1: 抓 token
JOB_TOKEN=$(gcloud auth print-identity-token --audiences=後端URL)

# Step 2: 組裝整個 nginx.conf
cat > /etc/nginx/nginx.conf <<EOF
server {
    location /api/jobs {
        proxy_pass https://job-service-xxx.run.app;
        proxy_set_header Authorization "Bearer $JOB_TOKEN";
    }
}
EOF

# Step 3: 啟動
nginx -g 'daemon off;'

# Step 4: 每 45 分鐘更新
while true; do
    sleep 2700
    # 重新抓 token、重寫 nginx.conf
    nginx -s reload
done
```

### 評價

| 面向 | 結論 | 說明 |
|------|------|------|
| 功能 | [OK] | GCP 官方文件有這個 pattern，確實能帶上有效 token |
| 維護 | [WARNING] | entrypoint.sh 幾百行在組裝 nginx 設定字串，除錯困難 |
| 穩定 | [WARNING] | reload 瞬間可能丟 request；token 抓失敗會載入舊設定 |

> **比喻**：這就像每次開車前都要現場組裝方向盤和引擎。方向盤和引擎本身沒變，但 token（鑰匙）每小時換一把，所以每次出發前都要把整台車重新組裝一次。功能上能開，但非常累贅。

### 為什麼不讓前端直接呼叫後端 URL

當初所有後端 Cloud Run 都有獨立的公網 URL（如 `https://job-service-xxx.run.app`），但我們**不應該讓瀏覽器知道這些 URL**。原因有三：

1. **後端不應該直接暴露在公網** — 企業系統的安全原則，所有 API 流量應該經過統一的入口（Gateway 或前端代理）
2. **隱藏後端實作** — 前端只需要知道 `/api/jobs`，後端服務怎麼部署、有幾個、在哪裡，前端不應該知道
3. **統一控管** — 驗證、授權、限流、監控都在一個點（Nginx 或 Gateway）處理

所以反向代理不只是為了 CORS，更是為了**架構安全**。當初需要 Nginx（或任何 API Gateway）是必然的，只是選了 Nginx 來兼任這個角色。

### 當初選 Nginx 是對的嗎？

**結論：不是最佳選擇，但理由充分。**

| 方案 | 角色 | 靜態檔案 | IAM Token | 監控/限流 | 費用 | 遷移彈性 |
|------|------|---------|-----------|-----------|------|----------|
| **Nginx（當初選的）** | 自己兼任 | 自己 serve | entrypoint.sh 抓 token、寫入設定 | 沒有 | 免費（Cloud Run container 成本） | 高（平台無關） |
| **GCP Cloud Endpoints** | 專職 Gateway | 需要另外放 Storage/CDN | 內建處理 | 有 | 有費用 | 低（綁定 GCP） |

**當初為什麼選 Nginx**：

1. **免費**：跑在 Cloud Run container 裡，不需要額外付 Gateway 費用
2. **熟悉**：團隊已經會用 Nginx，不需要學 Cloud Endpoints
3. **彈性**：設定完全自己掌控，想怎麼改就怎麼改

**選 Cloud Endpoints 會更好的原因**：

1. **IAM token 不需要自己抓**：Cloud Endpoints 會自動處理 service-to-service 認證，entrypoint.sh 不需要幾百行抓 token 的邏輯
2. **監控和限流內建**：不需要自己在 Nginx 裡寫 rate limiting
3. **靜態檔案放 Cloud Storage + CDN**：比 Nginx serve 更快、更便宜

**但後來證明選 Nginx 是對的**：

因為專案後來離開 GCP 搬到 Azure。Cloud Endpoints 是 GCP 專屬，搬不走。Nginx 是平台無關的，GCP、Azure、AWS、自己家 VM 都能跑。當初的「不是最佳」變成了後來的「幸好有彈性」。

### 當初可以怎麼做更好（實作層面）

即使選了 Nginx，entrypoint.sh 的實作方式也可以更好。

**核心原則**：靜態的 nginx 設定不應該和動態的 token 混在一起組裝。

| 方案 | 做法 | 優點 | 缺點 |
|------|------|------|------|
| **A. 只更新 token 檔案**（最實際） | nginx.conf 靜態不動，entrypoint.sh 每 45 分鐘只重寫一個 `token.conf`，nginx 用 `include` 引用 | 大部分 nginx 設定是靜態的，除錯容易；reload 風險只影響一個檔案 | 還是需要 reload，只是範圍變小 |
| **B. 用 API Gateway** | 部署 GCP Cloud Endpoints，所有後端通過 Gateway 暴露，Gateway 處理 IAM 認證 | Nginx 完全不需要管 token，變回單純的反向代理 | 多一個基礎設施要學、要付錢 |
| **C. Workload Identity**（GCP 最佳實踐） | 讓 Nginx 容器使用固定的 GCP Service Account，GCP 自動處理 service-to-service 認證 | 不需要手動抓 token、不需要 reload、不需要寫入檔案 | 需要理解 GCP IAM 和 Workload Identity，設定較複雜 |

**方案 C 是 GCP 官方最佳實踐**：Cloud Run 服務之間調用時，只要呼叫方（Nginx container）有正確的 Service Account，GCP 會自動附上有效的認證資訊。這樣 entrypoint.sh 完全不需要抓 token，nginx.conf 可以完全靜態，和現在的架構一樣乾淨。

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

| 類別 | 來源 | 說明 |
|------|------|------|
| **核心邏輯** | 一開始就有 | SPA 路由、反向代理、CORS，30 行就能搞定 |
| **envsubst + template** | 離開 GCP 時加 | 取代動態產生 nginx.conf，更乾淨 |
| **resolver** | Docker 時期加 | 解析容器名稱，後來改為環境變數支援 Azure |
| **Azure workaround** | 搬到 Azure 時加 | Header buffer、SSL verify off、error_log stderr，平台補丁 |

如果你有一天離開 Azure，核心邏輯那 30 行帶走就好，其他都是平台特定的補丁。