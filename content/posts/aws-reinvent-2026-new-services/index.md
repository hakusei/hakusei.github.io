---
title: AWS re:Invent 2026 重點整理！新服務一次看
date: 2026-12-06T01:26:31+08:00
draft: false
tags:
  - AWS
  - reinvent
  - AWSreinvent2026
cover:
  image: cover.png
  alt: 文章封面
  hiddenInSingle: false
---
## 前言

**AWS re:Invent 2026** 於 2026 年 11 月 30 日至 12 月 4 日在拉斯維加斯舉行！re:Invent 是 AWS 的年度技術大會，為期五天，場地分布於多間飯店。發表的形式除了 Keynote，還有分組會議、技術實作、展覽與閉門交流；內容方面，則包含最新 AWS 雲端服務、自研硬體晶片與創新解決方案等內容，可說是乾貨滿滿！

根據當年科技趨勢，AWS re:Invent 每年也都有不同主軸。**今年 re:Invent 的主軸為「企業正式運行代理式 AI (Agentic AI)」**。隨著現代 AI 的性能快速迭代提升，許多企業開始導入 Agentic AI 以提升效率，卻常因「如何管理 agent 權限」、「如何確認 agent 實際做了什麼」等合規與資安問題未解，遲遲無法正式上線。本文分為兩大部分：第一部分整理技術面的新服務；第二部分整理 Partner 系統、政策相關之更新。

## 圖片好讀版

![re:Invent 2026 新服務](image01.png)
![re:Invent 2026 Partner](image02.png)
## 第一部分・AWS 新服務與技術

本部分整理的新服務與技術，內容主要整理自 CEO Keynote 與 Developer Keynote。今年的重點明顯放在「讓 agent 能被信任地放進正式環境」：從 agent 的治理與資安、支撐 agent 的資料層，到底層的模型與運算晶片，以及讓開發者更好上手的工具，以下依這四個領域分別整理。

### **Agent 治理與資安**

今年最大亮點。核心敘事是**替 agent 建立身分、預算、規則與稽核**，讓它能被信任地放進正式環境。

**AWS Greenlight (preview)**

AWS Greenlight 是一項利用自動推理 (automated reasoning) 為 AI agent 建立確定性規則與邊界的服務，讓企業在處理高風險或複雜任務時，能以數學邏輯證明 agent 始終遵守規範，而不必過度依賴人工逐一審核。使用者以自然語言描述規則，Greenlight 再將其轉為確定性規則，並在 agent 之外強制執行。其特色是規則部署在 agent 推理迴圈之外的執行引擎中，因此 **agent 無法查看或修改規則，違規行動會被直接阻擋**。

**IAM for agents (preview)**

IAM for agents 把既有的 AWS 身分與存取管理延伸到 AI agent 身上，**為每一個 agent 發放可驗證的專屬身分**，而不再讓 agent 共用人類使用者或應用程式的憑證。過去多個 agent 共用同一個 IAM role 時，難以分辨是誰執行了操作。**現在每個 agent 在既有 role 之上另有專屬身分，可在 IAM policy 中引用，也能在 CloudTrail 中追溯記錄「哪一個 agent、在什麼時間、做了什麼」**。這讓 agent 的行為變得可稽核、可追責，是企業敢把 agent 放進正式環境的前提。

**Amazon Bedrock Gateway (gated preview，需申請)**

個人認為 Amazon Bedrock Gateway 絕對是今年的一大亮點！Amazon Bedrock Gateway 是一個**集中管理所有 AI 請求的閘道**，讓企業把分散在各團隊、各帳號的模型呼叫收攏到同一個控管點。它的三個核心能力是：把每一筆請求綁定到特定使用者或應用程式身分、跨多個帳號控管誰可以使用哪些模型、以及用可強制執行的預算管理整體花費。對於治理與成本失控的擔憂，它提供的是「看得到、管得住」的中央化解法。

**Claude Managed Agents for Bedrock (preview)**

Claude Managed Agents for Bedrock 讓企業直接**在 AWS 環境內運行由 Anthropic Claude 驅動的 agent**，而不必自行搭建與維運基礎設施。對資料落地或法規有要求的企業。另外，AWS 也宣布可透過 AWS AI Factories 在客戶的資料中心執行 Claude 模型，這是與 Managed Agents 分開的方案。它的價值在於把「強大的 agent 模型」與「企業級的可控部署」結合，降低導入門檻。

**AWS Continuum**

AWS Continuum 是一項自主式 (autonomous) 資安服務，核心概念是把「AWS 的安全訊號與洞察」和「你組織自身獨特的情境」結合起來，打造自身環境的防禦。本次大會為它新增了三項能力，**強調以 AI agent 對抗 AI 驅動的攻擊**，也就是用機器的速度即時偵測與修復，而不是靠人工逐一處理。它也是後面 Partner 段落「免費資安健檢」在找到問題後，實際進行修復的引擎。

