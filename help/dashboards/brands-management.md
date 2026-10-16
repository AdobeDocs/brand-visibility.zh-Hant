---
title: 品牌管理
description: 了解如何使用品牌管理來建立品牌、設定市場、管理 URL 和連線，以及組織提示。
source-git-commit: 298beffb28570abcd06cc760fa624826d8a6809d
workflow-type: tm+mt
source-wordcount: '1121'
ht-degree: 100%
---

# 品牌管理

品牌管理是設定和管理您在 Adobe Brand Visibility 中監控之品牌的中心位置。 在這裡，您可以建立品牌、設定進行品牌監視的市場、管理網站和別名、組織提示，以及追蹤市場中的其他品牌。

Adobe Brand Visibility 中的每個品牌存在感、提示策略、提示庫和機會，都與品牌相關聯。

![品牌管理頁面列出使用中及待處理的品牌](/help/dashboards/assets/brands-management-overview.png)

## 建立品牌 {#create-a-brand}

品牌代表您要在 AI 產生的回答中監視的企業、產品或組織。

在試用版體驗期間，您會建立單一品牌做為上線的一部分。 增強型版本支援從品牌管理建立及管理多個品牌。

若要建立品牌：

1. 導覽至「**設定** > **品牌管理**」。
1. 選取「**建立品牌**」。
1. 輸入品牌名稱。
1. 您可選擇是否要提供說明。
1. 選取產業。
1. 將品牌與網站建立關聯。
1. 選取「**建立**」。

如果品牌需要額外的審閱，您也可以先將品牌儲存為&#x200B;**待處理**，後續再行啟用。

![新增顯示基本步驟的品牌精靈，其中包含品牌名稱、說明和產業](/help/dashboards/assets/brands-management-create-brand.png)

## 設定市場 {#configure-markets}

市場會定義 Adobe Brand Visibility 測量品牌存在感的位置。

每個市場都包括：

* 國家/地區或區域
* 語言
* 網站

您可以為每個品牌設定多個市場，藉以監視您的品牌在不同區域和語言中的顯示方式。

透過增強型版本，您也可以在建立市場時，選擇新增由 Semrush 支援的開始提示集。

![新增包含國家、語言、市場網站的市場對話框，以及新增 Semrush 支援之建議提示的選項](/help/dashboards/assets/brands-management-configure-markets.png)

## 管理品牌 URL {#manage-brand-urls}

使用 **URL** 索引標籤管理與您品牌相關聯的網站。

品牌 URL 會決定在監視品牌存在感及產生洞察時，哪些 Adobe Brand Visibility 網站將與您的品牌建立關聯。

每個 URL 都有以下其中一種狀態：

| 狀態 | 說明 |
|---|---|
| **已上線** | 網域已向 Adobe Brand Visibility 註冊。 Adobe Brand Visibility 可以分析網站內容、產生站內最佳化機會，以及連線內容傳遞網路型功能，例如代理式流量和轉介流量。 |
| **網站未註冊** | URL 與品牌相關聯僅是為供引用追蹤之用。 在網域上線之前，Adobe Brand Visibility 不會分析網站內容或產生站內機會。 |

### 新增 URL {#add-a-url}

新增 URL，將其他網站與您的品牌建立關聯。

新增 URL 可讓 Adobe Brand Visibility 在您的品牌存在感中辨識該網站的引用和提及次數。 但是，單獨新增 URL **不會**&#x200B;將網域上線進行內容分析。

例如：

* 區域網站
* 產品網站
* 微網站
* 社群輪廓
* 贏取的內容來源

### 將網域上線 {#onboard-a-domain}

將網域上線後，系統會向 Adobe Brand Visibility 註冊該網域，用於進行內容分析和最佳化。

網域上線後，Adobe Brand Visibility 可以：

* 抓取和分析您的網站內容。
* 產生站內最佳化機會。
* 連接內容傳遞網路記錄轉送。
* 呈現代理式流量和轉介流量洞察。
* 測量已部署之最佳化的影響。

在&#x200B;**試用版**&#x200B;期間，您將&#x200B;**一個網域**&#x200B;上線，做為試用版啟用和上線程序的一部分。 此網域會成為整個試用版期間用於內容分析的主要網站。

在&#x200B;**增強型體驗**&#x200B;中，您可以從 **URL** 索引標籤將其他網域加入。 如果 URL 顯示&#x200B;**網站未註冊**，您必須加入網域，才能解除鎖定站內分析和最佳化功能。

>[!NOTE]
>
>URL 不需上線即可與品牌建立關聯。 於此狀態下，Adobe Brand Visibility 會使用 URL 進行引用追蹤，但在網域上線之前，無法使用網站分析、最佳化機會和內容傳遞網路型功能。

