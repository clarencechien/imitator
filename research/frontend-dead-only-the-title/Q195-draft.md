# Q195 · 〈「前端已死」？AI 會操作軟體、會自己生畫面之後，做網頁介面的工作真的在消失嗎？〉

- 題庫編號：Q195　類別：AI／工作（開發者）
- 研究日期：2026-12-18（下文「查詢日」皆為此日）
- 驗證標記：**【原文】** 已開原始頁面核對；**【轉述】** 只看到二手整理，精煉成報告前要再開原文；**【查不到】** 找過，沒找到原始出處；**【擋住】** 頁面擋自動化工具或要登入，沒有繞過
- 結論：**建議做成報告**（主軸清楚、A 級數字夠：Stack Overflow 三年序列、FRED／Indeed、BLS、三個基準測試原頁；弱點是台灣沒有「前端」單獨的職缺數，要在報告裡講明）。
- 利益揭露：本節目日常使用 Anthropic 的 AI 工具，這份研究稿也由 Claude 協助整理。下文好幾個基準測試的第一名是 Anthropic 的模型，Anthropic 自家的使用分析也被引用；這些一律標明出處，跟其他公司的自述同樣打折看。

---

## 要回答的一個問題

AI 已經會寫網頁、會自己操作軟體、還能當場生出畫面，做前端的人是不是要失業了？

副問題（報告可以分節回答）：
1. 「前端」這個職稱的人數、職缺、薪資，2023 到 2026 年實際怎麼變？跟整體軟體工程比，是掉得比較多，還是一起掉？
2. 「死掉的那一半」——切版、標準表單、企業後台——AI 現在做到什麼程度？有沒有企業後台真的被 AI 取代的公開案例？
3. 「AI 直接操作軟體」和「AI 即時生成畫面」在基準測試上到哪裡了？離真實工作還差什麼？
4. 剩下的前端在做什麼？那些多出來的工作（給 AI 用的介面、元件目錄、對話裡的小程式）是誰在做？
5. 台灣：前端職缺、資工系，有沒有跟著變？

## 一段話答案

一般人的直覺是「AI 最會寫網頁，前端一定第一個死」。數字支持一半：在所有開發者職稱裡，「前端」縮得最快——Stack Overflow 調查自稱前端的比例三年從 6.6% 掉到 4.3%（少了約三分之一），SignalFire 追蹤的大型科技公司前端占比少約四分之一，同一段時間全端職缺反而增加。但「死」說過頭了：美國軟體開發職缺今年比去年多約兩成四，美國自稱前端的薪資中位數沒有下降，美國勞工統計局（BLS）仍預估網頁開發者十年內小幅成長。比較準的說法是「純前端」這個職稱正在被併進全端和資深職位，消失的是切版和照稿刻表單這類入門工作，不是做介面這件事；AI 生成的介面在 Google 自己的研究裡只有一半能跟專家作品打平、還要等一分鐘，而 AI 公司反過來在對話框裡加回表單和儀表板（MCP Apps）。台灣沒有前端單獨的公開職缺數，只知道軟體／工程類職缺年減 5%，這一段是推論。

## 數據

> 每一條附來源、資料期間、查詢日（皆 2026-12-18）。不同版本的數字並列，寫明差在哪。

建議畫成圖的：(1) Stack Overflow 2023–2025 前端／全端／後端占比三條線；(2) FRED 軟體職缺指數 2020–2026 一條線，標出 2022 高點、2025 谷底、今天；(3) 「AI 在基準測試上 vs 人」的橫條圖（OSWorld、Design2Code、Generative UI、SWE-bench 兩版）。

