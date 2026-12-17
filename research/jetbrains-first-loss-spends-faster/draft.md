# Q140 · 〈JetBrains 一邊漲價一邊請人自願離職：IDE 還有人付錢嗎？AI 代理人搶走的是哪一段錢？〉

- 題庫編號：Q140　類別：AI／工作（開發工具產業）
- 研究日期：2026-12-15（下文「查詢日」皆為此日）
- 驗證標記：**【原文】** 已開原始頁面核對；**【轉述】** 只看到二手整理，精煉成報告前要再開原文；**【未核】** 數字還沒對到原始來源
- 結論：**建議做成報告**。JetBrains 的財報、官方公告、兩份大型開發者調查、微軟法說逐字稿都打得開，正反兩面都有 A 級數字，而且「虧損」的真正原因（匯損）跟流行說法不一樣，有反直覺的點可講。
- 利益揭露：本節目使用 Claude（Anthropic）。Claude Code 是本題討論的代理人工具之一，和 JetBrains、Cursor、GitHub Copilot、OpenAI Codex 是競爭關係。下文引用 Anthropic 的數字一律跟其他家用同一標準處理，引用 JetBrains 調查中「Claude Code 第一」的結果時，也同時列出 JetBrains 自己是 Cursor、Copilot 的競爭者、調查有自家偏誤的問題。

---

## 要回答的一個問題

寫程式的人都開始叫 AI 代理人寫了，那賣寫程式軟體（IDE）的公司還收得到錢嗎？

副問題：
1. JetBrains 12 月這兩件事（漲價、自願離職）原文到底說了什麼？「首度虧損」是真的嗎、虧在哪裡？
2. IDE 還有多少人在用、在付錢？開發者調查怎麼說？
3. 錢流到哪裡去了：Cursor、GitHub Copilot、Claude Code、Codex 各收多少、怎麼收？
4. 「IDE 已死」這個說法哪裡對、哪裡不對？JetBrains 的 Air 押的是什麼？
5. 台灣的開發者和公司在這波裡站在哪裡？

## 一段話答案

一般人的直覺是：大家改用 AI 代理人寫程式，IDE 公司的生意就塌了，JetBrains 虧錢、裁員就是證明。數字只支持一半。JetBrains 主要銷售公司 2025 年營收仍成長約 6%，預收的訂閱款還多了約三成，帳面虧損主要來自捷克克朗升值造成的約 15 億克朗匯損，營運上仍賺錢；但營業利益一年掉了六成多，同一段時間代理人工具的收入是以「幾個月翻倍」的速度在長。所以目前的答案是：IDE 的授權費還在付，沒有消失，但它從「開發者預算的主菜」變成「一張不再成長的固定帳單」；新增的錢幾乎都流向按用量計費的代理人和模型（連 JetBrains 自己 2026 上半年的 AI 支出都長了約 10 倍）。JetBrains 縮編、漲價、做 Air，是在賭「代理人越多，越需要一個看得懂、驗得了、管得住的地方」；這個賭注成不成，2027 年底前看不出來。

## 數據

> 每一條附來源、資料期間、查詢日（皆 2026-12-15）。不同版本的數字並列，寫明差在哪。

