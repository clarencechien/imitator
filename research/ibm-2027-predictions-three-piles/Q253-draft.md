# Q253 · 〈IBM 說 2027 年 agent 會成群上工、網站要開第二個入口、模型邊做邊改自己：八個預測裡，哪些今天已經量得到，哪些是在賣東西？〉

## 能不能獨立成篇

**判斷：可以，建議做成獨立的番外篇，不要塞進 Q226 當一個框。**

理由三條：

1. **有自己的主軸，跟 Q226 不重疊。** Q226 問的是「用過 AI」到「改了做法」中間的落差（擴散慢）；這篇問的是「年底預測片怎麼讀」：八項裡哪些在描述今天、哪些跟講者公司的產品同名、哪些才是真的未知。這是一把可以重複用的尺，Q226 的框裝不下八列對照。
2. **可核對的材料夠。** 八項每一項都找得到至少一個今天的一手數字或文件：METR 2026-11-20 時間跨度更新（翻倍 3.61 個月）、Cloudflare 2026 年度回顧（HTML 請求六成來自機器人）、Cloudflare 對前 20 萬網域的 agent 標準掃描（Markdown 協商 3.9%、MCP 伺服器卡和 API 目錄合計不到 15 個網站）、NIST NCCoE agent 身分概念文件（600 多位評論者）、IBM 自己的產品新聞稿（Agent Identity 2026-10-26 GA）、METR 對「發現有沒有加速」的筆記、兩篇 2026 持續學習論文、Nature 的 AutoDNA。台灣這一格也有：金管會 10 月的代理 AI 安全諮詢文件、CIO Taiwan 調查（複雜多步驟 agent 上線只有 9.8%）。
3. **一年後可以逐條對帳。** 影片的八項正好變成八列對帳簿，2027-12 回來對。

保留：swarm（agent 群）那一項跟 Q221（多 agent 比單一 agent 強嗎）、Q44（一個人管一隊 agent）重疊，這篇只放一列、連過去，不展開。長時程那一項只引 METR 的新數字，METR 是誰、口徑怎麼改過，連 Q23〈ai-19-percent-40-hours〉，不重講。篇幅建議比 Q214、Q226 短（一張八列計分板＋三段深一點的：身分、agent 原生網路、長時程）。

**建議主軸**：年底預測片是三種東西混在一起：已經發生的事、講者公司的產品型錄、真的還不知道的事。IBM 這八項拆開來，三項今天已經量得到（甚至已經上市），三項跟 IBM 今年秋天剛賣的東西同名，真正要等 2027 才知道答案的是持續學習、長時程、科學發現，而這三項今天的數字都比影片的語氣保守。

---

- 題庫編號：Q253　類別：AI／工作（Q214／Q226 番外）
- 研究日期：2026-12-22（下文「查詢日」皆為此日）
- 驗證標記：**【原文】** 已開原始頁面核對；**【轉述】** 只看到二手整理，精煉成報告前要再開原文；**【未核】** 打不開或被擋（登入、Cloudflare 驗證），沒有繞過
- 結論：**建議做成報告**（八項各有一手數字或文件可對；IBM 自家產品對得上其中三項，可以當「預測 vs 型錄」的示範；缺口是影片逐字稿沒有拿到，所有講者引句都只能標轉述）
- **利益揭露**：
  - 被檢驗的是 IBM 的影片，IBM 賣 watsonx Orchestrate（agent 編排）、IBM Agent Identity（agent 身分）、HashiCorp Vault（憑證），也做 NorthPole 類腦推論晶片；影片說明欄的連結導到 IBM 的 AI agents 介紹頁（utm 參數 `YT-201-AI-Trends`）。
  - 這份研究稿是 Claude（Anthropic 的模型，Opus 5.5）寫的。文中引到三個跟 Anthropic 有關的數字：Cloudflare 說 Claude 在第四季占 AI agent 請求的 50%；Anthropic 自己公布的 MCP 數字；Anthropic Economic Index 的寫程式占比。這三個一律標「廠商自報」或註明 Anthropic 是被量的一方，主軸不靠它們。MCP 是 Anthropic 提出、2025-12 捐給 Linux 基金會的。

---

## 要回答的一個問題

IBM 的 2027 年八個 agent 預測，哪些今天已經有數字、哪些只是 IBM 自己在賣的東西換個說法？

副問題：
1. 八項裡，哪幾項其實已經發生了？哪幾項跟 IBM 今年上市的產品同名？
2. 「agent 能獨立工作的時間每幾個月翻倍」「網路流量越來越多來自 agent」這兩個最常被轉述的說法，數字怎麼說？
3. 「agent 身分與認證」從預測變成產品和標準草案，走到哪了？台灣有沒有規則？
4. 真的還不知道答案的那幾項（持續學習、科學發現），今天的論文數字站在哪裡？
5. 一年後拿什麼回來對？

## 一段話答案

一般人的直覺是：年底預測片講的是「明年才會發生的事」，大公司的專家講的應該比較準。拆開來看，兩件事都不太對。**八項裡有三項今天已經量得到，甚至已經上市**：網路上 HTML 請求約六成已經來自機器人（Cloudflare 2026），Adobe 在 2026 年 6 月就把 AI 助理放進 Premiere 公測（影片舉的剪片例子），agent 身分管理 IBM 自己 10 月 26 日已經 GA。**三項跟 IBM 今年賣的產品同名**：「中央編排層」是 watsonx Orchestrate 產品頁的原話，「agent 身分」是 IBM Agent Identity，「仿人腦的低功耗架構」對上 IBM 研究院的 NorthPole 晶片。**真正還不知道的是持續學習、長時程、科學發現三項**，而它們今天的數字比影片的語氣保守：METR 的時間跨度確實每約 3.6 個月翻倍，但 METR 自己說那不是「AI 能獨立工作多久」；最新的持續學習基準最好的系統只過 47.7% 的關卡；METR 檢查「發現有沒有加速」，漏洞發現明顯加速，演算法最佳化看不到加速。所以比較準的讀法是：**這支影片是一份「今天的現況＋IBM 型錄＋三個真問題」的混合清單，不是八個獨立的預測**。

---

## 數據

> 每一條附來源、資料期間、查詢日 2026-12-22。正文表格最多 3 張，原始數字放「完整數據」附錄。

### 一、影片本身（先確認我們在核對什麼）