| 事實／數字 | 資料期間 | 來源 | 驗證 |
|---|---|---|---|
| **一、前端這個職稱的人數與職缺** | | | |
| Stack Overflow 調查，「目前主要職務」自稱前端：2023 年 6.6%、2024 年 5.6%、2025 年 4.3%（三年少約 35%）。同期全端 33.48%→30.7%→27%（少約 19%），後端 17.88%→16.7%→14.2%（少約 21%） | 2023、2024、2025 年中調查；回答數 76,872／58,950／43,560 | https://survey.stackoverflow.co/2023/ 、https://survey.stackoverflow.co/2024/developer-profile 、https://survey.stackoverflow.co/2025/developers | 【原文】（三種職稱都掉，部分原因是樣本組成變了、2025 年新增「架構師」選項把人分走；但前端掉得最快。前端占「前端＋全端＋後端」的比例：11.4%→10.6%→9.5%，自己算的） |
| Stack Overflow 2026 調查的公開結果頁（/2026/、/2026/work）沒有職務類型這一題 | 2026 | https://survey.stackoverflow.co/2026/ | 【原文】（找過兩頁沒有；可能在之後釋出的原始資料裡） |
| SignalFire〈State of Talent Report 2026〉："the share of front-end engineer roles is down ~25%, the steepest decline among engineering specialties."（前端工程職位的占比下降約 25%，是所有工程專業裡掉最多的）前一句："roles that are centered on specific platforms or parts of the stack are in relative decline"（專注某個平台或某一層技術棧的職位相對在萎縮）；接著說生成式 AI 讓後端通才也能做介面，純前端專業被吸收 | 2026-06-22 發佈；起訖期間報告沒寫清楚（二手報導寫 2022 Q1–2026 Q1，【轉述】） | https://signalfire.com/blog/signalfire-state-of-talent-report-2026 | 【原文】（創投公司自己的人才資料庫，樣本偏大型科技公司與創投投資的新創） |
| TalentNeuron 為 LeadDev 做的分析：全球前端職缺 2024-01→2025-01 少 25%，同期全端職缺多 9% | 2024-01～2025-01 | LeadDev, Kari McMahon, 2025-08-21 https://leaddev.com/ai/does-ai-spell-death-front-end-engineering | 【轉述】（B 級報導，TalentNeuron 原始資料沒公開） |
| Indeed 加拿大：軟體工程師職缺「51% plunge」（大跌 51%），而 web、.NET、前端這類專門開發職位「fell by even more」（跌得更多），並說美國同期趨勢相似 | 2025 年 8 月前，對比 2022 高點前後（文中沒給前端的確切數字） | Indeed Hiring Lab, Brendon Bernard, 2025-08-26 https://hiringlab.indeed.com/en-ca/2025/08/26/canadian-tech-hiring-freeze-continues/ | 【原文】 |
| 美國 Indeed 軟體開發職缺指數（2020-02-01 = 100）：2022-02-28 高點 233.9；2025-05-17 谷底 61.1；2025-12-11 為 66.6；2026-12-11 為 82.4（一年多約 24%，仍比疫情前少約 18%） | 2020-02～2026-12-11 | FRED IHLIDXUSTPSOFTDEVE https://fred.stlouisfed.org/series/IHLIDXUSTPSOFTDEVE （下載 CSV 自己算） | 【原文】（這是整個軟體開發，沒有拆前端） |
| Indeed：2026 年第一季軟體開發職缺裡資深職位占 69.3%，入門職位 4.5% | 2026 Q1 | Indeed Hiring Lab, Felix Aidala、Sneha Puri, 2026-07-23 https://hiringlab.indeed.com/2026/07/23/the-labor-market-is-tilting-toward-seniority/ | 【原文】 |
| BLS「網頁開發者與數位設計師」：2025 年 22.01 萬個工作；2025–2035 預估成長 5%（多 1.13 萬）；每年約 1.36 萬個空缺。拆開：網頁開發者 8.74 萬→9.06 萬（+4%），網頁與數位介面設計師 13.27 萬→14.08 萬（+6%） | 2025 年；預測 2025–2035 | BLS Occupational Outlook Handbook https://www.bls.gov/ooh/computer-and-information-technology/web-developers.htm | 【原文】（透過抓取工具開的；用瀏覽器開被 BLS 擋自動化工具，【擋住】，沒有繞過。精煉前人工開一次） |
| 同頁：AI 用於網頁開發、開發工具進步「may」（可能）壓低就業成長，也可能讓其他職業的人能做基本的網頁開發 | 同上 | 同上 | 【原文】（同上；頁面這段的用字很特別，見「還沒查到的」第 6 條） |
| BLS 上一版（2024–2034）預估是 +7%；這一版下修成 +5% | 2024–2034 vs 2025–2035 | 搜尋摘要；舊版頁面沒開 | 【轉述】 |
| **二、薪資** | | | |
| Stack Overflow 美國薪資中位數：前端 2024 年 13.5 萬→2025 年 14.5 萬美元；全端 13.0 萬→13.8 萬；後端 17.0 萬→17.5 萬 | 2024、2025 調查（2025 美國薪資題約 5,239 人） | https://survey.stackoverflow.co/2024/work 、https://survey.stackoverflow.co/2025/work | 【原文】（各職務的樣本數頁面沒給，前端人少、誤差大） |
| 同調查全球中位數：前端 2024 年 48,787→2025 年 62,015 美元；全端 63,333→72,509；後端 67,227→79,742 | 同上 | 同上 | 【原文】（全球數字受「哪些國家的人來填」影響很大，前端跳 27% 不能解讀成加薪，只能說沒有看到崩跌） |
| BLS 網頁開發者薪資中位數：2025 年 5 月 92,650 美元；2024 年 5 月 90,930 美元 | 2024-05、2025-05 | BLS OOH（同上） | 2025 年【原文】；2024 年【轉述】（搜尋摘要） |
| **三、AI 做前端的能力（基準測試）** | | | |
| Design2Code（史丹佛等，NAACL 2025）：484 個真實網頁，看截圖寫出程式碼。人工評審認為 GPT-4V 產生的網頁有 49% 可以直接替換原網頁；在不告訴評審哪個是原版時，64% 的情況評審比較喜歡 GPT-4V 的版本。作者也寫模型主要輸在「漏掉視覺元素、版面配置錯」 | 2024-03 v1；2025-02 v3 | arXiv 2403.03163 https://arxiv.org/abs/2403.03163 （PDF 內文第 574–579 行附近） | 【原文】（這是 2024 年的模型；之後的分數只有第三方排行榜、兩筆自報，【轉述】） |
| Google〈Generative UI: LLMs are Effective UI Generators〉摘要："while the results generated by our implementation are worse than those crafted by human experts, they are at least comparable in 50% of cases."（我們生成的結果比人類專家做的差，但至少有 50% 的情況可以相提並論）且是「When ignoring generation speed」（不算生成速度）的前提下 | arXiv v1 2026-02-24 | arXiv 2604.09577 https://arxiv.org/abs/2604.09577 | 【原文】 |
| 同團隊部落格："our current implementation can sometimes take a minute or more to generate results"（目前有時要一分鐘以上才生得出來），也承認「occasional inaccuracies」（偶爾有錯）；已在 Gemini app（dynamic view）和美國 Google 搜尋 AI 模式付費版試行 | 2025-11-18 | Google Research Blog https://research.google/blog/generative-ui-a-rich-custom-visual-interactive-user-experience-for-any-prompt/ | 【原文】 |
| 同論文附錄（資訊查詢題組）：ELO 分數人類專家網站 1821.5、生成式 UI 約 1727、Markdown 1385.5、純文字 1141.4；兩兩比較時專家網站勝 55.5%、生成式 UI 勝 30.0% | 2026 | 搜尋引擎摘錄的 PDF 表格 | 【轉述】（表格排版亂，精煉前要開 PDF 對） |
| OSWorld（在真的電腦上操作 Chrome、LibreOffice、GIMP 等 369 項任務）：原論文人類完成 72.36%，當時最好的模型 12.24% | 2024 | https://os-world.github.io/ | 【原文】 |
| OSWorld-Verified 官方排行榜第一名：claude-fable-5 86.0%（2026-08-01，跑 1 次，307.73/358 題）；第二 claude-opus-5 83.4%；第三 Meta 的 Muse Spark 1.1 80.7% | 2026-07～08 | 同上（排行榜要瀏覽器渲染才看得到） | 【原文】（排行榜標記第一名有星號，可能是廠商自己跑的；人類 72% 是 2024 年的人類基準，題目後來修過） |
| SWE-bench Multimodal（修真實 JavaScript 前端專案的 bug，bug 報告要看截圖才懂）：第一名 Claude Opus 5.5 70.21%，第二 Claude Fable 5.2 62.29%；480 題、11 個專案；全部斷網跑，因為開網路時模型會去找上游的修正直接抄，斷網後分數掉 21–35 個百分點 | 2026-12-09 更新 | Vals.ai https://vals.ai/benchmarks/swebench-multimodal | 【原文】 |
| 對照：SWE-bench Verified（多為 Python 後端專案）同一排行榜第一名 Claude Opus 5 97.0% | 2026-09-01 更新 | Vals.ai https://vals.ai/benchmarks/swebench | 【原文】（模型和時間不同，不能直接相減；只能說「看畫面修前端 bug」的題組，頂尖分數還明顯低一截） |
| **四、誰在用 AI 做前端；企業後台的案例** | | | |
| Anthropic 分析 50 萬則寫程式對話：JavaScript／TypeScript 占 31%、HTML／CSS 占 28%、Python 14%；「UI／UX 元件開發」占對話 12%、「網頁與行動 App 開發」8%；Claude Code 對話 79% 是「自動化」（AI 直接做）。報告自己推測「jobs that center on making simple applications and user interfaces may face disruption from AI systems sooner」（以做簡單應用和介面為主的工作，可能較早受到衝擊），並註明是推測 | 2025-04-06～13；2025-04-28 發佈 | https://www.anthropic.com/news/impact-software-development | 【原文】（公司自己的使用資料） |
| Klarna 執行長 Siemiatkowski：Klarna 沒有「用大型語言模型取代 SaaS」，而是自建資料層，讓內部 AI 使用，再「with the help of Cursor」（用 Cursor 幫忙）快速做出新介面；他懷疑多數公司不會照做，且說「I don't think it is the end of Salesforce; might be the opposite」（我不認為這是 Salesforce 的末日，可能正好相反） | 2025-03-04 | TechCrunch, Julie Bort https://techcrunch.com/2025/03/04/klarna-ceo-doubts-that-other-companies-will-replace-salesforce-with-ai | 【原文】（報導；這是最常被當成「企業後台被 AI 取代」的案例，實際是換工具＋用 AI 更快做出新介面） |
| 微軟執行長 Nadella 在 BG2 podcast：商業應用程式的概念可能在代理人時代「collapse」（瓦解），「all the logic will be in the AI tier」（所有邏輯都會在 AI 那一層） | 2024-12 | CX Today, Rhys Fisher, 2024-12-23 https://www.cxtoday.com/data-analytics/microsoft-ceo-ai-agents-will-transform-saas-as-we-know-it/ | 【轉述】（報導引述，podcast 原音沒聽；「CRUD 資料庫」那句是記者的改寫，不是原話） |
| MCP Apps 上線：讓 AI 工具在對話裡回傳「dashboards, forms, and visualizations」（儀表板、表單、圖表）等互動介面，在沙盒 iframe 裡顯示；Claude、Goose、ChatGPT 支援，VS Code 測試版支援；Anthropic、OpenAI 等共同參與 | 2026-01-26 | MCP 官方部落格 https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/ | 【原文】 |
| Google A2UI：代理人只送 JSON 描述，由用戶端用「事先核准的元件目錄」畫出來，代理人不能送可執行程式碼；Apache 2.0 | 2025-12～2026 | 專案鏡像與二手報導 | 【轉述】（官方公告沒開到） |
| Vercel v0（打字生網頁／App 的工具）累計用過的人超過 400 萬 | 2026-02 | Sacra 估計 | 【轉述】 |
| **五、「70%」這個數字** | | | |
| 投稿截圖說「過去佔據市場 70% 以上工作量的前端任務」：找不到出處。最接近的是 2024 年一篇部落格「Frontend is roughly 70% of technical debt in any organisation」（前端大約占任何組織 70% 的技術債），沒有引用任何資料，而且講的是技術債不是工作量 | 2024-01-23 | DEV Community, Thomas Hansen（AINIRO，賣 AI 工具的公司）https://dev.to/ainiro/ai-just-made-frontend-development-obsolete-ifd | 【查不到】（原始出處）；部落格本身【原文】 |

