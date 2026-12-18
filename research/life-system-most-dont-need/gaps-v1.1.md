# Q161 v1.1 補充研究：Link 是不是虛擬卡、個人需不需要「紀錄系統」、旅遊手帳、個人 AI 小工具

查詢日 2026-12-18。對象報告：`Q161-report.raw.html`〈人生交給系統，每一代留下的都是少數〉（v1）。

標記：【原文】這次開過原始頁面；【轉述】只看到媒體、搜尋摘要或二手整理；【公司自己說的】數字出自公司本身；【推論】依來源推出；【查不到】找過沒有；【擋住】頁面有登入牆、驗證碼或 403，沒有繞過。

---

## 1. Stripe Link：是錢包，不是卡；虛擬卡只是它對某些商家的付法；台灣用不到

**一句話答案**：Link 是 Stripe 的「存好付款方式的錢包」，Muse 在不收 Link 的商家結帳時，Link 才替那一筆發一張一次性虛擬卡（或卡組織的代理人代碼）。所以「是虛擬卡的概念」只對一半。台灣兩邊都卡住：台灣不在 Link 代理人付款開放的國家名單裡，Stripe 也不收台灣註冊的商家。

### 1.1 Link 是什麼

| 來源 | 日期 | 寫了什麼 | 標記 |
|---|---|---|---|
| [Stripe Docs：Link](https://docs.stripe.com/payments/wallets/link) | 2026-12-18 查看 | Link 是「Stripe's digital wallet」，「securely saves and autofills customer address and payment details, with support for cards, US bank accounts, BNPLs」。付款方式類別寫 **Wallet**。消費者地區「Worldwide except India」；商家「With the exception of India, Stripe accounts worldwide can accept Link payments」 | 【原文】 |
| [Stripe 新聞稿：Stripe helps Meta Muse shop with Link](https://stripe.com/newsroom/news/stripe-helps-meta-muse-shop-with-link) | 2026-09-08 | Meta 把「Link's wallet for agents」接進 Muse。「US consumers can connect their Link accounts to Muse」。收 Link 的商家：Muse「can check out instantly using a US consumer's preferred payment method saved in Link」。其他商家：「Link issues Muse a single-use virtual card scoped to the approved purchase」。每筆「approve the transaction total directly in the chat interface」，「Muse never sees their underlying payment details」 | 【原文】 |
| [Stripe 部落格：Giving agents the ability to pay](https://stripe.com/blog/giving-agents-the-ability-to-pay) | 2026-04-29 | Link 給代理人的錢包建在新的「Issuing for agents」上；代理人可以拿到「one-time-use card」或「Shared Payment Token（SPT）」，背後是使用者存在 Link 裡的卡和銀行帳戶；每次都要本人審過才把憑證交給代理人；之後打算加消費上限、讓部分動作免核准。頁面沒寫開放國家 | 【原文】 |
| [TechCrunch 2026-04-30](https://techcrunch.com/2026/04/30/stripe-link-digital-wallet-ai-agents-shopping/) | 2026-04-30 | 同上；Link 有網頁、iOS、Android；沒寫國家，也沒寫使用者人數 | 【轉述】 |
| [GitHub stripe/link-cli](https://github.com/stripe/link-cli) | 2026-12-18 查看 | 代理人提出「spend request」，預設拿到的是卡號（PAN）：「either a network agentic token (Visa, Mastercard, or Amex) or a single-use virtual card」，可以在任何結帳頁用，包括不收 Link、不用 Stripe 的商家。SPT 給能直接收程式付款的商家。核准走手機推播，30 分鐘內要按；核准前沒有卡號 | 【原文】 |
| [Link 開發文件 Availability](https://docs.link.com/) | 2026-12-18 查看 | 「Agent payments are supported for users with Link accounts in the following geographies」：美洲 加拿大、墨西哥、美國；歐洲（只有 Private Preview）法、德、義、西、英；亞太 **澳洲、日本、新加坡**。「Your business and the sellers your customers buy from can be outside these countries.」**台灣不在名單上** | 【原文】 |
| [Link 客服：Link agent wallet](https://support.link.com/topics/link-agent-wallet) | 2026-12-18 查看 | 「Every transaction requires biometric approval of the spend amount before any money is spent.」沒寫國家 | 【原文】 |

整理（自己整理的）：

- Link 本體是錢包：你把卡存進去，在收 Link 的商家一鍵付。
- 「虛擬卡」是錢包對代理人的一種出法：代理人拿不到你的真卡號，每一筆拿一張只對那筆金額、那個商家有效的卡號，或卡組織發的代理人代碼。
- Muse 的兩條路因此是：商家收 Link → 直接扣你存在 Link 的付款方式；商家不收 → Link 發一次性卡號給 Muse。

### 1.2 台灣能不能用

| 角色 | 答案 | 依據 |
|---|---|---|
| 台灣消費者，讓 Muse 用 Link 付錢 | 不能。Stripe 寫只有美國消費者能把 Link 接到 Muse；Link 代理人付款的 11 國名單也沒有台灣 | Stripe 新聞稿【原文】、docs.link.com【原文】 |
| 台灣消費者，在海外 Stripe 商家用 Link 一般結帳 | 文件寫消費者地區「Worldwide except India」，照字面台灣人可以；註冊 Link 帳號時能不能用台灣手機號碼，這次**查不到**官方說法 | Stripe Docs【原文】；註冊條件【查不到】 |
| 台灣註冊的商家開 Stripe 帳號收款 | 不能。Stripe 全球開放名單 51 個國家／地區（含香港、日本、新加坡、馬來西亞、泰國、印尼），沒有台灣 | [stripe.com/global](https://stripe.com/global)【原文，2026-12-18 查看】；台灣開發者文章也寫「台灣不支援收款，若掛海外公司可用」（[iThome 鐵人賽](https://ithelp.ithome.com.tw/articles/10396944)【轉述】） |
| Muse 台灣 11 家夥伴（momo、PChome、蝦皮、長榮、KKday…） | 本地商家不可能是「收 Link 的 Stripe 商家」，除非走海外公司；Agoda、Klook 這類海外平台另當別論【推論】。台灣版目前直接付款沒開放，付錢那一步自己做（中央社、經理人、天下，已在 v1） | 【推論】 |

一個邊角：一次性卡號是 Stripe Issuing 發的卡，理論上可以刷台灣商家（對商家而言就是一張外國卡）。卡不是問題，卡住的是發卡那一端：只有名單上國家的 Link 帳號能叫 Link 發卡【推論】。

### 1.3 報告現在怎麼寫，哪裡要改

報告原句（頁 06 正文）：

> 購物有兩條路。一條是 Stripe 的 Link：在不直接支援 Link 的商家，它替每筆核准過的購買發一張一次性卡號，Muse 看不到你真正的卡號，每一筆的總金額都要你在對話裡核准。Stripe 的新聞稿寫明，目前只有美國消費者能把 Link 帳號接上 Muse（Stripe 新聞稿，已對過原文）。另一條是 Muse 用你存在憑證區的商家帳號登入，刷你存的卡（天下雜誌 2026-12-11，媒體整理）。

頁 06 圖表與表格：「每一筆交易的總金額（Stripe 寫的，目前只適用美國）」、「Link 一次性卡號｜只開放美國消費者｜已對過原文（Stripe）」。附錄：「Link｜只開放美國消費者；每筆金額在對話裡核准」。

問題：

1. **沒說 Link 是什麼**。讀者只看到「發一次性卡號」，自然讀成「Link＝虛擬卡」。編者的疑問就是從這裡來的。要先寫「Link 是 Stripe 的錢包，存你的卡」，再寫「在不收 Link 的商家，它才發一次性卡號」。
2. **漏了收 Link 商家那條**：那種商家是直接扣你存在 Link 的付款方式，不發新卡。新聞稿兩條都寫了，報告只轉了一條。
3. **「只開放美國消費者」的範圍要寫清楚**：新聞稿說的是「把 Link 接上 Muse」只限美國。Link 代理人錢包本身開放 11 國（其中 5 國是私人預覽），台灣不在內。這兩件事都讓台灣人用不到，但理由不同。
4. **台灣「直接付款還沒開放」可以補一個結構上的理由**：台灣不在 Link 代理人付款名單、Stripe 不收台灣註冊商家。Meta 台灣版之後要開付款，比較可能接本地卡組織或金流的路，不是 Link【推論；Meta 沒說會用哪條】。
5. 「Link 一次性卡號只開放美國消費者，已對過原文」這格的「已對過」只對得上「接 Muse 只限美國」，對不上「一次性卡號只限美國」。link-cli README 寫 Financial insights 只限美國，沒寫一次性卡號只限美國。

### 1.4 別家代理人在台灣怎麼付錢

| 路線 | 台灣現況 | 來源 | 標記 |
|---|---|---|---|
| Mastercard Agent Pay（每個代理人一組 Agentic Token） | 2026-03-26 萬事達卡與星展（台灣）完成台灣第一筆「經身分驗證的代理式 AI 交易」：在 AI 對話裡訂機場接送，用綁定的萬事達卡付款。報導寫 Agent Pay 2025 年在美國推出，2026 年陸續在澳、紐、新、馬、印、韓完成交易。**沒寫何時對一般持卡人開放** | [經濟日報 2026-03-26](https://udn.com/news/story/7239/9404852)；萬事達卡台灣新聞稿 [連結](https://www.mastercard.com/tw/zh/news-and-trends/press/2026/march/first-agentic-transaction-in-taiwan.html) | 經濟日報【轉述】；萬事達卡原稿【擋住，Access Denied】 |
| Visa Intelligent Commerce／Visa Agentic Ready | 2026-05-05 宣布台灣首波 9 家發卡行：國泰世華、中信、星展、玉山、北富銀、凱基、永豐、台新、聯邦。第一階段是讓銀行在受控環境測試 AI 代理發起的交易，**沒寫消費者何時能用** | [NOWnews 2026-05-05](https://www.nownews.com/news/6822397) | 【轉述】 |
| Visa × 台灣大 | 2026-06-16：myfone 網路門市當「全台首個 AI 代理商務消費場景」，推 Visa Intelligent Commerce 與 Trusted Agent Protocol；首波只限 Open Possible 聯名卡持卡人，「將開放」，沒有日期。報導提到 momo 只是介紹台灣大業務，沒說 momo 參與 | [工商時報 2026-06-16](https://www.ctee.com.tw/news/20260616701133-430201) | 【轉述】 |
| OpenAI Instant Checkout／Agentic Commerce Protocol（與 Stripe 合作） | 2025-09 上線時只限美國使用者、美國 Etsy 賣家；有報導說美國以外不會早於 2026。2026-12 是否擴及台灣，**查不到** | [OpenAI 公告](https://openai.com/index/buy-it-in-chatgpt/)（搜尋摘要）、[eWeek](https://www.eweek.com/fr/openai/news-buy-it-in-chatgpt/) | 【轉述】 |

**一句話**：台灣的代理人付款在卡組織那一端有進度（萬事達卡做完第一筆、Visa 九家銀行在測），但到 2026-12 都還在試點、限特定卡；Link 那條路台灣沒有開。

---

## 2. 缺的那個概念：個人需不需要一套「人生的紀錄系統」

**一句話答案**：公司需要紀錄系統，是因為很多人要對同一份正本負責；個人生活裡真正要「以這裡為準」的紀錄（錢、病歷、稅、證件），多半已經由銀行、健保署、國稅局替你保管。自己要維護的，是計畫、行程、回憶這些工作紙，它們不需要當正本，也不怕換工具【推論】。

### 2.1 企業的紀錄系統是什麼（已上線報告，只摘要）

〈工作比紀錄大〉（[線上](https://imitator.ai-apps.work/r/incumbents-are-coming)，本機 `archive/report/incumbents-are-coming.html`）：

- 紀錄系統（SoR）定義：「公司認定『以這裡為準』的那套系統」，例如 CRM、合約系統、工單系統。
- 四級梯子：I Retrieval（找、摘要）→ II Process（依規則執行）→ III Policy（把 playbook 套到灰色案例）→ IV Principal（策略判斷，圖上沒有任何大廠到這一級）。
- 主句：「顧客要完成的工作，始終比他們擁有的那份紀錄大」；「記得發生過，不代表學會怎麼做好」——memory 不告訴 agent 這次做得好不好。

拿來對照個人（自己整理的）：

| | 企業 SoR | 個人生活 |
|---|---|---|
| 誰維護 | 專職人員、會計、IT；有稽核、報稅的外部壓力 | 你自己一個人；沒有人查帳 |
| 為什麼要有正本 | 很多人、很多系統要對同一筆資料取得一致 | 多數資料只有你在看；需要一致的（稅、健保、銀行）已經在機構那裡 |
| 工具停了會怎樣 | 換系統是專案，有預算、有遷移 | 看匯出做得好不好；常常是自己默默放棄 |
| 對應到梯子 | 大廠在 I、II 級往上爬 | Muse 這類代理人在做 II 級（照你給的規則訂、買），IV 級（要不要去、花多少）還是你 |

### 2.2 個人的「正本」其實在機構手上

| 來源 | 日期 | 寫了什麼 | 標記 |
|---|---|---|---|
| [衛福部：健康存摺查詢突破 6 億次](https://mohw.gov.tw/cp-16-85958-1.html) | 2026-03-28 | 健保快易通「健康存摺」使用人數「已突破 1,248 萬人」，累計查詢「超過 6 億次」 | 【原文】 |
| 財政部綜所稅（媒體轉述） | 2025-06 | 113 年度截至 6-22 已申報 612 萬件，其中網路申報 537 萬件、稅額試算 72 萬件；另一則說手機報稅占網路申報約 42% | [中時新聞網](https://wantrich.chinatimes.com/news/20250623900601-420501) 等【轉述，財政部原稿沒開】 |

讀法【推論】：1,248 萬人會去看健保署替他存的病歷與用藥，報稅有一部分直接用國稅局的資料試算。個人的「正本」在別人那裡，你看的是抄本。這和 `ai-platform-2026-12`「抄本人手一份、正本只有一扇門」是同一個結構。

### 2.3 自己維護的那一份：花時間整理不一定有回報

| 來源 | 日期 | 寫了什麼 | 標記 |
|---|---|---|---|
| Whittaker 等，〈Am I wasting my time organizing email?〉CHI 2011（[ACM](https://dl.acm.org/doi/10.1145/1978942.1979457)） | 2011 | 345 位長期使用者、8.5 萬次找回舊信。報導引研究者原句：「Contrary to our expectations, high filers were no more successful at finding messages than low filers」；建資料夾的人找得略慢 | ACM 原文【擋住 403】；[iTnews 2011-05-25](https://www.itnews.com.au/news/ibm-says-email-filing-a-waste-of-time-258539)【轉述】 |
| Ferreira 等，〈How People Manage Knowledge in their "Second Brains"〉 | 2025-09（arXiv 2509.20187） | IBM 巴西研究院，7 位用 Obsidian 的研究員。主要發現：「participants' knowledge retrieval strategy influences how they build and maintain their content」。樣本小，量的是怎麼用，不是多少人放棄 | [arXiv](https://www.arxiv.org/pdf/2509.20187)【原文】 |
| 「82% 的人六個月內放棄 PKM 系統」 | — | 只在一篇沒具名來源的部落格出現 | 【查不到出處，不能用】 |
| Tiago Forte《Building a Second Brain》 | 2022-06-14 出版 | 第三方 PR 網站說賣 40 萬本、學員 2 至 2.5 萬人，沒寫出處 | [everything-pr](https://everything-pr.com/tiago-forte-productivity-educator)【轉述，未核實】；**採用後放棄率【查不到】** |

### 2.4 工具停了會怎樣

| 工具 | 日期 | 發生什麼 | 來源 | 標記 |
|---|---|---|---|---|
| Google Reader | 2013-03-13 宣布、07-01 關閉 | 理由是使用下滑；約四個月可用 Google Takeout 匯出訂閱 | [Tom's Hardware](https://www.tomshardware.com/news/Google-Reader-Shut-Down-July-Axed,21522.html)、[Engadget](https://www.engadget.com/2013/03/13/google-reader-shut-down-spring-cleaning/) | 【轉述】 |
| Mint（Intuit 記帳） | 2023-11 宣布、2024-03 停 | 2021 年約 360 萬活躍使用者；使用者被移到 Credit Karma，淨值功能搬過去，**預算功能沒有**：Credit Karma 寫「does not offer the ability to set monthly and category budgets」 | [Engadget 2023-12-08 更新](https://www.engadget.com/intuit-is-closing-down-mint-its-popular-free-budget-tracking-app-054145229.html) | 【原文（報導）】；360 萬引 Bloomberg【轉述】 |
| Pocket（Mozilla 稍後讀） | 2025-07-08 關閉 | 之後只能匯出；Mozilla 客服頁寫匯出到 2025-11-12 截止、資料排程永久刪除（原公告寫 10-08，後來延） | Mozilla 客服頁 [英文](https://support.mozilla.org/en-US/kb/future-of-pocket) | 英文頁【擋住，驗證碼】；日期依其他語系頁的搜尋摘要【轉述】 |
| Notion 匯出 | 現況 | Obsidian 官方匯入說明：「We recommend that you do not use Notion's Markdown export as it omits important data」；用 zip 匯入「Does not preserve Databases」，要走 API 才保得住資料庫 | [Obsidian Help](https://obsidian.md/help/import/notion) | 【原文】（競品的說法） |
| Anything（AI 做 App 平台） | 2026-12 宣布 | 已在 `ai-apps-more-made-few-paid` 頁 03：2027-01-04 停止代管、03-04 刪除沒匯出的專案 | 9to5Mac 2026-12-07 | 已在前篇 |
| Evernote | 已在 Q161 頁 01 | 不重講 | | |

讀法【推論】：工具停掉時，損失的不是資料本身（多半能匯出），是「結構」——資料庫關聯、預算分類、你花時間建的那一層。這正好是「把人生放進系統」最花時間的那部分。

### 2.5 和 Muse 的關係

v1 主軸是「這一代要你交帳號，不要你花時間建系統」。加上這一節後可以多說一句：代理人自己也在建一份關於你的紀錄（記憶、偏好、授權過的帳號）。照〈工作比紀錄大〉的說法，記住你上週訂過什麼不等於知道這次做得好不好【推論】。這份紀錄搬不搬得走，Meta 沒公開說明【查不到】。

---

## 3. 台灣的旅遊手帳：Excel → Notion 範本 → 自己用 AI 生一個網頁

**一句話答案**：三個階段各有可以引用的例子，但「台灣人在 Threads 上一路從 Excel、Notion 換到 AI 寫的 App」這條演進沒有任何數字；Threads 本身有登入牆，讀不到。

| 階段 | 證據 | 來源 | 標記 |
|---|---|---|---|
| Excel／Google 試算表 | 台灣旅遊網站整理工具比較，寫「知名創作者與許多自助旅行老手不約而同地給出同一個答案：Excel / Google 試算表」；理由是彈性、跨裝置共享、公式算預算與匯率 | [UPtoGo 旅行行程表](https://uptogo.com.tw/旅遊/旅行行程表/) | 【轉述，搜尋摘要】 |
| Notion 範本 | Notion 官方範本庫（繁中頁）「旅行規劃範本」956 個，「旅行範本」1,186 個；同頁有中文範本如「獨旅範本（大阪為例）」。同一篇 UPtoGo 說 Notion 學習曲線陡、出國時靠網路 | [Notion 旅行規劃範本](https://www.notion.com/zh-tw/templates/category/travel-planner)、[旅行範本](https://www.notion.com/zh-tw/templates/category/travel) | 範本數【原文，2026-12-18 查看】；台灣作者占多少【查不到】 |
| 專用 App | Funliday（台灣團隊）媒體頁：350 萬 MAU（「平台整體歷史最高」，沒寫是全球還台灣）、App 累積下載 400 萬（標「台灣」） | [Funliday 媒體頁](https://www.funliday.com/tw/press) | 【公司自己說的】 |
| 用 AI 生一個自己的手帳網頁 | 〈自由行手帳交給 Claude 做！不寫程式生出福岡 6 天 5 夜網頁〉：用 Claude 免費版 Artifacts、中文提示詞，要「日系旅遊手帳」風格；做出日期切換、景點時間軸、交通指引、航班卡片、天氣穿搭、行前清單、日圓記帳換算台幣、緊急電話，可下載單一 HTML。原始來源《數位時代》，LINE TODAY 轉載，頁面顯示 11 月 21 日、沒寫年份，頁尾註明「初稿為 AI 編撰」 | [LINE TODAY](https://today.line.me/tw/v3/article/l2LBvQk) | 【轉述】；《數位時代》原文沒找到 |
| AI 行程工具反向接回 App | Funliday 2026 年有 AI 功能、把 ChatGPT 行程轉成地圖行程（搜尋摘要）；台灣虎航活動頁導入 AI 行程規劃工具（媒體頁） | Funliday 媒體頁 | 【轉述】 |
| Threads 上的分享 | 用 Playwright 開 Threads 搜尋「旅遊手帳 AI」和 #旅遊手帳，未登入顯示「No results」並要求登入 | threads.com | 【擋住，登入牆】 |
| 調查數字（多少人用哪種工具做行程） | 沒找到台灣的問卷 | — | 【查不到】 |

讀法【推論】：

- 旅遊手帳是**一趟旅行用一次**的東西。用「留存率」量它不對，它本來就該在回國後停用。這跟 Evernote、Notion 的「人生系統」不同，也跟企業 SoR 不同：它比較像專案的工作紙。
- 從 Excel 到 Notion 到 AI 網頁，變的是「排版和手機上好不好看」，不變的是內容要自己決定（去哪、幾點、花多少）。這和頁 02「有用的是把下一步寫具體」一致。
- AI 生的手帳網頁是單一 HTML、不收別人個資、不接金流，正好落在 `ai-built-it-few-users` 第一階「自己用，一套方法大致夠」。

---

## 4. 個人寫的 AI 小 App 有沒有用、需不需要

**一句話答案**：已上線的三篇講過「做得出來、賣不出去、自己用要看條件」；這裡要補的是「家常菜」那一派的說法——只給幾個人用、不打算長大的軟體，本來就不該用留存和營收量。它撐多久仍然沒有人量過。

### 4.1 已上線報告（只連結，不重講）

| 報告 | 和這題有關的那一句 |
|---|---|
| [〈寫 App 變便宜了，賣給第二家店沒有變容易〉](https://imitator.ai-apps.work/r/app-cheap-second-shop-hard)（Q69） | AI 補上的是寫，賣沒有資料顯示變便宜（企業／商業那一側） |
| [〈自己用別拿時薪算，拿去賣一年後月收中位數 72 美元〉](https://imitator.ai-apps.work/r/ai-apps-more-made-few-paid)（Q131） | 「自己寫來自己用划算」要三個條件：那段時間本來不賺錢、AI 月費本來就在付、不收別人個資不接金流。個人自用工具能撐多久「沒有人量過」；Zapier 調查外行上班族 54% 說做的工作工具大多還在用；展示站作品放超過一年 17.6% 連不上；已引 Kevin Roose「software for one」 |
| [〈AI 幫你做出來了，一開始很順是因為人還少〉](https://imitator.ai-apps.work/r/ai-built-it-few-users)（Q24） | 三階：自己用→團隊內→對外收個資或金流；第一階「一套方法大致夠」；不分階的是用量計費要設上限 |

編者說的「一個是企業一個是個人」：Q69 是商業那一側，Q131、Q24 是個人那一側；`incumbents-are-coming` 是企業紀錄系統。Q161 補上的是「個人的紀錄」這一格，前面沒有一篇正面講。

### 4.2 「家常菜軟體」的說法（新增）

| 來源 | 日期 | 寫了什麼 | 標記 |
|---|---|---|---|
| Robin Sloan〈An app can be a home-cooked meal〉 | 2020-02 | 替家人做的傳訊 App BoopSnoop，約一週做完，後端是一個 S3 bucket 加幾個 Lambda；四個人、三個時區，上線後一直是四個每日使用者、「zero churn」；自稱「the programming equivalent of a home cook」；App「won't change unless we want it to change」 | [robinsloan.com](https://www.robinsloan.com/notes/home-cooked-app/)【原文】 |
| Clay Shirky〈Situated Software〉 | 2004-03-30 | 「designed for use by a specific social group, rather than for a generic set of 'users'」，對照追求規模的「Web School」 | [gwern.net 存檔](https://www.gwern.net/doc/technology/2004-03-30-shirky-situatedsoftware.html)【原文（存檔）】 |
| Maggie Appleton〈Home-Cooked Software and Barefoot Developers〉 | 2024-05（Local-first Conference 演講） | 預測語言模型會帶來給小社群用的在地軟體，做的人是會用 Notion、Airtable 但不碰命令列的「barefoot developers」；她自己說主張「slightly bold」。頁面幾乎沒談誰修 bug、誰維護 | [maggieappleton.com](https://maggieappleton.com/home-cooked-software)【原文】；是預測，不是發現 |
| 個人自用工具的留存調查 | — | 沒有 | 【查不到】（同 Q131 結論） |

讀法【推論】：

- 「有沒有用」的量法要換。Sloan 的 App 四個人用、零流失，用 App Store 的眼光是失敗，用家人的眼光是成功。旅遊手帳網頁同理：一趟旅行、四個旅伴，用完就收。
- 「需不需要」回到 Q131 的三個條件，再加一個這篇的：它要不要當正本。只當工作紙（行程、清單、記帳草稿），壞了重做一個成本低；要當正本（家裡的保單、病歷、稅），那份正本多半已經在機構手上，自己做一個小 App 去存，等於多一份要維護的抄本。
- 證據上限：除了 Sloan 的一家四口，沒有任何個人工具壽命的資料。

---

## 5. 修改建議：主軸、頁 00 結論、新材料放哪

### 5.1 立論檢查（現在的主軸夠不夠）

v1 主軸：「每一代把生活放進系統的工具都是很多人試、少數人留下；AI 代理人把門檻從花時間經營換成交出帳號和授權；邀請碼熱度不等於需要，台灣沒有特別焦慮。」

缺口：

1. **沒有回答「需不需要」的前提**——個人到底需不需要一套像企業 SoR 的東西。v1 只量了「留不留得下」，留下的少可以有兩種解釋：工具不好用，或本來就不需要那麼多。第 2 節的材料讓第二種解釋有依據（正本在機構、整理不一定有回報、工作紙本來就短命）。
2. **「留下的是少數」對旅遊手帳、家常菜軟體不適用**，它們本來就設計成短命或小眾。不補的話，主軸會把「用完就收」也算成失敗。
3. **Link 段落有事實層的不精確**（第 1.3 節），要改。

建議主軸改為（草案）：

> 公司需要紀錄系統，因為很多人要對同一份正本負責；個人生活裡要當正本的錢、病歷、稅，多半已經由銀行、健保署、國稅局保管，自己整理的是行程、計畫這些用完就收的工作紙。所以每一代「人生系統」都是很多人試、少數人留下，留下的是真的有東西要長期管的人。AI 代理人不要你建系統，要你交帳號；在台灣，付錢那一步目前連金流的路都還沒接上。

### 5.2 頁 00 結論三組（草案，各組不重複）

**站得住的**

- 歷代「人生系統」都是很多人註冊、少數人留下（Evernote、生產力訂閱、ChatGPT agent，頁 01、04）。【沿用】
- 個人要當正本的紀錄多半在機構手上：健康存摺 1,248 萬人在用（衛福部 2026-03）。【新增，頁 02 新段】
- 工具停掉時丟的是結構，不是資料：Mint 停掉後預算功能沒有跟著搬，Notion 的 Markdown 匯出會漏資料庫。【新增】
- Muse 下載快、留下少：隔天 73%、第 14 天 22.5%（頁 03）。【沿用】
- 台灣擔心跟不上 AI 的是少數，用過 AI 代理人的約每 15 人 1 個（頁 05）。【沿用，合併兩句】
- 台灣用 Muse 還不能讓它付錢，Link 代理人付款的開放名單沒有台灣，Stripe 也不收台灣商家（頁 06）。【新增，取代 v1「要的是帳號不是時間」那句裡的付款部分】

**要有這些條件才成立**

- 「Muse 留得住人」要廣告和送額度退場後數字還在（頁 03）。【沿用】
- 「交給 AI 代理人省時間」要固定、重複、出錯代價低的雜事（頁 07）。【沿用】
- 「自己用 AI 做小 App 有用」要它只當工作紙、不當正本，不收別人個資、不接金流；拿留存和營收量它是量錯對象（頁 07 新段，連 Q131、Q24）。【新增】
- 「把生活系統化有用」要把下一步寫具體；用 Excel、Notion 還是 AI 網頁不是重點（頁 02）。【沿用，加入旅遊手帳例子】
- 「台灣大家都在搶」要扣掉邀請碼獎勵（頁 05）。【沿用】
- 「付錢的是公司」要 Notion 的多人協作多半是公司團隊，推論（頁 01）。【沿用】
- 「交出個資很危險」要分清楚授權範圍和交易責任（頁 06）。【沿用】

**還不知道的**

- Muse 在台灣的下載與每日使用；每月活躍與付費人數。【沿用，合併】
- AI 代理人在生活事務上省多少時間。【沿用】
- 個人自用的小工具、AI 生的手帳網頁能用多久；台灣有多少人從 Excel、Notion 換到 AI 做的工具。【新增】
- 台灣卡組織的代理人付款（萬事達卡、Visa）何時對一般持卡人開放，Muse 台灣版付款會接哪一條。【新增，取代 v1「何時開放代付款」】
- Muse 替你記下的偏好與授權紀錄能不能匯出。【新增】
- Evernote 現在多少人在用；台灣手帳市場大小。【沿用】

### 5.3 新材料放哪

| 新材料 | 放哪 | 做法 |
|---|---|---|
| Link 是錢包、兩條付法、11 國名單、Stripe 不收台灣商家 | 頁 06「購物有兩條路」那段，和圖表、查證表、附錄 | 改寫那段；查證表「Link 一次性卡號｜只開放美國消費者」拆成兩列：「Link 接 Muse｜只限美國消費者」「Link 代理人付款｜11 國，沒有台灣」 |
| 卡組織在台灣的代理人付款進度 | 頁 06 末「台灣版」小節，一段；附錄加三列 | 只寫進度與「沒寫何時開放」，不評比 |
| 企業 SoR 對照個人、正本在機構手上、整理不一定有回報、工具停掉丟結構 | 頁 01 前新增一頁，或併入頁 02 前半（建議新頁「公司為什麼需要紀錄系統，個人為什麼多半不用」），連 `incumbents-are-coming`、`ai-platform-2026-12` | 企業端只摘兩句＋連結，不重講梯子 |
| 旅遊手帳三階段、福岡 AI 手帳案例、Notion 956 個範本、Funliday | 頁 02「紙本和計畫」後半 | 當「寫具體用哪種工具都行」的台灣例子；Threads 標登入牆 |
| 家常菜軟體、Sloan、Shirky、Appleton | 頁 07「條件是什麼」後加一段；頁 09 反方加一條「少數人用不代表沒用，有些工具本來就只給幾個人用」 | Q131、Q24 用一句加連結，不重講數字 |
| 查不到的 | 頁 10 加四格：Link 台灣手機能否註冊；個人工具壽命；台灣行程工具使用調查；Muse 記憶能否匯出 | |
| 延伸閱讀 | 加 `incumbents-are-coming`、`ai-apps-more-made-few-paid`、`ai-built-it-few-users` | |

---

## 查詢紀錄（擋住與查不到）

- 擋住：萬事達卡台灣新聞稿（Access Denied）、ACM 論文頁（403）、Mozilla Pocket 英文客服頁（驗證碼）、Threads 搜尋與標籤頁（登入牆）。都沒有繞過。
- 查不到：Link 消費者帳號能否用台灣手機註冊；《數位時代》福岡手帳原文與年份；台灣行程工具使用調查；PKM／第二大腦放棄率的可靠數字；Notion 台灣使用者數；個人自用工具留存；OpenAI Instant Checkout 2026-12 是否擴及台灣。
