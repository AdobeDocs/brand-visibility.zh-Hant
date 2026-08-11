---
title: Adobe Analytics 整合
description: 瞭解如何連結Adobe Analytics與Adobe Brand Visibility，在引薦流量儀表板中測量AI驅動的探索、網站參與和業務成果。
feature: Referral Traffic
autotag-review: '2026-07-15T16:46:49.693Z'
TQID: 'https://experienceleague.adobe.com/H0p8HV2bf1KuKYqF1ByAF2BpGlb4YScsWDQU5mMkTRY'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
subfeature_v2:
  - id: e69d5a42-0217-4ca5-9396-a9a826a170da
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
source-git-commit: 080ca6ca28d213a151ce524f7fb4056ea0e57c9e
workflow-type: tm+mt
source-wordcount: 1175
ht-degree: 46%

---


# Adobe Analytics 整合

Adobe Analytics整合將Adobe Brand Visibility與您組織的Adobe Analytics資料連線在一起，讓您能夠測量AI驅動的探索如何轉化為實際的網站參與度和業務成果。 整合程序完成後，可於「**業務影響**」標籤下的「**轉介流量**」儀表板中使用資料。

透過連結分析資料與AI可見性深入分析，Adobe Brand Visibility可協助您追蹤：

* AI 轉介頁面上的使用者參與度。
* 與 AI 探索歷程相連結的轉換訊號。
* 生成式引擎最佳化的績效影響。

這項整合能消弭 AI 能見度衡量與業務績效分析之間的差距。 團隊現在不僅可以檢視品牌如何出現於 AI 回答中，還可以檢視使用者進入網站後所發生的情形。

## 可用性 {#availability}

>[!IMPORTANT]
>
>Adobe Analytics整合包含在付費Adobe Brand Visibility選件中。 使用免費試用版的客戶在升級至付費產品方案之前，無法連結 Adobe Analytics。

## 將 Adobe Analytics 連結至轉介流量儀表板 {#connect}

連結流程從「[轉介流量](/help/dashboards/referral-traffic.md)」儀表板開始，如下所示：

### 開始之前 {#before-you-start}

* Adobe Analytics整合需要付費的Adobe Brand Visibility選件。
* 使用可在與您設定之網站相同的IMS組織中存取Adobe Analytics的Adobe帳戶登入。
* 您的Adobe Analytics產品存取權必須包含您要連線的報表套裝。
* 您必須有在Adobe Brand Visibility中管理設定的許可權。

您不需要建立Adobe Developer Console專案，也不需要提供技術帳戶、使用者端ID或使用者端密碼。 Adobe Brand Visibility會使用您現有的Adobe登入來探索您已有存取權的Adobe Analytics公司和報表套裝。

1. 開啟「[轉介流量](/help/dashboards/referral-traffic.md)」儀表板。 預設視圖為「**流量洞察**」。

