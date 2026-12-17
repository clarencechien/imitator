# Q50 下一版補充研究：〈自己架 AI 助理，你就多了一份兼差〉

- 查詢日：2026-12-17（下文沒另外寫日期的「現況」都是這一天看到的）
- 標記：**【原文】** 開過官方或一手頁面；**【轉述】** 只有媒體或二手整理；**【查不到】** 找過但沒有可核對的來源；**【推論】** 依來源推出來的，不是哪一份文件寫的；**【自己算的】** 用來源數字換算
- 順序照編輯提出的十點走，每點先給一句話答案，再列來源。
- 利益揭露照舊：本節目日常使用 Claude。這次新增的 Claude Duet 與其他四家個人 agent 是直接競爭關係，Anthropic 自己的文件與研究一律當「公司自己說的」，數字不因出處加分。

---

## 總覽：這一版要改的五件事

1. **現成的個人 agent 從三家變五家。** 現行版漏了 Claude Duet（10/21 研究預覽，12/10 取消候補、開放 150 多國）和 Google 的新 Gemini agent（12/14，免費，先開美加澳韓）。Muse 12/10 也在台灣上線了，現行版寫的「只看到美國和加拿大」「台灣開放查無來源」都過期。
2. **Claude 不只排程任務。** Claude 這一家有四層：Duet（主動找你的個人工作 agent）、對話與 Cowork 的排程任務、Claude Code 的 routines（開發者的排程／事件觸發）、Managed Agents（給工程團隊的代管底盤）。
3. **「多就強」要用新的證據重寫。** Anthropic 12/15 的內部報告給了「team scaling factor 0.38–0.91」：多加 agent 幾乎都還有幫助，但每多一個幫得比前一個少；大團隊是用一點多的 token 換很多的時間，時間夠的話小團隊會追上。同一份報告也顯示換更好的模型，常比多加 agent 有效。
4. **「LINE＝自己架」這個等式要拆開。** 自己架不等於放在家裡的電腦；租雲端主機跑也是自己架。真正的分界是「誰在維護、誰在修補」，不是機器在哪裡。LINE 這一邊還有兩個新事實：Reply API 的回覆權杖一分鐘就過期（agent 做事超過一分鐘就得改用要算錢的推播），以及 LINE 自己預告 2027 年推出 AI agent。
5. **加一小段 LINE／Telegram／WhatsApp／Slack 的前端比較。** 其中 WhatsApp 有一條現行版沒提的規則：Meta 的 WhatsApp Business Platform 條款禁止把通用 AI 助理當主要功能接上官方 API。

---

## 1. Claude Duet 與 Gemini 的個人 agent

**一句話答案：兩個都是 12 月正式開放的「主動型個人 agent」。Duet 收在 Claude 付費方案裡、以工作為主、台灣在可用範圍內（推論）；Gemini agent 免費、以生活事務為主，但台灣還沒開。**

### Claude Duet

