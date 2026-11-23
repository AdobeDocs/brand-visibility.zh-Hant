---
title: 快速開始
description: 了解如何新增您的品牌和網域、啟動您的試用版，以及完成 Adobe Brand Visibility (前身為 LLM Optimizer) 的設定。
feature: Quickstart, Onboarding
autotag-review: '2026-07-15T18:07:16.514Z'
TQID: 'https://experienceleague.adobe.com/Hp5j1st4fkfiBVKTTL-eHQX6Ovmw61-2hX2g1T8Ui8Y'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: a080bb92-ba2a-4e53-ba60-f5184d1a9e9a
    internal-label: Getting started
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f7c00d6696d5b660bc5563a4e8d1fcfc9e534998
workflow-type: tm+mt
source-wordcount: '1366'
ht-degree: 83%
---

# 快速開始

若要開始使用 Adobe Brand Visibility，請完成上線程序。 然後，請自訂類別、主題和提示，設定內容傳遞網路記錄轉送並開啟[儀表板](/help/dashboards/dashboards-overview.md)，即可獲得更完整的洞察。

>[!NOTE]
>
>LLM Optimizer 已演進為 Adobe Brand Visibility，在單一工作流程中結合 Adobe 的最佳化功能與 Semrush 的市場情報。 客戶現在可以順暢地從了解其在 AI 可見度方面的落差，藉此排定商機的優先順序，以及部署能改善品牌可見度的最佳化內容。


## 品牌導向體驗 {#brand-centric-experience}

根據預設，客戶會從聚焦式、品牌優先的介面搭配由上線流程驅動的設定開始使用。 在這個介面中，每個組織開始時都有一個使用中的品牌並可以選擇其他建議品牌。<!--Existing Adobe Brand Visibility customers will shift to this Brand Centric experience gradually.-->

## 上線概觀

上線程序從您將網域和品牌名稱上線開始。 上線歷程的各部分將於下文詳細說明，並提供實用提示，協助您儘快開始使用 Adobe Brand Visibility。

### 允許 Adobe Brand Visibility 存取公開頁面

為了提供精確的內容和技術建議，Adobe Brand Visibility 需要存取您的公開頁面。 這是透過安全內部爬蟲（Spacecat/1.0使用者代理）和Content AI服務實現的。

Content AI服務會分析公開可用的內容，以建立知識庫，為常見問題集機會、品牌宣告事實檢查和內容建議等功能提供支援。

#### 設定需求

* 將`Spacecat/1.0`使用者代理程式新增至您網站的robots.txt檔案或bot-traffic管理規則中的允許清單。
* 將CDN、防火牆或機器人流量管理設定中的下列IP位址和CIDR範圍列入允許清單，讓Adobe Brand Visibility服務能夠存取您的公開頁面。
* 確保面向公眾的頁面不會在網域或CDN層級遭到封鎖。 限制存取可防止Adobe Brand Visibility分析內容及產生深入分析和最佳化建議。

#### 允許清單的IP位址

為確保Adobe Brand Visibility可存取您的公開內容，請將下列IP位址和CIDR範圍列入允許清單：

* `18.232.5.47`
* `3.94.219.54`
* `34.205.100.249`
* `44.218.57.115`
* `54.87.205.187`
* `20.14.237.169`
* `20.14.237.68`
* `20.14.237.145`
* `20.14.237.180`
* `52.138.118.227`
* `4.152.82.80/28`
* `4.153.64.32/28`
* `4.152.81.16/28`
* `4.152.81.32/28`
* `4.152.81.48/28`
* `4.152.81.64/28`
* `4.152.81.80/28`
* `4.152.81.96/28`
* `4.152.81.112/28`
* `4.152.81.128/28`
* `4.152.81.144/28`
* `4.152.81.160/28`
* `4.152.81.176/28`
* `4.152.81.192/28`
* `4.152.81.208/28`
* `4.152.81.224/28`
* `4.152.81.240/28`

