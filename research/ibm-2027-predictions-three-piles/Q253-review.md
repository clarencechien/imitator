# 審稿：Q253〈IBM 的 2027 年八個 agent 預測：哪些今天量得到，哪些在賣東西〉（Q214／Q226 番外）

查詢日 2026-12-22。

## 結論

**修改後可以，建議獨立成一篇短的番外。** 八項每一項都有今天的一手數字或文件可以對，主要數字這次重開來源都對得上。要修的是兩處講太滿的地方：「三項跟 IBM 產品同名」實際是兩項在賣、一項是研究原型；「影片把題目長度講成獨立工作時間」只能算到中文轉述頭上，因為逐字稿沒拿到。

**最弱的一環：影片逐字稿沒有拿到。** 八項的歸屬和所有引句都來自華爾街見聞的中文轉述（經富途牛牛轉載）。報告能確定的只有章節標題（The Futurist 原樣轉貼的說明欄）和 YouTube oEmbed 的片名、頻道。任何「影片說了 X」的判定，尤其是「獨立」這個詞、「數兆瓦」、「數萬個 agent 身分」，都只能寫成「照轉述」。如果原話其實有引 METR 或有加但書，頁 04 的批評對象要從 IBM 改成轉述者。

## 1. 立論夠了嗎

- 主張「八項是今天的現況、IBM 的型錄和真正未知的混合」撐得住，但要改兩個數法：
  1. **「三項同名」降成「兩項在賣＋一項研究原型」。** watsonx Orchestrate（第 1 項）和 IBM Agent Identity（第 7 項）是產品頁上買得到的東西。NorthPole（第 3 項）論文自己寫 research prototype，沒有在賣。把它算成「型錄」是誇大。
  2. **「編排層」是整個產業的通用詞**，IBM 產品頁用同一句話，不等於講者在唸型錄。能確定的是：IBM 賣這一類產品，而且影片說明欄第一個連結帶著行銷追蹤參數導到 IBM 的 AI agents 頁（這次重新查過轉址，`utm_id=YT-201-AI-Trends-`）。報告照這個強度寫。
- 推論跳太快的一處：研究稿 3-3 寫「影片錯在把題目長度講成 agent 能自己做多久」。華爾街見聞的標題「独立干活时长又将翻倍」是媒體下的，內文「智能体独立处理任务的长度」也是轉述。報告改成「轉述這樣寫，原話沒核到」。
- 證據等級：Gartner 兩份新聞稿這次直接開是 403，沒有繞過；改用搜尋摘要和多家報導交叉確認，報告標「新聞稿頁面這次打不開，依搜尋摘要與媒體報導」。McKinsey 40%、IEA 用電、Adobe 公測、金管會文件維持「媒體報導」或「未核實」。多 agent 預印本這次直接開了 arXiv 摘要頁，可以升一級（日期是 12-17，不是 12-18）。
- 挖深一層（自己算的）：
  - 可靠度每多一個 9，五成機率做得完的步數多十倍：99% 是 69 步、99.9% 是 693 步、99.99% 是 6,931 步。影片的 37%／90% 是這條曲線上的兩個點。
  - IBM Agent Identity 正式上市到影片發布隔 56 天；NIST 概念文件到影片隔 319 天。
  - 金融業用代理式 AI 的 33 家，占受調 383 家的 8.6%、占已用 AI 的 164 家的 20%。
  - 機器人占 HTML 請求 60%，網站支援 Markdown 協商 3.9%，差約 15 倍。

## 2. 主軸

最強的一條：**年底預測片先分三堆再讀：在講今天的、講者公司在賣的、真的要等的。** IBM 這八項，三項在講今天（機器人流量、agent 身分、剪片助理），兩項是 IBM 型錄上的產品（編排、身分），真正要等 2027 的是持續學習、長時程、科學發現，這三項今天的數字都比轉述的語氣保守。

沒有分散。照研究稿建議，swarm 只放一列並註明另有後續；METR 口徑連 Q23 和 Q226，不重講。MCP 註冊表的自數資料、Gartner 其他預測、Cloudflare 其他數字移到附錄。「一年後對帳」不進報告，見文末對帳點。

## 3. 數字對嗎