### **資料層**

**AWS Context**

AWS Context 解決的是「agent 看得到資料，卻不懂資料彼此怎麼關聯」的問題。它**自動建立一張「活的資料地圖」(context graph)**，把企業的業務名詞、規則與政策標好，讓 agent 直接查圖、只取用相關部分，答得更快、更省、更準；而且會越用越聰明：一次更正就回饋進圖，其他 agent 下次不再犯，同時沿用 IAM 權限、每個答案都可回溯稽核。在支援的 AWS 資料服務上，建立與儲存 context graph 免費；Ontologies 與 Snowflake、Databricks 目錄支援已進入預覽，Context for code 則預計將於明年初推出。

![AWS Context](image03.png "re:Invent 上的 EXPO 也有 AWS 的展區，會有專人介紹 AWS 的服務")

**Athena powered by DuckDB (preview)**

這項更新讓 Amazon Athena 可選用開源的 DuckDB 作為查詢引擎。AWS 宣稱查詢速度最高為 engine v3 的兩倍，100 GB 以上的查詢成本最多降低 50%，訴求是**查詢更快、成本更低**。DuckDB 以輕量、擅長單機分析著稱，AWS 也計畫把它擴展到 EMR 與 Redshift，等於讓 DuckDB 成為跨多個分析服務的共用查詢方言。對 agent 而言，底層查詢愈快愈省，代表它取用資料的回應更即時。

### **AI 模型與底層運算晶片**

**Amazon Ergo**

Amazon Ergo 是 AWS 自家推出的開放權重 (open-weights) 模型，專門針對軟體工程與 agent 工作流設計。它的賣點不是追求最強的通用能力，而是「**又快又便宜**」：在 Bedrock 上每秒可輸出超過 400 個 token，定價約為每百萬 token 輸入 1 美元、輸出 3 美元，並已整合進 AWS 的 AI 開發工具 Kiro。**對需要大量、反覆呼叫模型的 agent 應用來說，比起頂尖能力，低成本、高速度與夠用的效能更划算。**

**Trainium3SR / Trainium4**

這是 AWS 自研 AI 晶片的新進展。Trainium3SR 將 Trainium3 與一顆 SRAM 架構的新晶片搭配，專為推論場景最佳化，運算力預計為 Trainium3 的 10 倍；下一代 Trainium4 則預告在 2027 年下半年推出。AWS 自研晶片的目的，是用更低的硬體成本支撐大規模 AI 訓練與推論，**降低對外部 GPU 的依賴**。

**Graviton5**

Graviton5 是 AWS 自研、基於 Arm 架構的新一代通用處理器，這次一口氣推出 C9gn、I9g、X9g 等六款 instance。相較前代，它強化了網路與記憶體密集型工作負載的表現。對一般運算與資料處理而言，Graviton 系列的賣點一向是「**同樣效能、更低成本與功耗**」，部分 instance 已上線。

**EC2 P7（NVIDIA Vera Rubin）/ Nitro v7**

EC2 P7 系列是面向大型 AI 訓練與推論的頂規運算，**採用 NVIDIA 最新的 Rubin GPU**，並已正式推出。Nitro 是 AWS 自研的硬體與軟體系統，負責把虛擬化、網路、儲存與安全等工作從主處理器卸載出來。新一代 Nitro v7 的**單卡頻寬最高達 1.6 Tbps，為前代的 4 倍**，首款搭載的 instance 是採用 Graviton5 的 C9gn。

### **開發者工具**

**Lambda Web Functions**

Lambda Web Functions 讓既有的 Express 或 Next.js 伺服器應用，**幾乎不用改寫就能直接部署到 AWS Lambda** 上執行。過去要把傳統 Web 伺服器搬到 serverless，往往需要大幅調整程式架構；這項功能大幅降低了「既有應用上雲、轉為 serverless」的門檻，對開發者是很實際的省力工具。

**Kiro Crew**

Kiro Crew 是能長時間執行任務、保留上下文的 agent 工作區；這次新增的 Shared Kiro Crew 讓團隊成員共用同一組 agent，讓多名開發者協作同一組 AI 助理，而不是各自為政。它的價值在於**把 AI 輔助開發從「個人工具」提升為「團隊共用資產」**，有助於維持團隊在程式風格與作法上的一致性，並提升整體效率。

**Project C2**

Project C2 (Code Confidence) 結合大型語言模型與自動推理，用來找出難以重現的程式缺陷，目前以並行 (concurrency) 問題為主，並以受限預覽開放給少數客戶。AWS 表示已在 22 個開源專案中找出超過 800 個 bug。

