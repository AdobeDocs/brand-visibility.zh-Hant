---
title: 發行說明
description: 請審閱 Adobe Brand Visibility 的發行說明，包括各個版本的新增功能、增強功能和錯誤修正。
autotag-review: '2026-09-04T18:57:21.759Z'
TQID: 'https://experienceleague.adobe.com/Is6-9GeRsgT-OURiwEVBQw7dktz0DpBGgs4OIrWbUKc'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: c898dfb2-0885-42fb-b2af-b2d756752646
    internal-label: Best practices
  - id: ce425a62-d677-4226-bccd-fea5dcf04388
    internal-label: Prompt management
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: f8667931-f646-4dd3-af2a-b9d0cb8098ad
    internal-label: Taxonomy
source-git-commit: a5c9d0734c65763c16d1d1db1e67323d6925e86e
workflow-type: tm+mt
source-wordcount: '4435'
ht-degree: 80%
---

# 發行說明

Adobe Brand Visibility 會定期更新，提供新功能、增強功能並修正錯誤。 請審閱以下發行說明，了解各個版本的變更內容。

## 2026-12-02

**新增功能：**

* **提示限制**
  * Adobe Brand Visibility現在會根據客戶合約中的即時配置強制執行即時限制，這些限制會在其組織內所有品牌和市場之間共用。 客戶可以直接在提示資料庫中，檢視提示使用量、剩餘容量以及依品牌和市場的配置劃分。 「提示資料庫」中的產品內橫幅會在客戶接近或達到其提示限制時提醒客戶。 一旦達到限制，客戶必須刪除現有提示或購買額外的提示容量，才能新增或匯入新提示。

## 2026-11-30

**新增功能：**
* **MCP &amp; Ask ABV**
  * **支付客戶的ABV MCP Server** — 將Adobe Brand Visibility連線至外部AI助理，例如ChatGPT、Claude和Microsoft Copilot，以存取品牌可見度深入分析、分析各個AI平台的效能、找出最佳化機會，並直接在您偏好的AI助理中採取行動。
  * **向付費客戶詢問ABV** — 推出產品內的對話式AI助理，讓使用者能夠探索品牌可見度資料、發掘見解、瞭解效能驅動因素，以及使用自然語言識別可操作的建議。 使用者也可以上傳檔案、PDF和影像，為其分析提供額外的內容。 要求助理儲存常用的分析，將其儲存為私人、可重複使用的配方，然後依名稱重新執行，以簡化週期性分析工作流程。
* **增強概觀頁面**
  * 重新設計的概觀儀表板可協助客戶瞭解其品牌在AI平台上的表現、可能帶動效能變更的因素，以及下一步要聚焦於何處。 客戶可以探索與最佳化部署和外部AI事件一起的引薦流量趨勢、使用Ask ABV調查效能變更，並根據他們的最新提示策略、品牌宣告和最佳化機會來探索建議的動作。
* **自訂儀表板**
  * 付費客戶可以建立個人化儀表板，將品牌存在感、情緒、競爭績效、代理流量、引薦流量和最佳化商機的各個量度整合在一起。 客戶可以善用預先設定的控制面板，或透過可自訂的視覺效果、維度、篩選器和事件註解建立自己的控制面板，以符合其獨特的分析和報告需求。
* **品牌宣告事實檢查**
  * 識別ChatGPT針對您的品牌所發表的錯誤或誤導性宣告。 事實檢查會自動驗證品牌擁有的內容和權威第三方來源的宣告、提供支援證據，並呈現現場和異地最佳化建議以解決不準確問題。 可供付費客戶使用。

## 2026-11-20

**新增功能：**

* **機會**
  * **站外機會的執行簡報** — 針對Reddit、YouTube和所引用協力廠商來源提供的站外建議現在隨附執行簡報，內容涵蓋該做什麼，以及為何這對社群和公關團隊的支援證據很重要。 可以複製或下載簡報，以便與進行工作的團隊分享。
  * **內容新鮮度機會** — 使用Target關鍵字和相關產品頁面的連結重新整理過時的內容，並使用Source的「最佳化」部署更新。
  * **H1與中繼資料商機** — 透過Source最佳化，最佳化H1S、中繼標題與目標關鍵字相關的中繼說明，以更清楚的內容探索和部署更新。
* **代理式流量**
  * **個人代理程式追蹤** — 使用Adobe Managed CDN (Fastly)的客戶現在可以從個人代理程式取得流量的深入分析，包括ChatGPT Agent和Meta Muse，瞭解這些代理程式存取哪些網站頁面、流量和請求成功率，以協助品牌瞭解代理程式活動。
* **整合**
  * **更簡單的Analytics連線** - Google Search Console和GA4連線流程會以可靠的方式開啟登入標籤，並提供更清楚的連線錯誤。
