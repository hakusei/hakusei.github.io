+++
date = '2026-01-26T21:38:09+08:00'
draft = false
title = '2026 AWS Certified Solutions Architect — Professional (SAP-C02) AWS 證照準備心得'
tags = ['AWS', 'AWS Certification', 'AWS SAP', 'Solutions Architect']
[cover]
image = 'cover.png'
alt = 'AWS SAP-C02 證照心得'
hiddenInSingle = true
+++

> 本文最初發表於 [Medium](https://medium.com/@hakusei6161/2026-aws-certified-solutions-architect-professional-sap-c02-aws-%E8%AD%89%E7%85%A7%E6%BA%96%E5%82%99%E5%BF%83%E5%BE%97-3beea4176bcd)。

![AWS SAP 證照](img-01.png "AWS SAP 證照")

## 前言

[**AWS Solutions Architect — Professional（SAP）**](https://aws.amazon.com/tw/certification/certified-solutions-architect-professional/)是雲端產業中公認的高階技術標竿之一，代表持證者具備設計、部署與優化大規模、複雜雲端架構的能力。這個認證不僅要求深度理解 AWS 各項核心服務，更著重於實務經驗、架構決策能力與企業級系統的最佳實踐，是雲端架構師與資深雲端顧問的專業指標認證。

考試等級：專業級  
考試費用：300 美金  
考試時間：180 分鐘 (可以申請 ESL 加時 30 分)  
考試形式：總共 75 題，單選題 + 複選題 (約 10 題左右)  
合格標準：滿分 1000，需超過 750 分才算合格  
證照有效時間：3 年

根據考試指南，建議參加此項考試者具備 2 年或以上使用 AWS 服務設計和實作雲端解決方案的經驗。考試人員需要有能力評估雲端應用程式需求，為在 AWS 上部署應用程式提出架構建議，並為複雜組織內跨多個應用程式和專案的架構設計提供指導。

## 應考背景

從 2025 年 4 月踏入雲端產業，就定了目標想要在一年內考到 AWS SAP 證照。工作上我主要負責 AWS 的 PM，平常會接觸 AWS 最主要是組織/帳號層面的管理和節費方案如 RI/SP 的操作，2025 年 7 月中考到 AWS SAA 助理級證照。準備時間的話，因為我在 7 ~ 10 月跑去準備 GCP 的證照，所以 11 月才開始投入 AWS SAP 的考試，所以從正式投入考試到實際考到大概花了三個月。讀書時間平日 1 ～ 2 小時，假日則是 4 ～ 5 小時左右。

報考動機的話，其實公司只有要求到有助理級的 SAA 就可以了，但一方面考到這張證照對職涯有幫助；一方面想說既然都在這個產業了，難免還是想要挑戰看看雲端產業最具指標性之一的證照，所以就去報考了。

到成績公布之前都不相信自己能考過，最後很幸運的一次就通關，最後成績是 775/1000。

## 備考資源

根據個人經驗， AWS 的證照考試比較不會有跟題庫重複的題目，尤其是 SAP 的題目情境又更戲更複雜，所以與其死背題庫，我更建議從基礎理解觀念再搭配題目練習對準備考試比較有效，對實際職場應用上也比較有幫助。

在教材選擇上，與 SAA 相同，我主要是看 Udemy 上 的線上課程 [Ultimate AWS Certified Solutions Architect Professional 2026](https://www.udemy.com/course/aws-solutions-architect-professional/)。同樣都是 Stephane Maarek 老師的線上課，因為 SAP 都是 SAA 的細節延伸，所以就沒有 Hands-on 實作演練，而是更深入地涵蓋各個層面的考題，並根據不同的服務與企業場景劃分章節。看課程影片我會先把講義投影片下載下來，邊聽邊作筆記，如果聽了還是不太懂的話，就會把這段講義 ChatGPT 去請 AI 解釋再補充到投影片上。

![(AWS SAP 筆記)](img-02.png "遇到過去沒看過且複雜的觀念時，就會在投影片裡直接註記！")

## 題目練習

題目練習我一樣是在 Udemy 上買 Stephane Maarek 老師的題目 [Practice Exam AWS Certified Solutions Architect Professional](https://www.udemy.com/course/practice-exam-aws-certified-solutions-architect-professional/)，包含一回 30 題試測驗及兩回 75 題完整模擬題。後者其實就等同實際考試的模擬 (網站有計時功能)。強烈建議練習時要不中斷完整模擬 3 小時的考試流程，才能真正模擬考試當時的狀況。寫完考題後，如果遇到不熟的觀念或講義沒有涵蓋的細節，我也會直接整理並補充回投影片講義。我個人在準備的時候花非常多時間在檢討錯題，建議要知道每一題的每個選項對在哪、錯在哪，對觀念的建立比較有幫助。

另外我覺得這份題庫難度比實際考試高，我自己練習三回模擬考的答對率分別是 46%、62%、49% (實際要 75% 才算通過) 真的是慘不忍睹，但最後還是順利通過了正式考試。所以練習的時候千萬不要太挫折，重點還是把每一題搞清楚！

其他的話，我知道有些人會讀官方的白皮書，我的話會把官方文件當成類似「字典」的角色，如果遇到常出現的服務，想要了解這個服務實際的運作以及技術細節的時候，才會去讀白皮書來對齊官方的邏輯。

## 實戰應試技巧

SAP 的題目難度與 SAA 相比又上升了一個層次，除了題目本身難度與複雜度提升之外，還有就是時間上的問題！正式考試須在 180 分鐘內完成 75 題。實際考試題目可以有多長呢 … 可以參考 [Practice Exam AWS Certified Solutions Architect Professional](https://www.udemy.com/course/practice-exam-aws-certified-solutions-architect-professional/) 提供的範例問題：

![(AWS SAP 考試題目範例)](img-03.png "題目真的又臭又長…都快搞不清楚是在考雲端架構還是在考英文閱讀了")

當然實際考試不是每一題都這麼長，但這種長度的題目數量也不少，所以時間真的會不夠用。雖然可以申請額外的 **ESL 英文加時 30 分鐘**變成 210 分鐘，但時間依然非常緊繃 (等於一題 2.8 分鐘內要完成)。我最後是差不多在最後 3 分鐘時才寫完，幾乎沒有檢查的時間…

![(ESL+30min)](img-04.png "可以在報名前先在報名系統申請ESL 非英文考生加時，非常有幫助")

另外在報名考試的時候可以選擇用中文考試，我 SAA 考英文，這次 SAP 就選用中文來考試。選擇中文考試的話題目預設會顯示簡體中文，介面上方會有「顯示英文」按鈕，按下去後會彈出一個有英文題目的視窗。只是這個視窗會擋住原本中文的題目，所以要對照的時候要挪來挪去滿麻煩的…，所以如果對英文閱讀有信心我是覺得不用特別選中文考試。

## 核心考點與解題技巧

除了題目與選項的長度大幅增加外，**架構的複雜度才是真正的挑戰**。考題不是單純的服務定義（例如：選出這個情境下最適合的資料庫服務），而是**模擬真實又複雜的企業情境**，例如大規模上雲遷移或既有架構的現代化優化。與 SAA 類似，SAP 的選項中常會出現多個技術上可行的解決方案。不是單純的選對或錯，而是要選「最適合的選項」… 這也是這個考試最刁鑽的地方。

企業需求的線索通常會在**放在題目最後的一到兩行**。例如如果企業強調 **Most cost-effective（成本最低）**，答案可能是 S3 搭配 Glacier；但如果企業強調 **Minimum operational overhead（最小運維開銷）**，答案則會傾向 Serverless 或 Managed Services。**需要根據題目的優先級（成本、效能、穩定性、維運難度……）決定答案。**

考試內容的部分相較於 SAA，整理 SAP 新增且常出現的重點題型如下：

- **多帳號管理 (Multi-Account)：** 包含 **AWS Organizations** 與 **SCP (Service Control Policies)** 的權限控管。這部分是 SAP 的基本盤，是相對容易拿分的類別。
- **進階網路架構 (Networking)：** 除了基本的 VPC、Subnet、CIDR、NAT 系列之外，**Direct Connect (DX)**、**Site-to-Site VPN**、**Transit Gateway**、**VPC Endpoint** (絕對要分清 **Gateway Endpoint** 與 **Interface Endpoint** 的支援對象差異) 的出現比重增加很多。
- **大規模遷移 (Migration)：** 我覺得是最難的一部份 (因為涉及許多地端情境)。建議精確區分以下易混淆服務：  
  **- 資料傳輸：** DMS、DataSync、Transfer Family、Snowball 系列。  
  **- 探索與遷移工具：** MGN (SMS)、Application Discovery Service。
- **身分驗證與權限管理：** 除了本來就超愛考的 IAM 外，SAP 增加了「混合雲身分串接」的架構（例如串接現有的 **Active Directory**）。這部分雖然看起來很複雜，但只要畫圖搞清楚每一個階段的 Token 傳遞與驗證流程，其實就滿單純的了。
- **流量分配 (Route 53 + CloudFront + LB)：** 這三者單看服務不難，但在 SAP 中會考組合應用，加上它們各自都有類似的功能 (像是 Routing 和 Health Check)，如果觀念不清楚的話，很容易會被選項誤導。
- **CI/CD 與部署策略：** 這部分也是相比 SAA，SAP 出現更多的考題。建議掌握 **Elastic Beanstalk** 與 **CodeDeploy** 在藍綠部署時的機制差異。
- **其他冷門服務：** 像是 **AppStream 2.0** 與 **WorkSpaces** 等也有出現 1～2題

當然，經典服務如 EC2、S3、RDS 以及解耦必考的 Kinesis 系列、SQS 、CloudWatch、CloudTrail 等服務依然是考試的重點，只是 SAA 已經考很多了就不重複敘述了。

## 總結

回顧這幾個月的備考過程，雖然每天看講義、練題目的過程很辛苦，但在收到 SAP 考試結果的那一刻，確實有一種一切都值得了的釋放感～也很開心達成原本訂下的目標。話雖然這麼說，證照只是一個里程碑，實際在面對客戶千奇百怪的架構問題與技術難題的時候，我還是深深體會到自己還是太菜了～

![SAP cretified](img-05.png "拿到這張證書一切辛苦都值得了！")

下一步的目標應該就是考 GCP PCA (Professional Cloud Architect)，把 GCP 的專業級證照補齊，然後再回頭考 AWS Certified AI Practitioner 跟 AWS Certified SysOps Administrator (SOA)，強化自己在 AI 跟雲端維運上的能力。

以上就是這次的分享，感謝閱讀～！
