---
title: ADOBE BRAND VISIBILITY MCP
description: 瞭解如何使用Adobe Brand Visibility (ABV)模型內容通訊協定(MCP)伺服器，從Ask ABV、CX Enterprise Coworker和外部AI助理存取ABV深入分析。
source-git-commit: 8b191237e7f5be9160457e59c2b612ed98b861f0
workflow-type: tm+mt
source-wordcount: '2226'
ht-degree: 2%
---

# ADOBE BRAND VISIBILITY MCP {#abv-mcp}

Adobe Brand Visibility (ABV)模型內容通訊協定(MCP)伺服器將Adobe Brand Visibility智慧和功能直接帶入您偏好的AI助理。

使用自然語言時，您可以：

* 瞭解您的品牌如何出現在AI產生的回答中。
* 分析競爭績效，找出市場機會。
* 瞭解AI平台如何代表您的品牌，以及哪些來源會影響AI產生的答案。
* 建置並調整您的提示監視策略。
* 找出提高AI可見度的機會，並部署支援的最佳化措施。
* 瞭解AI機器人和代理程式如何存取您的網站，以及AI平台如何推動引薦流量。
* 上傳檔案、PDF和影像以提供問題的其他內容，並將您自己的資訊與Adobe Brand Visibility見解相結合。

回應使用Adobe Brand Visibility資料，並在適用時包含產品內相關檢視的連結，以便您驗證發現並繼續分析。

>[!NOTE]
>
>Adobe Brand Visibility MCP僅適用於ABV付費客戶。

## 透過對話式體驗存取Adobe Brand Visibility {#conversational-experiences}

您可以跨多個對話式體驗，使用自然語言與Adobe Brand Visibility互動。

### 詢問 ABV {#ask-abv}

「詢問ABV」是Adobe Brand Visibility中的原生對話體驗。

您可以詢問有關品牌AI可見度的問題、調查績效趨勢、探索競爭見解並找出機會來改善您品牌的AI可見度，而無需導覽個別儀表板。

「詢問ABV」也可讓您上傳檔案、PDF和影像，以便將您自己的業務內容帶入對話中，並將其與Adobe Brand Visibility智慧相結合。

**快速入門**