* **提示程式庫和提示策略**
  * **市場特定建議** — 提示策略現在會依世代市場來分組和篩選建議、持續接受/拒絕支援的市場特定決策，並將提示程式庫健康圖磚與選取的市場保持一致。
  * **預設市場** — 具有品牌設定許可權的使用者可以啟動預設市場，除非明確選取不同的市場，否則會自動開啟。
* **AI 能見度**
  * **僅限網站的可見度** — 符合資格的網域可從支援的AI可見度分析和匯出中排除子網域，且明確標示僅限根網域的量度，並說明不支援的領域。
  * **選擇性主題匯出** - AI可見性、市場比較和提示研究現在可讓您跨頁面收集主題，並僅匯出選取的主題。

## 錯誤修正

* 多項本地化修正。

## 2026-10-30

**新增功能：**

* **概觀**
  * 專屬的快速入門頁面現在將設定進度和教學課程資料庫彙整在一起，取代「概述」上的設定橫幅，讓您能夠在一個位置追蹤設定並尋找教學課程。
* **提示庫**
  * **追蹤的CSV匯入** — 提示CSV匯入現在會作為每個組織的追蹤背景工作來執行，而且先前接受的匯入可以復原，因此接受的匯入不會在途中遺失。
  * **選用類別** — 現在新增、編輯和匯入提示時，類別是選用的，因此您可以新增提示而不先指派一個提示。
* **提示策略**
  * **重新設計主題意向校準卡** — 此卡片現在會顯示最低資料需求以及更可操作的間隙評估，並深入分析每個結果背後的提示，因此您可以瞭解主題為何會依其方式評分，以及要新增什麼。
* **商機Workspace**
  * **延伸實驗報告** — 實驗報告現在會顯示自動測量延伸進度，包含可選取的報告、視窗特定的結果以及PDF匯出。
  * **已改善提示CSV** — 您現在可以從效能報表下載所有已改善的提示為CSV檔，以便您可以在應用程式外部檢閱或重複使用它們。
  * **目錄和摘要的影響測量** — 在Opportunity Workspace中，影響測量引擎現在會測量目錄和摘要最佳化，追蹤部署後的引文率變更，因此您可以檢視這些最佳化是否正在改善您的AI可見度。

## 錯誤修正

* 修正AI可見性顯示為百分比或其他模型分數的一部分；它現在顯示為0到100的分數，而分數有所變更。
* 修正在提示程式庫中新增提示內建立標籤時的當機。
* 多項本地化修正。

## 2026-10-23

**新增功能：**

* **提示庫**
  * **付費客戶的自訂標記**，提示庫中的自訂標記現在可供所有付費的 Adobe Brand Visibility 客戶使用，因此您可以為提示加上標記，依照自己的分類法整理大型提示庫。
* **機會與機會工作區**
  * **實驗完成通知**，在機會工作區中，實驗完成時現在會通知您，並附上直接前往結果的連結，因此您不必再回來查看。

## 錯誤修正

* 修正了提示庫 CSV 檔案中巢狀標記階層遭試算表編碼損毀的問題。
* 修正了 URL 檢查器對共用主機名稱的地區網站請求使用錯誤品牌的問題。
* 修正了摘要機會顯示不正確的高潛力 URL 篩選和計數的問題，並移除了清單的顯示上限。 部署和復原限制現在改以唯一 URL 計數。
* 修正了機會工作區中已復原的建議錯誤回到「已修正」狀態的問題。
* 多項本地化修正。


## 2026-10-09

**新增功能：**

* **品牌聲明**
  * **在所有聲明中搜尋**，在品牌聲明中，可從「所有聲明」清單搜尋聲明文字，計數、篩選條件與分頁會保持同步，讓您直接跳到特定聲明。
* **AI 能見度**
  * **追蹤前先選擇提示**，在 AI 能見度中追蹤主題時，現在可以挑選要新增的個別提示，而不會自動加入每個提示，因此追蹤只涵蓋您要的提示。
* **提示策略**
  * **更安全的建議動作**，在提示策略的建議卡片上，「全部追蹤」現在顯示在「關閉」之前，比較不容易不小心關閉建議。
* **提示庫**
  * **更清楚的背景進度**，提示的匯入、寫入和刪除在背景繼續進行時，會顯示更可靠的狀態，讓您知道變更仍在處理中，還是已經完成。
  * **更安全的提示刪除**，刪除確認現在會警告歷史資料將永久移除，重新設計的意見回饋卡片也可以選擇說明刪除原因，讓您在確認前知道會放棄什麼。


## 2026-10-03

**新增功能：**

* **AI 能見度**
  * **明確的每月快照**：月份選擇器取代滾動日期範圍，並提供逐月 KPI 比較，以及當月的「資料截至」指標，讓您選取的範圍與底層資料的計算方式一致。
