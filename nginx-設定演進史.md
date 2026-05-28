# Nginx 設定演進史

本文檔追溯 nginx.conf 從「單純的 CORS 反向代理設定」到現在這個樣子的過程，說明每個設定是為了解決什麼問題而加入的。

---

## 最初：在 GCP Cloud Run，為了讓 Nginx 代理帶上身份驗證 token

**背景**：專案一開始就在 GCP Cloud Run。前後端都用 Cloud Run 部署。

**為什麼要這麼做**：

GCP 的後端服務預設啟用了 IAM 驗證，意思是「沒帶 token 的 request 會被拒絕」。所以 Nginx 代理到後端時，每個 request 都要帶 `Authorization: Bearer <token>`。

**問題**：這個 token 每 60 分鐘過期，必須一直更新。

**當時的解法（動態產生 nginx.conf）**：

```bash
# entrypoint.sh 做的事情：

# Step 1: 用 gcloud CLI 抓 identity token
JOB_TOKEN=$(gcloud auth print-identity-token --audiences=後端URL)

# Step 2: 把 token 寫進 nginx.conf
# 整個 nginx.conf 是在啟動時「現場組裝」的
cat > /etc/nginx/nginx.conf <<EOF
server {
    location /api/jobs {
        proxy_pass https://job-service-xxx.run.app;
        proxy_set_header Authorization "Bearer $JOB_TOKEN";
    }
}
EOF

# Step 3: 啟動 Nginx
nginx -g 'daemon off;'

# Step 4: 背景執行「每 45 分鐘抓新 token、重寫設定檔、reload nginx」
while true; do
    sleep 2700
    # 重新抓 token、重寫 nginx.conf
    nginx -s reload  # 不關機，重新載入設定
done
```

**這是對的還是錯的？**

| 評價 | 說明 |
|------|------|
| [OK] 功能上是對的 | 這是 GCP 官方文件也有提到的 pattern，確實能讓 Nginx 代理帶上有效 token |
| [WARNING] 但維護上很麻煩 | entrypoint.sh 幾百行，一半在組裝 nginx 設定字串，除錯困難 |
| [WARNING] nginx reload 有風險 | reload 瞬間可能丟 request，而且如果 token 抓失敗，nginx 會載入舊設定 |

**簡單說**：

這就像「每次開車前都要現場組裝方向盤和引擎」。方向盤和引擎本身沒變，但 token（鑰匙）每小時換一把，所以你只好「每次出發前都把整台車重新組裝一次，順便換新鑰匙」。功能上能開，但非常累贅。

**需要 token 是對的，只是實作方式可以更好**

Token 驗證本身是合理的安全需求。現在 Azure 環境沒有強制 token，是因為練習階段暫時放寬，不是「不需要驗證比較好」。

**真正的改進點**：把「靜態 nginx 設定」和「動態 token」分開，而不是混在一起組裝。

| 做法 | entrypoint.sh 的職責 | nginx.conf 的狀態 |
|------|---------------------|-------------------|
| 當初（GCP） | 組裝整個 nginx.conf（幾百行靜態 + 一行動態） | 每次啟動重新產生，無法預覽 |
| 現在 | 只替換 `${PORT}`、`${JOB_SERVICE_URL}` 等環境變數 | 靜態 template，可預覽、可審查 |

**結論**：需要 token 沒錯，但「把靜態設定和動態值混在同一個檔案、用同一個腳本組裝」是維護上的問題。更好的做法是讓 nginx.conf 保持靜態，token 透過其他機制注入（如 Workload Identity 或獨立的 include 檔案）。

| 方案 | 做法 | 優點 | 缺點 |
|------|------|------|------|
| **A. 只更新 token 檔案**（最實際） | nginx.conf 靜態不動，entrypoint.sh 每 45 分鐘只重寫一個 `token.conf`，nginx 用 `include` 引用 | 大部分 nginx 設定是靜態的，除錯容易；reload 風險只影響一個檔案 | 還是需要 reload，只是範圍變小 |
| **B. 用 API Gateway**（架構層面） | 部署 GCP Cloud Endpoints，所有後端通過 Gateway 暴露，Gateway 處理 IAM 認證 | Nginx 完全不需要管 token，變回單純的反向代理 | 多一個基礎設施要學、要付錢 |
| **C. Workload Identity**（GCP 最佳實踐） | 讓 Nginx 容器使用固定的 GCP Service Account，GCP 自動處理 service-to-service 認證 | 不需要手動抓 token、不需要 reload、不需要寫入檔案 | 需要理解 GCP IAM 和 Workload Identity，設定較複雜 |

**方案 C 是 GCP 的官方最佳實踐**：Cloud Run 服務之間調用時，只要呼叫方（Nginx container）有正確的 Service Account，GCP 會自動附上有效的認證資訊。這樣 entrypoint.sh 完全不需要抓 token，nginx.conf 可以完全靜態，和現在的架構一樣乾淨。

**結論**：當初「動態產生 nginx.conf」在功能上是對的，但選了一條維護成本最高的路。如果當初用方案 C（Workload Identity），或者至少用方案 A（只更新 token 檔案），後來遷出 GCP 時會輕鬆很多。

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