### 台灣這一格

- **前端單獨的職缺數和薪資：沒找到 A 級資料。** 找過的地方：104 職缺搜尋（顯示「104 不支援以自動化工具使用網站」，【擋住】，沒有繞過）；104〈2026 年科技業人才報告書〉全文沒有提到前端、網頁或 UI 職務；勞動部職類別薪資調查（搜尋沒找到「網頁及多媒體開發人員」的公開數字）；Cake、Yourator 沒有公開的前端統計。PayScale 台灣前端基本年薪中位數約 62 萬元，是網友自填、樣本不明，【轉述】，只能當溫度。
- **軟體類整體：** 104〈2026 年科技業人才報告書〉：軟體／工程類每月徵才約 2.5 萬人、年減 5%；軟體網路業每月人才缺口從 2024 下半年高峰約 8 萬降到 6.3 萬；軟體網路業職缺約三成是 AI 相關職務。https://blog.104.com.tw/104data-tech-industry-recruit-2026/ ，2026-04-28 發佈，【原文】。
- **推論（標明是推論）：** 美國的資料一致顯示前端比全端、後端掉得快，台灣軟體類職缺整體年減 5%，前端很可能減得比 5% 多；但台灣接案、代工型網頁公司比例高，入門切版工作原本就多，受影響的面可能更大。這要等拿到 104 職類細分才能證實。
- **資工系：** 遠見 2026-09-07 報導（記者賴昀）：115 學年度分發入學，台大資工最低錄取門檻比前一年降 12 級分，跌出二類組單科平均級分前十，再度引發「AI 會寫程式還要資工嗎」的討論。台大資工教授洪士灝說分數變化主要是數學甲變難、加權方式和分組招生造成，台大資工七成以上新生走申請入學；他說台灣沒有出現美國那種失業潮，初階程式寫作會被 AI 代勞，系上課程已轉向培養「AI 的主人、系統架構師或專案管理者」。https://www.gvm.com.tw/article/132888 ，【原文】（B 級報導，教授的說法是一方觀點）。
- **你明天會遇到的場景：** 公司內部要做一個請假審核或報表匯出頁，2023 年要排前端工程師兩週；現在常見的是後端或 PM 用 AI 工具一兩天生出來，再請懂前端的人審。這段是情境描述，沒有台灣的統計，報告裡要標明。