* **代理式流量 &amp; 轉介流量**
  * **持續的自訂日期範圍**：自訂週選項 (包括不完整的週) 在重新整理和共用 URL 後都會保留，因此共用連結會開啟您所選的確切日期。
* **機會與機會工作區**
  * **更清楚的最佳化檢查**：在實驗的 URL 清單中，已最佳化的頁面會顯示綠色勾號，尚未確認為已最佳化的頁面會顯示橘色警告和 HTTP 狀態代碼，方便您看出哪些頁面仍需處理。

### 錯誤修正

* 修正已移除的競爭對手仍殘留在 AI 能見度中的問題；這些競爭對手現在會立即從「市場比較」和「歷史比較」消失，並在量度重新整理時顯示載入覆蓋。
* 修正代理式流量和轉介流量儀表板退回過期週次，並意外選取「自訂週」而不使用目前可用資料的問題。
* 修正缺少競爭者網域時，「提示策略」整個當機的問題。
* 修正機會工作區的內容差異預覽因過期下載連結而失敗的問題；現在會改為報告缺少的來源檔案。
* 修正已部署的最佳化在來源內容變更或缺少 Last-Modified 標頭時被標成「未最佳化」的問題；現在會維持「已最佳化」，並顯示說明警告。
* 多項本地化修正

## 2026-09-26

**新增功能：**

* **品牌聲明**

  * 報告層級的回饋，在「品牌聲明」報告、聲明類群或「熱門聲明/所有聲明」清單中的內嵌項目上，您現在可以透過評論對聲明進行評價 (按讚/不滿意)，這樣顯示的聲明也會隨著時間越加準確。

* **AI 能見度**

  * 持續模型選擇：您所選的 AI 模型現在會同步到「AI 能見度」、「提示研究」和「競爭者研究」標籤中，因此您每次切換檢視時就無需重新選取。

  * 根網域資料指示器：在 AI 能見度和每月客群中，當您選取子網域或子資料夾時便會顯示「根網域資料」徽章，這樣您就不會將根層級的數字與您選取範圍的資料混淆。

* **URL 檢查器**

  * 多模型平台篩選器：平台篩選器現在支援以「所有模型」檢視進行多選，以便您比較不同模型的引用行為。

  * 引用詳細資料中的平台標誌：引用詳細資料檢視會顯示每個 AI 平台的標誌，而非代碼清單，讓您一眼就能識別引用的來源。

  * 引用 URL 中的站外機會：AI 平台引用的第三方 URL (顯示在 URL 檢查器的引用清單中) 現在會顯示連結至相符站外機會的最佳化徽章，讓您可以直接採取行動來彌補差距，而無需另行追蹤。

* **代理式流量**

  * Meta AI 和 GitHub Copilot 平台：這兩個平台現在都可以在代理式流量平台篩選器中進行選取，因此其流量會正確歸因，而非歸類到「其他」桶中。

* **提示策略**

  * 選填關閉原因：當您在提示建議中關閉建議的提示時，您現在可以記下原因，如此將來的建議便會獲得更好的校正，而不會重複提供遭拒絕的相同建議。

  * 按需 Search Console 重新整理：從提示建議中按需提取新的 GSC 資料集 (而非等待排程)，並提供精確的冷卻計時器 (而非硬編碼的「10 分鐘」)。

* **提示庫**

  * 無限制的標記巢狀結構：在提示庫的標記篩選器和選取器 (包括 CSV 標記匯入/匯出) 中，自訂標記現在支援任意深度的巢狀結構，因此您的分類不會受到工具結構的限制。

* **機會與機會工作區**

  * 將實驗提示新增至您的提示庫：從實驗的績效報告中，將已證明能提高引用率的提示直接提升到您的提示庫中，這樣成功的提示就能被重複使用，而非埋沒在一次性報告中。

  * 取消進行中的最佳化：在進行中的 GEO 實驗中，您可以使用顯示可復原項目的對話框來將實驗中途取消，這樣就可以先停止不良的實驗，而不必等到它執行完成。

  * 內容機會 CSV 匯出；「常見問題」、「可讀性」、「摘要」和「目錄」機會區段現在會匯出建議層級的 CSV，讓您可以在應用程式之外分析或共用建議。

**錯誤修正：**

* 已修正以下情況：切換組織時會短暫地顯示錯誤的組織資料。

* 已修正以下問題：在短/行動裝置高度的視窗中，篩選器彈出視窗的「套用」按鈕渲染到畫面之外。

* 多項本地化修正。

* 已修正閘控式試用機會卡顯示完全模糊而非可見但鎖定的內容，以便試用客戶在升級前查看其將解鎖的項目。

