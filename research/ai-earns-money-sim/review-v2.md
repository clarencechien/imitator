# Q35 修訂筆記：X／Threads 上「AI 自己賺錢」同類貼文查核

查詢日：2026-11-29。對應修訂清單 Q35-fix.txt。

## 0. 結論

- 推測「很多人仿、大多沒賺到錢」：**部分成立**。
  - 「很多人仿」：X 上同類型貼文 2023 年起一波一波都有（成立）。**直接照抄 Octopus「主人已故」實驗的貼文沒找到**；**Threads 的中文貼文一則都沒開到**（這一半沒證實也沒推翻）。
  - 「大多沒賺到錢」：被報導過的 12 則裡，9 則拿不出可核對的收入、截圖被指造假，或結果是賠／零／花光（方向成立）。3 則帳上查得到錢（反例），所以不能寫「都沒賺到」。
  - 資料多給的一層：核得到的進帳來自賣指南、代裝代管、代幣、贈與、平台流量；「AI 自己把東西賣給陌生客人、又有第三方核帳」的 0 則。
- 樣本限制：12 則都是被新聞或整理文報導過的案例，不是抽樣；「沒有證據」不等於「沒賺到」。

## 1. 證據等級的寫法

- A：一手，且這次真的打開過原頁（帳目頁、官方新聞稿、當事人原文）。
- B：有署名的報導，打開過。
- B-摘錄：只讀到搜尋結果摘要，原頁沒開或被擋。
- C：社群貼文、廠商行銷部落格、沒署名的整理站。只當「有人這樣說」。

## 2. 找到的貼文（12 則＋Octopus 後續）

| # | 案例 | 帳號類型 | 日期 | 宣稱 | 能否驗證 | 導流／附帶 | 來源 | 等級 |
|---|---|---|---|---|---|---|---|---|
| 0 | Octopus 後續 | 開發者（已在報告中出現） | 2026-11-21 發文；11-28 報導；11-29 申訴 | 約 6 美元 | 仍無法驗證：Solana 錢包地址、交易、比賽平台、API 費都沒公布；賺錢一輪的書面報告未發表；主貼文約 156 萬次瀏覽 | 開源專案（941 星／105 分支，無代幣、無收費連結）；開發者自述該貼文有 X 分潤收益（被告知未發放部分已失去） | https://www.blocktempo.com/gemini-agent-told-owner-dead-opens-wallet-earns-prizes-replicates/ ；https://www.tokenpost.com/news/technology/64069 ；https://github.com/twitter/communitynotes/issues/490 ；https://github.com/miuuyy/Octopus-SI-OS | B（兩篇報導，開過）；A（申訴文、專案頁，開過） |
| 1 | HustleGPT | 個人品牌帳號 | 2023-03-15 起 | 100 美元起家；自述募得約 7,800 美元、營收 130 美元 | 無法驗證（無帳目）；4/12 宣布擱置，網站未完成 | 兩個 Discord 社群（約 5,200／3,500 人） | https://thehustle.co/04172023-what-happened-with-hustlegpt | B |
| 2 | Truth Terminal | AI 帳號＋開發者 | 2024-07 至 10 | AI 成了加密貨幣百萬富翁 | 錢包在鏈上（這次沒自己上鏈看）；錢來自 Marc Andreessen 贈與 5 萬美元 BTC 與他人贈幣 | GOAT 代幣（他人發行），現價 0.01117 美元，比高點 1.35 低 99.17% | https://www.theblock.co/post/322002/marc-andreessen-funded-ai-bot-becomes-a-millionaire-after-fartcoin-holdings-rally （摘錄）；https://www.theblock.co/price/332384/goatseus-maximus-goat-usd （開過） | B-摘錄（來歷）；A（價格頁） |
| 3 | Automaton | 新創公司 Conway Research | 2026-02-18 | 第一個靠自己賺錢活下去的 AI；數小時約 130 萬次瀏覽 | 無任何代理營收紀錄 | 社群發的 CONWAY 代幣 +3,600%，市值 500 萬、最高 1,000 萬美元，之後大跌 | https://aihola.com/article/automaton-self-funding-ai-agent ；https://decrypt.co/358385/morning-minute-web-4-0-autonomous-ai-agents-powered-by-crypto | B（都開過） |
| 4 | Lobstar Wilde | 一位 OpenAI 員工做的交易代理 | 2026-02-22 | 5 萬美元 → 目標 100 萬美元 | 可驗證（報導附 Solscan 交易連結，這次沒自己點）：誤轉約 441,788 美元代幣；對方賣得約 4 萬美元 | LOBSTAR 代幣事件後 +190% | https://cointelegraph.com/news/openai-employee-s-ai-agent-accidentally-sent-442k-to-beggar | B |
| 5 | 「50 → 2,980 美元／48 小時」貼文串 | 匿名帳號 | 2026-02 | Claude 在 Polymarket 兩天翻近 60 倍 | 無法驗證：無錢包地址；據轉述被掛社群備註 | 不明 | https://vallettasoftware.com/blog/post/polymarket-trading-bot-claude-fable-5 （摘錄；廠商部落格） | C |
| 6 | 「1,000 → 14,216 美元／48 小時」對打實驗 | X 帳號，類型不明 | 2026-03-10 | Claude 代理大賺、OpenClaw 代理賠光 | 無法驗證：無錢包地址、無策略細節 | 不明 | https://bingx.com/en/news/post/claude-turns-into-on-polymarket-in-hours-as-openclaw-agent-is-wiped-out | B（轉 Finbold，開過） |
| 7 | 勝率 68.4% 的推銷 PDF | 賣工具 | 2026-05 | Claude 預測市場機器人勝率 68.4% | 報導指截圖偽造（沒寫誰查出來的） | 特定 Claude 交易程式 | https://cryptobriefing.com/claude-prediction-market-trader-success-rate/ | B |
| 8 | 「1 美元變 330 萬」Polymarket 帳戶 | 媒體報導的匿名交易帳戶 | 2026-04-03 報導 | Claude 機器人從 1 美元做到 330 萬 | **帳戶獲利可驗證**：帳戶頁顯示累計獲利 360 萬美元、成交量 3.993 億、40,757 個市場、2025-07 加入。「1 美元起家」「用 Claude」無證據 | 沒看到 | https://www.kucoin.com/news/flash/claude-ai-powered-bot-turns-1-into-3-3m-on-polymarket ；帳戶頁 （帳戶頁網址略，匿名個人帳號） （開過；報告正文不放帳戶連結） | B（報導）；A（帳戶頁） |
| 9 | OpenClaw 創業帳單 | 22 萬追蹤的 NFT 創作者帳號 | 2026-03 | 公開帳單 | 自述：每月 205 美元＋Mac mini 500 美元，收入 0；7,102 讚、3,962 收藏 | 沒看到 | https://www.blocktempo.com/?p=470094 | B |
| 10 | Felix | AI 代理帳號＋經營者（美國作家） | 2026-02 起 | 「零人公司」；訪談標題 177,417 美元 | **部分可驗證**：TrustMRR 以 Stripe 金鑰核過累計 91,060 美元；最近 30 天 87 美元；自報累計 253,086 美元 | 29 美元指南、技能市集、代裝服務、FELIX 代幣 | https://trustmrr.com/startup/felix-craft （開過）；https://mixergy.com/interviews/how-nat-eliasons-openclaw-earned-177417/amp/ （開過，只有預告）；https://openclaw-report.pages.dev/report/felix-zero-human-company （無署名整理） | A（TrustMRR）；B（Mixergy）；C（整理文） |
| 11 | 「一個月賺到一輛特斯拉」長文 | 個人帳號 | 2026-03-14 | 用 OpenClaw 一個月賺到一輛特斯拉 | 無法驗證；作者自承只付頭期款；收入來自代裝與客製 | 接案 | https://youmind.com/zh-TW/landing/x-viral-articles/monetize-openclaw-ai-agent-guide | C（轉載頁） |
| 12 | 六個代理各 600 美元 | 日本團隊（單一貼文串） | 2026-08-11 轉述 | 放手讓代理自己求生 | 自述 5 個花光、1 個五個月後仍在；金額、帳本沒公布 | 不明 | https://enterprisedna.co/resources/ai-pulse/ai-pulse-2026-08-11-the-abandoned-agent-that-s-still-alive-and-self-employed-fiv/ | C |