| 事實／數字 | 資料期間 | 來源 | 驗證 |
|---|---|---|---|
| JetBrains 12/1 宣布「Voluntary Departure and Support Programme」，符合資格員工可領資遣自願離職；CEO 原話「We'll have a smaller team overall and move people between initiatives」（整體團隊會變小，人會在不同計畫間調動）；未公布人數 | 2026-12-01 | Kirill Skrygan〈JetBrains at 26: Our Priorities〉https://blog.jetbrains.com/blog/2026/12/01/jetbrains-at-26-our-priorities/（網頁回 403，經官方 RSS https://blog.jetbrains.com/blog/feed/ 讀全文） | 【原文】 |
| 同文：「AI is changing how software is developed and what customers need from JetBrains」；IDE、Air、Kotlin 持續開發，既有合約照履行 | 2026-12-01 | 同上 | 【原文】 |
| 漲價公告：2027-02-01 起 IDE、.NET 工具、dotUltimate、All Products Pack 訂閱漲價；理由是成本（含基礎設施與服務）與通膨；2/1 前續約可鎖舊價，最長三年 | 2026-11-30 公告 | https://blog.jetbrains.com/blog/2026/11/30/jetbrains-subscription-prices-will-increase-on-february-1-2027/（經 RSS） | 【原文】 |
| IntelliJ IDEA Ultimate 企業版每人每年 719 → 785 美元（約 +9%）；All Products Pack 企業版 979 → 1,069 美元（約 +9%） | 2027-02-01 生效 | https://www.jetbrains.com/idea/buy/（頁面切換「New pricing from Feb 1, 2027」讀取） | 【原文】 |
| 前一次漲價：2025-10-01 生效，IntelliJ IDEA 從 599 → 719 美元（約 +20%） | 2025-07-31 公告 | JetBrains 部落格 2025-07-31 公告；599/719 數字來自經銷商整理 | 【轉述】 |
| JetBrains s.r.o.（捷克，集團主要銷售公司）2025 年營收 160.08 億克朗，2024 年 150.65 億，+6.3% | 2025 曆年 | 捷克商業登記 Sbírka listin，C 86211/SL49，〈JBCZ_Zaverka 2025_CZE.pdf〉損益表第 01 行，https://or.justice.cz/ias/ui/vypis-sl-firma?subjektId=540142 | 【原文】 |
| 同公司 2025 營業利益 7.51 億克朗（2024：20.42 億，約 -63%）；財務損益 -10.75 億（2024：+9.41 億）；稅後淨損 3.15 億克朗（2024：淨利 24.79 億） | 2025 曆年 | 同上，損益表第 30、48、55 行 | 【原文】 |
| 附註 14 原文：「Výsledek hospodaření běžného období byl významně ovlivněn kurzovými ztrátami (1,516,003 tis. Kč) v důsledku posilování české koruny vůči hlavním cizím měnám」（本期損益受約 15.16 億克朗匯損顯著影響，原因是克朗對主要外幣升值）；所得稅附註亦稱虧損「主要受特殊匯率因素影響」 | 2025 曆年 | 同上，附註 14、所得稅附註 | 【原文】 |
| 預收收入（Výnosy příštích období，負債端遞延收入）117 億克朗，前一年 88.8 億，+32% | 2025-12-31 | 同上，資產負債表第 143 行 | 【原文】（解讀：有一部分可能是 2025-10 漲價前客戶提前多年續約，財報沒拆，屬推論） |
| 服務費用 142.8 億克朗（+17%），其中顧問費 6.0 億（前年 1.2 億）、行銷 21.5 億（+25%）、「其他服務」49.4 億（+65%）；向集團公司購買的軟體開發費 32.2 億（-24%） | 2025 曆年 | 同上，附註 19 | 【原文】 |
| 捷克公司平均員工 184 人（前年 168）；集團官網寫「2,600+ employees worldwide」、「12.5M+ recurring active users」 | 2025；官網查詢日 | 財報附註 21；https://www.jetbrains.com/company/ | 【原文】 |
| 「JetBrains 首度虧損」說法的出處：Helgi Library 整理的捷克法定財報，追溯到 2005 年 | 2005–2025 | https://www.helgilibrary.com/companies/jetbrains（Cloudflare 驗證頁擋住，未開）；Crowley Experiment、Conrad Report 轉述 | 【轉述】（2005–2023 是否全部獲利未逐年核；2023 年淨利 38.56 億、2024 年 24.79 億已在 2025 年報中看到） |
| 換算美元：2025 年營收約 7–8 億美元、淨損約 1,500 萬美元 | 2025 | 依財報內年底匯率（約 20.6 克朗兌 1 美元）與全年均價粗估 | 推論（換算，非來源數字） |
| JetBrains 2026 上半年自家 AI 支出「roughly tenfold」（約 10 倍）；Air Governance 管理公司內約 2,300 人的代理人用量 | 2026H1 | 〈Air Governance〉2026-10-22 https://blog.jetbrains.com/blog/2026/10/22/air-governance-manage-ai-agents-access-and-spend-throughout-your-organization/（經 RSS） | 【原文】 |
| Air Governance 商業版每位有 AI 權限的開發者每月 20 美元，AI 額度另購；支援 Claude Agent、Codex、Gemini CLI、Junie 等 | 2026-10-22 起 | 同上 | 【原文】 |
| JetBrains 調查：90% 專業開發者每週在工作中用 AI 代理人，68% 每天用 | 2026-05～07，>15,000 名專業開發者 | JetBrains Research〈AI Coding Agents: Adoption Trends〉https://blog.jetbrains.com/research/2026/08/ai-coding-agent-adoption-2026/ | 【原文】 |
| 同調查工作中使用率：Claude Code 39%（2026-01 為 18%）、GitHub Copilot 21%（一年前 29%）、Codex 16%（1 月 3%）、Cursor 12%（1 月 18%）、OpenCode 7%、Antigravity 6%、JetBrains AI／Junie 約 9%；Copilot 使用者有 39% 在 JetBrains IDE 裡用 | 2026-05～07 | 同上；1 月數字見 https://blog.jetbrains.com/research/2026/04/which-ai-coding-tools-do-developers-actually-use-at-work/ | 【原文】（JetBrains 是 Cursor、Copilot 的競爭者；調查已用非品牌廣告招募並把 JetBrains 使用者權重降 10%，偏誤仍可能存在） |
| 同調查：開發者自報平均約 47% 程式碼「完全由代理人寫」；超過 80% 由代理人寫的約 22% | 2026-05～07 | https://blog.jetbrains.com/research/2026/08/how-much-code-do-developers-really-let-agents-write/（經 RSS） | 【原文】（自報、分組區間取中點） |
| Stack Overflow 2026 調查：過去一年常用的 IDE，VS Code 70.9%、Notepad++ 27.8%、Visual Studio 27.6%、Vim 27.2%、IntelliJ IDEA 24.3%、Cursor 14.9%、Zed 11.4%、Windsurf 3.2% | 2026-06-23～08-05，IDE 題 n=13,193 | https://survey.stackoverflow.co/2026/technology/data | 【原文】 |
| 同調查：76.5% 受訪者「用 IDE 寫程式或操作代理人工具」；用 coding agent 的人裡 Claude Code 66%、GitHub Copilot 59% | 同上，總有效樣本 30,903 | https://survey.stackoverflow.co/2026/technology ；https://survey.stackoverflow.co/2026/ai | 【原文】 |
| 微軟：GitHub Copilot「now has 50 million users」；GitHub 上三分之一 PR 有代理人參與；6 月改成按用量計費 | FY26 Q4 法說，2026-07-29 | https://www.microsoft.com/en-us/investor/events/fy-2026/earnings-fy-2026-q4 | 【原文】（「users」未定義，含免費版） |
| 微軟：付費 Copilot 訂閱「over 4.7 million」，年增 75% | FY26 Q2 法說，2026-01-28 | https://www.microsoft.com/en-us/investor/events/fy-2026/earnings-fy-2026-q2 | 【原文】（之後沒有再公布付費數） |
| 微軟：GitHub 代理人功能的額度消耗在改按用量計費後「more than doubled」 | FY27 Q1 法說，2026-10 | https://www.microsoft.com/en-us/investor/events/fy-2027/earnings-fy-2027-q1 | 【原文】 |
| Anthropic：Claude Code 年化營收（run-rate）「over $2.5 billion」，2026 年初以來翻倍以上；Claude Code 企業訂閱 2026 年以來成長為 4 倍 | 2026-02-12 | https://www.anthropic.com/news/anthropic-raises-30-billion-series-g-funding-380-billion-post-money-valuation | 【原文】（之後未公布 Claude Code 單獨數字） |
| Cursor（Anysphere）年化營收：2025-06 約 5 億、2026-04/05 約 30 億、2026-06 約 40 億美元（6 月的數字來自「知情人士」） | 2025–2026 | Wikipedia（引 Bloomberg）、Dealroom 等 | 【轉述】【未核】 |
| SpaceX 以約 600 億美元全股票收購 Anysphere，2026-08-14 完成；Cursor app 2026-11-30 改名 Grok Build | 2026 | Wikipedia（引 SEC 8-K、Bloomberg Law、Engadget） | 【轉述】（8-K 未開） |
| OpenAI Codex 每週活躍使用者超過 500 萬 | 2026-06 | Constellation Research 等轉述 OpenAI 說法 | 【轉述】【未核】 |
| Stack Overflow 每月新問題數（API 計，已刪除的不算）：2014-03 約 20.7 萬、2022-11 約 10.9 萬、2024-11 約 2.1 萬、2025-11 約 5,300、2026-11 約 730 | 各月 | Stack Exchange API `/2.3/questions?filter=total`（查詢日自行呼叫） | 【原文】（近月會隨刪除與審核變動，只看量級） |