| 事實 | 資料期間 | 來源 | 驗證 |
|---|---|---|---|
| 標題〈AI Trends 2027: What's Next for AI Agents & Agentic AI?〉，頻道 IBM Technology | 2026-12-21 | [YouTube oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=2esNdX4-djY&format=json) | 【原文】 |
| 說明欄：講者 Martin Keen、Aaron Baughman；九個章節（01:40 Build AI-Native Architecture with Agent Swarms、04:00 Design the Agent-Native Web、06:15 Explore Neuro-Architected AI Models、08:39 Enable Continual Learning for AI Agents、10:49 Scale Long-Horizon AI Agents、12:51 Accelerate Scientific Discovery with AI Agents、14:14 Secure AI Agent Identity & Certification、15:53 Expand Human-AI Pairing Beyond Coding）；「AI was used in the creation of the transcript, thumbnail, and metadata for this video.」（逐字稿、縮圖和說明是用 AI 產生的） | 2026-12-21 | 說明欄經 [The Futurist 轉貼頁](https://www.thefuturist.co/ai-trends-2027-whats-next-for-ai-agents-agentic-ai/) 讀到（YouTube 頁面本身沒有讀出說明欄），跟 intake 所記一致 | 【轉述】（第三方原樣轉貼說明欄） |
| 說明欄第一個連結 `ibm.biz/~354SS6HyY` 轉址到 IBM「What are AI agents?」介紹頁，帶 `utm_id=YT-201-AI-Trends-` | 查詢日 | curl 查轉址 | 【原文】 |
| 影片長度 17:33、約 17.6 萬次觀看 | 2026-12-22 | intake（YouTube Data API） | 【轉述】 |
| 八項的歸屬（誰提哪項）和引句 | 2026-12-21 | 華爾街見聞，經富途牛牛轉載（使用者貼上的全文） | 【轉述】：逐字稿要登入，沒有繞過；找到的第三方頁（franksworld）是 AI 味很重的改寫，沒有逐字引句 |

**這一節的結論**：下文所有講者引句都是華爾街見聞的中文轉述，報告裡要標「轉述」。英文名詞（agent swarms、agent-native web、neuro-architected 等）可以用，因為出自章節標題。

### 二、八項計分板（主表 1）

分類規則：**A 已經發生**＝今天就有上市產品或大規模量測；**B 型錄**＝跟 IBM 2026 年上市或展示的產品同名、同說法；**C 真的未知**＝今天的數字還答不出 2027 年的樣子。一項可以同時是 A 和 B。

| # | 預測（講者） | 今天量得到什麼 | 分類 | 一句判定 |
|---|---|---|---|---|
| 1 | AI 原生架構＋agent 群，中央有編排層（Baughman） | 大企業 40% 說在規模化 agent（McKinsey 2026，轉述）；台灣在生產環境跑複雜多步驟 agent 的只有 9.8%（CIO Taiwan）；同算力下單一 agent 追平或勝過多 agent、成本最多低約 3 倍（2026-12-18 預印本，轉述）；Gartner 預測 2027 年底前超過四成 agent 專案會被取消 | B | 「agent 在上線」量得到，「成群比單一好」「從頭重寫成 AI 原生」量不到；說法和 watsonx Orchestrate 產品頁幾乎一樣 |
| 2 | Agent 原生網路：給 agent 的第二個介面（Keen） | 流量面：2026 年 HTML 請求約 60% 來自機器人，人類請求成長 27%、自動化請求成長 94%；介面面：前 20 萬網域裡 Markdown 協商 3.9%、AI 使用偏好宣告 4%、MCP 伺服器卡加 API 目錄不到 15 個網站；WebMCP 2026-06 才進 Chrome 149 試用 | A（流量）＋C（介面） | 訪客已經到了，第二個入口幾乎沒人蓋 |
| 3 | 神經架構 AI：從數兆瓦回到 20 瓦（Baughman） | 人腦約 20 瓦（PNAS 2021）；資料中心用電 2024 年約 415 TWh、2025 年約 485 TWh（IEA，轉述）；IBM NorthPole 研究原型：288 張卡、30 kW、跑 8B 模型 | B＋C | 能效是真問題，但「神經架構」沒有可量的定義；最接近的實物是 IBM 自己的研究晶片 |
| 4 | 持續學習：agent 邊做邊更新模型權重（Keen） | 產品：Cursor 2025-09 起用線上強化學習每 1.5–2 小時滾一版補全模型（全體共用，不是個別 agent）；論文：持續學習基準 CLE 最好的系統只過 47.7% 關卡；連續寫入 20 個新事實後，舊事實答對率 1%（用重複句）對 46%（用多樣改寫） | C | 「模型從使用中學」已有產品雛形，「每個 agent 改自己的權重」今天沒有可量的部署，遺忘仍是主要問題 |
| 5 | 長時程 agent：可靠度從 99% 到 99.9%，長度每幾個月翻倍（Keen） | 0.99^100≈36.6%、0.999^100≈90.5%（自己算，跟轉述一致）；METR 時間跨度翻倍 3.61 個月（95% 信賴區間 2.08–4.94），照趨勢 2027-07 碰到題組上限 200 小時；METR：時間跨度不是 AI 能獨立工作的時數 | C（量得到但口徑錯位） | 八項裡最量得到的一項，但影片把「題目長度」講成「獨立工作時間」 |
| 6 | 自主科學發現：agent 篩假說，只把最好的送進實驗室（Baughman） | METR 2026-08 筆記：漏洞發現明顯加速、數學有些加速、演算法最佳化看不到加速；AutoDNA（Nature 2026-11，中國上海團隊）自動跑 20 多種儀器、11,000 多步，人只補耗材 | C | 能自動驗證的領域在加速，「送進試管」的閉環還是單一實驗室的個案 |
| 7 | Agent 身分與認證，含「技能證書」（Baughman） | IBM Agent Identity 2026-10-26 GA；NIST NCCoE 概念文件（2026-02-05）收到 600 多位評論者，第一個示範場景是軟體開發流程；Gartner 把「AI Agent Identity」列為 2027 策略趨勢；台灣金管會 2026-10-13 發布代理 AI 安全諮詢文件 | A＋B | 身分已經是產品和標準草案；「技能證書」沒有找到任何標準，是這項裡唯一真的往前一步的部分 |
| 8 | AI 配對延伸到寫程式以外，例如剪片（Keen） | Adobe 2026-06-18 在 Premiere 等五個軟體推出 AI 助理公測，能分素材、批次改名、標記、從時間軸組出初剪（轉述）；Claude.ai 對話裡寫程式類占 35%（2026-02，廠商自報） | A | 影片舉的例子半年前已經公測，預測的是今天 |

**圖 1（建議）**：八格矩陣，橫軸「今天量得到多少」（沒有／部分／很多），縱軸「跟 IBM 產品的距離」（同名／相關／無關），八個點標上去。左上角（量不到、跟產品同名）就是最該打問號的。

**這一節的結論**：八項裡 1、3、7 三項跟 IBM 2026 年上市或展示的東西同名；2、7、8 三項今天就有大規模量測或已上市；剩下 4、5、6 三項是真的要等的，而且今天的數字都比影片保守。

### 三、三項深一點的核對

#### 3-1　Agent 身分：從預測變成型錄只花了兩個月（主表 2）

| 事實 | 日期 | 來源 | 驗證 |
|---|---|---|---|
| IBM Agent Identity 產品頁：「The identity control plane for agentic AI」；功能是發現、註冊、驗證、授權、治理 agent，整合 IBM Verify、HashiCorp Vault、watsonx Orchestrate，也跟 Microsoft Entra ID、Okta、Ping Identity 並用 | 查詢日 | [IBM 產品頁](https://www.ibm.com/products/agent-identity) | 【原文】 |
| IBM 新聞室 TechXchange 2026 列表：〈IBM Agent Identity is now generally available〉2026-10-26；〈IBM Introduces Identity and Control for AI Agents〉2026-10-27，寫「understand who owns each agent, control what it can access, and trace its actions」（知道每個 agent 歸誰、控制它能碰什麼、追蹤它做了什麼） | 2026-10-26／27 | [IBM Newsroom TechXchange 2026](https://newsroom.ibm.com/tech-xchange-2026) | 【原文】（列表摘要；全文新聞稿沒開） |
| 影片裡 Baughman 的說法（轉述）：每個企業的 agent 身分正擴展到數萬個；每個 agent 要有專用身分，不用靜態 API 金鑰或借用使用者憑證；要驗證誰擁有、能碰哪些工具；要發「技能證書」 | 2026-12-21 | 華爾街見聞轉述 | 【轉述】 |
| NIST NCCoE 概念文件〈Accelerating the Adoption of Software and Artificial Intelligence Agent Identity and Authorization〉，問的是識別、授權、稽核、不可否認，以及防提示注入 | 2026-02-05 | [NIST 公告](https://www.nist.gov/news-events/news/2026/02/new-concept-paper-identity-and-authority-software-agents) | 【原文】 |
| 收到 600 多位評論者意見；第一個示範場景放在軟體開發流程（DevSecOps）；改成滾動收意見、沒有固定截止日 | 2026-09-29 | [NIST 更新](https://nist.gov/news-events/news/2026/09/comments-software-and-agentic-ai-identity-concept-paper) | 【原文】 |
| Gartner 2027 策略科技趨勢列「AI Agent Identity」；預測 2028 年 25% 的企業資安事件可追溯到 agent 濫用（沒管好的機器權限、舊式憑證） | 2026-10-20 | [Gartner 新聞稿](https://www.gartner.com/en/newsroom/press-releases/2026-10-20-gartner-identifies-the-top-strategic-technology-trends-for-2027) | 【原文】 |
| IETF Web Bot Auth 工作組（機器人和 agent 對網站自我證明身分）運作中，2026-07 IETF 126 討論 HTTP 訊息簽章草案；還沒查到成為 RFC | 2026-07 | [IETF datatracker](https://datatracker.ietf.org/group/webbotauth/about/) 搜尋摘要 | 【轉述】 |
| 「技能證書」（skill certification，用可驗證憑證證明 agent 在某任務上的可靠度）：沒找到任何標準或草案 | 查詢日 | 搜 NIST、IETF、OpenID、W3C 公開頁 | 推論：目前是 IBM 講者自己的延伸 |

**這一節的結論**：影片播出時，「agent 身分」已經不是預測：標準機構在寫、Gartner 在列、IBM 已經在賣。真正屬於 2027 的只有「技能證書」那半句。這是「預測＝型錄」最清楚的一例，報告可以拿它當示範。

#### 3-2　Agent 原生網路：流量已經到了，入口沒人蓋

| 事實 | 期間 | 來源 | 驗證 |
|---|---|---|---|
| 2026 年 Cloudflare 網路上 60% 的 HTML 請求來自機器人；流量穩定的網站上，人類請求（所有內容類型）成長 27%、自動化請求成長 94%：「bots became the majority because their ranks grew faster, not because people went away」（機器人變多數是因為長得快，不是人離開了） | 2026 全年 | [Cloudflare 2026 Radar 年度回顧](https://blog.cloudflare.com/radar-2026-year-in-review/)（2026-12-16） | 【原文】 |
| 已驗證機器人裡，搜尋爬蟲 11 月占 19%、AI 訓練爬蟲 18%；Google 的占比從 1 月 37% 降到 11 月 26% | 2026-01 至 11 | 同上 | 【原文】 |
| 代表使用者行動的 AI agent 請求裡，Claude 9 月超過 ChatGPT，第四季平均占 50% | 2026 Q4 | 同上 | 【原文】（揭露：Anthropic 是被量的一方，本稿由 Claude 撰寫） |
| 前 20 萬網域掃描：78% 有 robots.txt；4% 在 robots.txt 宣告 AI 使用偏好；Markdown 內容協商 3.9%；MCP 伺服器卡和 API 目錄（RFC 9727）合計不到 15 個網站 | 2026-04-17 | [Cloudflare〈Agent Readiness〉](https://blog.cloudflare.com/agent-readiness/) | 【原文】 |
| 同文：測 7 個 agent，只有 Claude Code、OpenCode、Cursor 預設送 `Accept: text/markdown` | 2026-02 | 同上 | 【原文】 |
| WebMCP（網頁直接向 agent 宣告「這個按鈕是做什麼的」）2026-06-09 在 Chrome 149 開放 origin trial（限時試用）；Blink 意向文件寫試用 M149–M156，預計 M157 上線 | 2026-06 | [Chrome Developers](https://developer.chrome.com/blog/ai-webmcp-origin-trial) | 【原文】；M157 時程【轉述】 |
| MCP：Anthropic 2025-12-09 宣布捐給 Linux 基金會下的 Agentic AI Foundation 時，說公開伺服器超過 1 萬個、SDK 每月下載超過 9,700 萬 | 2025-12 | [Anthropic 公告](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation) | 【原文】（廠商自報） |
| MCP 官方註冊表目前登錄約 10.2 萬個不重複伺服器（其中約 7.3 萬個有遠端端點）；註冊表是自願登錄，不等於使用量，見附錄 A | 2026-12-22 | [registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io/v0.1/servers) | 【原文】（自己數的） |

**圖 2（建議）**：左右兩根對比長條。左：「來網站的訪客有多少是機器人」60%；右：「網站有多少準備了給 agent 的入口」Markdown 3.9%、AI 偏好 4%、MCP 伺服器卡＋API 目錄 ≈0%（<15/200,000）。一句圖說：訪客到了，門還是給人開的。

**這一節的結論**：Keen 說「越來越多流量來自 agent」，2026 年已經是事實；說「服務商會提供第二種介面」，到 2026 年 4 月幾乎沒有網站做。2027 年真正能對帳的是右邊那根長條會不會長起來。

#### 3-3　長時程：量得到，但影片講錯了量的是什麼

| 事實 | 期間 | 來源 | 驗證 |
|---|---|---|---|
| 影片（轉述）：100 步、每步 99% 可靠，整體成功約 37%；99.9% 則約 90%；智能體獨立處理任務的長度每幾個月翻一番 | 2026-12-21 | 華爾街見聞轉述 | 【轉述】 |
| 0.99^100 = 0.366；0.999^100 = 0.905 | — | 自己算 | 【原文】（算式） |
| METR：TH1.1＋TH2 合併題組，時間跨度約每 3.61 個月翻倍（95% 信賴區間 2.08–4.94），約 110 天；「naive extrapolation would imply that models reach a 50% time horizon equal to the longest score threshold on our task set (200 hours) in July 2027」（單純外推，2027 年 7 月會碰到題組最長的 200 小時） | 2026-11-20 | [METR Q4 2026 更新](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) | 【原文】 |
| 同文：可驗證的 TH2 子集，公開前沿模型時間跨度最高約 27 小時；標題就寫「getting harder to measure」（越來越難量） | 2026-11-20 | 同上 | 【原文】 |
| METR 2026-01-22 筆記：「Time horizon is not the length of time AIs can work independently」（時間跨度不是 AI 能獨立工作的時間） | 2026-01-22 | 經 Q23〈[ai-19-percent-40-hours](https://imitator.ai-apps.work/r/ai-19-percent-40-hours)〉頁 02 | 【轉述】（Q23 已開原文；本稿沿用，不重開） |
| 換算：3.61 個月翻倍 ≈ 一年約 10 倍（2^(12/3.61)≈10.0） | — | 自己算 | 推論 |

**這一節的結論**：可靠度那筆帳是對的，而且跟 METR 的另一個發現同方向：要求八成成功的時間跨度比五成短很多（Q23 有數字）。影片錯在把「題目長度用人類要花多久來算」講成「agent 能自己做多久」，這正是 Q23 頁 02 澄清過的誤讀，報告連過去就好。另一個可以順手講的巧合：3.61 個月翻倍換算下來正好約「一年 10 倍」，就是 Q226 裡 Elad Gil 那個沒有單位的「10X」唯一對得上的一把尺。

> **給 Q226 的回饋**：Q226 研究稿第 95 列把 METR TH1.1 的翻倍時間標成「轉述（只看到 Manifold、Digg 摘要）約 89–131 天」。METR 2026-11-20 原文已經可以直接引：合併題組 3.61 個月（110 天），先前 TH1.1 是 105 天。Q226 下一版可以改成【原文】。

### 四、其他五項的核對（細表在附錄）

**1　AI 原生架構＋agent 群**
- IBM watsonx Orchestrate 產品頁：「coordinates agents, tools, workflows and foundation models across your enterprise from a centralized orchestration layer」（從一個中央編排層協調全公司的 agent、工具、流程和基礎模型）【原文】，[產品頁](https://www.ibm.com/products/watsonx-orchestrate/multi-agent-orchestration)。影片裡 Baughman 說的「編排層負責分配工作並確保所有智能體集群相互通信」（轉述）幾乎是同一句話。
- IBM 去年也這樣預測：IBM Think〈The trends that will shape AI and tech in 2026〉（2026-01-01）裡，IBM 的 Chris Hay 說 2026 年「agent control planes and multi-agent dashboards becoming real」，IBM 研究院的 Ismael Faro 講「orchestration... across agent swarms」【原文】，[IBM Think](https://www.ibm.com/think/news/ai-tech-trends-predictions-2026)。**同一家公司連兩年把「agent 群＋編排」列為明年趨勢**。
- 採用數字：McKinsey〈The state of AI in 2026〉，營收 10 億美元以上的大企業 40% 說在規模化 agent（前一年 27%），小企業持平 22%，樣本 1,719 份【轉述】（PDF 和網頁都打不開：503／502）。
- 反方數字：2026-12-18 預印本〈What Do Additional Agents Buy?〉，固定工作流程和推論算力後，Sonnet 5 與 Gemini 3.8 Flash 上最佳化的單一 agent 追平或勝過多 agent，成本和延遲最多低約 3 倍【轉述】（經 Q221 GPT 初稿，arXiv 2612.28759 摘要）。
- Gartner 2025-06-25：「Over 40% of agentic AI projects will be canceled by the end of 2027」，原因是成本、價值不清、風險控管不足；並估計數千家 agent 廠商裡「只有約 130 家是真的」，其餘是「agent washing」（把舊的聊天機器人、RPA 改名叫 agent）【原文】，[Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027)。

**3　神經架構 AI**
- 「20 瓦」：PNAS 2021 Balasubramanian〈Brain power〉寫大腦「on an energy budget of 20 W」；同期 Levy 與 Calvert 算出皮質灰質約 3 瓦、出自葡萄糖攝取推得的 17–20 瓦，而且通訊耗能是計算的 35 倍【原文】，[PMC8364152](https://pmc.ncbi.nlm.nih.gov/articles/PMC8364152)。所以「20 瓦」是整顆腦的上限估計，真正「算」的那部分更少。
- 「數兆瓦」：影片沒有給出處。IEA 2025 年的《Energy and AI》估 2024 年全球資料中心用電約 415 TWh；IEA 2026 年 4 月更新說 2025 年成長 17%、AI 專用資料中心成長約 50%，總量約 485 TWh【轉述】（IEA 頁面被 Cloudflare 驗證擋住，沒有繞過）。
- IBM 自己的實物：NorthPole 研究原型系統，288 張卡、18 台 2U 伺服器、30 kW、可同時跑 3 份 Granite-3.3-8B，論文自稱「ideal for deploying agentic workflows」【原文】，[arXiv 2511.15950](https://arxiv.org/abs/2511.15950)（2025-11-20）。論文寫明是 research prototype，效能倍數都是 IBM 自己跟特定 GPU 比。
- 判定：影片把「系統 1／系統 2」連續體講成架構方向（轉述），這是心理學比喻，沒有可量的指標；2027 年能對帳的只有「資料中心用電」和「有沒有非 GPU 架構進到商用推論」。

**4　持續學習**
- Cursor〈Online RL for Tab〉（2025-09-12）：Tab 補全模型每天處理超過 4 億次請求，用使用者接受／拒絕當訊號做線上強化學習，一個檢查點從上線到收集下一輪資料約 1.5–2 小時；新模型建議少 21%、接受率高 28%【原文】，[Cursor 部落格](https://cursor.com/blog/tab-rl)。這是「模型從工作中學」最接近的量產例子，但它是全體使用者共用一個模型，不是影片說的「每個 agent 給自己的軌跡打分、更新自己」。
- 〈Continual Learning Exam〉（2026-10-25 預印本）：50 多位領域專家寫 120 個任務、600 個關卡、89 種職業；17 種模型＋框架組合，最好的只過 47.7% 關卡，五關全過的任務 23.3%；失敗後給回饋再改一次，中位數只多 5.3 個百分點【原文】，[arXiv 2610.33956](https://arxiv.org/abs/2610.33956)。
- 〈Can a Language Model Learn Facts Continually in Its Weights?〉（2026-07-13 預印本）：在 Qwen3 上一次寫入一個虛構事實、連續 20 次後，每次都用重複句訓練的話，前面事實只答對 1%；改用 24 種改寫訓練是 46%【原文】，[arXiv 2607.11020](https://arxiv.org/abs/2607.11020)。這就是影片自己提的「災難性遺忘」，今天的量級。
- 〈Do Agent Optimizers Compound?〉（2026-07-15 預印本）：在 Terminal-Bench 2.0 上反覆最佳化 agent 框架，只有把「回歸檢查」放進迴圈的方法才會越改越好，一般方法遇到新任務會掉到比沒最佳化還差【原文】，[arXiv 2607.14004](https://arxiv.org/abs/2607.14004)。注意：它改的是框架（提示、工具），不是權重。

**6　自主科學發現**
- METR 研究筆記〈Have We Seen an Acceleration in Discoveries?〉（2026-08-14）：用 2026 年 1 月當可能的轉折點，看公開資料的斜率：「Discovery of cyber vulnerabilities has accelerated sharply」（漏洞發現明顯加速）、數學「accelerated somewhat」、「Discovery of optimizations has not shown a dramatic acceleration」（演算法最佳化沒有明顯加速）；七個最佳化序列（CIFAR-10、nanoGPT、Stockfish 等）都沒看到斜率改變，METR 自己說「somewhat of a puzzle」；資料收集是 agent 做的，METR 說可能有錯【原文】，[METR](https://metr.org/notes/2026-08-14-llm-contribution-to-discoveries/)。
- AutoDNA（Nature 659 卷，2026-11-04，作者為上海交通大學等中國團隊）：AI 原生的生物分子實驗室，自動調度 20 多種儀器、超過 11,000 步，人只負責補試劑和耗材；四個應用之一是找到並驗證一個臨床上見過的 KRAS G13D 突變【原文】（摘要；全文付費沒開），[Nature](https://www.nature.com/articles/s41586-026-11228-6)。
- 判定：影片描述的「agent 把假說篩到最好的才送進試管」（轉述），今天有個案（AutoDNA、Google Co-Scientist 預印本），但 METR 的總量資料顯示加速集中在「電腦就能驗證」的領域。2027 年能對帳的是 METR 那幾條序列的斜率。

**8　AI 配對延伸到寫程式以外**
- Adobe 2026-06-18：Premiere、Photoshop、Illustrator、InDesign、Frame.io 的 AI 助理開放公測；Premiere 裡能把素材分進 bin、批次改名、找出訪談問題、加標記、「assemble a working starting point from the timeline」（從時間軸組出初剪）；After Effects 私測【轉述】（iClarified 報導；Adobe 新聞室頁面沒讀到）。
- Anthropic Economic Index（2026-03-24，樣本 2026-02-05 至 02-12）：Claude.ai 對話裡電腦與數學類任務占 35%，個人用途從 35% 升到 42%，寫程式的占比往 API 移【原文】，[Anthropic](https://www.anthropic.com/research/economic-index-march-2026-report)（廠商自報）。
- 判定：Keen 舉的剪片例子，2026 年中就有大廠產品公測。2027 年能對帳的不是「有沒有」，而是「有多少人真的這樣剪」：這就接回 Q226 的「用過 vs 改了做法」。

### 台灣這一格

| 事實 | 日期 | 來源 | 驗證 |
|---|---|---|---|
| 金管會 2026-10-13 發布〈金融業運用代理AI安全諮詢文件〉，徵詢 30 天；資訊服務處處長林裕泰：代理 AI 要當「數位員工」看，「它拿什麼樣鑰匙、可以開什麼樣的門」；分安全治理、風險分級、安全控管三面向，控管涵蓋身分、設備與執行環境、網路、應用與工作負載、資料防護；以客服為例，只整理客訴是中低風險，能直接回信給客戶是中高風險；「未來會朝指引方向邁進，但尚無時間表」 | 2026-10-13 | [中央社](https://cna.com.tw/news/afe/202610130306.aspx) | 【轉述】（金管會原始文件沒開） |
| 同一次：金融業「多數仍在實驗室階段，並未真正上線」 | 2026-10-13 | 同上 | 【轉述】 |
| 金管會 2026 金融業 AI 調查首度納入代理式 AI：33 家使用（證券期貨 15、銀行金控 11、保險 7），多用在資料蒐集、研究報告、程式碼檢核；383 家受調機構中 164 家用 AI（43%，兩年前 29%） | 2026-10-15 | [經濟日報](https://money.udn.com/money/story/5613/9817609) | 【轉述】 |
| CIO Taiwan《2027 CIO Insight 調查》：在已評估或導入 AI 的企業中，34.3% 有代理型 AI 上線，但 24.5% 是輕量（對話式表單、簡單流程觸發），在生產環境跑複雜多步驟任務的只有 9.8%；最大障礙 42.6% 選「缺 AI 代理架構設計人才」；臺大醫院資訊室協理尚榮基：照嚴謹定義「醫院不可能做到 30%」 | 2026-11-05 | [CIO Taiwan](https://www.cio.com.tw/121958) | 【原文】（媒體自辦調查；樣本數本頁沒寫） |
| 資策會 MIC：39% 組織開始用 AI Agent、23% 擴展到企業內部環節 | 2026-09-08 | [風傳媒](https://www.storm.mg/article/11162961) | 【轉述】 |
| 《人工智慧基本法》2026-01-14 公布施行；各目的事業主管機關要在 2028 年 1 月前訂定主管領域的 AI 管理規範與產業指引；數位部負責 AI 風險分類框架與驗證工具；主管機關是國科會 | 2026-05-21 院會 | [行政院](https://www.ey.gov.tw/Page/9277F759E41CCD91/999df6da-6539-4941-913f-5125d684c58d) | 【原文】 |
| 數位部「AI agent 身分」專門規範 | — | 搜數位部、行政院、眾開講 | 沒找到。數位部 2026-05 發布的是「AI 產業人才識別指引」，跟 agent 身分無關 |

**台灣這一格的結論**：台灣最接近「agent 身分與認證」的規則不在數位部，在金管會，而且它的說法（非人類身分、最小權限、可阻斷、可回溯）跟 IBM 產品頁、NIST 概念文件幾乎同一套詞。法律面的時間表是 2028 年 1 月前各部會出管理規範，所以 2027 年底台灣不太可能有通用的 agent 身分規則（推論）。企業面，「有 agent 上線」三到四成、「複雜多步驟在生產環境」一成，跟影片「agent 群成主流」的語氣差一個量級。

---

## 大家怎麼說（溫度計）

1. **「獨立幹活時長又將翻倍」**（華爾街見聞標題，經富途牛牛轉載，2026-12-22，瀏覽 1.6 萬）。對照：METR 的翻倍是真的（3.61 個月），但 METR 說那不是「獨立幹活時長」，是「題目長度用人類要花多久來算」。標題把 Q23 澄清過的誤讀又寫了一次。
2. **「Agent 原生 Web 興起」**（同一篇標題）。對照：流量面對（機器人占 HTML 請求六成），介面面不對（Markdown 協商 3.9%、MCP 伺服器卡幾乎為零）。「興起」要看的是後者。
3. **Theo（T3 Code）〈/swarm is amazing (kinda)〉**（YouTube，2026-12-19；原片自動字幕已對過，見 intake/2026-12-21-theo-swarm.md）：代理群「often doesn't」比較好，適合的工作不到 1/10、接近 1/100，卻占他 1/3 到一半的 PR。對照：這是一線使用者版的「agent 群」，跟影片「智能體集群將成為主流」的語氣相反，但跟「同算力下單一 agent 較省」的預印本對得上。揭露：影片有業配，Theo 推自家產品，Claude 是被比較的對象之一。
4. **英文轉寫站（franksworld 等）**把影片改寫成「ushering in an era defined by collaboration, reliability, and continuous learning」這類句子，沒有任何逐字引句。對照：年底預測片的二手版本幾乎都是 AI 改寫，二次轉述後連講者是誰都會掉，這篇的引句只能標轉述。

## 反方

1. **METR：時間跨度不是工作時數，而且越來越難量。** 這直接打在影片最常被轉述的那一句上。影響：報告裡「每幾個月翻倍」要改寫成「AI 能做完的題目，用人類要花多久來算，每約 3.6 個月翻倍」，不能寫成「agent 能自己做一週」。
2. **Gartner：2027 年底前超過四成 agent 專案會被取消，數千家廠商只有約 130 家是真的。** Gartner 自己也是賣顧問和報告的，但它跟 IBM 講的是相反方向。影響：計分板第 1 列不能只放採用率，要並列取消率預測，2027-12 回來對。
3. **同算力的單一 vs 多 agent 對照（2026-12-18 預印本）。** 影響：「agent 群」的好處有一部分是多花算力買來的，不是架構本身。限制：預印本、只核到摘要。
4. **METR 的「發現有沒有加速」筆記。** 加速集中在漏洞，最佳化沒有。影響：「自主科學發現」這項 2027 年最可能的結果是「某些領域很明顯、整體看不出來」，而不是影片說的「真正的科學突破」。
5. **台灣第一線 CIO 的質疑**（CIO Taiwan）：臺大醫院尚榮基說照嚴謹定義醫院不可能有三成；康達盛通丁平碩說 34.3% 是整份調查「最不像實際現場的數字」。影響：所有「X% 企業已導入 agent」都要先問定義，這也適用 McKinsey 的 40%。
6. **Futurum（分析機構）對 IBM 身分產品的評語**：憑證層是實在的強項，執行期授權才是整個類別更難的問題【轉述】。影響：就算「agent 身分」2027 年普及，也不等於 agent 被管好了。

對結論的總影響：反方都不是說 IBM 錯，而是說它把「方向對」講成「明年成主流」。這正好支持主軸：分清楚哪些是現況、哪些是型錄、哪些是未知。

## 一年後可以對帳的點

| 要對的東西 | 現在的值／說法 | 來源 | 對帳日 |
|---|---|---|---|
| ① 規模化 agent 的企業比例；agent 專案取消率 | 大企業 40%、小企業 22%（McKinsey 2026，轉述）；Gartner 預測 2027 年底取消 >40% | McKinsey 2027 版、Gartner | 2027-12-21 |
| ② 機器人占 HTML 請求；網站準備 agent 入口的比例 | 60%（2026 全年）；Markdown 協商 3.9%、MCP 伺服器卡＋API 目錄 <15 站（2026-04） | Cloudflare 2027 年度回顧、Radar「Adoption of AI agent standards」 | 2027-12-21 |
| ②' WebMCP 有沒有正式上線 | Chrome 149 origin trial，預計 M157 | Chrome 版本紀錄 | 2027-12-21 |
| ③ 資料中心用電；非 GPU 架構進商用推論 | 約 485 TWh（2025，轉述）；NorthPole 仍是研究原型 | IEA、IBM | 2027-12-21 |
| ④ 有沒有主流產品讓個別 agent 更新自己的權重；CLE 最好成績 | 沒有（只有 Cursor 式全體線上 RL）；47.7% 關卡 | 各家產品公告、CLE 排行 | 2027-12-21 |
| ⑤ METR 時間跨度翻倍時間；有沒有碰到 200 小時上限 | 3.61 個月；外推 2027-07 碰到 200 小時 | METR | 2027-07-31、2027-12-21 |
| ⑥ METR 那幾條發現序列（漏洞、數學、最佳化）的斜率 | 漏洞明顯加速、最佳化沒有 | METR notes／repo | 2027-12-21 |
| ⑦ NIST NCCoE agent 身分專案有沒有出實作指引；金管會諮詢文件有沒有變成指引；有沒有任何「agent 技能證書」標準 | 概念文件＋意見摘要；諮詢文件無時間表；技能證書無 | NIST、金管會 | 2027-12-21 |
| ⑧ Adobe 等 AI 助理有沒有脫離公測、有沒有公布使用數字 | 2026-06 公測，無使用數字 | Adobe 財報、新聞室 | 2027-12-21 |
| IBM 下一支年底預測片，有幾項跟這支重複 | 2026 → 2027 已重複「agent 群＋編排」 | IBM Technology | 2027-12-31 |

## 鉤子和標題方向

1. **流行說法對上資料：「agent 能自己做的時間每幾個月翻倍」。** 數字真的在翻倍（3.6 個月），但翻倍的不是那個東西。成立的原因：這句話跨 Q23、Q226、本篇都出現過，聽眾最可能已經聽過。標題方向：〈每 3.6 個月翻倍的，不是 AI 能自己做多久〉。
2. **一個具體畫面：預測片播出時，預測已經在賣。** 10 月 26 日 IBM Agent Identity GA，12 月 21 日 IBM 的影片預測 2027 年 agent 身分會成為需求。成立的原因：日期都是原文、可截圖，不用評論就看得出來。標題方向：〈IBM 預測的 2027，有三項 IBM 已經在賣〉。
3. **一年後對帳：把八項排成計分板。** 成立的原因：年底預測片每年都有，這篇做出一張可以重複用的表（已經發生／型錄／真的未知），2027 年底同一張表再跑一次。標題方向：〈年底 AI 預測怎麼讀：先分三堆〉。
4. **聽眾自己的處境：你的網站有六成訪客不是人。** 成立的原因：Cloudflare 的數字跟每個有網站、有店面的人有關，而「給 agent 的入口」幾乎沒人做，是明天就能檢查的事。

## 跟已做內容怎麼區隔

查詢日 2026-12-22；查了 `questions.md`、`docs/series-map.md`、`runs/2026-W52/api/` 的 Q214／Q226 研究稿、`topics/METR.md`、`gpt-drafts/Q221-draft.md`、`intake/2026-12-21-theo-swarm.md`。

- **Q214〈anthropic-195x-what-it-measures〉（上篇）**：拆 Anthropic「195 倍」在量什麼。重疊：都在問「廠商說的數字在量什麼」。區隔：本篇的對象是預測片，不是內部數字；只在導言帶一句「這是同一個系列的第三種廠商數字」。
- **Q226〈ai-10x-work-not-faster〉（下篇）**：用過 vs 改了做法、Gil 的 10 倍、電力化。重疊：METR 翻倍時間當「10 倍」的換算尺；第 8 項（剪片配對）的「有產品 vs 有人在用」。區隔：本篇只用一句連回 Q226，主軸是「預測＝現況＋型錄＋未知」。回饋：Q226 的 METR TH1.1 數字可以升級成原文（見 3-3）。
- **Q23〈ai-19-percent-40-hours〉／Q36〈ai-lab-internal-models〉**：METR 是誰、時間跨度口徑。照 topics/METR.md 規則：本篇只引 2026-11-20 的 3.61 個月和 200 小時外推，「不是工作時數」那句連 Q23 頁 02，不重講。METR 主題檔在 12/3 之後的新東西：11/20 更新（Q23 已收）、11/30 固定研究任務提升試驗、12/5 OpenAI 困惑度筆記、12/15 隱藏行為研究、12/19 獎勵作弊筆記；本篇只用到 11/20 和 8/14 發現筆記，建議主題檔補一列「Q253：引 3.61 個月、200 小時外推、8/14 發現加速筆記」。
- **Q221（多 agent 比單一強嗎，GPT 初稿）／Q44（一個人管一隊 agent，排隊）／Q55（agent 團隊 vs 產線，候選）／Q50〈self-hosted-agent-side-job〉（自架、角色扮演）**：swarm 主題。本篇第 1 列只放一句預印本結論和 Theo，細節連 Q221；Q50 已上線的角色扮演段可以當延伸閱讀。
- **Q212（Claude Code 最佳實踐轉向環境配置，等你看）**：「harness」（安全帶、框架）在影片裡出現（轉述：保存檢查點、壓縮舊上下文），Q212 講得比較細，只連不講。
- **Q245（老闆裝懂、員工裝嗨，排隊）**：CIO Taiwan 的「定義不清」質疑可以共用，本篇只引一句。

## 還沒查到的

1. **影片逐字稿**：YouTube 字幕要登入，沒繞過；找到的英文轉寫站都是 AI 改寫、沒有逐字引句。為什麼重要：「數萬個 agent 身分」「每幾個月翻倍」「數兆瓦」這幾句要確認原話，特別是 Keen 有沒有說「independently」、有沒有引 METR。建議：用已登入的瀏覽器開字幕，或請 Clarence 像 Theo 那集一樣上傳自動字幕。
2. **IBM 2026-10-27 新聞稿全文、watsonx Orchestrate 10-27 新聞稿全文**：只讀到新聞室列表摘要和產品頁。重要性：確認 IBM 自己的 agent 數量說法（第三方轉述 IBM 引 Gartner「2028 年財星 500 大平均部署超過 15 萬個 agent」）。建議：newsroom.ibm.com 單篇頁。
3. **McKinsey 2026 原始 PDF**：伺服器 503／502。重要性：第 1 列的主數字。建議：換時間重試，或從 McKinsey 網頁版 exhibit 截圖。
4. **IEA 2026 年 4 月更新原文**：Cloudflare 驗證擋住。重要性：第 3 列「數兆瓦」的尺度。建議：用一般瀏覽器開 iea.org 那篇新聞和圖表頁。
5. **金管會〈金融業運用代理AI安全諮詢文件〉原文、金融業 AI 調查原始新聞稿**：只看到中央社、經濟日報。建議：金管會官網新聞稿、公共政策網路參與平臺。
6. **Adobe 2026-06-18 官方新聞稿**：只讀到 iClarified。建議：news.adobe.com 單篇。
7. **IETF Web Bot Auth 草案狀態**：只看到搜尋摘要。建議：datatracker 文件頁，看有沒有 WG 採納或送 IESG。
8. **IBM 去年的同一支影片（AI Trends 2026）**：沒找到影片 ID，只找到 IBM Think 2026-01-01 的文章。重要性：「一年後對帳」鉤子最好的素材是 IBM 自己去年預測了什麼、今年有沒有成真。建議：IBM Technology 頻道播放清單。
9. **「技能證書」**：查不到任何標準。推論：是講者延伸，不是正在進行的標準工作；若要更有把握，可以查 OpenID Foundation 的 agentic AI 白皮書和 W3C Verifiable Credentials 工作組有沒有相關提案。
10. **MCP 2026 年的官方採用數字**：沒找到 Agentic AI Foundation 的一週年數字，只有 2025-12 的 9,700 萬／1 萬。已用註冊表 API 自己數（見附錄），但註冊表只收自願登錄的伺服器，不等於實際部署數。

## 自我檢查

- [x] 一個 A 級可核對數字：METR 3.61 個月（2026-11-20 原文）；Cloudflare 60% HTML 請求（2026-12-16 原文）；Cloudflare 3.9%／<15 站（2026-04-17 原文）；NIST 600 多位評論者（原文）
- [x] 一個有份量的反方：METR「時間跨度不是工作時數」、Gartner 取消率、同算力預印本、METR 發現筆記
- [x] 台灣／聽眾連結：金管會代理 AI 諮詢文件、CIO Taiwan 9.8%、AI 基本法時程；「你的網站六成訪客不是人」
- [x] 一年後對帳點：十列，主要對帳日 2027-12-21
- [x] 三個數字重新核對過：① METR「3.61 months (95% CI 2.08-4.94), or 110 days」與「200 hours in July 2027」（重抓 METR 頁面 grep 原句）；② Cloudflare「60% of requests for HTML content on Cloudflare's network came from bots」「human requests ... grew 27%, while automated requests grew 94%」（重讀年度回顧原文段落）；③ CLE「best-performing system clears only 47.7% of levels and completes all five levels in just 23.3% of tasks」（arXiv API 摘要原句）
- [x] 禁用詞檢查過（全文搜「不只是」「讓我們」「值得注意」「總的來說」「顛覆」「革命性」「炸裂」、驚嘆號：無）
- [x] C 級來源只出現在「大家怎麼說」（Theo、華爾街見聞標題、franksworld）；正文第 1 列提到 Theo 只當「見大家怎麼說」的指引，不當事實依據

---

## 附錄：完整數據

### A. MCP 官方註冊表（自己數）

（見下方，查詢日 2026-12-22，用 `registry.modelcontextprotocol.io/v0.1/servers` 公開 API 逐頁數完）

| 項目 | 數字 |
|---|---|
| API 回傳的全部條目（含同一伺服器的舊版本） | 380,652 |
| 標為最新版的伺服器（＝不重複名稱） | 101,856 |
| 其中狀態 active | 100,296 |
| 其中有遠端端點（remotes，可直接連線，不用自己裝） | 73,369 |

最新版的發佈月份分佈（注意：這是「最新一版」的發佈月，伺服器一更新就會移到近期，所以不是首次登錄月；只能看出最近非常活躍）：2025-09：327｜2025-10：205｜2025-11：127｜2025-12：181｜2026-01：256｜2026-02：792｜2026-03：1,377｜2026-04：1,481｜2026-05：1,898｜2026-06：2,244｜2026-07：3,267｜2026-08：5,374｜2026-09：9,014｜2026-10：14,785｜2026-11：27,001｜2026-12（到 22 日）：33,527。

讀法與限制：
- 二手文章引「2026-05-24 註冊表 9,652 個」【轉述】；跟今天的約 10.2 萬比，七個月約十倍。但沒有逐月快照，無法排除自動化大量登錄（同一作者批次產生大量伺服器）；本稿沒有做作者集中度分析。
- 註冊表是自願登錄，數的是「有人登記」，不是「有 agent 在用」，也不是網站端的「第二個入口」。跟 Cloudflare 掃描的「MCP 伺服器卡 <15 站」量的是不同東西：前者是開發者發佈的工具，後者是一般網站有沒有對 agent 宣告入口。
- 報告用法建議：只當「開發者那一側長得很快」的佐證，不當「agent 原生網路已經來了」的證據。

### B. METR 2026-11-20 其他數字

| 數字 | 原文位置 |
|---|---|
| TH2 可驗證子集單獨看，翻倍 1.65 個月（95% 信賴區間 0.79–3.99），METR 說可能是加速、也可能是題組較單一 | 3.C.1 |
| OpenAI 內部研究任務的資料隱含翻倍約 3.8 個月，跟 METR 的 3.6 個月相近 | 3.C.1 |
| MirrorCode：Opus 5.5 解出 77% 中大型程式重寫題，這類題人類專家要數週到數月 | 第 2 節 |
| 15 場 Al Zimmermann 多月最佳化競賽，最強模型中位數排在人類參賽者第 96–98 百分位 | 第 2 節 |
| 最長的 TH2 可驗證任務跑 48 小時 | 表 1 |

### C. Cloudflare 2026 年度回顧其他相關數字

| 數字 | 期間 |
|---|---|
| AI Gateway 請求：OpenAI 41%、Google 29% | 2026 全年 |
| 73% 的 HTTPS 連線已用後量子加密（年初約 60%） | 2026 |
| 台灣：颱風巴威前，dgpa.gov.tw（人事行政總處停班停課）登上台灣熱門網域第一 | 2026 |

### D. Gartner 2027 相關預測（2026-09-15／10-20 原文）

| 預測 | 年份 |
|---|---|
| 2030 年底前，人、公司、政府建立的超過 100 億個自主 agent 會塞爆公共服務 | 2030 |
| 2029 年 80% 的新應用是「用不到一年就丟」的 | 2029 |
| 2028 年 25% 企業資安事件可追溯到 agent 濫用 | 2028 |
| 2027 年重視資料語意的組織，agent 準確度提高最多 80%、成本降最多 60% | 2027 |
| 2028 年至少 15% 日常工作決策由 agent 自主做出（2024 年 0%）；33% 企業軟體含 agent（2024 年不到 1%） | 2028（2025-06 發布） |

### E. IBM 2026 年產品對照

| 影片的說法（轉述） | IBM 產品／研究 | 日期 | 來源 |
|---|---|---|---|
| 編排層分配工作、讓 agent 群互相溝通 | watsonx Orchestrate「centralized orchestration layer」；Think 2026（5 月）定位為多 agent 控制平面（SiliconANGLE 轉述）；TechXchange 新增 Discover、Contain、Evaluate（Discover、Contain 為技術預覽，轉述） | 2026-05、2026-10-27 | [產品頁](https://www.ibm.com/products/watsonx-orchestrate/multi-agent-orchestration)【原文】 |
| 每個 agent 要專用身分，不用靜態 API 金鑰 | IBM Agent Identity GA；HashiCorp Vault 2.2 加 agent 帳號、自動換憑證（轉述） | 2026-10-26 | [產品頁](https://www.ibm.com/products/agent-identity)、[新聞室](https://newsroom.ibm.com/tech-xchange-2026)【原文】 |
| 模仿人腦能效 | NorthPole 研究原型（288 卡、30 kW） | 2025-11-20 | [arXiv 2511.15950](https://arxiv.org/abs/2511.15950)【原文】 |
| （影片導流） | 說明欄連結到 IBM「What are AI agents?」頁，utm `YT-201-AI-Trends-` | 2026-12-21 | curl 轉址【原文】 |