## 管理連線 {#manage-connections}

網域上線後，您可以為該 URL 設定其他連線。

若要管理連線：

1. 導覽至「**設定** > **品牌管理**」。
1. 選取品牌。
1. 開啟「**URL**」索引標籤。
1. 選取一個已上線的 URL。
1. 按一下「**管理連線**」。

可用的連線依所選取的 URL 而定。

![已上線的 URL 列，其管理連線按鈕為突出顯示](/help/dashboards/assets/brands-management-manage-connections-button.png)

![管理連線對話框，有內容傳遞網路設定、Google Search Console 和 Analytics 索引標籤](/help/dashboards/assets/brands-management-manage-connections-modal.png)

### 內容傳遞網路設定 {#cdn-configuration}

設定您的內容傳遞網路，啟用網站分析和 AI 流量功能。

於內容傳遞網路設定索引標籤，您可以：

* 確認 Adobe Brand Visibility 可以存取您的公開頁面。
* 設定內容傳遞網路記錄轉送，啟用代理式流量和轉介流量洞察。
* 設定路由，支援邊緣型最佳化部署。 如需詳細資訊，請參閱[邊緣最佳化](/help/dashboards/optimize-at-edge/overview.md)頁面。

會顯示每個功能的連線狀態和設定進度。 如需詳細資訊，請參閱 [BYOCDN 記錄轉送](/help/overview/log-forwarding/log-forwarding-overview.md)。

### Google Search Console {#google-search-console}

連線 Google Search Console，利用搜尋效能資料豐富 Adobe Brand Visibility。

連線您的帳戶後，Adobe Brand Visibility 可以使用 Google Search Console 量度，提供最佳化機會和搜尋效能的其他內容。 如需詳細資訊，請參閱 [Google Search Console](/help/dashboards/customer-configuration.md#google-console)。

### Analytics {#analytics}

連線您的分析服務提供者，測量 AI 驅動流量的業務影響。

支援的提供者包括：

* [Adobe Analytics](/help/dashboards/adobe-analytics-integration.md)
* [Google Analytics 4](/help/dashboards/google-analytics-integration.md)

Analytics 整合能啟用歸因於 AI 產生流量的轉介流量、參與、轉換和收入報告。

## 管理別名 {#manage-aliases}

別名代表您品牌的替代名稱，可能會顯示在 AI 產生的回答中。

例如，您可以將縮寫、產品名稱或常用的品牌變化版本設定為別名。 計算品牌存在感時，提及這些別名的情況會歸因於上層品牌。

![品牌別名索引標籤顯示未設定任何別名](/help/dashboards/assets/brands-management-aliases.png)

## 管理類別 {#manage-categories}

類別會組織各個市場中的品牌提示。 無論是追蹤哪個市場，其都能提供一致的方式來組織、篩選及報告相關提示。

每個類別都包含按共同主題分組的提示集合。

* 在&#x200B;**試用版體驗**&#x200B;中，提示會在&#x200B;**主題**&#x200B;中整理歸類。
* 在&#x200B;**增強型體驗**&#x200B;中，**主題**&#x200B;會重新命名為&#x200B;**子類別**，提供更靈活的組織結構，同時維持與類別的相同關係。

使用&#x200B;**類別**&#x200B;索引標籤可以：

* 建立和管理類別。
* 建立和管理主題 (試用版) 或子類別 (增強型)。
* 檢視指派給每個類別的提示數量。
* 檢視追蹤類別中提示的市場。

### 建立類別 {#create-a-category}

若要建立類別：

1. 導覽至「**設定** > **品牌管理**」。
1. 選取您要管理的品牌。
1. 開啟「**類別**」索引標籤。
1. 選取「**新增類別**」。
1. 輸入類別名稱。
1. 儲存您的變更。

>[!NOTE]
>
>類別適用於試用版和增強型體驗兩者。 在增強型體驗中，**主題**&#x200B;會重新命名為&#x200B;**子類別**。 現有主題會保留，並在升級後顯示為其對應類別中的子類別。

![使用類別清單、提示計數和市場來管理您的類別標籤](/help/dashboards/assets/brands-management-categories.png)

## 追蹤其他品牌 {#track-other-brands}

您可以設定其他品牌，為您的品牌存在感提供內容。

對於每個追蹤品牌，請明確指出：

* 品牌名稱
* 網站

追蹤其他品牌可讓品牌存在感將您的效能與相同市場內的其他品牌進行比較。

![其他品牌追蹤索引標籤，具有上傳 CSV 或新增其他品牌的選項](/help/dashboards/assets/brands-management-track-other-brands.png)