圖的建議（精煉時畫）：
1. JetBrains 捷克公司 2024→2025「營收→營業利益→匯損→淨損」瀑布圖：讓聽眾看到虧損是從哪一格掉下去的。
2. JetBrains 調查 2026-01 對 2026-05～07 工作中使用率斜線圖：Claude Code、Copilot、Codex、Cursor、JetBrains AI 五條線。
3. 一張「開發者一年的工具帳單」示意：IDE 授權（固定，每年 719→785 美元）對上代理人（按月訂閱＋按用量），標出哪一段在長。

### 台灣這一格

- **公司端**：iThome《2026 CIO & CISO 大調查》（2026-05-15，王宏仁）：32% 的台灣大型企業今年要採用「AI 增強軟體工程」，GenAI 領先企業高達 57%；代理式 AI 採用率從 17% 升到 32%。https://www.ithome.com.tw/news/175863 【原文】（只看到新聞稿，完整報告的樣本數與題目定義未看到；題目問的是「計畫採用」，不是已購買授權）
- **開發者個人用哪個 IDE、哪個代理人**：沒找到台灣單獨的公開數字。找過：iThome、iT 邦幫忙（只有一篇部落格宣稱 65% 採用率但無原始連結，不採用）、JetBrains 調查文章（只拆到中國、日本、韓國，東亞代理人比例約是歐洲兩倍，沒拆台灣）、Stack Overflow 調查網頁（有國別欄位但網頁介面沒有台灣切片）。推論：Stack Overflow 與 JetBrains 都公開原始資料，可自己篩台灣樣本，但台灣樣本量估計只有幾十到一兩百份，誤差大，只能當參考。
- **價格**：JetBrains 對台灣顯示美元定價，2/1 漲價同樣適用；台灣公司多半透過經銷商買授權，公司是否續約到 2/1 前鎖價、改買 Copilot／Claude 企業方案，沒找到調查。

