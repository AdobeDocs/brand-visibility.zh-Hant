---
title: Adobe Commerce整合
description: 瞭解如何將Adobe Commerce Cloud或內部部署、[!DNL Adobe Commerce as a Cloud Service]、Adobe Commerce Optimizer或協力廠商目錄連線至[!DNL Adobe Brand Visibility]。
role: Admin, User
recommendations: noCatalog
source-git-commit: d30d8e3a0003dfea811590b3e56868a2b3f1a6cb
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 2%
---

# 將商務目錄連線至[!DNL Adobe Brand Visibility]

將商務目錄連線至[!DNL Adobe Brand Visibility]，以便您可以檢閱目錄商機和管理核准的最佳化。 連線步驟取決於管理目錄的位置。

## 選擇連線路徑

使用與您的目錄來源相符的工作：

雲端基礎結構或內部部署目錄、[!DNL Adobe Commerce Optimizer]目錄或協力廠商目錄上的[!DNL Adobe Commerce]已擷取到[!DNL Adobe Commerce Optimizer]

- [[!DNL Adobe Commerce Cloud]或內部部署或 [!DNL Adobe Commerce as a Cloud Service]](#connect-your-adobe-commerce-cloud-or-on-premises-catalog)
- [[!DNL Adobe Commerce Optimizer]](#connect-your-adobe-commerce-optimizer-or-third-party-commerce-catalog)
- [協力廠商商務平台](https://experienceleague.adobe.com/en/docs/commerce/abv-integration/third-party-commerce/third-party-commerce)

## 常見必要條件

連線目錄之前，請確認下列專案：

- 您的組織已布建[!DNL Adobe Brand Visibility]。
- 您知道要連線的品牌和商店檢視，包括店面URL。
- 目錄和店面資料可透過所選商務架構存取。
- 您知道您是設定沙箱還是生產環境，以及目錄和[!DNL Adobe Brand Visibility]使用預期的環境。
- Commerce管理員可提供架構特定的存取詳細資訊。 針對[!DNL Adobe Commerce Optimizer]，請與您的技術客戶經理協調以完成租使用者連線。

## 連線您的Adobe Commerce Cloud或內部部署或[!DNL Adobe Commerce as a Cloud Service]目錄 {#connect-your-adobe-commerce-cloud-or-on-premises-catalog}

設定存放區檢視連線，讓[!DNL Adobe Brand Visibility]可以存取您的[!DNL Adobe Commerce]目錄。 準備好商店檢視URL、環境ID、網站代碼、商店代碼和商店檢視代碼。

1. 在[!DNL Adobe Brand Visibility]中，在左側邊欄上，移至&#x200B;**[!UICONTROL 設定]** > **[!UICONTROL 品牌管理]**。
1. 尋找您要設定的品牌，然後按一下其鉛筆圖示。

   ![品牌管理中的品牌卡，鉛筆編輯圖示反白顯示](assets/brand-management-edit-icon.png)

1. 按一下「**[!UICONTROL 管理連線]**」。
1. 在&#x200B;**[!UICONTROL Commerce]**&#x200B;索引標籤Select，然後按一下&#x200B;**[!UICONTROL 新增商店檢視]**。

   ![Commerce設定表單，包含必要的商店檢視URL、環境ID、網站代碼、商店代碼和商店檢視代碼欄位](assets/abv-commerce-paas-config.png)

1. 輸入必要的&#x200B;**[!UICONTROL 存放區檢視URL]**。

   使用商店檢視的URL。 包含任何地區設定或路徑前置詞，例如`https://brand.example.com/fr/`。

1. 輸入必要的&#x200B;**[!UICONTROL 環境ID]**，識別[!DNL Adobe Brand Visibility]連線的[!DNL Adobe Commerce]環境。

1. 輸入必要的&#x200B;**[!UICONTROL 網站代碼]**、**[!UICONTROL 商店代碼]**&#x200B;和&#x200B;**[!UICONTROL 商店檢視代碼]**。

   使用您要連線的網站、商店和商店檢視的程式碼。

1. 如有需要，請為您的[!DNL Adobe Commerce]執行個體輸入&#x200B;**[!UICONTROL 主機名稱]**。

1. 如有需要，請輸入&#x200B;**[!UICONTROL Adobe Commerce端點]**，這是您[!DNL Adobe Commerce]執行個體的URL。

1. 輸入用於驗證[!DNL Adobe Commerce] API之要求的&#x200B;**[!UICONTROL API金鑰]**。

   若要複製金鑰，請按一下[複製]。**&#x200B;**

1. 按一下&#x200B;**[!UICONTROL 儲存]**。

### 欄位說明 {#commerce-connection-fields}

| 欄位 | 說明 |
| --- | --- |
| [!UICONTROL 存放區檢視URL] | 必要資訊。 與存放區檢視相對應的URL，包括任何地區設定或路徑前置詞。 |
| [!UICONTROL 環境ID] | 必要資訊。 連線存取之[!DNL Adobe Commerce]環境的唯一識別碼。 |
| [!UICONTROL 網站代碼] | 必要資訊。 [!DNL Adobe Commerce]網站的程式碼。 |
| [!UICONTROL 存放區代碼] | 必要資訊。 [!DNL Adobe Commerce]存放區的代碼。 |
| [!UICONTROL 存放區檢視代碼] | 必要資訊。 [!DNL Adobe Commerce]存放區檢視的程式碼。 |
| [!UICONTROL 主機名稱] | 您的[!DNL Adobe Commerce]執行個體的主機名稱。 |
| [!UICONTROL Adobe Commerce端點] | [!DNL Adobe Commerce]執行個體的URL。 |
| [!UICONTROL API 金鑰] | 用於存取[!DNL Adobe Commerce] API的驗證金鑰。 |

若要移除存放區檢視設定，請開啟其專案，然後按一下[刪除]。**&#x200B;**

### 確認租使用者和環境整備

- 除非是有意為之，否則請確認連線的&#x200B;**沙箱**&#x200B;專案未與&#x200B;**生產** Commerce資料混合。
- 在Experience Cloud和Commerce中調整&#x200B;**使用者角色**，讓核准部署動作的人員同時擁有適當的許可權。

核准的目錄擴充功能會直接套用至您的[!DNL Adobe Commerce]目錄。 Edge最佳化可將PDP最佳化提供給店面的AI代理程式。

## 連線您的Adobe Commerce Optimizer或協力廠商商務目錄

請先開啟Commerce設定並新增商店檢視。 然後遵循符合您目錄來源的標籤。 對於協力廠商商務，協力廠商平台仍為真實來源，[!DNL Adobe Commerce Optimizer]會提供[!DNL Adobe Brand Visibility]使用的中介目錄。

## 開啟Commerce設定 {#open-commerce-configuration}

對[!DNL Adobe Commerce Optimizer]使用這些步驟。

1. 在[!DNL Adobe Brand Visibility]中，在左側邊欄上，移至&#x200B;**[!UICONTROL 設定]** > **[!UICONTROL 品牌管理]**。
1. 尋找您要設定的品牌，然後按一下其鉛筆圖示。

   ![品牌管理中的品牌卡，鉛筆編輯圖示反白顯示](assets/brand-management-edit-icon.png)

1. 按一下「**[!UICONTROL 管理連線]**」。
1. 在&#x200B;**[!UICONTROL Commerce]**&#x200B;索引標籤Select，然後按一下&#x200B;**[!UICONTROL 新增商店檢視]**。

   ![Commerce設定](assets/abv-commerce-config.png)

1. 輸入&#x200B;**[!UICONTROL 存放區檢視URL]** （必要）。

   使用該存放區檢視的店面URL，包括任何地區設定或路徑前置詞（例如，`https://brand.example.com/`或`https://brand.example.com/fr/`）。

1. 輸入&#x200B;**[!UICONTROL 環境識別碼]** （必要），此識別碼可識別[!DNL Adobe Brand Visibility]應連線的[!DNL Adobe Commerce Optimizer]環境。
1. 選用性：選取產品名稱或說明的&#x200B;**[!UICONTROL 限制產品名稱的最大字元數]**&#x200B;和&#x200B;**[!UICONTROL 限制產品說明的最大字元數]**，然後輸入限制，以設定產品名稱或說明的最大字元數。

1. 按一下「**[!UICONTROL 儲存]**」以儲存設定。

儲存後，請等待任何&#x200B;**初始同步**&#x200B;或驗證工作完成，然後再為該存放區檢視依賴目錄或稽核結果。

若要移除存放區檢視設定，請開啟該專案，然後按一下&#x200B;**[!UICONTROL 刪除]**。

### 欄位說明

| 欄位 | 說明 |
| --- | --- |
| [!UICONTROL 存放區檢視URL] | 存放區檢視[!DNL Adobe Brand Visibility]的公用URL應視為在目錄和稽核工作流程的範圍內。 |
| [!UICONTROL 環境ID] | 連線存取之[!DNL Adobe Commerce]環境的唯一識別碼。 |
| 產品名稱字元限制 | 產生的產品名稱建議的可選最大字元數。 |
| 產品說明字元限制 | 產生的產品說明建議的可選最大字元數。 |

### 確認租使用者和環境整備

- 除非是有意為之，否則請確認連線的&#x200B;**沙箱**&#x200B;專案未與&#x200B;**生產** Commerce資料混合。
- 在Experience Cloud和Commerce中調整&#x200B;**使用者角色**，讓核准部署動作的人員同時擁有適當的許可權。

1. 確認目錄是否可用且已在[!DNL Adobe Commerce Optimizer]中同步。
1. 輸入店面的&#x200B;**[!UICONTROL 商店檢視URL]**，然後按一下&#x200B;**[!UICONTROL 儲存]**。
1. 請與您的技術客戶經理合作，將[!DNL Adobe Commerce Optimizer]目錄連線到您的[!DNL Adobe Brand Visibility]租使用者，然後確認目錄和店面資料是否可用。

核准的目錄擴充功能會作為圖層儲存在[!DNL Adobe Commerce Optimizer]中。 Edge最佳化可將PDP最佳化提供給店面的AI代理程式。

## 後續步驟

將雲端或內部部署、[!DNL Adobe Commerce as a Cloud Service]、[!DNL Adobe Commerce Optimizer]或協力廠商目錄上的[!DNL Adobe Commerce]連線至[!DNL Adobe Brand Visibility]後，您就可以解除鎖定目錄和產品頁面清單機會。

- [目錄擴充機會](./opportunities/enrich-product-catalog.md)
- [產品詳細資料頁面商機](./opportunities/enrich-product-detail-pages.md)
