# Q127 · 〈SpaceX 併了 xAI 又上市以後，到底是賣火箭還是賣 AI？〉

- 題庫編號：Q127（Q100 下篇）　類別：科技對帳／AI 基礎建設
- 研究日期：2026-12-09（下文「查詢日」皆為此日）
- 驗證標記：**【原文】** 已開原始頁面核對；**【轉述】** 只看到二手整理，精煉成報告前要再開原文
- 結論：**建議做成報告**。SpaceX 自己的 10-Q 已經把「多少是 AI」切成三個部門的數字，答案可以直接用一手資料講；「Elon speed」那半邊有新的、有日期的承諾（30 天翻倍、年底 2.5 到 3 GW），一個月內就能對第一次帳。
- **利益衝突揭露（必放）**：這份研究稿由 Anthropic 開發的模型 Claude 協助撰寫。Anthropic 是本文的主角之一：媒體報導它就是 SpaceX 季報裡占營收 34.5% 的「Customer B」，Anthropic 自己的公開說明書也寫了向 SpaceX 租算力的合約。intake 轉述 Epoch AI 把 Anthropic 列為 Colossus 2 的使用者之一（Epoch 頁面文字這次沒看到使用者欄，待核）。報告提到 Anthropic 的地方都要附這段揭露。

---

## 要回答的一個問題

SpaceX 現在賺的、花的、被估的錢，有多少是 AI？

副問題（報告可以分節回答）：
1. 營收、獲利、資本支出、估值，各有多少落在 AI（SpaceX 叫它「超級智慧」部門，Super Intelligence，簡稱 SI）？
2. 它的「AI 收入」到底是賣什麼：賣 Grok，還是把 GPU 租給別人？
3. xAI 那些「Elon speed」的事蹟（Colossus 122 天、GPU 翻倍、Colossus 2 30 天再翻倍），哪些有出處、花了多久、代價是什麼？
4. 反過來，xAI 給了日期卻延期的有哪些？
5. Tesla 和 SpaceX 的合併為什麼在 12 月 7 日破局，跟「SpaceX 是不是 AI 公司」有什麼關係？（只引用 Q100）

## 一段話答案

一般人的直覺是：SpaceX 是火箭公司，Starlink 是它的金雞母，AI 是 Musk 塞進來的副業。到 2026 年第三季，數字推翻了這個直覺的一半。那一季 SpaceX 營收 146 億美元，AI 部門占 52%，第一次超過 Starlink；資本支出 196 億美元裡，84% 花在 AI 機房。但這個「AI」主要是把 GPU 租出去：一位客戶（媒體報導是 Anthropic）就占全公司營收 34.5%，等於 AI 部門的三分之二。扣掉這一家，AI 只占營收約 17%。所以比較準的說法是：**SpaceX 現在是一家「靠 Starlink 賺錢、把錢和債大量砸進 AI 機房、再把機房租給別的 AI 公司」的公司**；火箭本身（太空部門）營收占 12%、那一季營業虧損。估值有多少是 AI，公司沒拆，市場也沒有單一答案，只能用併購時的價格推一個量級（約兩成，推論）。

「Elon speed」那半邊，有出處的事蹟是真的快（Colossus 1 從開工到上線 122 天，這是 Musk 自己算的；Nvidia 執行長黃仁勳說一般要三年規劃加一年建置），代價也是真的：燃氣渦輪先裝後補許可、全國有色人種協進會（NAACP）提告、跟營造商互告超過 5 億美元。給了日期的 AI 承諾則和 Q100 的結論一致：Grok 3 晚了約七週，Grok 5 從「2025 年底」到今天還沒出來；「Colossus 2 約 30 天翻倍」照他自己季報上講的部署速度算，看起來偏樂觀（推論），2027 年 1 月上旬就能對帳。

## 數據

> 每一條附來源、資料期間、查詢日 2026-12-09。不同版本的數字並列，寫明差在哪。正文表格只留這一張，原始數字放文末附錄。