## 大家怎麼說（溫度計）

1. **「JetBrains 把自己 Kodak 掉了」**：Geoffrey Huntley〈to Kodak yourself out of business〉，ghuntley.com/kodak，2026-10-08。原話：「They essentially Kodaked themselves.」（他們基本上把自己變成了柯達。）、「JetBrains could only see the world through the lens of the IDE」（JetBrains 只會透過 IDE 的鏡片看世界）、「IDEs were dead and we needed better tools.」（IDE 已經死了，我們需要更好的工具。）他說 JetBrains 的對策只有漲價和低品質產品。
   - 對照：Clarence 說的「gh 的 KOL」應該就是 ghuntley（Geoffrey Huntley）。他文中的「首度虧損」對得上捷克財報（淨損 3.15 億克朗），但他沒提虧損主要來自匯損；營業面確實大幅縮水（營業利益 -63%），這點他的方向對。「IDE 已死」跟 Stack Overflow 的 VS Code 70.9%、76.5% 受訪者仍用 IDE 對不上。作者曾任 Canva tech lead、Gitpod（雲端開發環境）員工，自己站在「新工具」那一邊；他的 disclosures 頁沒開，精煉前要看。
2. **「JetBrains Posts Its First-Ever Loss. The Terminal Won.」**（JetBrains 首度虧損，終端機贏了）：dev.to 貼文（max_quimby），2026 年秋。對照：「首度虧損」對；「終端機贏了」只有一半，JetBrains 調查裡 Claude Code、Codex 確實成長最快，但 Copilot 使用者有 39% 是在 JetBrains IDE 裡用，Stack Overflow 調查也把「在 IDE 裡操作代理人」算進 IDE 使用。
3. **「I never open my IDE anymore」**（我再也不開 IDE 了）：JetBrains 自己在〈Why We Still Need an IDE〉（2026-10-20）引用的社群說法。對照：JetBrains 調查只有約 22% 開發者八成以上程式碼交給代理人，約 23% 仍以手寫為主，多數人在中間。
4. **INSIDE（2026-12-06）**推測「未來 12 個月其他 IDE／開發者平台公司也會調整」：屬評論，不是事實；INSIDE 自註初稿由 AI 協助。可放進對帳。

