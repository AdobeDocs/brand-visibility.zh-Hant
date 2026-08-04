---
title: Google Analytics 整合
description: 瞭解如何將Google Analytics 4與Adobe Brand Visibility連結，以在引薦流量儀表板中測量AI驅動的探索、網站參與和業務成果。
feature: Referral Traffic
autotag-review: '2026-07-15T17:51:53.586Z'
TQID: 'https://experienceleague.adobe.com/SvWn3W6hpVsWNzfWdJFvPs94lwlKX4ufjjcXKM-6xIc'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
subfeature_v2:
  - id: f5a6cbd1-8a9a-4c79-a6db-ba46537f516e
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
source-git-commit: 55d7496358dc4a51cd65480ba22b893fdfd99635
workflow-type: tm+mt
source-wordcount: 1205
ht-degree: 58%

---


# Google Analytics 整合

Google Analytics 4 (GA4)整合將Adobe Brand Visibility與您組織的GA4資料連線在一起，讓您能夠測量ChatGPT、Gemini、Copilot、Claude和Perplexity等平台上的AI驅動探索如何轉化為實際的網站參與度和業務成果。 連線GA4屬性後，Adobe Brand Visibility會將GA4屬性的引薦流量、參與和轉換量度提取至這些來源，並將其顯示在「**業務影響**」標籤下的「**引薦流量**」儀表板中。

>[!IMPORTANT]
>
>GA4整合包含在付費Adobe Brand Visibility選件中。 使用免費試用版的客戶在升級至付費產品方案之前，將無法連接 GA4。

## 開始之前 {#before-you-begin}

若要完成連線，您需要：

* 對您要連接的 GA4 屬性具有至少&#x200B;**檢視器**&#x200B;存取權的 Google 帳戶。 屬性層級的存取權在 Google Analytics 中的&#x200B;**「管理員」>「屬性存取權管理」**&#x200B;之下管理。
* 在Adobe Brand Visibility中管理設定的許可權（否則，可看見但停用連線按鈕）。
* 允許來自Adobe Brand Visibility來源（Google登入步驟）的快顯視窗的瀏覽器會在新標籤中開啟。

您&#x200B;**不**&#x200B;需要建立 Google Cloud 專案、產生服務帳戶、上傳 JSON 金鑰或輸入屬性 ID。 Adobe Brand Visibility會透過Google的標準OAuth同意畫面代理連線。

## 將 GA4 連接到「轉介流量」儀表板 {#connect}

連結流程從「[轉介流量](/help/dashboards/referral-traffic.md)」儀表板開始，如下所示：

1. 在Adobe Brand Visibility中開啟&#x200B;**引薦流量**。