## 第二部分・Partner Keynote 更新

Partner Keynote 的主軸是 AWS 合作夥伴在 agentic 時代的兩大方向，一是**把 agentic 全面導入夥伴的系統與流程**：從 APN、各 Program 的申請，到共同銷售與商機管理，都開始加入 AI agent 來加速與自動化；二是**未來 funding 的推進原則改以「成果」為依據**，夥伴能拿到多少 Funding，將直接綁定其實際帶動的營收，而不再是投入的工時。

![AWS Partner Keynote](image04.png "Partner Keynote 活動會場，場地螢幕設計是多面開放還挺酷的")
### **Partner Program 更新**

**Forward Deployed Engineering (FDE) Competency**

FDE Competency 是 AWS **首個專門驗證「agentic AI 交付能力」的認證**，確認合作夥伴真的能把 AI 專案從試點做到正式上線。所謂 forward deployed engineer，是進駐客戶團隊、從第一天就依客戶的 KPI 動手、一路做到方案在生產環境運行的工程師；AWS 預期這類專案在 45 到 90 天內上線。現場以 NTT DATA × Dataflow 為例，導入後把案件處理成本降低 52%，但最終決策仍由人把關。

**MSP Program (agentic-first)**

AWS 的託管服務供應商 (MSP) 計畫正轉向 agentic-first，也就是**由 AI agent 來監控、營運與優化客戶環境**。夥伴依託管成熟度分為五個階段，愈成熟獎勵愈高；自動化的客戶證明把上線時間從數週縮短到一小時內，且自 2027 年起，驗證將從一年一次的稽核，改為依夥伴在客戶帳號中實際動作的連續合規。

**Security Health Improvement Program**

這是**一項免費的資安健檢計畫**，夥伴可提供給任何正在使用 AI 的 AWS 客戶。夥伴會評估客戶環境（包含 AI 與 agent 的安全性）、擬出有優先順序的修補計畫，並把每次服務登記為共銷商機；找到的問題再交由 AWS Continuum 修復，由 agent 以攻擊者的視角測試應用與程式，並在每次發布時回修。

**Reseller incentives (2027 年初起)**

這是針對經銷商的獎勵優化。授權的 Solution Provider 與 Distributor 在銷售 AWS Quick 與 Amazon CloudFront 時可獲得更好的經濟效益，而且**自動套用、不需另外報名**：**AWS Quick 自一月用量起**、CloudFront 自二月用量起生效。

### **Partner Central 更新**

**Demand Center**

Demand Center 進駐 Partner Central，把共同行銷、共同銷售與市場開發基金 (MDF) 整合到同一個地方，讓夥伴能規劃、撥款並追蹤需求開發活動。它主打「**從點子到上線活動不到 10 分鐘**」，而且已成交的商機可以在數分鐘內變成已發布的案例，並直接上架到該夥伴在 Marketplace 的方案頁。它取代了原本的 Marketing Central。

**Account Mapping and Planning**

Account Mapping and Planning 取代過去用試算表手動比對客戶名單的做法。夥伴以 CSV、API 或 CRM 整合上傳目標客戶名單，AWS 比對自家資料後，回傳每個客戶的購買傾向、各方案的成交機率，以及是否符合特定計畫資格。它讓夥伴的業務開發**從憑經驗猜測，轉為以資料為依據**。

**Partner Central Agents (agentic co-selling)**

這項更新**讓共同銷售 (co-selling) 走向 agentic**。Partner Central Agents 會協助強化每一筆商機並給出明確的下一步，夥伴也能一次批次更新數百筆商機，或用自然語言直接詢問營收、管線與 Funding 狀況。搭配 AWS Quick 的 Skills 與 Partner Central MCP Server，夥伴還能從自己的 CRM 或工作區登記共銷商機、申請 Funding。

### **Funding 相關資訊**

**核心轉變：Program-based → Activity-based**

以前夥伴要先搞懂幾十個計畫（每個都有自己的申請方式、條款、撥款規則），才知道該申請哪個。新制度反過來，夥伴只要說「我現在要做什麼事」，系統再自動幫你對應到背後的計畫與 Funding。

**Unified Funding Framework (2027 Q1 起)**

Unified Funding Framework 把原本分散的各種夥伴 Funding 計畫，重新整理成對應四大成長階段 (Build、Market、Sell、Adopt and Grow) 的統一架構，每個階段再分成 Foundational、Differentiated、Strategic 三個層級。它呼應整場大會「成果經濟」的主軸：自 2027 年 Q1 起分階段推出，商業合作的**Funding 將直接綁定夥伴所帶動的營收**。