* 在建立、重新命名和刪除標記時，現在會在伺服器暫時中斷時自動重試，而不會顯示您必須手動重試的錯誤。

* 已修正從錯誤的資料來源載入涵蓋範圍差距提示建議，並顯示空的內容。

* 已修正子資料夾追蹤的品牌會錯誤地設定上層網域資料範圍，這會高估或錯誤歸因特定產品線品牌的能見度。

## 2026-09-19

**新增功能：**

* **付費客戶可搶先體驗自訂標記**：支援大量作業的自訂標記可讓付費客戶根據自己的分類 (而非工具的預設類別) 來組織大型提示庫。
* **代理式和轉介流量中的多選平台篩選器**：在這兩個儀表板中都能同時依據多個平台進行篩選。

**錯誤修正：**

* 已修正品牌聲明本地化問題。

## 2026-09-12

**新增功能：**

* **試用客戶的按需品牌聲明**：試用客戶可以自行觸發品牌聲明運行。
* **提示庫 CSV 匯出中的來源欄**：提示匯出內容現在會直接包含底層來源值，因此進行下游分析的客戶無需交叉參考應用程式就能得知提示的來源。
* **擴充的代理式機器人分類**：有幾款新識別的機器人現在已進行分類 (其中「研究」已合併到「聊天機器人」中)，這樣代理式流量報告就可以正確地造訪它們，而不是將其全都歸為同一類。

**錯誤修正：**

* 已修正市場比較的「已提及」欄始終顯示靜態計數，而非含有實際提及數的品牌，導致客戶看到誤導性的競爭者資料。
* 已修正「概觀」情緒圖表是依提示計數而非提及計數繪製。
* 已修正在分類移轉後，GSC 提示卡被靜默地捨棄，導致部分客戶的提示遺失，而未指明原因。
* 已修正錯誤頁面的國家/地區篩選器顯示了原始代碼，而非完整的國家/地區名稱。
* 已修正子路徑網站重新提示進行 CDN/分析設定，而非從根網域繼承設定，以及相關的進度卡住錯誤。
* 已修正儘管底層引用有效，品牌存在感引用 KPI 仍顯示 0，客戶可能會認為其內容根本沒有被引用。

* 已修正以下問題：「URL 績效最佳者」說明始終顯示硬編碼的計數 10，而非實際數字。

## 2026-09-02

**新增功能：**

* **品牌聲明**：不僅了解您的品牌是否出現在 AI 產生的回答中，更深入發掘 AI 系統對您品牌的實際評價。 品牌聲明會顯示針對您品牌所形成的認知、強調最重要的認知，並揭示影響這些認知的來源。 從那裡，您可以了解促成該敘述的因素，並將這些洞察轉化為策略和機會，從而強化您的品牌在 AI 體驗中的呈現方式。

## 2026-08-20

**新增功能：**

* **簡化付費客戶的提及與引用量度** - 量度&#x200B;**「包含提及的回答」**&#x200B;與&#x200B;**「包含引用的回答」**&#x200B;已重新命名為&#x200B;**「提及」**&#x200B;與&#x200B;**「引用」**。 已移除個別發生次數的計算，改為採用更簡便、以回答為基礎的計算方式。

## 2026-08-04

**新增功能：**

* **Adobe Brand Visibility 現已正式發佈** - LLM Optimizer 已更名為 Adobe Brand Visibility，並提供統一的企業工作流程。 請參閱 [Adobe Brand Visibility 新增功能](/help/overview/whats-new.md)。
* **[AI 能見度](/help/dashboards/ai-visibility.md)** - 由 Semrush Enterprise AIO 資料驅動，可即時掌握 AI 搜尋結果中的品牌存在感，並進行競爭基準比較。
* **自助式品牌與網域上線** - 付費客戶可管理多個品牌，試用版使用者則可管理單一網域。 請參閱[快速入門](/help/overview/quick-start.md)。
* **提示策略** - 結合來自 Semrush、Google Search Console、合成人物誌和引用嘗試的高影響力提示。 請參閱[提示管理](/help/dashboards/prompt-management.md)。
* **[品牌存在感](/help/dashboards/brand-visibility-overview.md)** - 持續監測聲量佔比、品牌能見度和來源能見度量度。
* **[機會工作區](/help/dashboards/opportunities/opportunity-workspace.md)** - 透過部署追蹤和生命週期管理，組織最佳化策略。
* **[影響測量引擎](/help/dashboards/opportunities/impact-measurement-engine.md)** - 透過追蹤引用率變化，測量復原內容能見度最佳化的效果。

## 2026-08-01

**新增功能：**

* Adobe 於 8 月 3 日宣布推出 Adobe Brand Visibility，提供升級版 [AI 能見度](/help/dashboards/ai-visibility.md)、提示策略、品牌存在感量度和各項[機會工作區](/help/dashboards/opportunities/opportunity-workspace.md)功能。