1. 在[https://abv.adobe.com](https://abv.adobe.com)登入Adobe Brand Visibility。
1. 開啟&#x200B;**詢問ABV**。
1. 詢問有關您品牌的AI可見度的問題。
1. 或者上傳檔案、PDF或影像，為您的問題提供其他內容。
1. 提出後續問題以探索見解並完善您的分析。

例如：

*我的品牌聲音份額在過去四週如何變化，以及哪些競爭者獲得可見度？*

![依品牌顯示聲音份額和品牌可見度的「詢問ABV」交談](/help/dashboards/abv-mcp/assets/abv-mcp-ask-abv.png)

#### 使用您自己的檔案和影像 {#work-with-your-own-documents-and-images}

將檔案直接上傳到Ask ABV對話中，為您的問題提供其他內容。

例如，您可以上傳：

* 行銷策略和行銷活動簡報。
* 業務優先順序和產品上市計畫。
* 品牌指導方針與產品資訊。
* 效能報告和競爭研究。
* AI產生答案的熒幕擷取畫面或其他相關資訊。

詢問ABV可以使用您上傳檔案中的資訊以及Adobe Brand Visibility資料，協助您調查業務問題並識別相關機會。

### CX Enterprise Coworker {#cx-enterprise-coworker}

Adobe Brand Visibility與CX Enterprise Coworker原生整合，因此您可以直接在同事體驗中存取Adobe Brand Visibility見解和支援的動作。

您也可以搭配使用Adobe Brand Visibility情報與其他連線的Adobe產品功能，以支援跨產品工作流程。

Adobe Brand Visibility MCP伺服器會與「同事閘道」整合，而預設的「同事資訊清單」會包含它。 如果您的組織已啟用且使用預設設定，則不需要手動註冊、連線或設定ABV MCP伺服器。

**快速入門**

1. 開啟CX Enterprise Coworker。
1. 開始對話。
1. 詢問有關您品牌的AI可見度的問題。

例如：

*使用Adobe Brand Visibility，提供過去四週我品牌的品牌存在感績效執行摘要。*

![CX Enterprise Coworker交談顯示來自Adobe Brand Visibility的品牌存在感摘要](/help/dashboards/abv-mcp/assets/abv-mcp-cx-enterprise-coworker.png)

>[!NOTE]
>
>您現有的產品權益和使用者許可權可控管Adobe Brand Visibility功能的存取權。

### 外部AI助理 {#external-ai-assistants}

您可以透過Adobe Brand Visibility MCP伺服器，將Adobe Brand Visibility連線至相容的外部AI助理。

這可讓您存取偏好的AI助理中的Adobe Brand Visibility見解和支援的動作，並將Adobe Brand Visibility智慧與其他連線的應用程式和資料來源結合。

對於Enterprise AI助理部署，管理員可能需要先集中設定聯結器，然後個別使用者才能使用其Adobe帳戶連線。

#### 相容的AI助理 {#compatible-ai-assistants}

您可以將Adobe Brand Visibility MCP伺服器連線至下列應用程式：

* 合唱團克勞德
* OpenAI ChatGPT
* Microsoft Copilot Studio
* Microsoft 365 Copilot
* GitHub Copilot
* 克勞德程式碼
* 游標
* OpenAI程式碼
* Gemini CLI

透過Streamable HTTP搭配OAuth驗證支援遠端MCP伺服器的AI助理也可能相容。

外部AI助理需要初始連線和驗證設定。 支援的功能可能會因AI助理、訂閱計畫和管理員設定而異。

## 選擇對話式體驗 {#choosing-a-conversational-experience}

| | 詢問 ABV | CX Enterprise Coworker | 外部AI助理 |
|---|---|---|---|
| **您存取的位置** | 在Adobe Brand Visibility中 | 在CX Enterprise Coworker中 | 在您偏好的AI助理中 |
| **主要優點** | ABV中的對話式分析 | 跨產品Adobe工作流程 | 現有工作流程中的ABV智慧 |
| **必須設定** | 無 | 使用預設設定的已啟用組織為「無」 | 初始MCP連線和驗證 |
| **存取許可權** | 現有ABV許可權 | 現有ABV許可權 | 現有的ABV許可權和使用者端專屬控制項 |

## 連線您的AI助理 {#connect-your-ai-assistant}

本節說明如何將外部AI助理連線到Adobe Brand Visibility MCP伺服器。

如果您使用「詢問ABV」或CX Enterprise Coworker搭配預設設定，則不需要遵循這些連線指示。

### 開始之前 {#before-you-begin}

若要使用Adobe Brand Visibility MCP伺服器，您需要：

* 透過您的Adobe帳戶存取Adobe Brand Visibility ([https://abv.adobe.com](https://abv.adobe.com))。
* 存取相容的AI助理。
* 在適用的情況下設定自訂聯結器的許可權。

MCP伺服器僅提供您已在Adobe Brand Visibility中授權存取之組織和品牌的存取權。

在商業和企業工作區中，管理員可能需要為組織新增一次聯結器。 接著，每位使用者會使用自己的Adobe帳戶連線。

**連線詳細資料**

| 設定 | 詳細資料 |
|---|---|
| 伺服器URL | `https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility` |
| 連線名稱 | Adobe Brand Visibility |
| 連線型別 | 遠端MCP伺服器 |
| 傳輸 | 可串流的HTTP |
| 驗證 | OAuth 2.0 |
| 登入 | 現有的Adobe帳戶 |

Adobe主控伺服器，並透過公用網際網路存取。 您不需要設定防火牆、VPN或IP允許清單。

伺服器支援自動OAuth使用者端註冊。 大部分的AI助理都不需要您設定使用者端ID、使用者端密碼或API金鑰。

某些使用者端（例如Microsoft 365 Copilot同盟聯結器）需要額外的OAuth設定。

>[!NOTE]
>
>以下連線指示反映每個提供者截至2026年10月的檔案。 功能表名稱、訂閱需求和支援的功能可能會變更。

### 合唱團克勞德 {#anthropic-claude}

支援的計畫：免費、Pro、Max、團隊和企業。 自由計畫僅限於一個自訂聯結器。

設定聯結器後，您便可以將其用於[claude.ai](http://claude.ai)、Claude Desktop、Cowork和Claude行動應用程式。 您無法從行動裝置新增聯結器。

#### 個別計畫 — 免費、專業和最大 {#claude-individual-plans}

1. 瀏覽至&#x200B;**自訂** > **聯結器**。
1. Select **+新增**，然後&#x200B;**新增自訂聯結器**。
1. 輸入`Adobe Brand Visibility`作為聯結器名稱。
1. 輸入Adobe Brand Visibility MCP伺服器URL並選取&#x200B;**繼續**。
1. 檢閱自動偵測的驗證設定。
1. Select **繼續**，然後&#x200B;**新增**。
1. Adobe Brand Visibility旁的Select **連線**。
1. 使用您的Adobe帳戶登入。

#### 團隊和企業計畫 {#claude-team-and-enterprise-plans}

授權組織擁有者或管理員必須先新增聯結器。

**系統管理員設定**

1. 瀏覽至&#x200B;**組織設定** > **聯結器**。
1. Select **新增** > **自訂** > **網頁**。
1. 輸入`Adobe Brand Visibility`作為聯結器名稱。
1. 輸入Adobe Brand Visibility MCP伺服器URL。
1. 檢閱偵測到的驗證設定。
1. 在&#x200B;**驗證**&#x200B;下，選取&#x200B;**需要時登入** （建議）或&#x200B;**立即登入**。
1. 將&#x200B;**要求標頭**&#x200B;保留空白。
1. 選取「**新增**」。

**個別使用者設定**

1. 瀏覽至&#x200B;**自訂** > **聯結器**。
1. 找到Adobe Brand Visibility。
1. Select **連線**。
1. 使用您的Adobe帳戶登入。

**在交談中使用ABV**

在聊天輸入中Select **+**&#x200B;按鈕，開啟&#x200B;**聯結器**&#x200B;並啟用Adobe Brand Visibility。

### OpenAI ChatGPT {#openai-chatgpt}

支援計畫：Plus、Pro、Business、Enterprise和Edu，依據2026年10月的安裝指南。

支援的介面：網頁上的ChatGPT。

支援的動作會因訂閱計畫而異。 個人計畫可能僅支援讀取和擷取操作，而企業、企業和Edu則支援取決於管理員設定的其他操作。

#### 個人計畫 — Plus與Pro {#chatgpt-personal-plans}

1. 瀏覽至&#x200B;**設定** > **應用程式** > **進階設定**。
1. 啟用&#x200B;**開發人員模式**。
1. 返回&#x200B;**設定** > **應用程式**&#x200B;並選取&#x200B;**建立**。
1. 輸入下列設定：
   * 名稱：`Adobe Brand Visibility`
   * 描述： `Answers questions about brand visibility in AI-generated answers using Adobe Brand Visibility data.`
   * MCP伺服器URL： `https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility`
   * 驗證： **OAuth**
1. 確認您信任此連線。
1. 選取「**建立**」。
1. 使用您的Adobe帳戶登入。

#### 企業工作區 {#chatgpt-business-workspaces}

授權的工作區管理員或擁有者必須建立和發佈連線。

1. 瀏覽至&#x200B;**Workspace設定** > **應用程式** > **建立**。
1. 提示時啟用&#x200B;**開發人員模式**。
1. 輸入聯結器名稱、說明、伺服器URL和OAuth驗證。
1. Select **掃描工具**。
1. 使用您的Adobe帳戶進行驗證。
1. 選取「**建立**」。
1. 在新交談中測試草稿連線。
1. 瀏覽至&#x200B;**Workspace設定** > **應用程式** > **草稿**，然後選取&#x200B;**發佈**。

接著Workspace成員便可在其「應用程式」設定中找到Adobe Brand Visibility，並使用其個別Adobe帳戶連線。

#### 企業與Edu工作區 {#chatgpt-enterprise-and-edu-workspaces}

1. 管理員可在&#x200B;**Workspace設定** > **許可權和角色** > **連線資料**&#x200B;下啟用&#x200B;**開發人員模式**。
1. 授權的使用者在其個人設定中啟用&#x200B;**開發人員模式**。
1. 使用與商務工作區相同的設定來建立連線。
1. 管理員從&#x200B;**Workspace設定** > **應用程式** > **草稿**&#x200B;發佈連線。
1. 視需要設定允許的動作和使用者存取權。

>[!NOTE]
>
>新Adobe Brand Visibility MCP功能可用時，**管理員**&#x200B;可能需要在&#x200B;**Workspace設定** > **應用程式** > **動作控制** > **重新整理**&#x200B;下重新整理已發佈的連線。 新發現的動作可能需要明確啟用。

**在交談中使用Adobe Brand Visibility**

開始新的對話，然後從「工具」選單中選取「Adobe Brand Visibility」，或直接在訊息中提及「Adobe Brand Visibility」。

如需後續問題，需要其他ABV資料，請視需要選擇或再次提及聯結器。

### Microsoft Copilot Studio {#microsoft-copilot-studio}

Microsoft Copilot Studio可讓您建立使用Adobe Brand Visibility資料和支援動作的自訂代理。 您可以將這些代理程式發佈到Microsoft Teams和Microsoft 365 Copilot之類的管道。

**先決條件**

* 存取Microsoft Copilot Studio。
* 編輯代理程式的許可權。
* 允許連線的Power Platform資料原則。

**安裝程式**

1. 開啟您的代理程式並導覽至&#x200B;**工具**。
1. Select **新增工具** > **新增工具** > **模型內容通訊協定**。
1. 輸入下列內容：
   * 伺服器名稱： `Adobe Brand Visibility`
   * 伺服器描述： `Provides insights into brand visibility in AI-generated answers, including mentions, citations, sentiment, share of voice, competitors, topics, agentic traffic, referral traffic, and tracked prompts.`
   * 伺服器URL： `https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility`
1. Select **OAuth 2.0**&#x200B;作為驗證方法。
1. Select **動態探索**。
1. Select **建立**，然後按&#x200B;**下一步**。
1. Select **建立新連線**。
1. 使用您的Adobe帳戶登入。
1. Select **新增至代理程式**。
1. 測試代理程式，並將其發佈到您選取的管道。

如果需要唯讀代理程式，管理員可以停用修改資料的權能。

### Microsoft 365 Copilot {#microsoft-365-copilot}

Microsoft 365管理員可透過自訂同盟聯結器提供Adobe Brand Visibility。 同盟聯結器專為唯讀存取而設計。 如果您需要寫入動作，請改為考慮Microsoft Copilot Studio。

**先決條件**

* 全域管理員或AI管理員許可權。
* Microsoft 365 Copilot授權。
* 存取Teams開發人員入口網站。
* 來自Adobe的OAuth設定詳細資料。

>[!NOTE]
>
>設定此連線之前，請聯絡您的Adobe客戶成功工程師。

**安裝程式**

1. 開啟Teams開發人員入口網站。
1. 導覽至&#x200B;**工具** > **OAuth使用者端註冊** > **新OAuth連線**。
1. 輸入Adobe提供的OAuth設定。
1. 儲存設定並複製OAuth使用者端註冊ID。
1. 在Microsoft 365系統管理中心，瀏覽至&#x200B;**Copilot** > **聯結器** > **相簿**。
1. Select **建立新的聯結器**。
1. Select **連線到MCP伺服器**。
1. 輸入`Adobe Brand Visibility`作為顯示名稱，輸入ABV MCP伺服器URL作為基底URL。
1. 輸入OAuth註冊ID並儲存。
1. 使用&#x200B;**分段轉出**&#x200B;測試連線，然後再將其部署給所有使用者。

### Visual Studio Code中的GitHub Copilot {#github-copilot-vscode}

**必要條件：**&#x200B;具有GitHub Copilot的最新Visual Studio Code版本已驗證。

1. 開啟「命令浮動視窗」。
1. 執行&#x200B;**MCP：新增伺服器**。
1. Select **HTTP**。
1. 輸入ABV MCP伺服器URL。
1. 輸入`adobe-brand-visibility`作為伺服器名稱。
1. Select **全域**&#x200B;或&#x200B;**Workspace**&#x200B;設定。
1. 信任並在出現提示時啟動伺服器。
1. 使用您的Adobe帳戶登入。
1. 在「代理程式」模式中開啟Copilot Chat，並確認Adobe Brand Visibility出現在工具清單中。

或者，將下列設定新增至您工作區的`.vscode/mcp.json`檔案：

```json
{
  "servers": {
    "adobe-brand-visibility": {
      "type": "http",
      "url": "https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility"
    }
  }
}
```

### Github Copilot應用程式 {#github-copilot-app}

1. 瀏覽至&#x200B;**自訂** > **MCP** > **新增自訂伺服器**。
1. Select **HTTPS**。
1. 輸入`Adobe Brand Visibility`作為標題。
1. 輸入Adobe Brand Visibility MCP伺服器URL。
1. 選取「**儲存**」。
1. 出現提示時，使用您的Adobe帳戶登入。

若要在交談中使用聯結器，請輸入`/`並選取&#x200B;**Adobe Brand Visibility**。

### 克勞德程式碼 {#claude-code}

在終端機中執行以下命令：

```
claude mcp add --transport http adobe-brand-visibility https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility
```

新增`--scope user`以使該連線可用於所有專案。

啟動Claude程式碼、輸入`/mcp`、選取`adobe-brand-visibility`並選擇&#x200B;**驗證**&#x200B;以使用您的Adobe帳戶登入。

### 游標 {#cursor}

瀏覽至&#x200B;**資料指標設定** > **MCP** > **新增MCP伺服器**。

或者，為所有專案將下列設定新增至`~/.cursor/mcp.json`，或為特定專案新增至`.cursor/mcp.json`：

```json
{
  "mcpServers": {
    "adobe-brand-visibility": {
      "url": "https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility"
    }
  }
}
```

Select **連線**&#x200B;或&#x200B;**伺服器旁需要登入**，並使用您的Adobe帳戶進行驗證。

### OpenAI程式碼 {#openai-codex}

執行以下命令：

```
codex mcp add adobe-brand-visibility --url https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility
codex mcp login adobe-brand-visibility
```

或者，在Codex案頭應用程式中，瀏覽至&#x200B;**設定** > **MCP伺服器** > **新增伺服器**，選取&#x200B;**可串流的HTTP**，然後輸入ABV MCP伺服器URL。

### Gemini CLI {#gemini-cli}

執行以下命令：

```
gemini mcp add --transport http --scope user adobe-brand-visibility https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility
```

啟動Gemini CLI並執行：

```
/mcp auth adobe-brand-visibility
```

使用您的Adobe帳戶進行驗證，並使用`/mcp`來驗證連線。

或者，在`~/.gemini/settings.json`中設定伺服器：

```json
{
  "mcpServers": {
    "adobe-brand-visibility": {
      "httpUrl": "https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility"
    }
  }
}
```

### 其他MCP相容的AI助理 {#other-mcp-compatible-ai-assistants}

若要連接：

1. 找到新增自訂聯結器MCP伺服器或工具的選項。
1. 輸入Adobe Brand Visibility MCP伺服器URL。
1. Select OAuth驗證或使用自動偵測的設定。
1. 使用您的Adobe帳戶登入。

僅支援本機安裝MCP伺服器的AI助理無法直接連線至Adobe Brand Visibility MCP伺服器。

### 驗證您的連線 {#verify-your-connection}

將Adobe Brand Visibility連線至您的AI助理後，在啟用聯結器的情況下開始對話並詢問：

*使用Adobe Brand Visibility，我可以存取哪些組織和品牌？*

助理應傳回您有權存取的組織和品牌。