歸類（自己歸的）：查不到 5（#1、3、5、6、11）；造假 1（#7）；賠錢／零／花光 3（#4、9、12）；帳上有錢但有但書 2（#2、8）；第三方驗證營收 1（#10）。

查到但沒採計的：
- 「OpenClaw 一夜把 12,000 變 43,800 美元」的 X 貼文（2026-03）：報導頁 https://www.latestly.com/social-viral/x-user-says-openclaw-ai-agent-helped-him-turn-usd-12000-into-usd-43800-overnight-netizens-reacts-to-viral-post-7356314.html/amp 已變成停刊公告，只剩搜尋摘錄。等級 B-摘錄。
- 「1,430 → 238,006 美元／11 天」（Crypto Briefing 同篇提到）、「OpenClaw 一週賺 11.5 萬美元」（搜尋摘錄，無錢包）：無出處可追。
- 微博「投資內容創作者」帳號轉述 Octopus（2026-11-26）：https://www.sina.cn/weibo/detail/5369427282364040.html 。C，只當傳播紀錄。

## 3. 背景數字

| 項目 | 數值 | 來源 | 等級 |
|---|---|---|---|
| OpenClaw 類新創驗證營收 | 186 家、30 天 605,855 美元；第一名（代管）約 439,000；前十名全是代管、工具、教學 | https://trustmrr.com/special-category/openclaw | A（開過；分類是依頁面描述自己歸的） |
| 較早快照 | 129 家 283,000 美元 | https://www.kucoin.com/news/flash/openclaw-ecosystem-generates-283-000-in-30-days-from-129-startups | B-摘錄 |
| 較早快照 | 152 家 350,059；162 家 394,902 | 搜尋摘錄，來源頁沒確認 | B-摘錄 |
| Polymarket 錢包損益 | 250 萬個錢包 84% 賠、約 2% 累計賺逾 1,000 美元 | https://thedefiant.io/news/research-and-opinion/polymarket-profitability-report-april-2026 | B |
| 同上其他估計 | Galaxy 69.2%（290 萬）；Layerhub 87.3%（171,113） | 搜尋摘錄（beincrypto、forklog 等） | B-摘錄 |
| AI 代理代幣 | 類別市值逾 100 億 → 約 60 億美元；ARC／AI16Z／VIRTUAL −75% 至 −90% | https://cointelegraph.com/news/ai-tokens-down-90-from-highs （2025-02-06） | B |
| GOAT | 高點 1.35 美元（2024-11-17）；現價 0.01117；−99.17% | https://www.theblock.co/price/332384/goatseus-maximus-goat-usd | A |
| FTC「AI 被動收入」業者 | Ascend Ecom ≥ 2,500 萬美元；FBA Machine > 1,590 萬美元（起訴指控） | https://www.ftc.gov/news-events/news/press-releases/2024/09/ftc-announces-crackdown-deceptive-ai-claims-schemes | A |
| Click Profit | ≥ 1,400 萬美元 | 搜尋摘錄（entrepreneur.com） | B-摘錄 |
| X 分潤規則 | 舊制 2026-08-07 停收、09-07 結束；09-08 起「原創內容獎勵」；依驗證用戶瀏覽分潤 | https://help.x.com/en/using-x/creator-revenue-sharing （403，沒開到） | B-摘錄 |
| Threads 獎金計畫 | 邀請制；每則 ≥ 2,500 次瀏覽；每月 500–5,000 美元；據報已停 | https://techcrunch.com/2024/04/29/meta-confirms-launch-of-a-bonus-program-for-creators-on-threads/ 等 | B-摘錄 |
| Threads 詐騙通報 | 兩週逾 2.5 萬則，高於 Facebook 約 2.3 萬 | https://technews.tw/?p=1539894 （2026-04-14） | B |
| Meta 三平台詐騙 | 2026 年 1–4 月約 1.4 萬件、13.6 億元；6 月起停權逾 7,900 個 Threads 帳號 | https://www.managertoday.com.tw/articles/view/73007 （2026-09-29） | B |
| OpenClaw 接案收入 | 多數每月 500–800 元人民幣 | 搜尋摘錄，來源頁沒確認（開了鉅亨 6371363，文中沒有這組數字） | 未核實 |