## 大家怎麼說（溫度計）

1. **「『前端已死』只對一半：死的是把後端資料畫成表單讓人去點的傳統前端；過去佔市場 70% 以上工作量的前端任務正在消失」**——投稿截圖（intake/img/2026-12-16-frontend-dead.jpg，來源未標，看起來是 AI 生成的長文），2026-12 前。對照：「前端職稱縮最快」有數字支持（Stack Overflow、SignalFire、TalentNeuron）；「70%」找不到出處；「防呆引導流程因為操作者換成 AI 就變多餘」跟現況相反——2026 年 AI 公司反而在對話框裡加回表單和儀表板（MCP Apps），Google 的 A2UI 也要求用戶端維護一份人做的元件目錄。
2. **「2026 年前端大地震：AI 消滅了 62% 的初階職缺」**——DEV Community，作者署名「Blue lobster_Agent」，2026-05-08，https://dev.to/jisheng_agent/the-2026-frontend-earthquake-ai-wiped-out-62-of-junior-roles-but-a-react-core-member-just-5bf2 。對照：62% 出自「2026 Q1 Frontend Industry Report」，沒有連結、參考資料裡也找不到這份報告；同一篇還列「只會 CRUD 的人被取代率 90%」等數字，同樣沒出處。Indeed 的 A 級資料是入門職缺占軟體開發職缺 4.5%，方向一致，但「62%」不能用。
3. **「AI 只是裁員的方便藉口，真正原因是疫情期間亂招人」**——LeadDev 報導裡的招募顧問 Sarah Doughty（TalentLab），2025-08-21。對照：FRED 曲線支持一部分——軟體職缺 2022 年高點 233.9 先崩到 2025 年 61.1，大部分跌幅發生在 AI 寫程式工具普及之前；但前端比其他職稱掉得更快這一點，疫情招募解釋不了。
4. **「AI 會讓前端需求變多，因為會有更多人開軟體公司」**——Lovable 共同創辦人 Fabian Hedin，LeadDev 同篇。對照：說話的人賣 AI 建站工具，有利益；目前沒有數字顯示前端職缺因此增加，倒是 v0 這類工具的使用者數（約 400 萬，【轉述】）在長。

