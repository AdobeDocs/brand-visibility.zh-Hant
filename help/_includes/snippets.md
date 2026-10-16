---
source-git-commit: cd6e1b8e3b3c77933ec79da49fb81f459ad528f1
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 100%
---
# 程式碼片段

## 檢查 Adobe Brand Visibility 中的路由狀態 {#verify-routing-status-in-ui}

您也可以在 Adobe Brand Visibility 使用者介面中確認流量路由的狀態。 導覽至「**客戶設定**」，然後選取「**內容傳遞網路設定**」索引標籤。

![將最佳化部署到 AI 代理：已完成](/help/assets/optimize-at-edge/byocdn-CDN-traffic-routed-tick.png)

## 透過防火牆規則允許邊緣最佳化 (選用) {#waf-allowlist-setup}

如果您的內容傳遞網路使用 WAF 或機器人管理員：

* 將 WAF 或機器人管理員中的 `*AdobeEdgeOptimize/1.0*` 使用者代理加入允許清單，讓邊緣最佳化服務可以擷取您的來源內容。
* 如果您的防火牆需要使用者代理以外的其他驗證，請產生密碼 (例如，`openssl rand -hex 32`) 並：
  * 將附有密碼的 `x-edgeoptimize-fetcher-key` 新增到路由規則中，與其他 `x-edgeoptimize-*` 標頭一起。
  * 新增 WAF 或機器人管理員規則，允許 `x-edgeoptimize-fetcher-key` 符合相同密碼時的請求。
* 邊緣最佳化會依原樣轉送此標題；您擁有完整的金鑰生命週期。

## 返回概觀 {#return-to-overview}

若要了解更多關於邊緣最佳化的內容，包括可用的機會、自動最佳化工作流程和常見問題，請返回[邊緣最佳化概觀](/help/dashboards/optimize-at-edge/overview.md)。