| 事實／數字 | 資料期間 | 來源 | 驗證 |
|---|---|---|---|
| 營收 145.75 億美元：太空 17.67、連網（Starlink）52.48、SI 75.60 億；SI 占 51.9%（自己算的） | 2026 Q3 | [SpaceX 10-Q](https://www.sec.gov/Archives/edgar/data/1181412/000162828026066880/spcx-20260930.htm) 部門營收表 | 【原文】 |
| 前三季營收 270.83 億：SI 109.39 億，占 40.4%；去年同期 SI 占 16.6%（自己算的） | 2026 1–9 月 | 同上 | 【原文】 |
| 營業利益 27.91 億：太空 −0.07、連網 +23.67、SI +4.31 億；前三季 SI 是 −32.95 億、連網 +52.11 億、太空 −12.11 億 | 2026 Q3、1–9 月 | 同上，部門經營結果 | 【原文】 |
| 部門調整後 EBITDA 88.09 億：SI 49.53 億（56%）、連網 34.99 億、太空 3.57 億 | 2026 Q3 | 同上，非 GAAP 調節表 | 【原文】 |
| 資本支出 195.93 億：SI 164.44 億（84%，自己算的）、太空 16.06、連網 15.43 億；前三季合計 480.69 億 | 2026 Q3 | [SpaceX Q3 財報新聞稿 8-K](https://www.sec.gov/Archives/edgar/data/0001181412/000162828026066482/spaceexplorationtechnologi.htm)；前三季數字見 10-Q 現金流量表 | 【原文】（8-K 經擷取工具讀，部門別資本支出精煉前要再對一次表格） |
| Q4 資本支出指引 350–400 億美元 | 2026 Q4（預估） | [Q3 電話會議逐字稿](https://s21.q4cdn.com/184289198/files/content_files/SpaceX-Third-Quarter-2026-Webcast-Transcript.pdf)，財務長 | 【原文】 |
| 「Customer B」占合併營收 34.5%（前三季 24.2%），全部在 SI 部門；去年同期不到 10%。換算約 50.3 億美元，占 SI 的 66.5%（自己算的） | 2026 Q3 | 10-Q 客戶集中度附註 | 【原文】 |
| Customer B 就是 Anthropic | 2026 Q3 | Bloomberg 引一位匿名消息來源，經 [AI Weekly](https://aiweekly.co/alerts/anthropic-was-345-of-spacexs-q3-revenue-bloomberg-says)、[CellCog](https://cellcog.ai/blog/anthropic-spacex-largest-customer/) 轉述；兩邊文件都沒點名 | 【轉述】 |
| Anthropic 向 SpaceX 子公司租 Nvidia GPU 算力：最多 1,205 億美元、到 2029 年；全部容量交付後（預計 2026-12）每月約 31 億美元；不可取消期 2027-01 和 2027-03 到期，之後任一方提前 90 天通知可解約 | 2026-05 到 10 月簽訂／修訂 | [Anthropic S-1](https://www.sec.gov/Archives/edgar/data/2130357/000162828026067168/anthropicpbc-sx1.htm)（2026-10 申報） | 【原文】 |
| SI 營收組成：解決方案與基礎設施 70.22 億、廣告 5.38 億；其中 Cursor（8 月中併入）6.08 億 | 2026 Q3 | 8-K 新聞稿、10-Q | 【原文】 |
| 「名目算力」（GPU 數 × 每顆的全部耗電，不含冷卻）1.7 GW；6 月底 1.4 GW；一年前 0.6 GW | 2026-09-30 | 10-Q 關鍵指標、8-K | 【原文】 |
| 財務長：10 月底接近 2 GW，「本季末」2.5–3 GW；年底 12 月年化營收 1,000 億美元 | 2026-10-20 說 | Q3 逐字稿 | 【原文】 |
| Musk：每月上線約 20 萬顆 GB300；2027 年底「不少於 13 GW」；2027 Q2 底 44 萬顆 Vera Rubin 訓練叢集；2027 年底年化營收 5,000 億到 1 兆美元 | 2026-10-20 說 | Q3 逐字稿 | 【原文】 |
| 市值約 1.84 兆美元，股價 135.13 美元（IPO 價 135 美元），52 週區間 104.83–225.64 | 2026-12-08 收盤 | [stockanalysis](https://stockanalysis.com/stocks/spcx/)；股數 82.47 億 A 股 + 53.35 億 B 股見 10-Q 封面 | 【轉述】（行情網站；股數【原文】） |
| 市值版本：Investing.com 1.84 兆（12-09）、Public.com 1.75 兆（12-08）、Macrotrends 1.884 兆（12-03） | 2026-12 上旬 | 搜尋結果彙整 | 【轉述】，差在取價日 |
| 營收倍數：用過去四季營收 320.4 億算約 57 倍；用 Q3 年化 583 億算約 32 倍（自己算的） | 2026-12-08 | 同上 | 推論 |
| 併購 xAI 時：合併後 1.25 兆，SpaceX 1 兆、xAI 2,500 億（xAI 占 20%） | 2026-02-02 | [Bloomberg](https://bloomberg.com/news/articles/2026-02-02/elon-musk-s-spacex-said-to-combine-with-xai-ahead-of-mega-ipo)（匿名消息）、[TechCrunch](https://techcrunch.com/2026/02/02/elon-musk-spacex-acquires-xai-data-centers-space-merger/) | 【轉述】；10-Q 寫是同一控制人下的換股合併，沒有收購價 |
| 收購 Cursor 隱含股權價值 600 億美元，商譽 366 億；SI 部門商譽 479 億，占全公司 99% | 2026-08-14 完成 | 10-Q 附註 6、20 | 【原文】 |
| Colossus 2 的 IT 功率 1,246 MW、約 147.5 萬顆 H100 等效；Amazon New Carlisle 1,037 MW、OpenAI Stargate Abilene 824 MW | 頁面更新 2026-12-09 | [Epoch AI 資料中心表](https://epoch.ai/data/data-centers) | 【原文】（經擷取工具讀；資本成本、使用者、2027 Q1 預測值頁面文字沒列） |
| Musk：「Colossus 2 will be ~double that number within ~30 days」（Colossus 2 大約 30 天內會是這個數字的兩倍） | 2026-12-06 X | [Crypto Briefing](https://cryptobriefing.com/colossus-2-double-it-power-30-days/)、[ExplainX](https://explainx.ai/blog/colossus-2-1246-mw-largest-ai-data-center-epoch-double-30-days-claimed-vs-verified-december-2026) | 【轉述】，原貼文沒開到 |
| Colossus 1：100k H100，「from start to finish, it was done in 122 days」（從開始到完成花了 122 天），並說「幾個月內」翻倍到 20 萬 | 2024-09-02 X | [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/xai-colossus-supercomputer-with-100k-h100-gpus-comes-online-musk-lays-out-plans-to-double-gpu-count-to-200k-with-50k-h100-and-50k-h200) | 【轉述】 |
| 黃仁勳：一般的超級電腦「would take normally three years to plan」，再花一年把設備弄起來；「there's only one person in the world who could do that」 | 2024-10 BG2 Pod | [Entrepreneur／Business Insider 2024-10-15](https://www.entrepreneur.com/business-news/nvidia-ceo-jensen-huang-praises-elon-musk-xai-superhuman/481325) | 【轉述】 |
| 從 10 萬翻倍到 20 萬顆 GPU 花 92 天 | 2025-02 宣布 | [Built In](https://builtin.com/artificial-intelligence/xai-supercomputer-colossus) 等 | 【轉述】 |
| Southaven 41 台燃氣渦輪取得永久許可（合計約 1,200 MW），州許可委員會 11 月駁回環團上訴；許可前臨時渦輪 7 月數到 69 台、約 1,775 MW | 2026-03-10 核准；2026-07；2026-11 | [Mississippi Free Press](https://www.mississippifreepress.org/mississippi-permit-board-grants-xais-request-for-41-southaven-gas-turbines-to-power-memphis-data-center/)、[Scientific American 2026-09-09](https://www.scientificamerican.com/article/spacexais-colossus-data-center-is-fueling-a-massive-backlash/)、[Action News 5](https://www.actionnews5.com/2026/11/11/state-rejects-appeal-over-spacexais-air-permit-southaven-facility/) | 【轉述】 |
| NAACP 2026-04-14 告 xAI 的渦輪違反《空氣清淨法》；聯邦政府聲請介入要求駁回，10-19 法院准介入但不准駁回 | 2026-04 到 10 月 | 10-Q 法律程序附註 | 【原文】 |
| SpaceX 子公司告孟菲斯機房的營造商，求償逾 5 億美元；對方反訴並登記約 5.69 億美元工程留置權 | 2026-08 起 | 10-Q 法律程序附註 | 【原文】 |
| 與董事 Gracias 的 Valor 做的 AI 硬體售後租回，被認定為融資，帳上債務 128.97 億美元（自己加總） | 2026-09-30 | 10-Q 關係人交易附註 | 【原文】 |
| Colossus 2 接上 TVA（田納西河谷管理局）500 kV 電網，Musk 說「almost 1 GW」額外電力；TVA 確認接通，但沒確認 GW 數 | 2026-11-29 | [Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/spacex-colossus-2-connects-tva-185701534.html)、[Voltgrid](https://voltgridnews.com/story/spacex-colossus-2-musk-says-tva-link-adds-almost-1-gw-at-500-kv) | 【轉述】，DCD 原文、TVA 聲明沒開到 |
| Tesla 8-K：兩家特別委員會「unable to reach agreement on the terms, including … valuation」，終止合併討論，Tesla 委員會解散、顧問解約 | 2026-12-07 | [Tesla 8-K](https://www.sec.gov/Archives/edgar/data/0001318605/000162828026077532/tsla-20261207.htm) | 【原文】 |
| 談判中的溢價區間 10–30%，談不攏；分析師 Ives（所屬機構以 CNBC 原文為準，未核）說 Tesla 要每股 475 美元以上才談得成 | 2026-12-07 | [CNBC](https://www.cnbc.com/2026/12/07/spacex-and-tesla-terminate-merger-talks.html) | 【轉述】（消息來源） |
| 12-07 股價：Tesla 收盤 −10.36%（CNBC）／−8%（Business Insider）／盤前 −9.4%；SpaceX 收盤 −2.89%（CNBC）／「漲逾 1%」（BI）／盤前 +3.3% | 2026-12-07 | CNBC、BI（Clarence 提供，未開到）、intake | 【轉述】，差在盤前、盤中、收盤 |

### 台灣這一格

1. **Starlink 在台灣**：沒有。2026 年立法院通過放寬低軌衛星外資持股的修法（外界稱「星鏈條款」，三讀月份有 7 月、8 月兩種報導），Starlink 還是沒有申請；它堅持全資子公司經營、談判破局。數位發展部長林宜敬 11 月 9 日在立法院說對方態度不友善、email 不回【轉述】（[Taipei Times 2026-05-17](https://www.taipeitimes.com/News/taiwan/archives/2026/05/17/2003857478)、[INSIDE](https://www.inside.com.tw/article/42868-starlink-taiwan-clause-passed-moda-minister-unfriendly-emails-unanswered)）。中華電信合作的是 Eutelsat OneWeb。台灣聽眾付的 Starlink 帳單是零，SpaceX 營收裡三分之一以上的 Starlink 跟台灣家戶無關。
2. **台灣供應鏈在 Colossus 的角色**：沒找到點名到 Colossus 2 的台廠出貨證據。有的是：Colossus 1 的機櫃一半 Supermicro、一半 Dell（[Glenn Klockwood 筆記](https://glennklockwood.com/garden/systems/Colossus)、ServeTheHome 影片）【轉述】；2026 年 4 月全球 GB200／GB300 機櫃約 8,300 櫃，鴻海約 3,700 櫃、占四成多（[科技新報 2026-05-12](https://finance.technews.tw/2026/05/12/foxconn-leads-quanta-and-wistron-in-ai-server-shipments/) 引外資通路訪查）【轉述】。推論：Musk 說每月上線 20 萬顆 GB300，以台廠在 GB300 機櫃的份額，這批機櫃大部分很可能經過台灣代工廠或其海外廠，但這是推論，不是證據。
3. **台灣的總體數字**：財政部 12 月 9 日公布，前 11 月出口 8,510.2 億美元、年增 47.4%，前 11 月對美出超破 2,000 億美元，財政部說今年外貿「圍繞著 AI 商機運轉」【轉述】（[中央社 2026-12-09](https://www.cna.com.tw/news/afe/202612090292.aspx)）。SpaceX 第四季單季要花 350–400 億美元資本支出，大部分是 AI 機房；它是台灣伺服器鏈終端買家之一，但占多少查不到。

## 大家怎麼說（溫度計）

1. **「30 天後，一座 SpaceX 機房的 AI 算力會比整個歐盟加起來還多」**（法國部落格 MACCUS、印度 RC Labs 等轉貼，2026-12-06 前後，[MACCUS](https://maccus.fr/en/colossus-2-eu-ai-compute/)）。對：Epoch AI 的表上 Colossus 2 確實是目前最大的單一機房。不對：這句的前提是 Musk 的「30 天翻倍」，那還沒發生；而且 Epoch 的 IT 功率和 SpaceX 自己的「名目算力」定義不同，不能直接相加比較。
2. **「SpaceX 已經是 AI 公司了，AI 營收超過 Starlink」**（[KuCoin 快訊](https://www.kucoin.com/news/flash/spacex-ai-segment-surpasses-starlink-as-top-revenue-earner-in-q3-2026)、X 上大量轉貼，2026-10）。對：Q3 單季 SI 52%。不對：前三季合計只有 40%；SI 前三季營業虧損 33 億美元，賺錢的還是 Starlink；而 SI 的三分之二來自一位可以 90 天通知解約的客戶。
3. **「Anthropic 已經跟分析師說，明年中以後不續約」**（X 貼文 2026-11-11，經 [Teslarati](https://www.teslarati.com/spacex-spcx-delivers-blockbuster-q3-results-super-intelligence-booms/)、CellCog 轉述）。這一則沒有任何可以核對的出處。能核對的只有 Anthropic S-1：不可取消期 2027 年 1 月、3 月到期，之後雙方都可以 90 天通知解約。也就是說「可以不續」是合約寫的，「決定不續」沒有證據。
4. **「Elon speed：122 天蓋好全世界最強的 AI 叢集」**（X 上 Musk 粉絲帳號長期引用，例如 @teslaownersSV）。對：122 天是 Musk 自己公布的工期，黃仁勳公開背書過「一般要好幾年」。不對的地方：122 天是事後說的工期，不是事前承諾的期限（Q100 已經排除在準時清單外）；而且速度有一部分來自先裝燃氣渦輪、後補許可。

## 反方

1. **「這不是 AI 公司，是 GPU 房東」**：最有份量的反方來自 SpaceX 自己的文件。Q3 SI 營收的三分之二來自單一客戶的租約，Anthropic S-1 寫明 2027 年第一季以後雙方都能 90 天解約。Musk 在電話會議上說，他刻意簽短約、照現貨價租，賭每瓦算力的價值會上升，續約價格「higher dollars per watt」（每瓦價格更高）【原文】。如果反過來，算力租金下跌、或 Anthropic 換到自家或其他雲端（它的 S-1 同時列了 Amazon、Google、Microsoft、AMD 的算力合約）【原文】，SI 營收可能比漲上來時更快掉下去。SemiAnalysis 說 11 月 B300、GB300 租價比前月降約一成（intake 引述，原文沒開到【轉述】），跟 Musk 的說法方向相反。對結論的影響：「SpaceX 是 AI 公司」要改成「SpaceX 現在的 AI 收入大多是租賃收入，客戶集中」。
2. **代價不在財報的營收行裡**：Scientific American 2026-09-09 的長篇報導整理了 Southaven 臨時渦輪的數量、氮氧化物估算（NAACP 估 33 台未許可渦輪每年 2,508 噸）、住家附近 PM2.5 超標約三分之一天數（監測無法判定來源）【轉述】。聯邦政府站在 xAI 這邊聲請介入（10-Q【原文】）。這不推翻「快」，但說明「快」有一部分是把成本轉給鄰居和法院。
3. **「太空資料中心」**：Musk 在併購 xAI 時說「2 到 3 年內」太空會是最便宜的 AI 算力來源【轉述】（[TechRadar](https://www.techradar.com/ai-platforms-assistants/musk-insists-that-the-lowest-cost-way-to-generate-ai-compute-will-be-in-space-within-three-years-after-spacex-acquired-xai-but-that-timeline-is-more-science-fiction-than-strategy)）。黃仁勳說那「是個夢」，Microsoft 總裁 Brad Smith 說會很意外【轉述】（[Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/spacex-ceo-elon-musk-says-ai-compute-in-space-will-be-the-lowest-cost-option-in-5-years-but-nvidias-jensen-huang-says-its-a-dream)）。到今天 SpaceX 的 AI 營收和資本支出全部在地面機房，季報沒有太空算力的營收。
4. **估值的反方**：1.84 兆美元的市值，用過去四季營收算是 57 倍。這個倍數比較接近 AI 公司而不是火箭或電信公司，但股價在 12 月 8 日回到 IPO 價附近、比 52 週高點低四成（自己算的），市場對「AI 那一段值多少」並沒有共識。

## 一年後可以對帳的點

| 要對的東西 | 現在的值／說法 | 來源 | 對帳日 |
|---|---|---|---|
| Colossus 2 IT 功率是否約翻倍到 ~2.5 GW | Epoch 1,246 MW；Musk 12-06 說「~30 天」翻倍 | Epoch AI、Musk X（轉述） | 2027-01-07 |
| SpaceX 名目算力是否到 2.5–3 GW | 9 月底 1.7 GW；財務長 10-20 說「本季末」2.5–3 | 10-Q、Q3 逐字稿 | 2027-02（Q4 財報；名目到 2026-12-31） |
| 2026 年 12 月年化營收是否達 1,000 億美元 | 財務長說「on track」 | Q3 逐字稿 | 2027-02（Q4 財報） |
| SI 占營收比例 | Q3 51.9%；前三季 40.4% | 10-Q | 2027-12-07（看 2027 Q3 10-Q） |
| 最大客戶占比、Anthropic 是否續約 | Customer B 34.5%；不可取消期 2027-01／03 到期 | 10-Q、Anthropic S-1 | 2027-12-07 |
| 2027 年底算力「不少於 13 GW」 | 9 月底 1.7 GW | Q3 逐字稿 | 2027-12-31（實際用 2028-02 的 Q4 財報對） |
| 2027 Q2 底 44 萬顆 Vera Rubin 訓練叢集上線 | Musk 10-20 說 | Q3 逐字稿 | 2027-07-31 |
| 2027 年底年化營收 5,000 億到 1 兆美元 | Q3 年化約 583 億 | Q3 逐字稿、10-Q | 2027-12-31 |
| Grok 5 是否發布 | 原說 2025 年底；到 12-09 未發布；Musk 11-10 說「2 or 3 months」 | 二手彙整（轉述） | 2027-02-10 |
| Southaven 渦輪訴訟（NAACP 案）結果 | 聯邦政府已介入，未判決 | 10-Q | 2027-12-07 |
| 孟菲斯廢水回收廠是否復工 | 停在半途；市營電力公司執行長轉述 SpaceXAI 總裁說 2027 Q1 可能復工 | Scientific American（轉述） | 2027-04-01 |
| Tesla 與 SpaceX 合併是否重啟 | 12-07 終止；前 Tesla 高管 McNeill 說約半年後可能重談 | Tesla 8-K、CNBC | 2027-06-07 |

## 鉤子和標題方向

1. **流行說法對上資料：「SpaceX 的 AI 營收超過 Starlink 了」**。成立，因為 10-Q 有單季 52% 這個數字，但同一份文件也寫了「一位客戶占 34.5%」，同一張表就能把這句話拆成兩半。標題方向：〈SpaceX 一半營收是 AI，其中三分之二來自同一個房客〉。
2. **一個具體畫面：Musk 在 10 月的電話會議上講 Monty Python 的「起司店」短劇**，說他想跟別的雲端租 GB300 跑推論，每家都說沒貨。成立，因為逐字稿有原話，而且這個畫面同時說明了為什麼他能高價出租、以及為什麼這個價格可能不會永遠高。
3. **一年後（其實是一個月後）對帳：「30 天翻倍」**。成立，因為原話有日期、有基準數字（Epoch 1,246 MW），對帳日 2027-01-07 就在節目上架後不久，可以做成追蹤短片。要避免倒數計時口吻，只寫「1 月上旬會知道」。
4. **聽眾自己的處境：「你用的 AI，可能就跑在孟菲斯的燃氣渦輪旁邊」**。部分成立：Anthropic 租了 Colossus 的算力是 S-1 寫的，但哪些服務跑在哪個機房沒有公開。用的時候要搭配利益衝突揭露，也要講明「跑在哪裡」查不到。

## 跟已做內容怎麼區隔

查了 `/home/user/imitator/archive/report/` 與 `docs/series-map.md`，查詢日 2026-12-09。

- **Q100 `spacex-impossible-vs-elon-dates`（v2.2，2026-12-07）**：重疊在「做得到 vs 準時」框架、Colossus 122 天為何不算準時、Grok 3／Grok 5 一筆帶過、合併時間線與 8-K。這篇只引用它的框架和合併段落，新增的是 SpaceX 財報部門別、Anthropic 合約、xAI 自己的承諾清單和代價。Q100 頁 08 已經說「Colossus 和 Grok 之後會有另一篇專門談」，這篇就是那一篇。
- **Q115（GPU 叢集網路）**：Colossus 的網路架構、外租 GB300、大小叢集租金走勢只引用，不展開。
- **Q79 `ai-plays-diablo-hand-or-brain`**：Grok 能力只引用。
- **`xAI-will-win`（2025 舊版觀點文）、`small-money-on-spacex`、`ownership-token`、`spacex`（AR 行事曆）**：前兩篇有投資觀點，這篇不給投資建議、不談目標價；只引用、不重做。
- **`founder-came-back`（Q64）**：提過 SpaceX 招股書和接班人，這篇不碰治理。

## 還沒查到的

1. **Musk 2026-12-06、12-05 兩則 X 原貼文**：只看到轉述。重要，因為「30 天翻倍」是這篇最有日期的承諾。去 x.com 原帖存檔或 Epoch AI 官方帳號那一串。
2. **Epoch AI 對 Colossus 2 的 2027 Q1 預測**：intake 說 1,776 MW，另一篇查核文說 1,511 MW（2027-02）。Epoch 頁面文字沒列預測值。去 Epoch 的下載資料檔（CSV）或時間軸圖的原始資料。
3. **SpaceX 估值裡 AI 值多少**：公司沒拆，xAI 併購是同一控制人換股、沒有收購價。只有 Bloomberg 匿名消息的 2,500 億。推論：用併購時 xAI 2,500 億加 Cursor 600 億，約占當時合計的兩成多；但 IPO 後 AI 營收成長了九倍，這個比例很可能已經過時。可以找賣方研究的分部估值（SOTP）報告當 B 級參考。
4. **Colossus 1 和 2 各自的 GPU 數**：10-Q 改用 GW 揭露，不給 GPU 數。Colossus 1「超過 22 萬顆」只見於 Scientific American。可以查 SpaceX S-1 是否有截至 2025 年底的 GPU 數。
5. **「名目算力」和 Epoch「IT 功率」的換算**：兩者定義接近但不相同，加上 Epoch 只算 Colossus 2，SpaceX 算全部機房。推論：9 月底 1.7 GW 名目算力若有約 1.2 GW 在 Colossus 2，其餘在 Colossus 1 與其他機房，量級合理；但沒有公司數字可核。
6. **「30 天翻倍」可不可能**：推論（標明是推論）：Musk 自己說每月上線約 20 萬顆 GB300。假設每顆連 CPU、網路約 1.5 到 2 kW，一個月約增加 300 到 400 MW；要在 30 天內再加約 1,250 MW，需要這個速度的三到四倍，除非 Epoch 的基準（據報導用 10 月 28 日衛星影像）已經落後，或有大量已裝機但還沒被 Epoch 計入的建築。每顆 GB300 的全部耗電要再找 Nvidia 規格核對。
7. **Southaven 空污許可原文（Mississippi DEQ）、TVA 聲明、DCD 報導原文、SemiAnalysis 11 月租價**：都只看到轉述。去 MDEQ 許可資料庫、TVA 新聞室、DCD、SemiAnalysis。
8. **xAI 給過日期的其他承諾**：Grok 4「7 月 4 日後」、Grok 2「8 月」原推文（Q100 也沒找到）；廢水回收廠的原始完工日期；Grok Bot「幾週內」企業版大規模部署（10-20 說）的現況。去 xAI 新聞頁、release notes、Memphis 市府紀錄。
9. **Business Insider 2026-12-07 原文**：工具無法開啟，只用 Clarence 提供的摘要。股價數字已並列各版本。
10. **台灣廠商在 Colossus 2 的實際出貨**：沒有任何點名報導。去鴻海、廣達、緯穎法說會逐字稿搜「xAI」「SpaceX」「Memphis」，或美國進口提單資料。

## 自我檢查

- [x] 一個 A 級可核對數字：SpaceX 10-Q 部門營收（SI 75.60 億／總營收 145.75 億）、Customer B 34.5%、Anthropic S-1 的 1,205 億與每月 31 億。
- [x] 一個有份量的反方：SpaceX 與 Anthropic 自己的文件寫明客戶集中與 90 天解約；Scientific American 長篇調查；黃仁勳、Brad Smith 對太空算力的公開質疑。
- [x] 台灣／聽眾連結：Starlink 未在台落地（NCC、數發部）；台灣 AI 伺服器出口與鴻海機櫃份額（轉述）；直接點名 Colossus 的台廠證據沒找到，已寫在「還沒查到的」。
- [x] 一年後對帳點：2027-01-07（30 天翻倍）、2027-12-07（SI 占比、客戶集中）等 12 項。
- [x] 三個數字重新核對過：(1) SI Q3 營收 7,560 百萬美元，10-Q 部門表與 8-K 一致；(2) Customer B 34.5%／前三季 24.2%，重開 10-Q 集中度附註；(3) Anthropic 合約「up to $120.5 billion」「approximately $3.1 billion … per month」，重開 S-1 原文。
- [x] 禁用詞檢查過：沒有「不只是…更是…」「讓我們一起」「在這個快速變化的時代」「值得注意的是」「總的來說」「顛覆」「革命性」「炸裂」、驚嘆號、表情符號。
- [x] C 級來源只出現在「大家怎麼說」：X 貼文、部落格轉貼只在該節；其他節引用的 Musk X 發言都是當成承諾本身（要對帳的對象），標了【轉述】，不是當成事實依據。

---

## 附錄：完整數據

### A. SpaceX 部門別（百萬美元；10-Q 與 Q3 8-K【原文】，占比自己算的）

| 項目 | 太空 | 連網（Starlink） | SI | 合計 |
|---|---|---|---|---|
| 2026 Q3 營收 | 1,767（12.1%） | 5,248（36.0%） | 7,560（51.9%） | 14,575 |
| 2025 Q3 營收 | 1,666 | 3,097 | 813（14.6%） | 5,576 |
| 2026 前三季營收 | 3,348 | 12,796 | 10,939（40.4%） | 27,083 |
| 2026 Q3 營業利益 | −7 | 2,367 | 431 | 2,791 |
| 2026 前三季營業利益 | −1,211 | 5,211 | −3,295 | 705 |
| 2026 Q3 部門調整後 EBITDA | 357 | 3,499 | 4,953 | 8,809 |
| 2026 Q3 資本支出 | 1,606 | 1,543 | 16,444（83.9%） | 19,593 |
| 商譽（2026-09-30） | 0 | 515 | 47,908 | 48,423 |

- SI 季營收推算：Q3 7,560，8-K 說季增 195%，Q2 約 2,563，Q1 約 816（自己算的，Q1+Q2 = 前三季 10,939 − 7,560）。
- Q3 淨利 4,404（含稅務利益與投資未實現利得）；前三季淨損 413。
- 9 月底現金及約當現金 512.94 億、短期有價證券 385.61 億；總債務與融資租賃 389.89 億。
- IPO：2026 年 6 月，每股 135 美元，6.389 億股，淨得 856.75 億。
- 積壓訂單 629.59 億，約 67% 一年內認列。
- Customer A（三部門都有，推測是美國政府，公司未說明）Q3 占 16.6%。
- Starlink 消費型訂戶 1,360 萬（一年前 720 萬），每戶每月營收 Q3 69 美元（一年前 83 美元）。

### B. 「Elon speed」與 xAI 給過日期的事（截至 2026-12-09）

| 事項 | 說了什麼、何時 | 結果 | 分類 | 驗證 |
|---|---|---|---|---|
| Colossus 1 | 2024-09-02 說 122 天完成 | 事後工期，無事前期限；Q100 不算準時 | 快，但不是承諾 | 【轉述】 |
| 10 萬 → 20 萬 GPU | 2024-09-02 說「幾個月內」 | 約 92 天，2025-02 宣布 | 大致兌現（期限模糊） | 【轉述】 |
| Grok 3 | 說 2024 年底 | 2025-02-17 發布，晚約七週 | 延期 | 【轉述】（TechCrunch 2025-01-02） |
| Grok 5 | 說 2025 年底，後改 2026 Q1 | 到 2026-12-09 未發布；最新是 4.x 系列 | 延期中 | 【轉述】 |
| 太空最便宜算力 | 2026-02 說 2 到 3 年內（另有「5 年內」的說法，先後順序待核） | 未到期；目前無太空算力營收 | 未到期 | 【轉述】 |
| 名目算力 2.5–3 GW | 2026-10-20 財務長說「本季末」 | 待 Q4 財報 | 未到期 | 【原文】 |
| Colossus 2 翻倍 | 2026-12-06 說約 30 天 | 待 2027-01 上旬 | 未到期 | 【轉述】 |
| 年化營收 1,000 億 | 2026-10-20 說 12 月 | 待 Q4 財報 | 未到期 | 【原文】 |
| 2027 年底 ≥13 GW、年化營收 5,000 億到 1 兆 | 2026-10-20 | 未到期 | 未到期 | 【原文】 |
| 廢水回收廠 | 原承諾日期未查到 | 停工，傳 2027 Q1 復工 | 延期（日期待核） | 【轉述】 |

### C. 代價清單

- 燃氣渦輪：Colossus 1 申請 15 台，環團空拍到 35 台在運轉（後核准 15 台）；Southaven 臨時渦輪 7 月 69 台、約 1,775 MW，永久許可 41 台約 1,200 MW【轉述】。
- 訴訟：NAACP《空氣清淨法》案（2026-04-14 起）；Grok.com 隱私集體訴訟；與營造商互告（求償逾 5 億 vs 留置權 5.69 億）【原文，10-Q】。
- 財務：Q3 SI 部門因併購 Cursor 認列 12.17 億股份報酬；Cursor 600 億股權價值裡有 230 億用於留才與替換員工股票（財務長）【原文】；與董事關係企業 Valor 的 AI 硬體融資 128.97 億【原文】。
- 社區：渦輪兩英里內至少 10 所學校、27 間教堂；低頻噪音估為背景值 4 到 16 倍；回收水廠停在半途【轉述，Scientific American】。