## 2026-06-05

**新增功能：**

* **[轉介流量](/help/dashboards/referral-traffic.md)洞察增強功能** - 現在可以透過垂直標記與游標停留工具提示以視覺化方式呈現模型和平台的變更，其中包括 5 月 7 日 ChatGPT 連結更新的標記。
* **[邊緣最佳化](/help/dashboards/optimize-at-edge/overview.md)：支援 Claude** - 內容最佳化工作流程現已支援 Claude 模型。
* **內容傳遞網路上線增強功能** - [AEM Cloud Service 管理的內容傳遞網路](/help/dashboards/optimize-at-edge/aemcs-managed-cdn.md)現已擴大 Fastly 支援，可使用一鍵上線功能對採用 WAF 保護機制的網域完成設定。

## 2026-05-22

**新增功能：**

* **預覽模式增強功能** - 鎖定的[機會](/help/dashboards/opportunities-overview.md)現在會在所有機會類型中顯示體驗預覽。
* **PDF 匯出功能擴充** - 現在可將[Reddit](/help/dashboards/opportunities/reddit-sentiment-analysis.md)、[YouTube](/help/dashboards/opportunities/youtube-sentiment-analysis.md)和[引用來源分析](/help/dashboards/opportunities/cited-sentiment-analysis.md)的機會匯出為 PDF。
* **提示策略檢查清單** - 五步驟引導式設定，涵蓋內容傳遞網路、Google Search Console、網站分析、手動提示上傳和提示建議。 請參閱[快速入門](/help/overview/quick-start.md)。
* **[客戶設定功能](/help/dashboards/customer-configuration.md)改善** - 在 CSV 上傳期間自動新增品牌市場、新增 CSV 預覽步驟，並可選取 [BYOCDN 記錄轉送](/help/overview/log-forwarding/log-forwarding-overview.md) 所使用的 AWS 區域。

## 2026-05-09

**新增功能：**

* **[Google Analytics 整合](/help/dashboards/google-analytics-integration.md)** - 現已正式開放付費客戶使用，用以測量[轉介流量](/help/dashboards/referral-traffic.md)。
* **[品牌存在感功能](/help/dashboards/brand-visibility-overview.md)增強** -「情緒波動因素」現在包含「區域」欄、洞察表格現在會依照量度值重新排序、市場概況圖例現在可套用篩選器，而資料中斷期間也會用視覺化方式呈現。
* **[機會](/help/dashboards/opportunities-overview.md)：CSV 匯出** - 匯出依 URL 與使用者代理分組的 4xx/5xx/403 錯誤機會資料。

## 2026-04-25

**新增功能：**