**AWS Revenue Measurement (ARM) (2027 起)**

AWS Revenue Measurement 是**衡量「夥伴實際帶動多少營收」的機制**，這次新增交易層級歸因、身分與 SaaS 帳號標記、共用工作負載的多夥伴分潤，並把涵蓋範圍延伸到 Amazon Bedrock。AWS 將從 2027 年起，依這套衡量結果逐一計畫地發放夥伴獎勵；**未來 Attribution 將變成關鍵：夥伴在客戶資源上加上標籤（做法類似 MAP tagging），ARM 再據此衡量營收，並影響 Funding 資格與金額，也就是 ARM 有沒有做直接影響 Partner 拿到多少錢。****

**MAP on AWS Transform**

這項更新把既有的 MAP 整合進 AWS Transform，用單一的 agentic 工作流把從商機、評估、撥款、合約到獎勵發放**一條龍自動化**，大幅減少人工追蹤。AWS Transform 是 AWS 的 agentic 遷移與現代化平台，把整個 migration 流程收進**單一的對話式介面**。夥伴或客戶在對話中下指令，背後由專門的 AI agent 執行實際工作；架構是「一個 engagement → 多個 workspace → 多個 job」，agent 負責跑 job，人負責下指令與做決策。

**MAP agentic AI experience**：這次示範把熟悉的 MAP 方法論（Assess → Mobilize → Migrate and Modernize）做成一次 agentic engagement，全程在 AWS Transform 的對話裡完成，核心精神是「你負責指揮，agent 做雜事」：

- **Assess**：agent 匯入盤點、建立 business case、檢查 MAP 資格並預填商機。
- **Mobilize**：agent 產生 landing zone 與網路、規劃 wave，並在對話中預填並送出 funding 申請。
- **Migrate and Modernize**：agent 部署複製、啟動測試機、協調切換，並**自動為每台搬遷的機器打上 aws-apn-id 標籤**——這個標籤讓 AWS Revenue Measurement 能衡量帶動的營收，進而解鎖並發放 Customer / Partner incentive。

對夥伴的好處可歸納為：單一入口、更快且自動核准的 funding、對話式操作，以及更低的營運負擔。**本次我們也有分別參加 MAP Agentic AI experience in AWS Transform 的方法論講座與實操工作坊。**

(註：MAP 將在 2027 年中將**由過去的 Assess-Mobilize-Migrate & Modernize，簡化為 Proof of Value-Deploy 兩階段**；其中 Proof of Value 階段的 Funding 最高可達現行的 3 倍；符合計畫條件的工作負載，由夥伴主導的部署最高可取得 1.8 倍 Funding)

### **Marketplace 相關資訊**

**Marketplace — Agent Mode**

Agent Mode 是 AWS Marketplace 的新採購模式，讓買家從一個業務使用案例出發，系統便跨軟體、服務、AI agent 與資料等品類提供推薦，接著**在同一個對話中處理合規、結帳到部署**。它把原本繁瑣的選購流程壓縮成一次對話，但每一筆採購仍需由人確認。

**Marketplace — AI agent 自主採購**

這項更新**讓 AI agent 能自行在 Marketplace 購買指定產品**。它透過 x402 代理付款協定與 AgentCore payments，以美元計入客戶既有的 AWS 帳單，且只能在客戶設定的額度內消費，每筆交易都可在 CloudTrail 稽核。這是「讓 agent 像員工一樣能採購工具」的具體落地，但企業仍須先設定合理額度，並定期檢視稽核紀錄。

**Marketplace — 人類買家降低門檻**

**美國買家現在可以不先開立 AWS 帳號**，只用 email 或社群帳號登入加一張信用卡，就能購買指定軟體；審批者可直接在瀏覽器完成簽核，採購流程也能串接到 Coupa、SAP Ariba 等企業採購系統。目的在於讓更多非技術背景的買家更容易在 Marketplace 下單。

## 結語

大家覺得如何呢？我個人最有感的就是 **Amazon Bedrock Gateway** 了。過去雖然有 AWS Budgets 等帳單成本管理工具作為輔助，但資料更新有延遲，難以即時阻止超支。例如，當有企業管理金鑰不慎造成金鑰外洩，即使已用 AWS Budgets 監控並及時更換金鑰，仍可能在短時間內被盜用大量 token，導致企業損失慘重。如果企業讓所有模型呼叫都經過 Bedrock Gateway，並限制繞過閘道的直接呼叫，就能在達到預算上限時擋下請求，縮小金鑰外洩造成的損失。其他像是 **AWS Continuum**、**AWS Context** 等，也都等不及想要實測看看了。以上就是 AWS re:Invent 2026 的重點整理！感謝觀看！