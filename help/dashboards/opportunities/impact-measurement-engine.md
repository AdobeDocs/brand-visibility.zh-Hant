---
title: 影響測量引擎
description: 瞭解Impact Measurement Engine如何驗證透過Opportunity Workspace部署的最佳化對現實世界的影響。
source-git-commit: d06acac997675bce05c7e314f9a5a3916343f065
workflow-type: tm+mt
source-wordcount: '769'
ht-degree: 0%

---


# 影響測量引擎

Impact Measurement Engine會驗證透過Opportunity Workspace部署的最佳化是否實際改善AI可見度，將部署的建議轉換為可測量、已驗證的結果。

對於支援的機會型別（例如&#x200B;**復原內容可見度**），Impact Measurement Engine會自動測量最佳化效能，並在Opportunity Workspace中顯示關鍵結果。 部署符合資格的最佳化時，Adobe Brand Visibility：

1. 在部署最佳化之前擷取基準效能。
1. 將最佳化部署至選取的URL。
1. 測量固定評估期間的績效。
1. 比較最佳化前後的結果。
1. 在Opportunity Workspace中產生影響分析。

此工作流程提供端對端最佳化體驗，從建議到可測量的影響，只需最少的手動工作。

機會Workspace中的![策略卡顯示已完成復原內容可見度策略的關鍵結果和最佳化程式](/help/dashboards/opportunities/assets/impact-measurement-engine-overview.png)

![效能摘要顯示基準線、最佳化後和變更值，以及引文率趨勢圖](/help/dashboards/opportunities/assets/impact-measurement-engine-performance-summary.png)

![顯示內容可見度量度和提示效能劃分的詳細分析](/help/dashboards/opportunities/assets/impact-measurement-engine-detailed-analysis.png)

![平台所引述的最佳URL執行者表格與新URL劃分](/help/dashboards/opportunities/assets/impact-measurement-engine-top-url-performers.png)

## 常見問題

**最佳化測量需要多久時間？**

復原內容可見度實驗通常會在約兩週內完成。 在此期間，影響測量引擎會在產生影響分析之前，持續評估已部署的最佳化。

**我應如何選取要最佳化的URL？**

若要取得有意義的結果，建議在每個部署中至少包含&#x200B;*高影響URL*&#x200B;篩選器中的20個URL。 *高影響URL*&#x200B;篩選器會識別最可能受益於最佳化的頁面。 對於復原內容可見度，這些是AI代理程式難以讀取並且有足夠的代理程式流量進行可靠測量的頁面。

較大的樣本大小有助於解釋AI回應的自然變異，並產生更可靠的結果。 若是試用版客戶，建議儘可能在單一部署中部署最多50個URL。

**我是否必須使用「高影響URL」篩選器來部署最佳化？**

否。 您可以最佳化任何頁面。 但是，包含&#x200B;*高影響URL*&#x200B;的部署更可能符合影響測量的資格，並產生有意義的結果。

**Impact Measurement Engine測量最佳化如何影響？**

當您部署支援的機會（例如復原內容可見度）時，Impact Measurement Engine會自動產生為所選URL量身打造的專用測量提示集。 這些提示會在頁面最佳化前測量頁面目前的效能，然後在最佳化後的整個期間重新執行，以量化AI回應中的變更。

**我可以在哪裡檢視測量提示？ 這些是否計入我的提示配額？**

用於實驗的測量提示可在機會Workspace內的對應策略中使用。 這些提示是專門為實驗建立的，僅在測量期間保持活動狀態。

為了確保無偏見的評估，這些評估會與您的「提示資料庫」分開，不計入您的「提示」配額，並在測量期間結束時自動淘汰。 這可確保您持續的品牌存在感量度不受實驗影響。

**Impact Measurement Engine提供哪些深入分析？**

對於復原內容可見度部署，Impact Measurement Engine主要會報告引文率和內容可見度變更，以及其他見解，例如表現最佳的URL、新引文的URL以及顯示改善效能的提示。 這些見解可在機會Workspace中建立的對應策略中使用。

**影響分析是否提供部署中每個URL的深入分析？**

否。 每個選取的頁面都會最佳化，但「影響測量引擎」只能測量具有足夠資料的頁面，以產生可靠的結果。 該分析使用您部署URL的代表性子集來反映整體最佳化影響。

**季節性是否會影響分析結果？**

否。 「影響測量引擎」會在部署前後評估一組固定的測量提示，以確保比較apples和apples之間的差異。 雖然季節性可能會影響網站流量或頁面人氣等量度，但不會影響引文率或影響分析所報告的內容可見度改善。

**為什麼我看不到部署的影響分析？**

只會針對符合資格的部署產生影響分析。 若要符合資格，部署應：

* 從&#x200B;*高影響URL*&#x200B;篩選器包含至少20個URL
* 適用於支援的機會，例如復原內容可見度。

若不符合這些條件，您的頁面仍會最佳化，但可能不會產生影響分析。

**我可以在測量期間編輯我的頁面嗎？**

建議避免在測量期間對部署中包含的頁面進行額外的內容變更。 維持這些頁面不變，有助於確保任何經測量的改善皆可歸因於已部署的最佳化。