## 反方

- **虧損不是 AI 造成的（至少帳面上）**：JetBrains 捷克財報附註自己寫明，虧損主要是約 15 億克朗匯損；營收還在長、預收訂閱款多了三成、營業利益仍為正。如果把匯損拿掉，2025 年仍是獲利。這直接削弱「AI 把 JetBrains 打到虧錢」的說法。影響：報告不能用「首度虧損」當 AI 衝擊的證據，要改用「營業利益掉六成」這個比較誠實的指標，而且要講清楚成本面漲的是行銷、顧問與「其他服務」，財報沒拆出 AI 支出佔多少。
- **IDE 用量沒有崩**：Stack Overflow 2026（n=13,193）VS Code 70.9%、IntelliJ 24.3%；Cursor 這個「AI 原生編輯器」14.9%，在 JetBrains 自己的調查裡工作使用率還從 18% 掉到 12%。代理人多半是「接進」IDE 而不是取代 IDE：Copilot、Claude Agent、Codex 都能在 JetBrains IDE 裡跑。影響：「IDE 還有人付錢嗎」的答案是有，問題在於付的錢不再成長、也不再是開發工具預算的大頭。
- **代理人公司的營收數字多半是自報或匿名來源**：Claude Code 25 億美元只有 2 月一筆、之後沒更新；Cursor 40 億來自知情人士；Copilot 50M「users」含免費版、付費數停在 1 月的 470 萬。拿這些跟 JetBrains 經審計的財報直接比，口徑不同（年化營收 vs 會計年度營收）。影響：報告要把「代理人收得比 IDE 多」寫成量級比較，不能寫成精確對比。
- **JetBrains 的調查有利益衝突**：它是 Cursor、Copilot 的競爭者，也是 Claude、Codex 的合作通路。它報出的 Cursor 下滑、Copilot 掉到 21%，Stack Overflow 調查（Copilot 59%、Claude Code 66%，母體是有用代理人的人）口徑不同，數字差很大。兩份要並列，不能挑一份。

## 一年後可以對帳的點

| 要對的東西 | 現在的值／說法 | 來源 | 對帳日 |
|---|---|---|---|
| JetBrains s.r.o. 2026 年營收、營業利益、淨利 | 2025：營收 160.1 億克朗（+6.3%）、營業利益 7.5 億、淨損 3.1 億 | 捷克 Sbírka listin（2025 年報 2026-07-30 才送件） | 2027-09-30 |
| JetBrains 官網員工數 | 2,600+ | jetbrains.com/company | 2027-12-15 |
| JetBrains 調查工作中使用率 Claude Code／Copilot／Codex／Cursor／JetBrains AI | 39%／21%／16%／12%／9% | JetBrains DevEco 2027 | 2027-12-15 |
| Stack Overflow 調查 IDE：VS Code／IntelliJ／Cursor | 70.9%／24.3%／14.9% | SO Developer Survey 2027 | 2027-10-31 |
| GitHub Copilot 使用者數（及是否再公布付費數） | 50M users；付費 470 萬（2026-01） | 微軟法說 | 2027-07-31 |
| Claude Code 單獨年化營收是否再公布 | 25 億美元以上（2026-02） | Anthropic 官方公告 | 2027-12-15 |
| 2027-02 漲價後 JetBrains 是否再有縮編或產品停止 | 12/1 自願離職，未公布人數 | JetBrains 官方部落格 | 2027-12-15 |
| INSIDE 預測「其他 IDE／開發者平台公司 12 個月內也會調整」 | 評論 | INSIDE 2026-12-06 | 2027-12-06 |
| Stack Overflow 每月新問題數 | 2026-11 約 730 | Stack Exchange API | 2027-12-15 |