1. 開啟「**業務影響**」分頁標籤。

   ![引薦流量，「業務影響」索引標籤與「連線」以檢視業務影響橫幅](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. 選取&#x200B;**連線至Analytics**，這會自動將您導向至&#x200B;**品牌管理> Analytics**。 在分析服務提供者選擇器中，選取「**連接 Google Analytics 4**」。

   使用Adobe Analytics、Google Analytics 4和Customer Journey Analytics的「品牌管理」中的![Analytics提供者選擇器](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. 選取「**連接帳戶**」。 新瀏覽器標籤開啟並顯示 Google 的登入畫面。

1. 使用可存取您要連接之 GA4 資源的 Google 帳戶登入。 在 Google 提示您時核准`See and download your Google Analytics data`權限 (`analytics.readonly` 範圍)。

1. Google會帶您返回Adobe Brand Visibility，其中列出您的帳戶可存取的GA4屬性。 選取要連接並提交的資源。

1. 返回Adobe Brand Visibility標籤。 「分析」分頁標籤會自動偵測已完成的連線，且 GA4 卡會顯示「**已連接**」狀態。

### 完成連結之後 {#after-connect}

GA4連線至Adobe Brand Visibility後，會發生下列情況：

* Adobe Brand Visibility會回填&#x200B;**過去四個完整的行事曆周**&#x200B;以及&#x200B;**目前行事曆周至今**。
* 回填之後，資料會&#x200B;**每日**&#x200B;重新整理，並提取&#x200B;**前一整日**&#x200B;的資料。

>[!NOTE]
>
>回填可能需要幾小時才能完成。 「業務影響」儀表板會隨著資料登陸而開始逐步填入；執行回填時，您不需要採取任何動作。

如果您重新連接 (例如切換 Google 帳戶或 GA4 資源)，則只會再次回填目前的日曆週，已載入的先前各週會保留。

## 運作方式 {#how-it-works}

### 連線模型

整合使用 Google 的標準 OAuth 2.0 使用者委派流程。 Adobe Brand Visibility會儲存範圍設定在您所選GA4屬性的重新整理Token，該權杖可讓Adobe Brand Visibility代表您呼叫GA4資料API （具有唯讀存取權），直到您從Google帳戶撤銷它為止。

### LLM 流量辨識方式

Adobe Brand Visibility只要求GA4處理工作階段GA4本身歸因於LLM平台的作業。 今天，這些是 `sessionSourceMedium` 符合 `chatgpt`、`gemini.google.com`、`copilot.microsoft.com`、`claude` 或 `perplexity` 其中一項的工作階段。 支援的 LLM 來源清單由 Adobe 維護，並可能會隨時間而擴展。

### 攝取的資料 {#data-ingested}

每個每日提取都會擷取包含下列項目的彙總報告：

**維度**

| GA4 維度 | 其代表內容 |
| --- | --- |
| `date` | 工作階段發生的日期。 |
| `landingPage` | 訪客在您網站上看到的第一個頁面。 |
| `countryId` | 訪客的國家/地區，由 GA4 的 IP 地理位置決定。 |
| `deviceCategory` | 行動裝置/桌上型電腦/平板電腦。 |
| `sessionSourceMedium` | GA4 所歸因的 LLM 來源/媒體。 |

**量度**

| GA4 量度 | 其代表內容 |
| --- | --- |
| `sessions` | 儲存桶中的工作階段數。 |
| `screenPageViews` | 儲存桶中的頁面瀏覽次數。 |
| `bounceRate` | 退回的工作階段比例。 |
| `totalPurchasers` | 不同的購買者 (如果已在 GA4 中設定電子商務)。 |
| `transactions` | 交易計數 (如果已設定電子商務)。 |
| `purchaseRevenue` | 購買收入 (USD)。 |
| `totalRevenue` | 總收入 (USD)。 |

### Adobe Brand Visibility如何使用此資料

Adobe Brand Visibility會使用此資料來填入業務影響控制面板的頁面層級效能、來源劃分、國家/地區和裝置分割以及時間趨勢。 沒有資料會用於訓練模型或在您的租用戶以外共用。

### 未攝取的內容

無使用者識別碼 (Google 用戶端 ID、IP 位址、裝置 ID)、無工作階段層級資料列、無事件層級資料列、無上述所列以外的自訂維度或量度，且無 GA4 客群或區段定義。

## 常見問題 {#faq}

問：在試用版期間是否能使用 GA4 整合？

否。 此整合僅適用於付費Adobe Brand Visibility客戶。

問：我需要建立 Google Cloud 專案或服務帳戶嗎？

不是。 連線是標準的 Google 登入流程。 Adobe Brand Visibility在Adobe端管理Google OAuth使用者端；您只需要在GA4屬性上擁有檢視器存取權的Google帳戶。

問：會收集或儲存哪些資料？

Adobe Brand Visibility可與來自您組織授權的GA4資料API的彙總量度搭配使用，而非原始事件層級資料。

問：用何種方式攝取資料？

貴組織授權Adobe Brand Visibility查詢GA4資料API以取得選取的屬性。 與 LLM 來源對應的轉介流量會透過該 API 取用。

問：資料重新整理的頻率為何？

資料將&#x200B;**每日**&#x200B;重新整理 (回填完成後前一整日)。

問：原始事件層級資料是否儲存在Adobe Brand Visibility中？

不是。 了解流量模式和趨勢時僅使用&#x200B;**彙總**&#x200B;量度。

問：是否會儲存完整 URL、查詢字串或頁面內容？

攝取著陸頁面路徑作為標準報告的一部分；此整合不會攝取查詢字串和頁面內容。

問：是否已儲存使用者識別碼 (Google 用戶端 ID、IP 位址、裝置 ID)？

不會。

問：資料會保留多久？

目前，資料會無限期儲存。

問：資料在傳輸中及靜態時是否會加密？

目前，資料在傳輸中會加密，但靜態時不會。 這個情況在未來更新時可能會改變。

問：是否會回填歷史資料？

是。 設定成功後，系統會回填過去四個完整日曆週和目前日曆週的資料。 另請參閱[連結之後](#after-connect)。

問：我可以中斷連接或撤銷存取權嗎？

是，隨時都可以。 您可以從Adobe Brand Visibility中的GA4卡重新連線至其他帳戶或屬性，或完全從您位於[https://myaccount.google.com/permissions](https://myaccount.google.com/permissions)的Google帳戶撤銷Adobe Brand Visibility的存取權。 撤銷存取權會停止提取新資料；先前擷取的彙總資料會保留在Adobe Brand Visibility中。

問：我的 GA4 資源已連接，但「業務影響」是空的。為什麼？

Adobe Brand Visibility只會提取GA4本身歸因於受支援LLM來源/媒體的工作階段（今日：ChatGPT、Gemini、Copilot、Claude、Perplexity）。 即使連線狀態良好，如果您的 GA4 資源尚未在顯示的時間範圍內記錄來自這些來源的轉介工作階段，則儀表板將會是空白的。