* **品牌導向體驗增強功能** - 品牌清單視圖現在提供可排序的欄、支援搜尋與內嵌編輯的類別管理功能，以及改良的主要 URL 選擇和上線精靈。 請參閱[品牌導向體驗](/help/overview/quick-start.md#brand-centric-experience)。
* **[代理式流量](/help/dashboards/agentic-traffic.md)支援** - 機器人分類已擴充，納入 OAI-AdsBot 和 Google Action Agent 的變體。
* **Adobe 管理的內容傳遞網路之邊緣最佳化** - [AEM Cloud Service Fastly 內容傳遞網路](/help/dashboards/optimize-at-edge/aemcs-managed-cdn.md)客戶現在可在 UI 中使用一鍵設定功能。
* **[邊緣最佳化](/help/dashboards/optimize-at-edge/overview.md)驗證工具的 Chrome 擴充功能** - 推出一項擴充功能，可用於驗證路由、檢查容錯移轉標頭，以及確認真人流量繞過設定。
* **AI Content Visibility Checker** - 更新擴充功能，提供更清楚的動作路徑、引導式後續步驟、可下載的報告，以及可分享的洞察。
* **[維基百科機會](/help/dashboards/opportunities/wikipedia-analysis.md)** - 將推薦項目匯出為結構化 PDF，其中包含效能基準和視覺化指標。

**錯誤修正：**

* 修正[品牌存在感](/help/dashboards/brand-visibility-overview.md)中自有品牌引用次數的重複資料刪除與顯示問題。
* 修正[客戶設定](/help/dashboards/customer-configuration.md)中品牌別名和主題名稱中非 ASCII 字元的處理方式。

## 2026-04-03

**新增功能：**

* **品牌導向體驗 - 現已正式推出** - 新客戶預設採用品牌優先的 UI，並透過上線流程完成設定。 請參閱[品牌導向體驗](/help/overview/quick-start.md#brand-centric-experience)。
* **[Adobe Analytics 整合](/help/dashboards/adobe-analytics-integration.md) - 現已正式推出** - 付費客戶可以連結 Adobe Analytics，以測量轉介流量和業務影響。
* **更新試用版體驗** - 提供引導式路徑，可針對單一機會類型在 10 個 URL 上部署最佳化；付費客戶看到的其他機會皆進行模糊處理。 請參閱[快速入門](/help/overview/quick-start.md)。
* **通知** - 最佳化正式上線時，會在應用程式內發送鈴鐺通知提醒您。

## 2026-03-14

**新增功能：**

* **內容傳遞網路設定重新設計** - 採用模組化的工作卡版面，支援中繼和生產環境。 請參閱 [BYOCDN 記錄轉送概觀](/help/overview/log-forwarding/log-forwarding-overview.md)。
* **[品牌存在感](/help/dashboards/brand-visibility-overview.md)增強功能** - 支援複選主題篩選並提供彙總洞察、閘控式「使用者意圖」欄，以及改善聲量佔比篩選功能。
* **區域與平台支援** - 已新增阿拉伯聯合大公國與科威特區域支援。

## 2026-03-06

**新增功能：**

* **概觀進度橫幅** - 五步驟上線橫幅，包含完成進度追蹤和引導式步驟流程。 請參閱[快速入門](/help/overview/quick-start.md)。
* **Google Search Console 提示表格重新設計** - 提供核取方塊選取功能，並有「新增所選項目」和「忽略選取項目」的批次操作。 請參閱[提示管理](/help/dashboards/prompt-management.md)。
* **Adobe Experience Cloud 中的 LLM Optimizer 圖示** - 新增圖示以方便付費客戶存取。

## 2026-03-03

**新增功能：**

* **市場範圍擴大 (香港)** - 選擇市場所使用的國家/區域代碼對應表已新增「香港」。
* **支援統一熱門度模型** - AI 和真人提示現在皆使用以 LLM 為基礎的熱門度預估功能，並改善工具提示。 請參閱[類別、主題、提示和其他追蹤項目的最佳做法](/help/overview/best-practices-topics-prompts.md)。
* **支援 Markdown 篩選器** - 新增 .md 內容類型篩選功能，並改善 [URL 檢查器](/help/dashboards/url-inspector.md)中的 URL 副檔名偵測功能。
* **工具提示增強功能** - 現在游標停留在被截斷的名稱和欄標題上方時，會顯示完整文字。

## 2026-02-21

**新增功能：**

* **LLMO 大學** - 精選影片庫，協助了解 Adobe Brand Visibility 功能與生成式引擎最佳化的最佳做法。 請參閱[最佳做法](/help/tutorials/best-practices.md)。
* **引用可讀性橫幅** -「概觀」頁面現在會顯示 AI 模型的內容可讀性，並提供[復原內容能見度](/help/dashboards/opportunities/recover-content-visibility.md)行動號召。
* **機會建議功能改善** - 一致的摘要排序方式、可選取的常見問題建議、修正維基百科相關警告，並以「已最佳化」核取記號取代原本的可引用性分數。 請參閱[機會概觀](/help/dashboards/opportunities-overview.md)。

**錯誤修正：**

* 修正套用篩選器時 [URL 檢查器](/help/dashboards/url-inspector.md)的「市場」欄消失的問題。
* 修正瀏覽器縮放至 110% 時，[轉介流量](/help/dashboards/referral-traffic.md)出現重新整理無限迴圈的問題。
* 修正載入期間內容傳遞網路設定面板出現畫面閃爍的問題。 請參閱 [BYOCDN 記錄轉送概觀](/help/overview/log-forwarding/log-forwarding-overview.md)。

## 2026-02-16

**新增功能：**

* **Google Search Console 整合 - 現已正式推出** - 直接整合 Google Search Console，可根據搜尋查詢提供建議提示。 請參閱[類別、主題、提示和其他追蹤項目的最佳做法](/help/overview/best-practices-topics-prompts.md)。
* **忽略 Google Search Console 的建議提示** - 將 Google Search Console 建議的提示標記為已忽略，以便專注於工作區。 請參閱[提示管理](/help/dashboards/prompt-management.md)。
* **全球 (WW) 區域支援更新** - 全球區域設定現在自動預設為美國區域。
* **內容傳遞網路記錄轉送的 S3 認證輪換** - Fastly 和 Akamai 內容傳遞網路使用者可以直接從「[客戶設定](/help/dashboards/customer-configuration.md)」輪換 S3 認證。

**錯誤修正：**

* 修正 [URL 檢查器](/help/dashboards/url-inspector.md)對引用網域資料套用篩選器的問題。
* 修正彈性容器中[品牌存在感](/help/dashboards/brand-visibility-overview.md)市場徽章遭截斷的問題。
* 解決處理大型品牌存在感資料集時，在「[概觀](/help/dashboards/dashboards-overview.md)」頁面上發生堆疊溢位錯誤的問題。

## 2026-02-07

**新增功能：**

* **包含關鍵量度的每週電子郵件摘要** - 提供選用的每週摘要報告，重點說明 Adobe Brand Visibility 的關鍵量度。
* **產品內微型教學影片** - 於產品各處新增情境式影片，方便快速學習。
* **UI 術語更新：「區域」改為「市場」** - 更新整個 UI 中的術語。
* **內容傳遞網路設定自動檢查** - 驗證頁面存取封鎖狀態，並提供引導式推薦項目。 請參閱 [BYOCDN 記錄轉送概觀](/help/overview/log-forwarding/log-forwarding-overview.md)。
* **LLM 轉介流量的智慧型裝置類型篩選** - 現在可以根據可用資料動態調整篩選器。 請參閱[轉介流量](/help/dashboards/referral-traffic.md)。
* **適用於[轉介流量](/help/dashboards/referral-traffic.md)**&#x200B;的情境式說明工具提示 - 新增內嵌說明工具提示，方便快速查看說明。
* **全新維基百科分析體驗 (離站最佳化)** - 提供改善維基百科存在感的專用 UI，具有「文章詳細資料」、「市場比較」和「建議」標籤。 請參閱[維基百科分析](/help/dashboards/opportunities/wikipedia-analysis.md)。
* **基本存取控制 (僅限付費客戶)** - 使用 IMS 使用者設定檔進行存取控制，付費客戶可依需求要求提供。 請參閱[存取控制](/help/dashboards/access-control.md)。

## 2026-01-23

**新增功能：**

* **類別支援台灣地區** - 類別現在支援將台灣列為可選區域。
* **適合 LLM 讀取的摘要機會之 AI 生成內容** - [新增適合 LLM 讀取的摘要](/help/dashboards/opportunities/add-llm-friendly-summaries.md)機會現已包含 AI 生成的摘要建議，可供審閱及編輯。
* **產品內「新增功能」對話框** - 發佈發行說明時會顯示對話框，通知使用者各項新功能。 請參閱 [Adobe Brand Visibility 新增功能](/help/overview/whats-new.md)。
* **自訂週別選取功能改善** - 提供複選選擇器，隨著歷史資料涵蓋範圍擴大，讓日期選取更加容易。

## 2026-01-06

**新增功能：**

* **提示庫現已開放下載** - 根據業界專家研究及對 6,000 多位客戶的分析所整理出的精選提示庫，現在可從「[客戶設定](/help/dashboards/customer-configuration.md)」頁面下載。
* **URL 層級最佳化機會** - [URL 檢查器](/help/dashboards/url-inspector.md)中的視覺化指標會突顯具有最佳化機會的 URL，而「URL 詳細資料」對話框則提供更深入的洞察。
* **「其他 BYOCDN」上線增強功能** - 擴大支援任何客戶內容傳遞網路設定。 請參閱[其他 (手動上傳)](/help/overview/log-forwarding/other.md)。
* **URL 詳細資料中的執行次數** - 在 [URL 檢查器](/help/dashboards/url-inspector.md)的「URL 詳細資料」對話框中，檢視主題和提示的執行次數。
* **[代理式流量](/help/dashboards/agentic-traffic.md)洞察**&#x200B;中不重複的代理 - 新增「不重複的代理」欄，透過彈出視窗顯示代理的數量和名稱。
* **德國的 Google AI 模式支援** - [品牌存在感](/help/dashboards/brand-visibility-overview.md)追蹤現已支援德國的 Google AI 模式。
* **品牌存在感匯出增強功能** - 資料洞察匯出現已包含能見度分數、提及次數和自有品牌引用次數的趨勢資料。 請參閱[品牌能見度概觀](/help/dashboards/brand-visibility-overview.md)。
* **新增主題理論基礎彈出視窗** - 彈出視窗會說明各主題的熱門原因或是特定歸類邏輯。 請參閱[提示管理](/help/dashboards/prompt-management.md)。

## 2025-12-15

**新增功能：**

* **引用網域洞察** - [URL 檢查器](/help/dashboards/url-inspector.md)中的新洞察會將引用資料彙總至網域層級，以找出會影響品牌敘事的外部網域。

## 2025-12-03

**新增功能：**

* **引用嘗試洞察** - 適用於自有 URL，可顯示 LLM 擷取各類頁面作為潛在資料來源的時間；不包含訓練機器人流量。 請參閱[引用嘗試](/help/dashboards/citation-attempt.md)。
* **代理式流量篩選** - 您現在可以在[代理式流量](/help/dashboards/agentic-traffic.md)中依媒體擷取器和動作代理進行篩選。 動作代理的觸發次數表示任務嘗試次數，而媒體擷取器則用來擷取視覺資產。
* **提示執行總數** - 顯示於 [URL 檢查器](/help/dashboards/url-inspector.md)的「URL 詳細資料」對話框中，並在主題層級彙總執行次數。

## 2025-12-01

**新增功能：**

* **[客戶設定](/help/dashboards/customer-configuration.md)稽核軌跡** - 所有項目均提供完整時間戳記和使用者歸因。
* **類別和品牌別名編輯** - 可編輯現有的類別和品牌別名，讓[客戶設定](/help/dashboards/customer-configuration.md)更具彈性。
* **視覺化變更指標** - 以藍點醒目標示所新增或修改的提示、類別、品牌別名和其他品牌。
* **市場比較圖表增強功能** - 於「[客戶設定](/help/dashboards/customer-configuration.md)」中設定的其他品牌，現在於市場比較圖表中皆可選取。
* **LLM 可讀性欄** - 已新增至[代理式流量](/help/dashboards/agentic-traffic.md)視圖中的 URL 效能分析，以顯示機器人對頁面內容的能見度。

## 2025-11-24

**新增功能：**

* **[概觀](/help/dashboards/dashboards-overview.md)頁面** - 提供高層級洞察視圖及直接導覽功能；支援分享並可匯出為 PDF。
* **[客戶設定](/help/dashboards/customer-configuration.md)增強功能** - 顯示所有提示 (使用者新增和自動產生)，提供主題和提示的集中追蹤功能。
* **彙總提示執行** - 於主題層級顯示，以更清楚地檢視經常執行的主題。 請參閱[提示管理](/help/dashboards/prompt-management.md)。
* **無障礙功能改善** - 增強多項功能以改善無障礙功能。

## 2025-11-14

**新增功能：**

* **改善登入體驗** - 提供應用程式內的 IMS 組織選擇器，方便切換。
* **[客戶設定](/help/dashboards/customer-configuration.md)**&#x200B;自動重新整理 - 在上線期間顯示所產生的類別。
* **主題和提示計數** - 已新增至主題篩選器，並在資料洞察表格中顯示每個主題的提示計數。 請參閱[提示管理](/help/dashboards/prompt-management.md)。
* **[代理式流量](/help/dashboards/agentic-traffic.md)洞察** - 在代理式流量趨勢圖表中新增全球趨勢視圖，以便與全球趨勢進行比較。
* **使用者代理篩選器** - 已新增至[代理式流量](/help/dashboards/agentic-traffic.md)，以進行更深入的流量來源分析。
* **匯出結果中的不重複代理** - 更清楚地掌握[代理式流量](/help/dashboards/agentic-traffic.md)中存取各個 URL 的不重複代理。

**錯誤修正：**

* 修正行動裝置上圖表消失的轉譯問題。
* 修正可能產生錯誤執行資料的平台特定查詢快取問題。

## 2025-10-30

**新增功能：**

* **[品牌存在感](/help/dashboards/brand-visibility-overview.md)** - 現在可以在網站上線期間使用 AI 產生的提示，現有網站則會在下一個執行週期自動產生提示。
* **[代理式流量](/help/dashboards/agentic-traffic.md)洞察** - 代理式流量趨勢圖表中的全球趨勢視圖，可將品牌表現與全球趨勢進行比較。
* **[客戶設定](/help/dashboards/customer-configuration.md)** - 建立類別時，準確對應 URL 或 URL 前置詞。

**錯誤修正：**

* 修正提示在匯入和匯出 CSV 檔案時的編碼問題，以確保完整支援各類字元。

## 2025-10-14

**正式推出：**

* **Adobe LLM Optimizer** - 宣佈正式推出，可協助了解及提升 AI 驅動搜尋中的品牌能見度。 請參閱 [Adobe Brand Visibility 概觀](/help/overview/overview.md)。
* **[品牌存在感](/help/dashboards/brand-visibility-overview.md)** - 透過提及、引用、情緒和聲量佔比洞察，追蹤品牌在 LLM 中的曝光情況。
* **[代理式](/help/dashboards/agentic-traffic.md)與[轉介流量](/help/dashboards/referral-traffic.md)洞察** - 了解 LLM 與您的內容互動的情況，以及引用如何帶動使用者造訪。
* **[URL 檢查器](/help/dashboards/url-inspector.md)** - 分析 AI 驅動搜尋中的頁面效能和競爭對手的引用能見度。
* **[最佳化機會](/help/dashboards/opportunities-overview.md)** - 提供提升品牌能見度的具體推薦項目。
* **[協作](/help/dashboards/collaboration.md)** - 邀請團隊成員，並將洞察匯出為 CSV 檔以進行深入分析。