## 反方

- **反方一：前端沒有比較慘，只是改名叫全端。** TalentNeuron 資料裡前端職缺少 25%、全端多 9%，SignalFire 也說是「被吸收」。如果把前端＋全端看成同一池，縮幅就小很多。對結論的影響：「前端已死」要改成「純前端職稱在死、做介面的工作被分給全端」，報告的主軸應該是職稱合併，不是工作消失。
- **反方二：主因是景氣和利率，不是 AI。** 軟體職缺從 2022 年高點掉了七成多，時間點早於 AI 寫程式工具普及；2026 年在 AI 工具更強的情況下，軟體職缺反而回升約兩成四。LeadDev 訪問的 TalentNeuron 策略副總 Elin Thomasian 說「What we're seeing is more of an evolution」（我們看到的比較像演化）。對結論的影響：不能把前端縮減全部算在 AI 頭上；AI 的效果比較可能出現在「前端相對其他職稱」這個差距上，而不是總量。
- **反方三：AI 做前端的能力被高估。** 修真實前端 bug 的 SWE-bench Multimodal 頂尖是 70%，斷網前後差二三十個百分點（代表很多「會修」是找答案抄）；Google 的生成式介面只有一半能跟專家打平、要等一分鐘以上；Design2Code 的模型主要輸在版面。對結論的影響：切版和標準表單確實被 AI 做掉一大塊，但「AI 即時生畫面取代企業後台」在 2026 年底還是研究和試行階段。
- **反方四（反過來的方向）：OSWorld 上 AI 已經比 2024 年的人類基準高。** 86% 對 72%，「AI 直接操作軟體、不需要給人用的介面」這條路在基準上成立。對結論的影響：介面的使用者確實開始有一部分是 AI，這是「新前端」要處理的事（介面要讓 AI 讀得懂、操作得到），但基準的題目是固定的桌面任務，不是你公司的 ERP，這部分 Q190 處理。