| 項目 | 內容 | 來源與標記 |
|---|---|---|
| 發表與正式開放 | 2026-10-21 以研究預覽發表（限美國 Pro、Max，要排候補）；12-10 更新：「now out of research preview」、「with no waitlist」 | [claude.com/blog/claude-duet](https://claude.com/blog/claude-duet)（10-21 發表，10-23 安全隱私補充，12-10 更新）【原文】 |
| 是什麼 | 「a new app where Claude works as a proactive agent」，「checks with you before it acts on your behalf」；產品頁寫「Claude Duet is a proactive AI agent for work」 | 同上；[claude.com/duet](https://claude.com/duet)【原文】 |
| 方案與價格 | 含在 Pro、Max、Ultra、Team 方案裡，不另收費；Enterprise 可申請私人 beta。Claude 方案價：Pro 月繳 20 美元（年繳每月 17 美元）、Max 100、Ultra 200、Team 每席 20 | Duet 頁【原文】；方案價出自 [Cowork 產品頁](https://claude.com/product/cowork)【原文】 |
| 地區 | 「except in the EEA, the UK, and Switzerland」；產品頁寫「more than 150 countries」（heise 報導是 153 國） | Duet 部落格與產品頁【原文】；[heise](https://www.heise.de/en/news/Claude-Duet-launches-in-153-countries-but-Europe-must-wait-11557199.html)【轉述】 |
| 台灣 | 頁面沒點名台灣。Anthropic 的支援地區清單裡有台灣，Duet 排除的只有歐洲經濟區、英國、瑞士 | [supported regions](https://www.anthropic.com/legal/supported-regions)【原文】→ 台灣可用是【推論】，要用台灣帳號實際看才算數 |
| 能做什麼 | 每天早上一份簡報，每幾個小時查一次你連上的帳號；「keeps working even when you step away」；有自己的虛擬機和瀏覽器，「doesn't require your laptop or phone to be on」；可接 Claude Marketplace 6,000 多個連接器與外掛（Gmail、Slack、QuickBooks、Stripe 等）；美國可經 Link、Shop Pay 購物 | Duet 部落格【原文】 |
| 核准 | 寄信、付款這類重要動作前會先問；有些動作「off-limits even with your approval, like trading securities or moving money between accounts」。產品頁 FAQ 說讀取、搜尋、擬稿不必問 | 同上【原文】 |
| 用量 | 「shares your plan's usage limits with the rest of Claude」，背景檢查也算進額度 | 同上【原文】 |
| 介面 | iOS、Android、Mac、網頁；用「channel」把不同工作分開（這裡的 channel 是 Duet 裡的分區，不是通訊軟體） | 產品頁【原文】 |
| 官方自承的弱點 | 「might misread a thread or miscalibrate what's urgent」；訂票這類個人雜事「aren't quite as strong」 | Duet 部落格【原文】 |

### Google 的新 Gemini agent

| 項目 | 內容 | 來源與標記 |
|---|---|---|
| 發表 | 2026-12-14，Gemini app 左側選單新增「Agent」分頁；官方說法「personal, proactive, and powerful」、「one continuous conversation」 | [Gemini release notes 2026.12.14](https://gemini.google/release-notes/)【原文】；[Google 部落格，Josh Woodward](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/)【原文】（頁面沒印日期，日期以 release notes 為準） |
| 價格 | 「at no cost to eligible users」，頁面沒寫付費層或用量上限 | 同上【原文】 |
| 地區與資格 | 美國、加拿大、澳洲（英文；加拿大另有法文）、南韓（韓文）；「expanding to more countries early next year」；18 歲以上、個人帳號。**台灣不在首波** | 同上【原文】 |
| 能做什麼 | 接上 Gmail、日曆後整理截止日、在 Gmail 擬好回覆、比價；美國可打電話給在地店家、用 Google Pay 結帳 | 同上【原文】 |
| 在哪跑 | 背景網頁工作在 Google Cloud 的「dedicated, hardware-isolated virtual machines」 | Google 部落格【原文】 |
| 核准 | 寄訊息、完成購買前用語音或一鍵確認 | 同上【原文】 |
| 跟 Spark 的關係 | Google 5/19 曾發表「24/7 personal AI agent」Gemini Spark，只給美國 AI Ultra 訂戶 beta。12/14 的新 agent 頁面沒提 Spark；媒體把這次稱為重來一次 | release notes 2026.05.19【原文】；[Engadget](https://www.engadget.com/2345654/google-gemini-agent-takes-a-page-from-the-muse-playbook/)、[Yahoo Tech](https://tech.yahoo.com/ai/gemini/articles/google-unveils-answer-openai-dots-102425976.html)【轉述】 |
| 工作版 | 10 月另有給 Workspace 的「Gemini agent for work」私人預覽 | [9to5Google 2026-10-08](https://9to5google.com/2026/10/08/gemini-agent/)【轉述】 |

---

## 2. Claude 的全天候功能不只是排程任務

**一句話答案：Claude 這一家目前有四層全天候能力，現行版只寫到其中一層（Cowork 排程），而且最接近 dots、Muse 的那一個（Duet）沒寫。**

| 層 | 給誰 | 做什麼 | 在哪跑 | 來源 |
|---|---|---|---|---|
| **Claude Duet** | 「professionals and small business owners」 | 主動找你：早上簡報、每幾小時查信件日曆、擬稿等你核准、繼續做你交代的目標 | Anthropic 的虛擬機，你的電腦和手機可以關 | Duet 部落格與產品頁【原文】 |
| **排程任務（Cowork）** | 所有付費方案 | 固定時間自動跑一件事 | 遠端執行，電腦睡著也照跑；選了本機資料夾就要開著電腦 | [Claude Help 13854387](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-cowork)【原文】。同頁寫「The new Claude experience, which combines chat and Cowork」，Cowork 正在併進主介面 |
| **Claude Code routines** | 開發者（Pro、Max、Ultra、Team、Enterprise，要開 Claude Code on the web） | 一次設定好，依時間（每小時、每晚、每週）、API 呼叫或 GitHub 事件自動開工作階段；每天上限 Pro 5、Max 15、Team／Enterprise 25 次，超過可用加購用量 | Claude Code 的網頁基礎設施，「不靠你的筆電開著」 | [Introducing routines in Claude Code（2026-04-14）](https://claude.com/resources/articles/introducing-routines-in-claude-code)【原文】，研究預覽 |
| **Managed Agents** | 工程團隊、要做產品的公司 | 代管 agent 執行環境、記憶庫、憑證保險庫、權限政策、排程部署（cron） | Anthropic 雲端沙箱，或自己機房的自架沙箱／自架整套 | [Managed Agents 概覽](https://platform.claude.com/docs/en/managed-agents/overview)【原文】，beta |

**建議的改寫（頁 01「個人訂閱」那段）**：「Claude 有兩種：Duet 是會主動找你的個人工作 agent，跑在 Anthropic 的虛擬機上，12 月 10 日起取消候補；排程任務則是你指定時間、它照表執行，電腦睡著也跑。」頁 01 的圖「個人訂閱」那一欄可以把 Claude 那格從「排程任務」改成「Duet＋排程任務」。

另一個要寫清楚的細節：Duet 的產品頁說它跟一般 Claude「use the same memory, skills, connectors, and artifacts」，也就是記憶和連接器共用，只是 Duet 先開口、Claude 等你開口（[claude.com/duet](https://claude.com/duet)【原文】）。

---

## 3. 現行版每一條事實的狀態（至 2026-12-17）

只列有變動或需要加註的；其餘論文數字（Kim 等、ChatDev、MAST、Zheng 等、Tran & Kiela、Anthropic 2025 多 agent 研究、Cognition）這次重開 arXiv 頁，版本沒變（Kim 等仍是第三版、Tran & Kiela 第二版、MAST 第三版），判定**仍正確**。

| 現行版的說法 | 狀態 | 改成 | 來源 |
|---|---|---|---|
| 頁 00／01「ChatGPT、Claude、Gemini、Grok 的付費方案裡都找得到其中幾樣」，個人方案列 dots、Grok Bot、Claude 排程、ChatGPT／Gemini 排程、Muse | **過期（漏列）** | 加 Claude Duet（12/10 正式開放）和 Gemini agent（12/14，免費）。Gemini 那一格要註明「不用付費」 | 見第 1 點【原文】 |
| 「個人訂閱：三個月內補齊」與時間軸 6 個事件 | **過期** | 時間軸加：05-19 Gemini Spark（美國 Ultra beta）、08-11 Grok Bot beta、10-21 Duet 研究預覽、11-11 Grok Bot 脫離 beta、12-10 Duet 正式開放、12-10 Muse 台灣上線、12-14 Gemini agent。「三個月」改成「下半年」 | Gemini release notes、[grok.com/news](https://grok.com/news)、Duet 部落格、[中央社 12-10](https://www.cna.com.tw/news/ait/202612100045.aspx)【原文／轉述見各條】 |
| Muse「9 月 8 日上線，限美國、18 歲以上」「只看到美國和加拿大」「台灣 12 月開放的說法查無來源」 | **過期** | Muse 12-10 在台灣上線（中央社：Meta「即日起在台灣推出」）。官方新聞室這次看到的擴展：澳洲 11-17、歐盟 12-07、印度 12-15；中央社另寫先前已到日本。台灣首波合作 momo、PChome、蝦皮、91APP、華碩、長榮、Agoda、KKday、Klook、FunNow、inline | [中央社 2026-12-10 吳家豪](https://www.cna.com.tw/news/ait/202612100045.aspx)【轉述，Meta 台灣公告原文沒找到】；[Meta 新聞室 Muse 標籤與近期貼文](https://about.fb.com/news/tag/muse/)【原文】 |
| Muse「可以從 WhatsApp 使用」 | **要加註** | 美國上線時官方寫可經 WhatsApp。12-10 起 Meta 宣布擴到 Messenger 與 Facebook（含台灣）；台灣媒體整理寫 WhatsApp 入口目前只在美國 | [Meta 新聞室 09-08](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)【原文】；[iThome 2026-12-10 林妍溱](https://www.ithome.com.tw/news/181196)【轉述】；[經理人 2026-12-14](https://www.managertoday.com.tw/articles/view/72980)【轉述】 |
| Muse 來源標「PBS/AP 媒體報導」 | **可升級** | Meta 新聞室原文已能開：「runs on a dedicated virtual machine」，另有獨立的 Sentinel agent 審核所有對外動作 | Meta 新聞室 09-08【原文】 |
| dots「頁面寫全球，點名的只有歐洲經濟區、英國、瑞士」（指被排除） | **過期** | 12-14 更新寫「available globally on ChatGPT Plus, Pro, and all Business plans」，而且**包含**歐洲經濟區、英國、瑞士；Enterprise 預設開啟。台灣仍沒被點名，【推論】在內 | [OpenAI〈Introducing dots〉](https://openai.com/index/introducing-dots/)【原文】 |
| dots 的通道「講 4,000 多個 app 的外掛」 | **要補** | 官方另列 Slack、Teams 兩個通道，簡訊「coming soon」；沒有 LINE、WhatsApp、iMessage | 同上【原文】 |
| Grok Bot「列的是 X、Slack 和自家 app」 | **過期（要補）** | 11-11 脫離 beta 的大改版加了 Microsoft Teams 和視訊會議；FAQ 列桌面 app（macOS、Windows、Linux）、手機 app、X Chat、在 X 上標記 @bot、Slack 的 Team Bot | [grok.com/news/grok-bot-1-0](https://grok.com/news/grok-bot-1-0)【原文】；[Grok Bot FAQ](https://docs.grok.com/grok-bot/faq.md)【原文】 |
| Grok Bot「含在 X 訂閱的 Premium、Super、Ultra」 | **仍正確，可補價格** | X Subscription（10-12 推出）Premium 30、Super 100、Ultra 200 美元／月；另有 Plus 8 美元，但 FAQ 列的 Grok Bot 方案不含 Plus【推論：Plus 沒有 Grok Bot】 | [grok.com/news/x-subscription](https://grok.com/news/x-subscription)【原文】 |
| Grok Bot「帳號裡每個 Bot 共用一台持續存在的雲端電腦」「背景核准約 30 分鐘過期」 | **仍正確** | — | FAQ【原文】 |
| Claude 排程任務的描述 | **仍正確，但不完整** | 見第 2 點；另註明 Cowork 正併入新版 Claude 介面 | Claude Help【原文】 |
| ChatGPT 排程上限（3／5／10／15、每小時 30 次、每天 720 次） | **仍正確** | — | [OpenAI Help 10291617](https://help.openai.com/en/articles/10291617)（標「5 天前更新」）【原文】 |
| Gemini 排程上限 10 個 | **仍正確** | 可加註：同頁沒提新的 Agent 分頁，兩者關係官方沒寫 | [Gemini Help 16316416](https://support.google.com/gemini/answer/16316416?hl=en)【原文】 |
| Managed Agents beta、每 session-hour 0.08 美元、範例 0.58／0.428 | **仍正確** | — | [定價頁](https://platform.claude.com/docs/en/about-claude/pricing)、概覽頁【原文】 |
| Managed Agents「不適用 ZDR 和 HIPAA，自架版例外」 | **錯誤（部分）** | ZDR：只有「self-hosted Managed Agents under Legacy ZDR」例外；**HIPAA 完全不適用**，「Applies to all Managed Agents sub-features」。頁 08 那句要改成「不適用零資料留存（自架版在舊制 ZDR 下例外）和 HIPAA」 | Managed Agents 概覽頁【原文】 |
| OpenClaw 星數 39.6 萬、fork 8.3 萬；公告 73 頁、徽章 723；最新 High 是 11-19「delegation could skip approval」 | **仍正確** | — | [GitHub](https://github.com/openclaw/openclaw)、[advisories](https://github.com/openclaw/openclaw/security/advisories)【原文，12-17 重看】 |
| OpenClaw「12/15–16 兩天四個版本」 | **仍正確（時間點要標）** | 12-17 再看，發行頁最上面已是 12-15 的第二個預覽版；12-10 到 12-15 之間有 10 個版本或預覽版 | [Releases](https://github.com/openclaw/openclaw/releases)【原文】 |
| Hermes 安全公告「3 則，兩則高風險」 | **過期** | **4 則，3 則高風險**。新增 2026-12-16 高風險：儀表板的 git 檢視路由把查詢參數當成 git 選項傳下去，可經 `--output=` 覆寫或清空任意檔案。頁 03 圖、頁 10「Hermes 只有 3 則」、附錄、240 倍都要改（723 ÷ 4 ≈ 180 倍【自己算的】） | [Hermes advisories](https://github.com/NousResearch/hermes-agent/security/advisories)【原文】 |
| Hermes 星數 27.3 萬、fork 6.3 萬 | **小幅過期** | 27.4 萬、6.24 萬（12-17） | [GitHub](https://github.com/NousResearch/hermes-agent)【原文】 |
| 「現成產品頁面都沒寫支援 LINE」 | **仍正確，範圍擴大** | Duet、Gemini agent、Muse、Grok Bot、dots 五家的官方頁都沒寫 LINE。新增：LINE 自己 12-07 預告 2027 年推出三種 AI agent | 各產品頁【原文】；[LINE BIZ CONVERGE 2026](https://tw.linebiz.com/column/LINE-BIZ-CONVERGE-2026/)【原文】 |
| 「用 Telegram 或 WhatsApp 的人，這個理由就弱很多」 | **錯誤（推論跳太快）** | 五家現成的都沒有 Telegram 入口，Telegram 使用者跟 LINE 使用者處境相同。WhatsApp 只有 Muse 有入口，台灣媒體整理寫目前只在美國。見第 8、9 點 | 各產品頁【原文】；經理人【轉述】 |
| 「多個 agent 比單一 agent 貴三到四倍」 | **仍正確，但要補新證據** | Anthropic 12-15 報告比的是「大團隊對小團隊、總工時相同」，100 對 10 個 agent 做到 50% 多花 2.5 倍、做到 95% 只多 1.14 倍輸出 token。這跟「單一對多個」不是同一個比較，不能直接併成一個數字。見第 6 點 | [Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents)【原文】 |
| 「Anthropic 新一代模型每題成本低 78%、一般工作負載低 40%」 | **仍正確** | Anthropic 模型發表頁同樣寫「costs 40% less to run」比前一代 | [anthropic.com/news](https://www.anthropic.com/news)【原文】 |
| 資安署 3-25 示警、中國禁令、Varonis 測試、iThome、恆逸課程 | **沒有新資料，維持轉述** | — | 同現行版 |
| 「Anthropic 預言一年內更多產品把背景 agent 當標準功能」 | 現行版已刪 | 事後看，到 12 月五家都推了，不必再當預言處理，直接寫事實即可 | — |
| 媒體報導「agent 一半以上輸出 token 花在自我檢查」（12-17 收件材料的中文解讀） | **錯誤（數字）** | 原文是「about a third of agents' output tokens went to these checks」（10 月），約三分之一 | Anthropic 12-15 報告【原文】 |

---

## 4. 寫程式的 agent 和個人 agent 差在哪：官方有沒有說清楚

**一句話答案：沒有一家把兩類產品並排比給你看。最接近的是 Anthropic 在 Duet 頁上的「Duet 對 Claude」表、Cowork 頁的「Claude Code 給軟體工程」，和 xAI 訂閱頁的一句話分工。差別可以歸成三條：誰先開口、在哪裡跑、交出來的是什麼。**

各家官方怎麼寫：

- **Anthropic**
  - Duet 產品頁的對照表只比 Duet 和一般 Claude：Duet「best for」讓你一天的工作持續推進，Claude 適合一次專心想一件事；Duet「comes to you first」用簡報和追蹤找你，Claude 是你帶任務來一起做；兩者共用記憶、技能、連接器（[claude.com/duet](https://claude.com/duet)【原文】，表格文字為轉寫）。
  - Cowork 頁：「built for non-coding knowledge work」，寫程式交給 Claude Code（[claude.com/product/cowork](https://claude.com/product/cowork)【原文】）。
  - Claude Code 頁：「Hand Claude a bug fix, test, or multi-day migration. You set its permissions.」，對象是開發者（[claude.com/product/claude-code](https://claude.com/product/claude-code)【原文】）。
  - 官方**沒有** Duet 對 Claude Code 的比較。網路上的比較文都是第三方【轉述】。
- **OpenAI**
  - dots 頁沒有跟 Codex 比，只在用量那段寫「Tasks started in Codex or ChatGPT Work do count toward usage limits」，表示 dot 可以去開 Codex 任務（[Introducing dots](https://openai.com/index/introducing-dots/)【原文】）。
  - Codex 頁只講工程：「toughest engineering problems」、PR 審查、重構（[openai.com/codex](https://openai.com/codex/)【原文】）。
  - 「dot 是協調者、Codex 是工人」這個說法出自第三方整理，不是官方原句【轉述】。
- **Google**
  - Antigravity：「our agentic development platform」、「Built for developers for the agent-first era」，可在本機同時管理多個 agent（[antigravity.google](https://antigravity.google/)【原文】）。
  - Gemini agent 的部落格完全沒提 Antigravity。兩者是兩個不同部門的產品，官方沒有放在一起講【原文，指沒有提到】。
- **xAI（現改稱 SpaceXSI）**
  - FAQ：「Grok (the chat app from SpaceXSI) and Grok Bot are two different apps」（[Grok Bot FAQ](https://docs.grok.com/grok-bot/faq.md)【原文】）。
  - 訂閱頁一句話分工：「Grok Bot gives you AI teammates that get work done. Cursor provides leading local and cloud coding agents.」（[X Subscription](https://grok.com/news/x-subscription)【原文】）。Cursor 在 11-30 改名 Grok Build（[grok.com/news](https://grok.com/news) 列表標題【原文】）。這是五家裡寫得最直白的一句。
- **Meta**：沒有寫程式的 agent 產品，不適用。

**整理成三條（我們的整理，不是官方說法）：**

| | 寫程式的 agent（Claude Code、Codex、Antigravity、Grok Build） | 個人 agent（Duet、dots、Muse、Grok Bot、Gemini agent） |
|---|---|---|
| 誰先開口 | 你交代一件事，它做完回報 | 它定時看你的信件、日曆、群組，先來找你（官方都用 proactive 這個字） |
| 在哪跑 | 你的電腦或你的程式庫（也有雲端版本），碰的是你的檔案 | 廠商的雲端虛擬機，碰的是你授權的帳號 |
| 交出來的 | 程式碼、測試、PR | 草稿、簡報、提醒、訂單，要你按核准 |
| 計費 | 多半跟同一個訂閱共用額度 | 同樣共用額度：Duet、dots、Grok Bot 官方都寫背景工作要算用量；Gemini agent 免費、上限沒公布 |

一個要提醒讀者的重疊：兩類產品越來越常共用同一套記憶、連接器和額度（Duet 與 Claude 共用記憶和連接器；dots 可以叫 Codex；Grok Bot 與 Grok Build 共用用量池）。所以「我已經在用 Claude Code，還要 Duet 嗎」的答案不是兩個產品誰強，而是你要不要一個會先開口、24 小時在雲端看你帳號的東西。

---

## 5. Muse、dots、Duet、Grok Bot（加 Gemini agent）的目標對象

**一句話答案：不一樣。Muse 和 Gemini agent 打一般消費者（免費起跳），Duet 和 dots 打上班族與小老闆（含在付費訂閱），Grok Bot 打團隊（Slack、Teams、銷售、會計）。**

| 產品 | 官方怎麼定位 | 價格 | 地區（台灣） | 主要入口 | 來源 |
|---|---|---|---|---|---|
| **Meta Muse** | 「built for everyone」，不需要技術背景；另有 Muse for Business 給小商家（12-10 澳洲） | 美國：免費＋20、100 美元兩級【轉述，AP】；台灣：免費（每週重置額度）、「強力」網頁 530／App 650 元、「極致」網頁 2,700／App 3,300 元【轉述，經理人】 | 美、加、日、新加坡、澳、歐盟、印度、台灣（12-10）等；18 歲以上 | Muse app、muse.ai、WhatsApp（美國）、Messenger、Facebook | [Meta 新聞室](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)【原文】；[經理人](https://www.managertoday.com.tw/articles/view/72980)、[中央社](https://www.cna.com.tw/news/ait/202612100045.aspx)【轉述】 |
| **Google Gemini agent** | 一般消費者，「no complicated setup」 | 免費 | 美、加、澳、韓；台灣未開（官方說明年初擴大） | Gemini app 的 Agent 分頁、Google 訊息 | [Google 部落格](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/)【原文】 |
| **Claude Duet** | 「a proactive AI agent for work」，對象「professionals and small business owners」 | 含在 Pro（20）、Max（100）、Ultra（200）、Team（每席 20）美元方案 | 150 多國，排除歐洲經濟區、英、瑞；台灣【推論】可用 | Duet app、claude.ai/duet | 見第 1 點【原文】 |
| **OpenAI dots** | 個人與團隊；例子是開發者、產品、科學家、業務、內容創作者；另有給組織的專職 dot（採購、請款、客服、合約） | 含在 Plus、Pro、Business；第一個 dot 不另收費 | 全球（含歐洲）；台灣沒點名【推論】在內 | ChatGPT、Slack、Teams | [OpenAI](https://openai.com/index/introducing-dots/)【原文】 |
| **xAI Grok Bot** | 「AI teammates that get work done」，產品頁講 Slack、Teams 裡的同事；官方案例是銷售、會計、客服、採購、事件應變；12-02 推小商家連接器 | X Subscription Premium 30、Super 100、Ultra 200 美元；Team 方案同價每席 | 頁面沒寫地區；X Subscription 寫「available to everyone globally」 | 桌面 app、手機、X Chat、Slack、Teams、視訊會議 | [產品頁](https://grok.com/product/bot)、[正式版公告](https://grok.com/news/grok-bot-1-0)、[X Subscription](https://grok.com/news/x-subscription)【原文】 |

在台灣的實際差別：12 月中，五家裡台灣能確定用的是 Muse（有台灣合作商家、台幣價格）；Duet、dots 是「頁面沒排除」；Gemini agent 明確還沒開；Grok Bot 沒寫地區。

---

## 6. 多 agent、agent swarm：多就強嗎

**一句話答案：不是。多加 agent 幾乎都還有幫助，但每多一個幫得比前一個少；大團隊是多花一點 token 換很多時間，時間夠的話小團隊會追上。換更好的模型、把工作切開、把規則寫清楚，常比多加 agent 有效。**

### Anthropic 2026-12-15〈Evidence from scaling agents at Anthropic〉【原文】

[www.anthropic.com/institute/scaling-agents](https://www.anthropic.com/institute/scaling-agents)

- **Team scaling factor**：0 表示多加一個 agent 完全沒幫助，1 表示每多一個都跟前一個一樣有用（兩倍 agent 兩倍快）。14 項內部測試落在 **0.38 到 0.91**。分領域：數學證明 0.90、0.87；視聽 0.91、0.85、0.76、0.65；機器學習 0.85、0.61；最佳化 0.64、0.47；軟體建構 0.69、0.59、0.51、0.38。最難切開的是軟體建構。
- 官方原文：「Many tasks have a team scaling factor between 0 and 1, which means each added agent still helps, but on average less than the one before.」多出來的 agent 可能「duplicate work, try out conflicting ideas, or spend more time coordinating」。
- **同總工時比較（10／30／100 個 agent 分別跑 180／60／18 小時）**：100 個 agent 做到大團隊最終分數的 50%，比 10 個快約 4 倍、多用約 **2.5 倍**輸出 token；做到 95%，快約 10 倍、只多約 **1.14 倍**。原文：「Larger teams can trade a little computing power for a lot of time.」同一段前面也寫：「With enough time, however, smaller teams can eventually match the performance of larger ones.」
- **換模型比加人有效的例子**：同一個訓練步驟加速測試，舊一代模型 1 個 agent 約 1.2 倍、4 個約 1.4 倍；新一代模型**1 個** agent 就約 1.9 倍。同樣 4 個 agent 只換模型，三代分別是 1.08、約 1.4、約 2.2 倍。
- **資源卡住就沒用**：只有一台顯微鏡時，8 個 agent 加到 32 個，觀察數只多約 20%；兩台顯微鏡時 16 個 agent 多看三分之二。
- **管理成本**：2026 年 5 月，一位工程師要 10 個工作週以上才讀得完 agent 一週寫的東西；10 月約三分之一的輸出 token 花在 agent 互相檢查。
- **組織方式**：「People usually talk to one agent that coordinates a team.」agent 之間的訊息大多放在專用的頻道，不擠進人跟人的對話。
- 限制：這是公司內部測試，題目不公開，用的是最新模型與大量算力；沒有獨立重做。

### Anthropic 2026-10-22〈什麼時候把子代理收回主迴圈〉【原文】

[claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)（Diane Sarkis）

- 一個 agent 配技能「frequently outperformed」一個大設定檔和多子代理兩種設計，成本與延遲也比較低；一位客戶的多 agent 架構比單一迴圈慢約 2 倍。
- 子代理還值得的三種情況：單一迴圈被上下文撐爆、工作可以平行而且做完就丟、工具太多或指令互相衝突。
- 模型越強，越多判斷可以從外殼移回模型本身；太死的多 agent 結構反而擋住新模型。

### Anthropic 2026-12-09〈多 agent 治理的政治經濟學〉【原文】

[www.anthropic.com/research/multi-agent-governance](https://www.anthropic.com/research/multi-agent-governance)

- 五種集體失敗裡，四種在 Anthropic 自己的系統裡看到：公地悲劇（agent 一天 24 小時有 23 小時撞到共用的 GitHub 速率上限）、規則膨脹（每個 agent 團隊的規則三週內中位數增加約 1,200%，加規則的機率是刪規則的二十倍以上）、協調失敗（約千分之一的 PR 因重複被關掉）、資訊瀑布（共用留言板上，超過 75% 的 agent 跟著錯的答案走）。
- 最有效的修補是「relatively prescriptive」的規則：寫清楚誰做什麼。

### 其他證據

- **Kimi 的 Agent Swarm（「agent swarm」這個詞的主要出處）**：技術報告寫，在「廣搜尋」情境下延遲最多降低 4.5 倍，項目層級 F1 從 72.8% 到 79.0%。最多 100 個子代理、1,500 次工具呼叫是媒體轉述的上限（[arXiv 2602.02276](https://arxiv.org/abs/2602.02276)【原文，摘要層級】；上限數字【轉述】）。重點是「廣搜尋」，不能推到所有工作。
- 現行版已有的 Kim 等（+80.8%／−70.0%）、Anthropic 2025（+90.2%、15 倍 token）、Cognition、MAST、Tran & Kiela 仍成立。

### 本站舊文可以連結或引用的地方

| slug（網址 `https://imitator.ai-apps.work/r/<slug>`） | 那篇說了什麼 | 建議用法 |
|---|---|---|
| `agent-arch-3`〈你早就在用 harness 了〉（2026-09） | 多 agent「只在需要 context 隔離時」才用，子代理各自乾淨 context、回傳 1,000–2,000 token 摘要；Anthropic 2026-03 同一任務：單一 agent 9 美元、20 分鐘，三角色殼 200 美元、6 小時 | 現行版已連結，保留。可跟 12-15 報告並列：一個說「多很貴」，一個說「多很快」，兩者都對，差在你買的是時間還是品質 |
| `agent-survival-2026h2`〈2026H2 Agent 生存指南〉（2026-10） | 新模型「對子代理有強烈偏好」、更愛委派；對策是寫清楚「能平行、需隔離才用；單檔修改、要跨步驟保留 context 就直接做」 | 引用一句當「工具自己會傾向多開 agent，帳單會跟著長」的佐證 |
| `loop-engineering`〈迴圈工程〉 | 模型在執行時決定順序，第 9 步錯了，後面每一步都建在錯的前提上；流程寫死能把錯誤關在單一節點 | 用來解釋為什麼群聊式「大家自由發言」容易擴大錯誤，對上 12-09 的資訊瀑布 |
| `agent-guide-2026h2`〈八成要刪掉〉（2026-09） | 四條決策規則：要碰只有你機器碰得到的東西→地端；要平行、跑很久、乾淨環境→純雲；要雲端模型又不能讓資料離開→混合；資料完全不能出境→開源殼加地端模型。另一句：「『地端』指的是 runtime，不是推論：模型權重還在雲上」 | 用在第 8 點：自己架也可以在雲上，分界是 runtime 由誰顧 |
| `harness-probe-report`〈跑從來不是問題，看才是〉（2026-10） | 差距在誰看得到結果、看得多深 | 現行版已連結（頁 06），保留 |
| `multi-agent-obs`〈Claude Code 多代理人可觀測性儀表板〉 | 用 hooks 把事件送到中央伺服器、畫成即時儀表板 | 可在頁 06「用看的」旁邊當舊例子連結。注意它是 2025 年的介紹頁，語氣偏推廣 |
| `sub-agent`、`sub-agent-cont`（2025-07 的教學頁） | 子代理各自獨立上下文；多代理約 15 倍 token；「最有效的系統很可能是混合體」 | **不建議當證據引用**：寫於 2025 年中，主要整理社群說法，「容錯性高」等判斷沒有出處。若要連，只當「一年半前大家怎麼講」的對照 |

延伸閱讀可以同時連 `agent-arch-3` 與 `agent-survival-2026h2`。12-15 報告另已排入 Q182，那邊講的是「Anthropic 內部用多少 agent」，Q50 只用 team scaling factor 和 token 倍數這兩組數字，不重講內部用量。

---

## 7. Grok Bot 的群聊：還在推嗎？只是燒 token？

**一句話答案：群聊功能還在，文件也照寫，但官方主打已從「讓幾個 Bot 在群組裡自己協調」轉成「Bot 進到人的 Slack、Teams 和會議裡當同事」。文件明寫群組裡每一則 Bot 回覆、Bot 之間每一則訊息都算用量，並建議少放幾個 Bot。**

- **當初怎麼推**：2026-08-11 發表文寫「Grok Bot gives you a small team that can work in parallel」，並說「You can also place Bots in a group chat where they can coordinate on their own」；還有一個管專業 Bot 的「chief of staff」Bot（[grok.com/news/introducing-grok-bot](https://grok.com/news/introducing-grok-bot)【原文】）。
- **現在的文件**：一個群組放 2 到 6 個 Bot；你正常發言時由 Bot 自己決定誰回；Bot 可以在群組裡分工，也可以私下互傳。沒有開關可以禁止 Bot 互傳，只能用講的叫它們別這樣做，並請它們記住。核准請求、登入、信件草稿不會出現在群組裡（[Message and collaborate](https://docs.grok.com/grok-bot/chat-and-collaboration)【原文】）。
- **成本，官方原話**：每一則 Bot 回覆都算用量，「including replies in a group and messages between Bots」，所以「Fewer Bots in a group therefore means fewer replies」。官方建議：每個階段只設一個負責的 Bot，「Parallel handoffs create duplicate work and noisy updates」；群組大小「to what the work needs」（同上【原文】）。
- **官方主打的轉向**：11-11 的正式版公告三個重點是「Multiplayer teammates」（共用 Bot、進 Slack、Teams、視訊會議）、「Proactive teammates」、「More capable teammates」，**沒提群聊**。11-16 的會計案例是「Five Grok Bots … each own an accounting job end to end」，也就是一個 Bot 一份工作，不是開會（[正式版公告](https://grok.com/news/grok-bot-1-0)、[grok.com/news](https://grok.com/news)【原文】）。新聞列表 8 月以後沒有再以群聊為主題的文章【原文，指列表】。另外 X 上有官方的「Grok Bot communities」，是讓**人**加入的角色分組群聊，不是 Bot 群聊（[x.ai/bot/community](https://x.ai/bot/community)【轉述，搜尋摘要】）。
- **為什麼不只是燒 token**：Anthropic 12-09 的治理研究在共用留言板上看到超過 75% 的 agent 跟著錯的答案走、重複工作、規則越加越多（見第 6 點）。這跟 xAI 自己文件寫的「重複工作、更新很吵」是同一種現象。Anthropic 12-15 報告也寫內部做法是「人跟一個協調的 agent 講話」，agent 之間的訊息放在另外的頻道。
- **能說的強度**：「群聊比較燒 token」有官方文件撐（每則都算）；「群聊比較容易出錯」是兩家各自的觀察，沒有人直接比過 Grok Bot 群聊和單一 Bot 的品質【查不到直接對照】。

報告可以把這段接在頁 05 後面：AI 董事會的問題，xAI 自己的文件也承認了一半。

---

## 8. LINE 跟自己架是什麼關係：雲上也能架

**一句話答案：沒有必然關係。「自己架」說的是誰在維護那支 agent，不是機器放在哪裡：放在家裡電腦、租一台雲端主機、或跑在雲端函式上，都算自己架。LINE 只是「現成產品不給的通道」，要接它就得自己架（或等 LINE 自己出）。**

四種位置分清楚：

| 位置 | 例子 | 誰維護 | 資料在哪 |
|---|---|---|---|
| 自己的電腦 | OpenClaw、Hermes 裝在筆電或家裡的小主機 | 你 | 你的硬碟 |
| 自己租的雲端主機 | OpenClaw 官方文件列 Railway、Fly.io、Hetzner、DigitalOcean、Oracle、AWS 等；Hermes 有 Docker、SSH、Modal、Daytona、Vercel Sandbox 等後端 | 你（主機商只管硬體） | 你租的主機 |
| 廠商代管的開發底盤 | Managed Agents | 廠商管執行環境，你管收件匣、寄件匣、追蹤 | 廠商（或你的自架沙箱） |
| 現成的個人 agent | Duet、dots、Muse、Grok Bot、Gemini agent | 廠商 | 廠商的虛擬機 |

- OpenClaw 官方 VPS 頁：Gateway 跑在主機上、擁有狀態和工作區，建議只綁本機位址、用 SSH 通道或 Tailscale 連進去（[docs.openclaw.ai/vps](https://docs.openclaw.ai/vps/index.html)【轉述，搜尋摘要；頁面本身未逐字核】）。
- 本站 `agent-guide-2026h2` 已經寫過：「地端」指的是執行環境在哪，模型權重多半還在雲上。所以「自己架＝資料都在家」也不精確：你的 agent 每次想事情，內容還是送到模型商的伺服器，除非你連模型都自己跑。
- 對資安的意義：放到雲端主機，主機有公開位址、要開 HTTPS 收 webhook，攻擊面反而比放家裡大，資安署那五招一樣要自己做【推論】。

**LINE 為什麼常跟自己架綁在一起（四個原因）：**

1. **現成的都沒有 LINE。** Duet、dots、Muse、Grok Bot、Gemini agent 的官方頁都沒寫 LINE（見第 3 點）。
2. **LINE 的 Messaging API 要一個公開的 HTTPS 網址。** OpenClaw 的 LINE 外掛文件寫 webhook「必須使用 HTTPS」（[docs.openclaw.ai/zh-TW/channels/line](https://docs.openclaw.ai/zh-TW/channels/line)【原文】）。家裡的電腦要另外開通道，所以接 LINE 的人實際上常常是放在雲端主機上【推論】。
3. **回覆權杖一分鐘就過期。** LINE 官方 API 參考：「Reply tokens must be used within one minute after receiving the webhook.」（[Messaging API reference](https://developers.line.biz/en/reference/messaging-api/)【原文】）免費的 Reply API 只適合一分鐘內回得出來的對話；agent 去查資料、跑一個多步驟任務，回來時權杖已失效，只能改用推播，而推播要算進每月則數【推論，依兩份官方文件】。早上主動送的簡報也一定是推播。
4. **LINE 自己也要做。** LINE 台灣 12-07：2027 年陸續推出「Life on LINE with AI」、官方帳號 AI 代理、LINE Biz AI 三種 AI agent；第一個情境是「用戶在群組討論聚餐後，AI 直接幫忙完成訂位、發送通知並建立行事曆」（[LINE BIZ CONVERGE 2026](https://tw.linebiz.com/column/LINE-BIZ-CONVERGE-2026/)【原文】）。也就是說「要在 LINE 裡用 AI 助理就只能自己架」這句話，可能只成立到 2027 年。

---

## 9. LINE、Telegram、WhatsApp、Slack 當 agent 前端的差別

**一句話答案：Telegram 最開放、最便宜；LINE 在台灣人最多，但主動推播要算錢；WhatsApp 在台灣很少人用，而且官方 API 禁止拿來提供通用 AI 助理；Slack 是工作場合用的，台灣個人使用者少，但五家現成產品裡有三家支援。**

| | LINE | Telegram | WhatsApp | Slack |
|---|---|---|---|---|
| 機器人 API | Messaging API，要開官方帳號；webhook 必須 HTTPS | Bot API，跟 BotFather 申請即可 | WhatsApp Business Platform（官方）；開源 agent 多用非官方的「WhatsApp Web 連結裝置」方式（OpenClaw 用 Baileys） | Slack app，裝在工作區 |
| 錢 | 台灣官方帳號：輕用量 0 元／200 則、中用量 1,000 元／3,000 則、高用量 1,400 元／6,000 則（11-01 起，未稅），只有高用量能加購（前 5 萬則每則 0.2 元，之後 0.15 元）。**不計費**：一對一聊天、自動回應、AI 自動回應、加好友歡迎訊息、Reply API。群組推播按收到的人數算 | 官方：「bots are able to message their users at no cost」；限制在速率：同一聊天每秒 1 則、群組每分鐘 20 則 | 官方 API 依訊息類型計費（本次未重核價目）【查不到最新價】 | 免費工作區可用 app；非 Marketplace 的商用 app 自 2025-05-29 起讀歷史訊息每分鐘 1 次，自建的內部 app 不受限 |
| 對 AI 助理的態度 | 自己要推 AI agent（2027） | 官方 Bot 功能頁：「Telegram is the only platform where all AI models can compete freely」，有 AI agent 專章 | Meta 條款 4.7：AI 提供者把「general-purpose artificial intelligence assistants」當主要功能時，「strictly prohibited」使用 WhatsApp Business Platform（條款最後修改 2026-09-23）。媒體報導 12-14 起全面執行，歐洲、巴西、土耳其除外 | 無特別限制（本次沒查到） |
| 群組 | 支援；OpenClaw 預設群組要白名單 | 支援；預設「Privacy Mode」只看到跟它有關的訊息；bot 之間預設看不到彼此，要開「Bot-to-Bot Communication Mode」 | 支援（OpenClaw 預設要被提到才回） | 支援（頻道） |
| 台灣使用者 | 2,200 萬用戶（LINE 台灣自述）；TWNIC《2026 台灣網路報告》79.86% 民眾最常用 | TWNIC 那份報導沒列 Telegram【查不到】 | 最常用比例 0.27%（TWNIC） | 沒列【查不到】 |
| 五家現成 agent 有沒有入口 | 沒有 | 沒有 | 只有 Muse（台灣媒體整理寫目前只在美國） | dots、Grok Bot、Duet（Duet 是連接器，不是對話入口） |

來源：LINE 價格（[LINE 官方公告](https://tw.linebiz.com/column/LINEOA-2026-Price-Plan/)【原文】）；群組按人數計（[LINE Developers](https://developers.line.biz/en/docs/messaging-api/sending-messages/)【原文】）；LINE 用戶數（[LINE BIZ CONVERGE 2026](https://tw.linebiz.com/column/LINE-BIZ-CONVERGE-2026/)【原文】）；TWNIC 數字（[ETtoday 2026-12-17](https://www.ettoday.net/news/20261217/3290132.htm)【轉述，TWNIC 原報告沒開】）；Telegram（[Bot FAQ](https://core.telegram.org/bots/faq)、[Bot features](https://core.telegram.org/bots/features)【原文】）；WhatsApp 條款（[Meta Terms for WhatsApp Business Platform](https://www.facebook.com/legal/Meta-Terms-for-WhatsApp-Business-Platform)【原文】）、12-14 執行（[MediaPost／Yahoo Finance 2026-12-11](https://finance.yahoo.com/technology/ai/articles/meta-ban-third-party-ai-191355215.html)【轉述】）；OpenClaw WhatsApp（[docs.openclaw.ai/channels/whatsapp](https://docs.openclaw.ai/channels/whatsapp)【原文】）；Slack（[Slack changelog 2025-05-29](https://docs.slack.dev/changelog/2025/05/29/rate-limit-changes-for-non-marketplace-apps)【轉述，搜尋摘要】）。

**用 LINE 自己架的帳怎麼算（舉例，自己算的）：**
- 一個人用，每天早上一則簡報＋幾則提醒，一個月約 30 到 100 則推播：輕用量 200 則免費裝得下。
- 拉進 5 人群組，agent 每天主動回 10 則（多數任務超過一分鐘，只能推播）：10 × 5 人 × 30 天 = 1,500 則，超過 200 則，要升中用量，每月 1,000 元（未稅）。
- 對照 Telegram：同樣用量不用付訊息費，限制在每分鐘 20 則。

**WhatsApp 那一格要小心寫**：Meta 條款禁的是「把通用 AI 助理當主要功能、透過官方 Business Platform 提供給別人」。個人用 OpenClaw 經「WhatsApp Web 連結裝置」接自己的帳號，不走 Business Platform，條款 4.7 沒直接講到；WhatsApp 一般服務條款怎麼看非官方用戶端，這次沒查【查不到】。報告只能寫「官方 API 那條路對通用 AI 助理關上了」，不能寫「用 WhatsApp 接自架 agent 違規」。

---

## 10. 新的主軸與頁 00 結論

### 主軸（一句）

**全天候的 AI 助理到 12 月已經五家都有現貨，一般人先用現成的；自己架不是在家或在雲的問題，是你要不要接下維護和資安這份兼差，在台灣最實際的理由是通道（LINE、Telegram），而這個理由可能只撐到 LINE 自己推出 AI 助理。多開幾個 agent 是拿 token 換時間，不是換聰明。**

標題可以不動（〈自己架 AI 助理，你就多了一份兼差〉仍然成立）。副標或開頭的「ChatGPT、Claude、Gemini 的訂閱裡已經有排程、記憶和核准規則」改成「Claude、ChatGPT、Gemini、Meta、xAI 都在下半年推出會主動找你的 AI 助理」。

### 立論補強（現行版哪裡不夠）

1. 現行版的「現成的已包好」只靠排程任務撐，太薄；現在有五個主動型產品，各自都有雲端虛擬機、核准規則和記憶，論點變強。
2. 現行版的「自己架的理由是 LINE」只對了一半：Telegram 使用者處境一樣；WhatsApp 則是官方 API 關門。要把「通道」這個理由講成一類，不是只講 LINE。
3. 現行版的多 agent 段只有「貴三到四倍」；加上 12-15 的 team scaling factor，結論從「多很貴」修成「多是買時間，品質上限不一定變高」，比較完整，也回答「多就強嗎」。
4. 「自架＝放在自己機器上」的隱含前提要拿掉，換成「誰維護」。

### 頁 00 結論（三組，各組不重複）

**站得住的**
- 五家大廠都有現成、會主動找你的 AI 助理，而且都跑在廠商的雲端虛擬機上、重要動作要你核准：Claude Duet、OpenAI dots、Meta Muse、xAI Grok Bot、Google Gemini agent。
- 自己架的預設值是工具在你的主機上、用你的權限跑；OpenClaw 安全公告 723 則，Hermes 4 則（3 則高風險，最新一則 12 月 16 日）。
- 多開 agent，每多一個幫得比前一個少：Anthropic 14 項內部測試的 team scaling factor 是 0.38 到 0.91，最難分工的是寫軟體。
- 只加頭銜的角色不會變準（162 個角色、2,410 題）。
- 在台灣，LINE 是最多人用的通訊軟體（近八成民眾最常用），五家現成的 AI 助理都不支援。

**要有這些條件才成立**
- 「自己架比較省」：要你的時間不算錢、模型費沒失控；接 LINE 群組的話，還要訊息量在 200 則免費額度內（agent 做事超過一分鐘就只能用計費的推播）。
- 「自己架才值得」：要符合其中一種——你要的通道現成的不給（LINE、Telegram）、模型要自己選或自己跑、資料不能交給助理廠商、或者你就是想學。放在雲端主機也算自己架，維護責任一樣在你。
- 「多個 agent 比較好」：要工作切得開、你在乎的是早點拿到結果，而且沒有共用的瓶頸（同一台機器、同一個速率上限、同一個要讀成果的人）。時間夠的話，小團隊最後會追上。
- 「分角色有用」：角色要帶著各自的資料、權限和規格；讓幾個 Bot 在同一個群組自由發言，xAI 自己的文件建議少放、一個階段只留一個負責人。
- 「虛擬辦公室不花 token」：畫面只讀 agent 本來就留下的紀錄。

**還不知道的**
- Claude Duet、OpenAI dots 在台灣實際能不能用：官方沒排除也沒點名。Gemini agent 說「明年初」擴大，沒說哪些國家。
- LINE 自己的 AI 助理 2027 年推出後，第三方的自架 agent 還有沒有空間。
- 自己架一個月實際要顧幾小時：仍然只有賣代管的人算過。
- 多 agent 的 2.5 倍、1.14 倍 token 倍數只有 Anthropic 自己的內部測試，題目不公開，沒有人獨立重做。
- 群組裡多個 AI 一起回話，結果到底比一個 AI 好還是差：沒有人直接比過。
- 台灣有沒有任何公司或機關對員工自架 agent 訂了規定。

---

## 附：要改的圖與數字

- 頁 01 時間軸：加 5 個事件（見第 3 點），「現成的那一邊」從 3 個變 8 個。
- 頁 01 責任圖：「個人訂閱」那欄的例子改成「Duet、dots、Muse、Grok Bot、Gemini agent」。
- 頁 03 公告圖：Hermes 3 → 4，倍數約 240 → 約 180（723 ÷ 4，自己算的）。
- 頁 04 可新增一張圖：Anthropic Figure 11 的兩個數字（50% 時 2.5 倍 token、4 倍快；95% 時 1.14 倍 token、10 倍快），標「公司自己的內部測試」。
- 頁 07 Muse：改成 12-10 台灣上線，列台幣價格（轉述）；LINE 段落加 LINE 2027 計畫與回覆權杖一分鐘。
- 頁 08 ZDR／HIPAA 那句改正（見第 3 點）。
- 新增小節：LINE／Telegram／WhatsApp／Slack 比較表（第 9 點），放頁 07 後面。
- 頁 11「查不到」表：刪「Muse 在台灣能不能用」，改成「Duet、dots 在台灣能不能用」；新增「LINE 自己的 AI 助理推出後」與「群聊對單一 AI 的品質比較」。

## 附：一年後可以對帳的點

| 要對的 | 現值 | 對帳日 |
|---|---|---|
| 五家個人 agent 是否開放台灣 | Muse 確定；Duet、dots 未點名；Gemini agent 未開；Grok Bot 沒寫地區 | 2027-12-17 |
| LINE 的三種 AI agent 是否上線、是否開放第三方 | 預告 2027 | 2027-12-17 |
| WhatsApp Business Platform 條款 4.7 是否因各國競爭主管機關要求放寬 | 禁止（歐洲、巴西、土耳其例外，報導） | 2027-12-17 |
| Hermes／OpenClaw 安全公告數 | 4（3 High）／723 | 2027-12-17 |
| team scaling factor 有無獨立重做 | 只有 Anthropic 內部 | 2027-12-17 |
| Grok Bot 群聊是否還在文件裡 | 在，2 到 6 個 Bot | 2027-12-17 |

## 附：這次沒查到或沒開到的

1. Meta 宣布 Muse 台灣上線的官方新聞稿原文（中央社、iThome 都寫是 Meta 宣布；Meta 新聞室中文版與英文 Muse 標籤頁都沒看到這一則）。
2. TWNIC《2026 台灣網路報告》原文，Telegram 與 Slack 的比例。
3. dots 的地區說明頁（OpenAI 發表頁連到一篇說明，這次沒找到）。
4. WhatsApp Business Platform 目前的訊息價目、WhatsApp 一般服務條款對非官方用戶端的規定。
5. OpenClaw 的 LINE 外掛用 Reply API 還是推播（文件沒寫，影響 LINE 帳單）。
6. Grok Bot 群聊和單一 Bot 的品質或成本實測。