1. 選取「**業務影響**」標籤。 若未連結分析提供者，會顯示橫幅：「**連結以檢視業務影響**」，以及「**連結 Analytics**」。

   ![引薦流量，「業務影響」索引標籤與「連線」以檢視業務影響橫幅](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. 選取&#x200B;**連線至Analytics**，這會自動將您導向至&#x200B;**品牌管理> Analytics**。 在Analytics提供者選擇器中，選取&#x200B;**連線Adobe Analytics**。

   使用Adobe Analytics、Google Analytics 4和Customer Journey Analytics的「品牌管理」中的![Analytics提供者選擇器](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. 選取&#x200B;**與Adobe Analytics連線**。 如果系統提示，請以可存取網站IMS組織和Adobe Analytics報表套裝的Adobe帳戶登入。

   ![使用「與Adobe Analytics連線」按鈕的Adobe Analytics連線步驟](/help/dashboards/assets/brands-management-analytics-connect.png)

1. 如果您的帳戶有多個可用的Adobe Analytics公司，請選取擁有您所需報表套裝的公司，然後選取「**繼續**」。 如果只有一個符合資格的公司可供使用，Adobe Brand Visibility會略過此步驟。

   ![Adobe Analytics公司選擇器顯示可用的公司](/help/dashboards/assets/brands-management-analytics-choose-company.png)

1. 檢閱建議的&#x200B;**報告套裝**&#x200B;和&#x200B;**頁面URL Dimension**，然後選取「**儲存並啟用**」。 請注意下列事項：

   * Adobe Brand Visibility會儘可能預先選取建議值；您可以變更任一選取專案。
   * 標準&#x200B;**頁面**&#x200B;維度可作為預設使用。
   * 如果您選擇不同的報表套裝，Adobe Brand Visibility會載入該套裝可用的頁面維度選項。

   ![報告套裝和頁面URL維度檢閱畫面（含「儲存並啟用」）](/help/dashboards/assets/brands-management-analytics-review-settings.png)

1. 儲存後，組態會顯示&#x200B;**已連線**&#x200B;狀態。 您可以使用「**前往轉介流量儀表板**」返回轉介流量儀表板。 在「**業務影響**」標籤上的「**轉介流量**」中，狀態應顯示為「**已連結 Adobe Analytics**」。

   顯示「已連線」狀態、報表套裝和頁面URL維度的![Adobe Analytics設定](/help/dashboards/assets/brands-management-analytics-connected.png)

### 如果您的公司或報表套裝遺失 {#troubleshooting}

連線流程會反映登入使用者現有的Adobe Analytics存取權，不會授與額外存取權。

* 確認您使用正確的Adobe帳戶和IMS組織登入。
* 請要求Adobe Analytics產品管理員或系統管理員驗證您的產品指派、產品設定檔許可權和報表套裝存取權。
* 存取變更後，視需要登出並重新登入，然後再次選取&#x200B;**與Adobe Analytics連線**。

### 完成連結之後 {#after-connect}

* Adobe Brand Visibility會回填&#x200B;**過去四個完整的行事曆周**&#x200B;以及&#x200B;**目前行事曆周至今**。
* 回填之後，資料會&#x200B;**每日**&#x200B;重新整理，並提取&#x200B;**前一整日**&#x200B;的資料。

>[!NOTE]
>
>回填可能需要幾小時才能完成。

## 了解業務影響的實際運作

AI 能見度只是其中一個環節。 若要了解您的最佳化努力是否推動業務成果，您必須知道訪客進入您的網站後發生什麼事。

此影片介紹&#x200B;**業務影響**&#x200B;檢視，其結合了Adobe Brand Visibility與Adobe Analytics，以顯示AI參照的流量如何轉換為參與、轉換和收入，協助您測量AI存在的真正價值。

>[!VIDEO](https://video.tv.adobe.com/v/3492514/?captions=chi_hant&learn=on){transcript=true}

## 運作方式 {#how-it-works}

### 設定

在設定期間，您可以定義Adobe Brand Visibility用於Adobe Analytics擷取的報表套裝和頁面維度。 頁面維度可以是標準 `variables/page` 對應或自訂 `eVar`，取決於您的報告套裝。

### LLM 流量辨識方式

透過 Adobe Analytics [反向連結類型 — 對話式 AI 工具](https://experienceleague.adobe.com/zh-hant/docs/analytics/components/dimensions/referrer-type#conversational-ai-tools)辨識 LLM 所產生的流量。

### 攝取的資料 {#data-ingested}

Adobe Brand Visibility已內嵌下列資料：

**維度**

* 反向連結網域
* 反向連結類型
* 國家/地區
* 裝置類型
* 選取的頁面維度

**量度**

* 頁面檢視量
* 造訪量
* 訪客
* 登入次數
* 退出
* 跳出數
* 單頁造訪次數
* 逗留時間
* 購物車數
* 加入購物車次數
* 從購物車移除次數
* 購物車瀏覽次數
* 結帳
* 訂單
* 收入
* 單位數

### Adobe Brand Visibility如何使用此資料

此資料集提供Adobe Brand Visibility的深入分析：

* 頁面層級 LLM 流量績效。
* 跨 LLM 來源的反向連結績效。
* 區域和裝置層級的趨勢。
* 下游商業轉化成果。

## 常見問題 {#faq}

問：試用版期間是否能使用 Adobe Analytics 整合？

否。 此整合僅適用於付費Adobe Brand Visibility客戶。

問：會收集或儲存哪些資料？

請參閱上方[攝取的資料](#data-ingested)章節。 Adobe Brand Visibility可與來自您組織授權的Adobe Analytics API的彙總量度搭配使用，而非原始點選層級資料。

問：用何種方式攝取資料？

貴組織授權Adobe Brand Visibility查詢Adobe Analytics API。 您可以透過這些 API 使用與 LLM 來源一致的轉介流量。

問：資料重新整理的頻率為何？

資料將&#x200B;**每日**&#x200B;重新整理 (回填完成後前一整日)。

問：原始點選層級資料是否儲存在Adobe Brand Visibility中？

不是。 了解流量模式和趨勢時僅使用&#x200B;**彙總**&#x200B;量度。

問：是否會儲存完整 URL、查詢字串或頁面內容？

可以攝取所選頁面維度使用的完整 URL；此整合不會攝取查詢字串和頁面內容。

問：是否會儲存使用者識別碼 (ECID、IP 位址、Cookie ID)？

不會。

問：資料會保留多久？

請留意，保留原則可能會有變動。 目前，資料會無限期儲存。

問：資料在傳輸中及靜態時是否會加密？

目前，資料在傳輸中會加密，但靜止時不會。 這個情況在未來更新時可能會改變。

問：是否會回填歷史資料？

是。 設定成功後，系統會回填過去四個完整日曆週和目前日曆週的資料。 另請參閱[連結之後](#after-connect)。