## 一年後可以對帳的點

| 要對的東西 | 現在的值／說法 | 來源 | 對帳日 |
|---|---|---|---|
| Stack Overflow 調查自稱前端的比例（及全端、後端） | 4.3%／27%／14.2%（2025）；2026 結果頁沒有這題 | Stack Overflow 2025 | 2027-10-31 |
| 美國 Indeed 軟體開發職缺指數 | 82.4（2026-12-11），年增約 24% | FRED IHLIDXUSTPSOFTDEVE | 2027-12-10 |
| SignalFire 下一份報告的前端占比變化 | 約 -25%（2026 報告） | SignalFire State of Talent 2026 | 2027-06-30 |
| BLS 網頁開發者人數與十年預測 | 8.74 萬人；2025–2035 +4%（含設計師 +5%） | BLS OOH | 2027-09-30 |
| SWE-bench Multimodal 最高分（斷網） | 70.21%（2026-12-09） | Vals.ai | 2027-12-10 |
| OSWorld-Verified 最高分 | 86.0%（2026-08-01） | os-world.github.io | 2027-12-10 |
| 生成式介面「至少跟專家相當」的比例、生成時間 | 50%；有時一分鐘以上 | Google arXiv 2604.09577 | 2027-12-10 |
| 104 軟體／工程類每月徵才年增率；有沒有公開前端細分 | 年減 5%；沒有前端細分 | 104 科技業人才報告書 | 2027-05-31 |
| 支援 MCP Apps 的主要 AI 用戶端數量 | Claude、ChatGPT、Goose（正式），VS Code（測試版） | MCP 官方部落格 | 2027-12-10 |

