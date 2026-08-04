---
title: 品牌管理
description: 瞭解如何使用品牌管理來建立品牌、設定市場、管理URL和連線，以及組織提示。
source-git-commit: 298beffb28570abcd06cc760fa624826d8a6809d
workflow-type: tm+mt
source-wordcount: '1121'
ht-degree: 2%

---


# 品牌管理

品牌管理是設定和管理您在Adobe Brand Visibility中監控之品牌的中心位置。 從這裡，您可以建立品牌、設定品牌監視的市場、管理網站和別名、組織提示以及追蹤市場中的其他品牌。

Adobe Brand Visibility中的每個品牌存在感、提示策略、提示程式庫和機會都與品牌相關聯。

![品牌管理頁面列出使用中及擱置中的品牌](/help/dashboards/assets/brands-management-overview.png)

## 建立品牌 {#create-a-brand}

品牌代表您要在AI產生的回應中監視的企業、產品或組織。

在試用體驗期間，您將建立單一品牌作為入門的一部分。 增強型版本支援從「品牌管理」建立及管理多個品牌。

若要建立品牌：

1. 瀏覽至&#x200B;**設定** > **品牌管理**。
1. 選取&#x200B;**建立品牌**。
1. 輸入品牌名稱。
1. 選擇性地提供說明。
1. 選取產業。
1. 將品牌與網站建立關聯。
1. 選取「**建立**」。

如果品牌需要額外的檢閱，您也可以先將品牌儲存為&#x200B;**擱置中**，再加以啟用。

![新增顯示基本步驟的品牌精靈，其中包含品牌名稱、說明和產業](/help/dashboards/assets/brands-management-create-brand.png)

## 設定市場 {#configure-markets}

市場可定義Adobe Brand Visibility測量品牌存在感的位置。

每個市場都包括：

* 國家或地區
* 語言
* 網站

您可以為每個品牌設定多個市場，以監控您的品牌在不同地區和語言中的顯示方式。

增強型版本也可讓您在建立市場時，選擇新增由Semrush提供支援的開始提示集。

![新增包含國家、語言、市場網站的市場對話方塊，以及新增Semrush支援的建議提示的選項](/help/dashboards/assets/brands-management-configure-markets.png)

## 管理品牌URL {#manage-brand-urls}

使用&#x200B;**URL**&#x200B;索引標籤來管理與您的品牌相關聯的網站。

品牌URL可決定在監控品牌存在感及產生深入分析時，哪些Adobe Brand Visibility網站與您的品牌建立關聯。

每個URL都有以下其中一種狀態：

| 狀態 | 說明 |
|---|---|
| **已上線** | 網域已向Adobe Brand Visibility註冊。 Adobe Brand Visibility可分析網站內容、產生網站最佳化機會，並連線CDN型功能，例如代理流量和引薦流量。 |
| **網站未註冊** | 此URL與品牌相關聯僅供引文追蹤之用。 在網域上線之前，Adobe Brand Visibility不會分析網站內容或產生站上機會。 |

### 新增URL {#add-a-url}

新增URL以將其他網站與您的品牌建立關聯。

新增URL可讓Adobe Brand Visibility在您的品牌存在感中辨識該網站的引文和提及內容。 但是，單獨新增URL不會在內容分析的網域上&#x200B;**加入**。

例如：

* 地區網站
* 產品網站
* 微網站
* 社交媒體設定檔
* 已認列內容來源

### 上線網域 {#onboard-a-domain}

上線網域後，系統會向Adobe Brand Visibility註冊該網域，以進行內容分析和最佳化。

網域上線後，Adobe Brand Visibility可以：

* 抓取和分析您的網站內容。
* 產生網站最佳化機會。
* 連線CDN記錄轉送。
* 表面代理流量和引薦流量深入分析。
* 衡量已部署最佳化的影響。

在&#x200B;**試用版**&#x200B;期間，您將&#x200B;**一個網域**&#x200B;上線，作為試用版啟用和上線程式的一部分。 此網域成為整個試用期間用於內容分析的主要網站。

在&#x200B;**增強型體驗**&#x200B;中，您可以從&#x200B;**URL**&#x200B;索引標籤將其他網域加入。 如果URL顯示&#x200B;**網站未註冊**，您必須加入網域，才能解除鎖定站上分析和最佳化功能。

>[!NOTE]
>
>URL不需上線即可與品牌建立關聯。 在此狀態下，Adobe Brand Visibility會使用URL進行引文追蹤，但在網域上線之前，無法使用網站分析、最佳化機會和CDN型功能。