## 鉤子和標題方向

1. **流行說法對上資料**：「JetBrains 首度虧損」是真的，但打開捷克財報，虧掉的那 3 億是匯率，不是 AI。成立的原因：原文就寫在附註 14，反直覺又可核對。
2. **聽眾自己的處境**：你的公司 2 月前要不要續 JetBrains、續幾年？IntelliJ 一年 719 變 785 美元，同一筆錢放在代理人上能用多久？成立的原因：漲價日期、價格、鎖價規則都是官方數字，台灣公司也適用。
3. **一個具體畫面**：做 IDE 的公司，自己的 AI 帳單半年長了 10 倍，還要做一套工具來管這筆錢。成立的原因：JetBrains 自己在 Air Governance 公告裡寫的，最能說明「錢流到哪」。
4. **一年後對帳**：去年說「IDE 已死」，今年 VS Code 還有七成、IntelliJ 兩成四；但 Stack Overflow 每月新問題從 20 萬掉到幾百。被吃掉的是哪一段？成立的原因：兩組都是 A 級數字，正好對照「工具還在、問答沒了」。

## 跟已做內容怎麼區隔

查了：`research/questions.md`、`/home/user/imitator/docs/series-map.md`、intake 檔（查詢日 2026-12-15）。

- **harness-probe-report**：引用 JetBrains 調查 90%/68% 當背景。這篇把同一份調查改成「工具市占與錢的流向」，主角是賣工具的公司，不是使用者的工作方式。
- **who-is-using-micro**（番外二，各家訂閱倍數表）：講使用者付的月租與單價。這篇講供應端：IDE 授權費跟代理人用量費怎麼此消彼長。可以引用它的訂閱價格表，不重做。
- **agent-survival-2026h2**：引用 JetBrains 的 token 測量。不重疊。
- **Q44（一個人管一隊 agent）**：講產品演進階梯。這篇只用它的時間軸當背景，不談 agent 協作方式。
- **Q131（個人端拿 AI 寫什麼、有沒有人付錢）**：需求端、一般人。這篇是專業開發者與工具公司。series-map 已標「JetBrains Q140、寫程式消失 Q143 偏做工具的公司／工程師，不算在這區，只互連」。
- **Q143（馬斯克說寫程式會消失）**、**Q179（英國稅務局 Copilot 省時）**：排隊中。Q143 會用到 Stack Overflow 與 JetBrains 調查，兩篇要分工：Q140 講錢和公司，Q143 講「寫程式」這個工作本身；Stack Overflow 問題數可以只在一篇當主數字。

## 還沒查到的

1. **JetBrains 集團合併營收**：只有捷克子公司法定財報；集團母公司 JetBrains N.V.（荷蘭）年報沒找。捷克公司向集團公司買研發（32 億克朗），利潤受移轉定價影響。建議查荷蘭商業登記（KvK）或 JetBrains N.V. 申報。
2. **自願離職方案的人數與資格**：官方沒公布。可追蹤 LinkedIn 員工數變化（C 級，只能當溫度計）或後續媒體報導。
3. **Helgi Library 原頁與「2005 年以來首度」**：被 Cloudflare 擋住。可以改從 Sbírka listin 逐年年報核對 2005–2022（2023、2024 已在 2025 年報看到為獲利）。
4. **Cursor 營收原始來源**：只有 Bloomberg 與知情人士；SpaceX 收購後可能在 SpaceX 財報或 S-1 裡揭露 Anysphere 營收。建議查 SEC EDGAR 的 SpaceX 8-K（2026-08）與後續 10-Q。
5. **Claude Code、Codex 2026 下半年數字**：Anthropic 2 月後沒單獨公布 Claude Code；Codex 500 萬週活躍只有轉述。查 Anthropic、OpenAI 官方公告與法說（若有上市文件）。
6. **成本面拆解**：JetBrains 財報「其他服務」+65% 裡多少是 AI 推論成本（買模型 API），財報沒拆。Air Governance 公告的「AI 支出 10 倍」是全集團內部用量，跟產品成本不同。
7. **台灣開發者的 IDE／代理人分佈與公司授權採購**：見「台灣這一格」。建議下載 Stack Overflow 2026 與 JetBrains DevEco 2026 原始資料篩台灣；或請台灣 JetBrains 經銷商提供續約趨勢（業者說法，要標明）。
8. **Huntley 的 disclosures 頁**：沒開，寫進報告前要看他目前的雇主與利益關係。