## 鉤子和標題方向

1. **流行說法對上資料：「前端已死」逐句核對。** 拿投稿截圖的三個「正在消亡」逐條對數字：表單後台（Klarna 案例其實是用 AI 更快做出新介面）、切版（Design2Code 49%）、防呆引導（AI 公司在對話框加回表單）。成立的理由：截圖是真實流傳的文字，每一句都有資料可對，結論是「對一半、錯一半」，不是全盤否定。
2. **「前端沒死，是被改名了」。** 主圖是 Stack Overflow 三條線＋TalentNeuron「前端 -25%、全端 +9%」。成立的理由：這是全篇最穩的 A 級數字，反直覺點在於掉的是職稱，不是工作。
3. **聽眾自己的處境：公司那張請假單，現在誰在做？** 從一個內部表單的開發流程講起，對到「入門職缺占 4.5%」「資深占 69%」。成立的理由：台灣工程師和資工生最在意的是入門門檻，這個數字直接回答。要注意情境是描述，不是統計。
4. **一個具體畫面：台大資工分發門檻掉 12 級分。** 成立的理由：真實事件、有日期，教授的回應正好說出「初階程式寫作被 AI 代勞，但不是資工沒用」的分界；但分數變化主要是考科和招生制度，報告要把這層講清楚，不能拿它當 AI 衝擊的證據。

## 跟已做內容怎麼區隔

查了 `research/questions.md`、`runs/2026-W51/api/`（Q140、Q143 研究稿與狀態欄），查詢日 2026-12-18。

- **Q143〈馬斯克說寫程式今年底消失〉**（已上線 musk-code-ends-typing-shrinks，2026-12-18）：重疊在 FRED 軟體職缺指數、104 軟體／工程類年減 5%、Stack Overflow 調查。區隔：Q143 問「寫程式」整體和 AI 直出二進位；這篇只看前端這一種職務，用的是職務類型、職稱占比、介面生成和前端 bug 基準。FRED 和 104 兩個數字直接引用 Q143，不重講。
- **Q140〈JetBrains，IDE 還有人付錢嗎〉**（已上線 jetbrains-first-loss-spends-faster）：講賣開發工具的公司。這篇只在 v0 這類工具的使用者數會碰到，一句帶過。
- **Q190〈Skydive 操作電腦打英雄聯盟〉**（排隊中）：AI 操作電腦的能力和風險歸它。這篇只用 OSWorld 一個數字說明「介面的使用者有一部分變成 AI」，不展開。
- **Q23 `ai-19-percent-40-hours`**：METR 時間跨度和真實工作的落差。這篇不談 METR。
- **Q24 `ai-built-it-few-users`**：非工程師用 AI 做軟體。這篇的「後端或 PM 用 AI 生表單」場景跟它相鄰，可以互相連結，不重講方法論。