## 管理連線 {#manage-connections}

網域上線後，您可以為該URL設定其他連線。

若要管理連線：

1. 瀏覽至&#x200B;**設定** > **品牌管理**。
1. 選取品牌。
1. 開啟&#x200B;**URL**&#x200B;標籤。
1. 選取已上線的URL。
1. 按一下&#x200B;**管理連線**。

可用的連線視選取的URL而定。

![已上線的URL列，其管理連線按鈕已強調顯示](/help/dashboards/assets/brands-management-manage-connections-button.png)

![使用CDN設定、Google Search Console和Analytics索引標籤管理連線對話方塊](/help/dashboards/assets/brands-management-manage-connections-modal.png)

### 內容傳遞網路設定 {#cdn-configuration}

設定您的CDN以啟用網站分析和AI流量功能。

從CDN設定索引標籤，您可以：

* 確認Adobe Brand Visibility可存取您的公開頁面。
* 設定CDN記錄轉送以啟用代理流量和引薦流量深入分析。
* 設定路由以支援邊緣型最佳化部署。 如需詳細資訊，請參閱[在Edge最佳化](/help/dashboards/optimize-at-edge/overview.md)。

將顯示每個功能的連線狀態和設定進度。 如需詳細資訊，請參閱[BYOCDN記錄檔轉送](/help/overview/log-forwarding/log-forwarding-overview.md)。

### Google Search Console {#google-search-console}

連線Google搜尋主控台，以利用搜尋效能資料豐富Adobe Brand Visibility。

在連線您的帳戶後，Adobe Brand Visibility可以使用Google搜尋控制檯量度，提供最佳化機會和搜尋效能的其他內容。 如需詳細資訊，請參閱[Google搜尋主控台](/help/dashboards/customer-configuration.md#google-console)。

### Analytics {#analytics}

連線您的分析提供者，以測量AI驅動流量的業務影響。

支援的提供者包括：

* [Adobe Analytics](/help/dashboards/adobe-analytics-integration.md)
* [Google Analytics 4](/help/dashboards/google-analytics-integration.md)

Analytics整合可啟用歸因於AI產生流量的引薦流量、參與、轉換和收入報表。

## 管理別名 {#manage-aliases}

別名代表您品牌的替代名稱，可能會顯示在AI產生的回應中。

例如，您可以將縮寫、產品名稱或常用的品牌變數設定為別名。 計算品牌存在感時，這些別名的提及會歸屬於父級品牌。

![品牌別名索引標籤未設定別名](/help/dashboards/assets/brands-management-aliases.png)

## 管理類別 {#manage-categories}

類別會組織各個市場中的品牌提示。 無論追蹤哪個市場，它們都提供了一致的方式來組織、篩選及報告相關提示。

每個類別都包含按共同主題分組的提示集合。

* 在&#x200B;**試用體驗**&#x200B;中，提示會在&#x200B;**主題**&#x200B;中整理。
* 在&#x200B;**增強型體驗**&#x200B;中，**主題**&#x200B;已重新命名為&#x200B;**子類別**，提供更靈活的組織結構，同時維持與類別的相同關係。

使用&#x200B;**類別**&#x200B;索引標籤可以：

* 建立和管理類別。
* 建立和管理主題（試用）或子類別（增強）。
* 檢視指派給每個類別的提示數。
* 檢視追蹤類別中提示的市場。

### 建立類別 {#create-a-category}

若要建立類別，請執行下列動作：

1. 瀏覽至&#x200B;**設定** > **品牌管理**。
1. 選取您要管理的品牌。
1. 開啟&#x200B;**類別**&#x200B;標籤。
1. 選取&#x200B;**新增類別**。
1. 輸入類別名稱。
1. 儲存您的變更。

>[!NOTE]
>
>類別適用於試用和增強體驗。 在增強體驗中，**主題**&#x200B;已重新命名為&#x200B;**子類別**。 現有主題會保留，並在升級後顯示為其對應類別中的子類別。

![使用類別清單、提示計數和市場來管理您的類別標籤](/help/dashboards/assets/brands-management-categories.png)

## 追蹤其他品牌 {#track-other-brands}

您可以設定其他品牌，為您的品牌存在感提供內容。

對於每個追蹤品牌，請指定：

* 品牌名稱
* 網站

追蹤其他品牌可讓品牌存在感將您的表現與相同市場內的其他品牌進行比較。

![包含選項的其他品牌追蹤標籤，可上傳CSV或新增其他品牌](/help/dashboards/assets/brands-management-track-other-brands.png)