## 自我檢查

- [x] 一個 A 級可核對數字：JetBrains s.r.o. 2025 年報（捷克商業登記）營收 160.08 億克朗、淨損 3.15 億克朗、匯損 15.16 億克朗。
- [x] 一個有份量的反方：財報附註自己把虧損歸因於匯損；Stack Overflow 調查 IDE 用量未崩；代理人營收多為自報、口徑不同。
- [x] 台灣／聽眾連結：iThome CIO 調查 32%；JetBrains 2027-02 漲價適用台灣客戶。台灣開發者個人工具分佈沒找到，已寫查過哪裡。
- [x] 一年後對帳點：9 列，對帳日 2027-07-31 至 2027-12-15。
- [x] 三個數字重新核對過：(1) 淨損 -314,874 千克朗（年報損益表第 55 行與附註 14 兩處一致）；(2) IntelliJ IDEA 24.3%（SO 2026 technology data 表格 3,201/13,193）；(3) GitHub Copilot「50 million users」（微軟 FY26 Q4 法說逐字稿）。
- [x] 禁用詞檢查過（「不只是…更是」「值得注意的是」「總的來說」「顛覆」「革命性」「炸裂」、驚嘆號、表情符號）。
- [x] C 級來源只出現在「大家怎麼說」：Huntley 部落格、dev.to 貼文只在該節；Wikipedia、Dealroom 屬整理來源，只用於標【轉述】的 Cursor 與 SpaceX 數字。

---

## 附錄：完整數據

JetBrains s.r.o. 損益摘要（千克朗，捷克會計準則，單一公司報表）

| 項目 | 2025 | 2024 |
|---|---|---|
| 營收（產品與服務） | 16,007,989 | 15,065,029 |
| 服務費用 | 14,279,211 | 12,208,295 |
| 人事費用 | 614,442 | 457,903 |
| 營業利益 | 750,596 | 2,041,654 |
| 其他財務費用（主要是匯損） | 1,531,104 | 46,529 |
| 財務損益 | -1,075,478 | 940,520 |
| 稅前損益 | -324,882 | 2,982,174 |
| 稅後淨損益 | -314,874 | 2,479,110 |
| 預收收入（負債） | 11,694,518 | 8,881,720 |
| 平均員工數 | 184 | 168 |
| 發放股利（給 JetBrains N.V.） | 1,665,360（2025-06-27 付 2024 年盈餘） | — |

來源：https://or.justice.cz/ias/ui/vypis-sl-firma?subjektId=540142 ，文件 C 86211/SL49/MSPH，2026-07-30 送件、2026-08-20 公開；查詢日 2026-12-15。

Stack Overflow 2026 IDE（過去一年常用，n=13,193，前 12 名）：VS Code 70.9%、Notepad++ 27.8%、Visual Studio 27.6%、Vim 27.2%、IntelliJ IDEA 24.3%、Cursor 14.9%、Neovim 14.7%、Android Studio 14.2%、PyCharm 13.5%、Nano 12.1%、Zed 11.4%、Jupyter 11.4%；Windsurf 3.2%、Kiro 2.8%、Antigravity 0.4%。「想繼續用」（admired）：Cursor 33.0%，IntelliJ 53.3%，VS Code 55.7%。

JetBrains 調查工作中使用率（2025 年中 → 2026-01 → 2026-05～07）：Claude Code 約 3% → 18% → 39%；GitHub Copilot 29%（2025）→ 29%（2026-01）→ 21%；Cursor — → 18% → 12%；Codex — → 3% → 16%。
