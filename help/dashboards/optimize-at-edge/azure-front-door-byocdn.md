---
title: 邊緣最佳化 - Azure Front Door (BYOCDN)
description: 了解在 Adobe Brand Visibility 中如何設定 Azure Front Door BYOCDN 以進行邊緣最佳化。
feature: Opportunities
autotag-review: '2026-07-15T17:40:54.797Z'
TQID: 'https://experienceleague.adobe.com/fe-kultqzWQdRdcUjzfNs21UpL6m5zcoAmaQyMMv5kk'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
  - id: e0828736-236a-487b-a478-5a635455eadc
    internal-label: Traffic analytics
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
  - id: e06fae5f-830b-4222-a469-b5e148d36465
    internal-label: Agentic traffic
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '770'
ht-degree: 100%
---

# Azure Front Door (BYOCDN)

此設定會將代理式流量 (來自 AI 機器人和 LLM 使用者代理的要求) 路由至 Edge Optimize 後端服務 (`live.edgeoptimize.net`)。 真人訪客和 SEO 機器人仍照常由您的來源伺服器提供服務。 若要測試設定，在完成設定之後，請於回應中尋找 `x-edgeoptimize-request-id` 標頭。

Azure Front Door 不會在邊緣執行自訂程式碼。 路由是使用&#x200B;**規則集**&#x200B;以及 Edge Optimize 專用的&#x200B;**來源群組**&#x200B;進行設定。 容錯移轉是透過 Azure Front Door 以優先順序為基礎的來源群組健康狀態探查來處理。

**先決條件**

設定 Azure Front Door 路由規則之前，請確定您已準備好以下項目：

* 您 Azure Front Door 設定檔的存取權。
* 從 Adobe Brand Visibility 使用者介面擷取的 Edge Optimize API 金鑰。 相關步驟請參閱[檢索 API 金鑰](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key)。
* (選用) 若要測試中繼路由，請參閱[中繼 API 金鑰](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional)。

## 步驟 1：為 Edge Optimize 建立來源群組

您的 Azure Front Door 設定檔已有預設來源群組指向您的來源。 為 Edge Optimize 建立&#x200B;**新**&#x200B;來源群組：

* **名稱：**`edge-optimize-origin-group`
* **來源 (基於優先順序的容錯移轉)：**
  * **優先順序 1** — `live.edgeoptimize.net` (來源主機標頭：`live.edgeoptimize.net`)
  * **優先順序 2** — 您的網域端點 (例如 `www.example.com`)。 這是用於容錯移轉：如果 Edge Optimize 健康狀態不佳，將請求路由至您的網域，而網域會重新進入 Azure Front Door，並從您的預設來源提供服務。
* **健康狀態探查：** **已啟用**
  * 路徑：`/health/<your-domain>`(例如 `/health/www.example.com`)
  * 通訊協定：HTTPS
  * 間隔：225 秒
* **工作階段親和原則：** **已停用**
* **憑證主體名稱驗證：** **已啟用**

![Edge Optimize 來源群組，包含兩個以優先順序為基礎的來源和健康狀態探查](/help/assets/optimize-at-edge/azure-front-door-origin-group.png)

>[!NOTE]
>
>`edge-optimize-origin-group` 來源群組在入口網站中顯示「**未關聯**」警告。 這是預期中的情況，因為這是透過「規則集」路由覆寫進行參照，而非直接透過路由。

## 步驟 2：設定路由

預設路由通常是使用您的 Azure Front Door 設定檔建立。 規則集 (步驟 3) 會覆寫代理式流量的來源群組，因此 Edge Optimize 不需要另外的路由。

## 步驟 3：建立規則集

移至「**規則集**」>「**新增規則集**」並將其命名為 `EORouting`。 依此順序新增三個規則。

![EORouting 規則集顯示標頭移除和機器人路由規則](/help/assets/optimize-at-edge/azure-front-door-ruleset-routing.png)

### 規則 1：StripIncomingEOHeaders01

移除傳入的 Edge Optimize 標頭以防止詐騙。 無條件 — 適用於所有請求。 停止評估：**關閉**。

**動作** — 刪除以下每個的請求標頭：

* `x-edgeoptimize-url`
* `x-edgeoptimize-config`
* `x-edgeoptimize-api-key`
* `x-edgeoptimize-fetcher-key`

### 規則 2：EOGPTBotRootGET03