#### 疑難排解存取問題

如果控制面板中的內容可見度顯示低下或缺少預期的建議，請確認Adobe Brand Visibility可存取您的公開頁面。限制存取是不完整索引的常見原因，並可能影響常見問題集、品牌宣告事實檢查和內容建議等功能。

此外，請確定您網站適用的存取控制組態允許上述`Spacecat/1.0`使用者代理程式和IP位址。

## 步驟 1：將您的品牌名稱和網域上線 {#step-1-onboard-your-domain}

若要開始使用 Adobe Brand Visibility，請先啟用您的試用版 (如適用)，並將您的品牌名稱和網域上線。

### 啟用試用版

依您的 Adobe 產品而定，啟用流程會有所不同。

#### AEM Cloud 客戶

若要啟用試用版，您身為 AEM Cloud 客戶，可以執行下列動作：

* 導覽至 [Experience Hub](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-cloud-service/content/experience-hub/experience-hub)，並使用產品公告卡片啟用 Adobe Brand Visibility。 選取「**試用 Adobe Brand Visibility**」後，您會重新導向至 [https://abv.adobe.com](https://abv.adobe.com)。 透過 IMS 登入，然後輸入網域和品牌名稱，開始上線程序。
* 或者直接前往 [https://abv.adobe.com](https://abv.adobe.com) 並登入。

![Adobe 品牌能見度試用版](/help/overview/assets/llm-trial.png)

#### Adobe Analytics 和 Adobe Customer Journey Analytics

Adobe Analytics 和 Adobe Customer Journey Analytics 的客戶會在 Experience Cloud 首頁看到一個橫幅。

![Adobe Experience Cloud 首頁上有「開始使用您的 Adobe Brand Visibility 試用版」橫幅](/help/overview/assets/experience-cloud-llmo-trial-banner.png)

您可以透過下列其中一種方式啟用試用版：

* 在橫幅中選取「**開始使用您的 Adobe Brand Visibility 試用版**」。
* 直接前往 [https://abv.adobe.com](https://abv.adobe.com) 並登入。

試用版啟用後，開始將您的品牌名稱和網域上線。

>[!NOTE]
>
> * **免費試用版：** AEM Cloud 和 Adobe Analytics/Customer Journey Analytics 客戶可以使用 Adobe Brand Visibility 的免費試用版。
> * **在 2026 年 4 月 1 日當天或之後啟用試用版的客戶，**&#x200B;可使用最多 100 個提示、一個網域，以及針對單一機會類型在最多 50 個 URL 中部署最佳化。
> * **在 2026 年 4 月 1 日之前啟用試用版的客戶，**&#x200B;根據其現有條款，可以繼續存取最多 200 個提示。
>
>超出上限的使用量需有另外的授權合約。 依「現狀」及「現可提供」之基礎提供存取權，並可隨時修改、限制或移除。 如需詳細資訊，請聯絡您的帳戶代表。

#### 將您的品牌名稱和網域上線

輸入您的品牌名稱和網域，即可開始使用 Adobe Brand Visibility。

1. 輸入您的品牌名稱和關聯的網域。

   * 這個網域應是您想要分析和最佳化內容的主要網域。

1. 完成上線。

   * 提交後，Adobe Brand Visibility 將開始分析您的網域名稱並產生洞察。

>[!NOTE]
>在處理完成前，新增加的提示不會顯示在「[品牌能見度視圖](/help/dashboards/brand-visibility-overview.md)」中。

>[!NOTE]
>您提供的網域將供組織中所有人使用，且無法變更。

在上線階段將生成一組少量的類別、主題和提示。 您的網站上線後不久，即可獲取針對這些提示所做的品牌存在感分析。

也可以在邊緣架構部署最佳化。 若要了解更多相關資訊，請參閱[邊緣架構最佳化 - 常見問題](/help/dashboards/optimize-at-edge/overview.md#frequently-asked-questions)。

此外，若要進行流量分析，請設定[內容傳遞網路記錄轉送](#step-4)。 Adobe Brand Visibility 需要利用代理式和轉介流量的品牌存在感資料與洞察，才能確認機會並提供能提高 AI 能見度的規範性建議。

### 非 AEM Cloud 客戶

您組織的業務合約定案後，您便會以組織選取的網域上線至 Adobe Brand Visibility。 上線完成後，請登入 [https://abv.adobe.com](https://abv.adobe.com)。

## 第 2 步：自訂類別、主題和提示 {#step-2-customize-categories-topics-and-prompts}

您的網站上線後，您便可以檢視根據上線階段自動生成的一小組提示進行的品牌存在感分析。 之後，您可以自訂品牌的類別、主題和提示。

### 品牌導向體驗的類別、主題和提示

您可以新增類別、主題和提示，如下所示：

* **類別** - 導覽至「**品牌管理**」，然後按一下「**類別**」。 類別是在全域層級定義，並套用至「品牌管理」下的所有品牌。

  ![在導覽中使用類別的品牌管理](/help/assets/brand-centric-experience/llmo-app-shell.png)

* **主題和提示** - 導覽至「**提示管理**」，建立主題和提示，包括特定品牌的提示。

>[!NOTE]
>您詢問 LLM 的確切提示並不會對外公開，因為 LLM 並未揭露這些內容。

>[!NOTE]
>
> 如需如何設定類別、主題、提示的詳細資訊，請參閱[設定類別、主題、提示的最佳做法](/help/overview/best-practices-topics-prompts.md)頁面。

## 第 3 步：品牌存在感洞察

您的網域上線後，您將會在品牌存在感視圖中看到根據上線期間自動生成的提示所獲取的初步洞察。 在您自訂自己的類別、主題和提示後，Adobe Brand Visibility 將根據您提供的提示自動觸發品牌存在感分析，並在 24 小時內提供結果。

導覽至「**品牌存在感**」，然後使用品牌下拉式選單選取要查看品牌存在感的品牌。 您也可以使用此體驗，在「**所有品牌**」層級檢視品牌能見度。

## 第 4 步：提供內容傳遞網路記錄轉送的相關資訊 {#step-4}

若要解除鎖定「代理式流量」和「轉介流量」洞察，請註冊內容傳遞網路記錄轉送，以便 Adobe Brand Visibility 讀取您的存取記錄。

### 內容傳遞網路記錄轉送

您可以用以下方式加入取自&#x200B;**品牌管理**&#x200B;的內容傳遞網路記錄轉送資訊：開啟「**品牌管理**」，然後點選「**內容傳遞網路**」標籤。

![品牌管理 — 內容傳遞網路記錄轉送](/help/assets/brand-centric-experience/brands-management-cdn.png)

>[!NOTE]
>關於使用客戶管理的內容傳遞網路 (BYOCDN) 時進行記錄轉送的詳細資訊，請參閱 [BYOCDN 記錄轉送概觀](/help/overview/log-forwarding/log-forwarding-overview.md)


## 第 5 步：探索儀表板並採取行動

提供內容傳遞網路記錄轉送的資訊後，您可以從左側的導覽區段存取所需的儀表板。

* 檢視[品牌能見度視圖](/help/dashboards/brand-visibility-overview.md)，並查看您的能見度分數及追蹤您與其他品牌相比的效能。
* 若已經設定內容傳遞網路記錄轉寄，請探索[代理式](/help/dashboards/agentic-traffic.md)和[轉介流量](/help/dashboards/referral-traffic.md)儀表板。
* 使用[機會](/help/dashboards/opportunities-overview.md)來找出需要改善的內容與技術項目。
* 匯出資料並與您的團隊協作，或邀請您的同事使用產品。

最後，若要完全了解 Adobe Brand Visibility 的功能，您應該探索所有可用的[儀表板](/help/dashboards/dashboards-overview.md)。