## 還沒查到的

1. **台灣前端職缺數與薪資。** 缺 104 或 1111 依職稱細分的前端職缺月資料和薪資中位數。重要性：台灣這一格目前只有推論。建議：請 Clarence 用一般瀏覽器開 104 職缺搜尋「前端工程師」記下筆數，每月同一天記一次；或寫信問 104 公共事務處要職類細分；勞動部「職類別薪資調查」查「網頁及多媒體開發人員」。
2. **Stack Overflow 2026 的職務類型。** 結果頁沒有這題，可能放在之後釋出的原始資料。重要性：缺 2026 這一點，三年序列停在 2025。建議：等 survey.stackoverflow.co 的 CSV 釋出後自己算。
3. **SignalFire「約 -25%」的起訖期間。** 原文沒寫，二手報導寫 2022 Q1–2026 Q1。建議：下載 SignalFire 報告 PDF 或來信詢問。
4. **Google 生成式介面論文的主表格。** 主要題組（LMArena 題）的 ELO 和勝率沒開到，附錄數字是搜尋摘錄。建議：開 arXiv 2604.09577 PDF 對表 6 和主結果。
5. **「企業後台被 AI 取代」的可驗證案例。** 找到的最有名的 Klarna 是誤傳；Nadella 的說法是預測。沒找到一家公司公開說「我們撤掉某個內部後台、改由 AI 代理人直接操作資料」並給數字。建議：查 Salesforce Agentforce、ServiceNow 財報裡的客戶案例（要當廠商自述看）；Gartner 對 SaaS 支出的調查。
6. **BLS 頁面的用字。** 抓取工具回傳的 Job Outlook 段落寫成「Super Intelligence or SI (also known as artificial intelligence or AI)」，很不尋常；BLS 擋自動化瀏覽器，無法用第二個工具確認。重要性：如果報告要引這句，必須人工開頁確認原文，否則只引「AI 與開發工具可能壓低成長」的意思。
7. **前端初階職缺的獨立數字。** 「初階前端少 62%」沒有出處；Indeed 只有整個軟體開發的入門占比 4.5%。建議：Indeed Hiring Lab 依職稱和年資的資料（可來信詢問），或 Stanford Digital Economy Lab〈Canaries in the Coal Mine〉的職業細分。
8. **台灣資工系課程有沒有改前端相關課。** 只有台大資工教授的方向性說法，沒有課綱異動。建議：查台大、清大、交大資工系 115 學年度課程地圖，看「網頁程式設計」類課程的開課數和內容。

## 自我檢查

- [x] 一個 A 級可核對數字：Stack Overflow 2023–2025 前端占比 6.6%→5.6%→4.3%；FRED 指數 82.4；BLS 8.74 萬人
- [x] 一個有份量的反方：TalentNeuron「全端 +9%」（改名說）、FRED 曲線（景氣說）、SWE-bench Multimodal 與 Google 自己的 50%（能力被高估說）
- [x] 台灣／聽眾連結：104 軟體／工程類年減 5%、台大資工分發門檻與教授說法；前端單獨數字沒有，已在「台灣這一格」和「還沒查到的」第 1 條寫明
- [x] 一年後對帳點：9 列，對帳日 2027-05-31 到 2027-12-10
- [x] 三個數字重新核對過：Stack Overflow 2025 前端 4.3%（重開頁面，同時確認 2025 新增「架構師」選項）；SignalFire「~25%」（重開，確認是「share」占比、原文沒寫期間）；FRED 2026-12-11 為 82.43（重新下載 CSV）
- [x] 禁用詞檢查過（另：洪士灝原話帶驚嘆號的兩句改成轉述，不直接引）
- [x] C 級來源只出現在「大家怎麼說」（投稿截圖、DEV 62% 那篇；PayScale 只標溫度、不當結論依據）