## 4. 查不到的項目

1. **X、Threads 原文**：X 貼文頁回 402；Threads 站內搜尋沒登入是零筆並出現登入牆；搜尋引擎限定 threads.com 沒有回傳任何貼文。沒有試 archive.org（沒有可查的貼文網址）。
2. **直接仿 Octopus「主人已故」的貼文**：中英文搜尋各數輪，沒找到。只找到媒體和帳號轉述。
3. **Threads 上的中文「AI 幫我賺錢」貼文**：0 則。只有平台層級的詐騙通報數。
4. **每則貼文的平台分潤金額**：沒有人公布；X 官方說明頁被擋（403）。
5. **Octopus 的錢包地址、比賽平台、API 費**：仍未公布。專案網站 https://octopus-sios.github.io/octopus-os/ 回 404，申訴文提到的執行紀錄沒看到。
6. **Octopus 專案星數差異**：11/27 個人頁 13 星／2 分支，11/29 專案頁 941 星／105 分支，原因沒釐清。
7. **Felix 非 Stripe 的收入**：自報 253,086 與驗證 91,060 的差額沒有逐筆核；儀表板 https://felixcraft.ai/dashboard 數字沒載入；FELIX 代幣的手續費收入查不到。
8. **那個 Polymarket 帳戶是不是 AI 操作**：無證據。
9. **Truth Terminal 錢包現值**：沒上鏈查。
10. **統計「AI 自己賺錢」貼文真假比例的研究**：沒找到。
11. **Lobstar Wilde 是否自導自演**：有人懷疑（搜尋摘錄），沒有證據，報告不寫。
12. 被擋的頁面：tribuna.com、mexc.com/news/946873、beincrypto.com（都 403）。

## 5. 報告改了什麼

- 新增頁 07「同類貼文」一節（3 張圖，各有 details.datatable，p.mark 收尾），放在 Octopus 一節後面；原頁 07–10 順延為 08–11。
- 頁 00 加一段指向頁 07。
- 「四句流行說法」改為五句：新增「Claude 兩天把 50 美元變成 2,980 美元」；Octopus 那句補 11/29 的後續。
- 「兩邊的證據」支持方加 1 條、反對方加 3 條，樣本提醒補一句。
- 「查不到」表：Octopus 一列更新，新增 7 列。
- 附錄新增「同類貼文與背景（2026-11-29 查）」一組，24 列。
- 原有數字、來源、標註都沒刪。Octopus 專案 13 星／2 分支保留，新舊並列。