在 HTML 頁面路徑上將機器人請求路由至 Edge Optimize。 停止評估：**開啟**。

**條件** (所有條件都必須相符)：

* 請求方法：**等於** `GET`
* 要求路徑：**RegEx** `(^$|^.*/$|(^|.*/)[^./]+$|^.*\.html$)` (符合網站根目錄、以 `/` 結尾的路徑、無擴充功能的頁面路徑，以及 `.html` 路徑)
* 使用者代理：**包含任何的** `chatgpt-user`、`gptbot`、`oai-searchbot`、`adobeedgeoptimize-ai`、`perplexitybot`、`perplexity-user`、`claudebot`、`claude-user`、`claude-searchbot`。 將字串轉換設為&#x200B;**小寫**。
* `x-edgeoptimize-monitor`：**不包含** `1`
* `x-edgeoptimize-request`：**不包含任何的** `failover`、`1`

**動作**：

* 覆寫請求標頭 `x-edgeoptimize-url` = `/{url_path}?{query_string}`
* 覆寫請求標頭 `x-edgeoptimize-config` = `LLMCLIENT=TRUE;`
* 覆寫請求標頭 `x-edgeoptimize-api-key` = `YOUR_API_KEY`
* 覆寫請求標頭 `x-edgeoptimize-monitor` = `1`
* 路由設定覆寫：來源群組 → `edge-optimize-origin-group`，轉送通訊協定 → 符合傳入要求，快取 → **已停用**

### 規則 3：HealthProbeRewrite03

重寫 Azure Front Door 健康狀態探查請求，以便透過 `/` 而非 `/health/<domain>` 連至您的來源。 這樣 Azure Front Door 便可以監視 Edge Optimize 可用性，且不需要在您的來源上有專屬的健康端點。 停止評估：**開啟**。

![健康狀態探查重寫規則](/help/assets/optimize-at-edge/azure-front-door-ruleset-healthprobe.png)

**條件** (所有條件都必須相符)：

* 請求 URL 路徑：**開頭為** `/health/`
* `x-fd-healthprobe`：**包含** `1`

**動作**：

* URL 重寫 — 來源模式：`/health/`，目標：`/`
* 覆寫回應標頭 `custom-origin-health` = `routed`(診斷：可在驗證後移除)
* 附加請求標頭 `user-agent` = ` AdobeEdgeOptimize/1.0` (新增前置空格：Azure Front Door 會依原樣附加該值)
* 覆寫路由設定：來源群組 → `default-origin-group`，轉送通訊協定 → 符合傳入要求，快取 → **已停用**

## 步驟 4：將規則集與路由關聯

開啟您的路由，捲動至底部的「**規則**」區段，然後從下拉式清單中選取「`EORouting` 規則集」。 如果您有現有的規則集，請使用「**移至頂端**」將 `EORouting` 放在 **#1**。 邊緣最佳化規則只會攔截代理式流量及 Edge Optimize 環回請求，所有其他流量會直接通過並且不影響您的其他規則。 儲存並等待傳播 (大約 20 分鐘)。

## 透過防火牆規則允許邊緣最佳化 (選用)

{{waf-allowlist-setup}}

## 驗證設定

完成設定後，請確認機器人流量會路由至 Edge Optimize，而真人流量不受影響。

**1. 測試機器人流量 (應經過最佳化)**

運用代理式使用者代理模擬 AI 機器人要求：

```
curl -svo /dev/null https://www.example.com/page.html \
  --header "user-agent: chatgpt-user"
```

成功的回應會包含 `x-edgeoptimize-request-id` 標頭，確認要求已經透過 Edge Optimize 進行路由：

```
< HTTP/2 200
< x-edgeoptimize-request-id: 50fce12d-0519-4fc6-af78-d928785c1b85
```

**2. 測試真人流量 (不應受到影響)**

模擬一般真人瀏覽器要求：

```
curl -svo /dev/null https://www.example.com/page.html \
  --header "user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36"
```

回應&#x200B;**不應**&#x200B;包含 `x-edgeoptimize-request-id` 標頭。 頁面內容和回應時間應與啟用邊緣最佳化之前維持相同。

**3. 如何區分這兩種情境**

| 頁首 | 機器人流量 (最佳化) | 真人流量 (不受影響) |
|---|---|---|
| `x-edgeoptimize-request-id` | 存在：包含唯一的要求 ID | 不存在 |

{{verify-routing-status-in-ui}}

{{return-to-overview}}