| 數字 | 稿中寫法 | 這次查到的 | 來源 | 判定 |
|---|---|---|---|---|
| METR 翻倍時間 | 3.61 個月（95% CI 2.08–4.94），110 天；2027-07 外推到 200 小時 | "doubling roughly every 3.61 months (95% CI 2.08-4.94), or 110 days"；"(200 hours) in July 2027"；前一版 105 天 | [METR 2026-11-20](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) | 對 |
| 機器人占 HTML 請求 | 60%；人類 +27%、自動化 +94% | "60% of requests for HTML content on Cloudflare's network came from bots"；"human requests for all content types grew 27%, while automated requests grew 94%" | [Cloudflare 2026 年度回顧](https://blog.cloudflare.com/radar-2026-year-in-review/) | 對 |
| Claude 占 AI agent 請求 | 第四季平均 50% | "by the fourth quarter it averaged 50% of AI agent requests" | 同上 | 對（利益揭露要留） |
| 網站的 agent 入口 | Markdown 協商 3.9%、AI 偏好 4%、MCP 伺服器卡＋API 目錄不到 15 站；前 20 萬網域 | 數字對。分母是「前 20 萬網域再濾掉轉址、廣告伺服器等類別」，不是整整 20 萬 | [Cloudflare Agent Readiness](https://blog.cloudflare.com/agent-readiness/)（2026-04-17） | 對，分母要加一句 |
| IBM Agent Identity 上市 | 2026-10-26 GA | 新聞室列表 "October 26, 2026 IBM Agent Identity is now generally available"；產品頁 "The identity control plane for agentic AI" | [IBM 新聞室](https://newsroom.ibm.com/tech-xchange-2026)、[產品頁](https://www.ibm.com/products/agent-identity) | 對 |
| NIST 評論者 | 600 多位；首個示範在軟體開發流程；滾動收意見 | "more than 600 commenters"；DevSecOps 專案提供第一個實作案例；"on a rolling basis"；發布日 2026-09-29 | [NIST](https://nist.gov/news-events/news/2026/09/comments-software-and-agentic-ai-identity-concept-paper) | 對 |
| Gartner 2028 預測 | 25% 的企業資安事件可追溯到 agent 濫用 | 新聞稿頁 403。搜尋摘要與 TechTarget、Network World：Gartner 用的詞是 breaches（資安外洩），不是 incidents | [Gartner 新聞稿](https://www.gartner.com/en/newsroom/press-releases/2026-10-20-gartner-identifies-the-top-strategic-technology-trends-for-2027) | 有出入：改「資安外洩」，標頁面沒開成 |
| CLE 最好成績 | 47.7% 關卡、五關全過 23.3%、回饋後中位數多 5.3 個百分點 | arXiv 摘要原句一致；120 題、600 關、89 種職務、17 種組合 | [arXiv 2610.33956](https://arxiv.org/abs/2610.33956) | 對 |
| CIO Taiwan | 34.3%／24.5%／9.8%；42.6% | 一致；另有 37.6% 選 API 整合不足 | [CIO Taiwan](https://www.cio.com.tw/121958) | 對 |
| 多 agent 對照預印本 | 2026-12-18，單一追平或勝過多 agent，成本最多低約 3 倍 | arXiv 登錄日 2026-12-17；"SAS match or beat every MAS across our benchmarks, usually at lower cost (up to three times cheaper)"；較舊較弱的模型上多 agent 仍會贏 | [arXiv 2612.28759](https://arxiv.org/abs/2612.28759) | 日期有出入（改 12-17）；補「舊模型上多 agent 會贏」 |

其他重開過、都對得上的：METR 2026-08-14 發現筆記（三句判定、七條最佳化序列、資料由 agent 收集；另補 cURL 漏洞 2025 年 9 個、2026 年到 6/24 是 36 個，Firefox 210 個對 342 個）；Cursor（每天 4 億多次請求、1.5–2 小時、少 21%、高 28%）；Chrome 149 WebMCP origin trial（2026-06-09）；兩篇持續學習預印本與 NorthPole 摘要；Nature AutoDNA 摘要；watsonx Orchestrate 產品頁原句；IBM Think 2026 文章兩句；中央社、經濟日報、行政院新聞稿；Anthropic 兩頁；YouTube oEmbed；The Futurist 轉貼的說明欄；IBM 短網址轉址；IETF webbotauth 文件列表（`draft-ietf-webbotauth-httpsig-protocol-01`，2026-10-29，WG 文件，沒有 RFC）。

沒開成的：PMC 那篇是 reCAPTCHA（沒有繞過，另由網頁擷取工具讀到轉述，內容一致，報告標「未逐字對過」）；Gartner 兩頁 403；McKinsey、IEA、Adobe 新聞室、金管會原始文件維持研究稿的狀態。MCP 註冊表的 10.2 萬是研究稿自己數的，這次只確認 API 還在、格式沒變，沒有重數。

## 4. 反方與台灣連結

- 反方夠份量：METR 自己的口徑澄清、METR 發現筆記、Gartner 取消率、同算力對照預印本、台灣 CIO 對 34.3% 的質疑。補一條對自己不利的：**「編排層」「agent 身分」是全產業都在講的詞**，Gartner、NIST、Microsoft、Okta 都在做，IBM 講它不代表只是在推銷。報告寫進「兩邊的證據」。
- 台灣站得住：金管會諮詢文件（中央社，原始文件沒開）、金融業 AI 調查（經濟日報）、CIO Taiwan、AI 基本法時程（行政院新聞稿原文）。「數位部沒有 agent 身分專門規範」是查不到，不是確認沒有，報告寫成「沒找到」。

## 5. AI 味與 FOMO 檢查

twtone 抓到的冒號提示語、分號和頓號連排，寫報告時拆句處理。twtone 抓不到的：

- 「從預測變成型錄只花了兩個月」：時間順序是反的（產品 10 月上市、影片 12 月發布），改成「影片發布時，產品已經上市 56 天」。
- 「這是『預測＝型錄』最清楚的一例」：對第 7 項成立，但別擴大到全片，改成只講這一項。
- 「標題把 Q23 澄清過的誤讀又寫了一次」：題庫編號不進報告，改成連到那一篇的篇名。
- 「跟影片『agent 群成主流』的語氣差一個量級」：「成主流」是轉述用詞，報告加「照轉述」。
- 「正好約一年 10 倍，就是 Gil 那個 10X 唯一對得上的一把尺」：Q226 已經寫過，報告只連過去，不再說「唯一」。

## 6. 修改清單

1. 所有講者引句標「轉述」，並在頁 00 用一個說明框交代：逐字稿沒拿到，能確認的只有片名、頻道、章節標題。
2. 「三項同名」改成「兩項 IBM 在賣、一項是 IBM 的研究原型」；計分板的分類跟著改。
3. 長時程那一節的批評對象改成「轉述的寫法」，METR 口徑連到〈「AI 讓工程師慢 19%」……〉和 Q226，不重講。
4. Gartner 2028 預測改成「資安外洩」，並標新聞稿頁面沒開成。
5. Cloudflare 掃描的分母補一句「前 20 萬網域濾掉轉址、廣告伺服器等類別」。
6. 多 agent 預印本日期改 12-17，補「較舊的模型上多 agent 仍會贏」；swarm 只留一列，註明另有一篇後續。
7. 利益揭露放頁 00：IBM 賣對應產品；Cloudflare 的 50% 量的是 Claude，而本篇由 Claude 撰寫；Q214／Q226 寫的是 Anthropic。
8. 「一年後對帳」不進報告；AutoDNA、華爾街見聞、富途牛牛寫明中國。

## 對帳點（進題庫對帳簿，不進報告）

| # | 要對的東西 | 現在的值／說法 | 來源 | 對帳日 |
|---|---|---|---|---|
| ① | 規模化 agent 的大企業比例；agent 專案取消率 | 大企業 40%、小企業 22%（McKinsey 2026，媒體報導）；Gartner 預測 2027 年底前取消超過四成 | McKinsey 2027 版、Gartner | 2027-12-21 |
| ①' | 多 agent 對單一 agent 的同算力對照有沒有被推翻 | 最新模型上單一 agent 追平或勝過，成本最多低約 3 倍（預印本） | arXiv 2612.28759 後續、正式發表版 | 2027-12-21 |
| ② | 機器人占 HTML 請求；人類與自動化請求成長率 | 60%；+27% 對 +94%（2026 全年） | Cloudflare 2027 年度回顧 | 2027-12-21 |
| ②' | 網站有 agent 入口的比例 | Markdown 協商 3.9%、AI 偏好 4%、MCP 伺服器卡＋API 目錄不到 15 站（2026-04） | Cloudflare Radar「Adoption of AI agent standards」 | 2027-12-21 |
| ②'' | WebMCP 有沒有正式上線 | Chrome 149 origin trial，預計 M157（時程為媒體報導） | Chrome 版本紀錄 | 2027-12-21 |
| ③ | 資料中心用電；非 GPU 架構有沒有進商用推論 | 約 485 TWh（2025，未核實）；NorthPole 仍是研究原型 | IEA、IBM | 2027-12-21 |
| ④ | 有沒有主流產品讓個別 agent 更新自己的權重；CLE 最好成績 | 沒有（只有 Cursor 式全體共用的線上學習）；47.7% 關卡、五關全過 23.3% | 各家公告、CLE 排行 | 2027-12-21 |
| ⑤ | METR 時間跨度翻倍時間；有沒有碰到 200 小時上限 | 3.61 個月；外推 2027-07 碰到 200 小時 | METR | 2027-07-31、2027-12-21 |
| ⑥ | METR 發現序列的斜率 | 漏洞明顯加速、數學有些、最佳化七條都沒有 | METR notes／repo | 2027-12-21 |
| ⑦ | NIST NCCoE 有沒有出實作指引；IETF Web Bot Auth 有沒有 RFC；金管會諮詢文件有沒有變成指引 | 概念文件＋意見摘要；`httpsig-protocol-01` 仍是草案；無時間表 | NIST、IETF datatracker、金管會 | 2027-12-21 |
| ⑦' | 有沒有任何「agent 技能證書」標準或草案 | 沒找到 | NIST、IETF、OpenID、W3C | 2027-12-21 |
| ⑧ | Adobe 等 AI 助理有沒有脫離公測、有沒有公布使用數字 | 2026-06-18 公測，無使用數字 | Adobe 財報、新聞室 | 2027-12-21 |
| ⑨ | 台灣在生產環境跑複雜多步驟 agent 的比例；金融業用代理式 AI 的家數 | 9.8%（CIO Taiwan）；33 家／383 家 | CIO Taiwan 2028 調查、金管會 2027 調查 | 2027-12-21 |
| ⑩ | IBM 下一支年底預測片跟這支重複幾項 | 2026 年文章與 2027 影片都有「agent 群＋編排」 | IBM Technology | 2027-12-31 |

## 系列檢查

1. **配色和版型**：Q214（帳冊綠，128°）和 Q226（抄表卡，50°）兩篇本身就是不同色系。這篇是番外，照內容另選材料（驗收用的牛皮紙吊牌，28°；戳章墨綠 168°），跟最近三篇的 paper 差 22° 以上、accent 差 68° 以上。eyebrow 寫「番外」，不沿用「上篇／下篇」。頁首頁尾各一條導覽連到兩篇。
2. **內文口徑**：METR 3.61 個月、「一年約 10 倍」跟 Q226 同一來源同一寫法，只連不重講；「時間跨度不是 AI 能連續工作幾小時」連到〈「AI 讓工程師慢 19%」……〉。Theo 的例子 Q226 頁 08 寫過，這篇不再引。沒有推翻前兩篇的結論。
3. **要不要更新前文**：
   - 一定要改：無（番外不在上下篇的導覽裡；要不要在 Q214／Q226 的導覽加一列「番外」等 Clarence 決定系列怎麼編）。
   - 視情況改：Q226 研究稿曾把 METR TH1.1 翻倍時間標成只看到二手摘要，已發佈的 v1.1 內文已直接引 METR 原文，不用動。

## 主題檔要更新的地方（topics/METR.md）

- 補一列「Q253：引 2026-11-20 的 3.61 個月、200 小時外推；引 2026-08-14 發現筆記；口徑連 Q23，不重講」。
- 12/3 之後 METR 新貼文（查詢日 12/22）：11/24 預訓練損失加速的解讀、11/30 固定研究任務提升、12/1 事件調查演練、12/5 趨勢斷點差異的可能解釋、12/11 agents vs adversaries、12/17 Hawk、12/19 獎勵作弊五問。沒有看到對時間跨度數字的新修正。
