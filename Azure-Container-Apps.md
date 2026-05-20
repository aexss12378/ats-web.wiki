# Azure Container Apps

## 簡介

Azure Container Apps 是 Microsoft Azure 提供的全託管無伺服器容器平台，讓開發者無需管理底層 Kubernetes 基礎設施，即可部署和執行容器化應用程式。

本專案的前端（`ats-web`）即部署於此服務。

---

## 架構概覽

```
GitHub Actions CI
      │
      ▼
Azure Container Registry (ACR)   ←  存放 Docker image
      │
      ▼
Azure Container Apps Environment (ats-env)
      │
      ├── ats-web               (前端 Angular)
      ├── applicant-service     (應徵者服務)
      ├── job-service           (職缺服務)
      ├── interview-service     (面試服務)
      ├── tracked-applicant-service
      ├── process-service
      └── recruitment-service
```

---

## 本專案資源資訊

| 項目 | 值 |
|------|----|
| 資源群組 | `<RESOURCE_GROUP>` |
| 地區 | Japan East |
| 環境名稱 | `<CONTAINER_APP_ENV>` |
| Container Registry | `<ACR_NAME>` |
| 前端 App 名稱 | `ats-web` |
| 前端網址 | `https://<APP_NAME>.<UNIQUE_ID>.japaneast.azurecontainerapps.io` |

---

## 核心概念

### Managed Environment
所有 Container Apps 共用一個環境（`ats-env`），環境內的服務可透過內部 DNS 互相溝通，無需對外暴露。

### Ingress
每個 Container App 可設定 HTTP ingress，對外提供 HTTPS 端點。`ats-web` 啟用了外部 ingress，其他後端服務僅允許內部流量。

### Revision
每次部署會產生一個新的 Revision（版本），支援流量切分（如 A/B 測試或金絲雀部署）。

### Scale
Container Apps 支援根據 HTTP 流量、CPU、記憶體或自訂指標自動水平擴縮，流量為零時可縮至 0 個執行個體（節省成本）。

---

## 部署流程

1. 推送程式碼到 `develop` 或 `prod` branch
2. GitHub Actions 觸發 CI pipeline
3. 執行 `npm run build` 建置 Angular
4. 建立 Docker image 並推送至 ACR
5. Azure Container Apps 拉取新 image 並自動更新 Revision

---

## 相關指令

```bash
# 查看所有 Container Apps
az containerapp list --resource-group <RESOURCE_GROUP> --output table

# 查看前端 App 詳細資訊
az containerapp show --name <APP_NAME> --resource-group <RESOURCE_GROUP>

# 查看前端 App 日誌
az containerapp logs show --name <APP_NAME> --resource-group <RESOURCE_GROUP> --follow

# 手動更新 image
az containerapp update \
  --name <APP_NAME> \
  --resource-group <RESOURCE_GROUP> \
  --image <ACR_NAME>.azurecr.io/ats-web:latest
```
