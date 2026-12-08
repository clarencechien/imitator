# Q99 v1.1 核實紀錄（2026-12-08）

v1 → v1.1。輸出：`Q99-report-v1.1.raw.html`（`Q99-report.raw.html`、`Q99-report.html` 沒動）。leak-check：0 處；spec_check 10/10（SVG 21、figure 21 全有 datatable、正文表 2、p.mark 10）。ar-tag 已寫成 `AUTORESEARCH · 自動研究 · Q99 · v1.1 · 查詢日 2026-12-08`；`imitator-origin` 改成「autoresearch Q99 · v1.1」。沒 commit、沒發佈、沒跑 report-finish。

Clarence 12/8 要補的四塊、重看立論、核實未核實，結果如下。

## 1. 主軸與結論

**主軸（改前）**
> 機器人進門市，先接走的是客人能自己動手的那一段（點餐、結帳、送餐）；會翻鍋、會炸的機器人十年了還在幾家到幾十家店。

**判斷：主軸站得住，但「機器人」用得太寬，是這篇最大的說過頭。** 照 ISO 8373:2021，點餐平板、自助結帳機不是機器人（沒有會移動或操作東西的驅動機構，判斷是客人在做）。v1 的頁 00 h2「機器人先接走的是點餐和結帳」、pull「機器人進門市，是從不碰食物……的那一段開始的」、tile「工廠對餐旅業，一年買的機器人」都把自助設備算成機器人，或把 IFR 餐旅類當成「餐旅業買的全部機器人」（IFR 方法說明：送餐機器人歸 AP5 運輸物流，不在 AP8 餐旅）。改口後主軸更準，方向沒變。另一處漏掉的反例：飲料補貨手臂已到東京 300 多家（媒體報導），比煮食機器人大一到兩個量級，v1 的圖 8 把「補貨」列為「還是人」是錯的。

**主軸（改後，註解）**
> 門市先交給機器的是客人能自己動手的那一段（點餐、結帳），那一段多半不是機器人；照定義算得上機器人又已量產的是送餐和補貨，會翻鍋、會炸的十年了還在幾家到幾十家店。

跟著改的地方：
- h1 不變。導言第二段「回答三件事」改成四件事，加「哪些其實不算機器人」。
- 頁 00 h2：「先交給機器的是點餐和結帳，那些多半不是機器人；廚房那一格還在試賣」
- 頁 00 第一段、pull、「答案分成三種」段、tile 1 標籤（「工廠對 IFR 餐旅類」並註明送餐另列）、tile 2 說明（41 家不算機器人）
- 頁 01 h2「餐旅業買的」→「IFR 餐旅類的」；頁 00、頁 01 的 p.mark 補一句
- 圖 10（原圖 8）：標題改「前三格交給機器了，其中只有送餐算機器人」；加「飲料補貨・擴大中」一列；「補貨」從「還是人」移出

**結論（新增，頁 00 p.mark 之前的 h3「結論：機器人進門市是真的，先量產的是送餐和補貨，不是煮食」，answer-list，比照 Q78 v1.1）**
- **站得住的。** 照 ISO 定義，點餐平板、自助結帳、券售機、販賣機不是機器人。算得上又量產的是送餐機器人（台灣 17.7% 業者、すかいらーく約 3,000 台）。碰熱鍋熱油的：日本超商 3 家、Flippy 約 14 台、東京的炒鍋／義大利麵機器每種一兩家。工廠 60 萬台對 IFR 餐旅類 5.6 萬台。「機器人搶服務業工作」說早了；「門市自動化已開始」對，只是先上場的多半不是機器人。
- **要有這些條件。** 一，廚房先改得像工廠（中國連鎖炒菜機、Sweetgreen 30 家；而且多半是沒有手臂的產線，算不算機器人有爭議）。二，做不到的那幾個百分點有人補（遠端操作補貨）。三，缺人和工資推、月租和補助拉；「機器變便宜」沒有獨立數字。
- **還不知道的。** 全球煮食機器人台數；全家 2027 年實際裝幾家；遠端操作「一人 50 台、4% 出錯」只有媒體報導；中國炒菜機只有業界和公司說法；東京「一坪」店沒有具名來源。

## 2. 四塊補充

### 2.1 東京一坪大、用中華炒鍋型機器人做義大利麵的小店 —— **查不到，縮成一段＋一張時間軸圖**

- 搜尋：日文「1坪／一坪 パスタ ロボット」「ワンオペ 極小店舗 パスタ 調理ロボット」「自動炒め機 パスタ店 中華鍋型」「ロボットが作るパスタ 立ち食い」、中文「東京 一坪 小店 機器人 炒鍋 義大利麵」「东京 机器人 炒锅 意大利面 小店」、英文「tiny Tokyo pasta shop robot wok」、SoraNews24 站內；TechMagic P-Robo 頁、PRONTO 相關報導。**沒有任何具名報導或店家／廠商公告提到一坪的炒鍋義大利麵店。** 店名、地點、開幕、機器廠商、價格、員工數、每小時份數都無法寫。
- 最接近的（都已開原文）：
  - エビノスパゲッティ丸ビル店，2022-06-30 開，PRONTO＋TechMagic「P-Robo」（機械手臂＋滑軌操作 4 支鍋），約 67.37 ㎡（約 20 坪）、32 席，比一般店少 1–2 人，第一份約 75 秒、之後每份約 45 秒，定食 1,250 日圓（未稅），說 5 年約 50 家（[流通ニュース 2022-06-27](https://www.ryutsuu.biz/report/o062771.html)、[Business Insider Japan](https://www.businessinsider.jp/post-255921)）；P-Robo 4,800×840×2,000 mm、1,000 kg（[TechMagic](https://techmagic.co.jp/en/p-robo/)）。之後店數查不到。「每小時 90 份」只在搜尋摘要出現，沒用。
  - Lawson 北大塚 2025-12-18 起用 I-Robo 2 炒義大利麵 3 種（[ニュースイッチ](https://newswitch.jp/p/47876)）。
  - 同類：花月嵐台場店 2026-05-21（I-Robo 2，[Foods Channel](https://foods-ch.infomart.co.jp/news/295884)）；キッチン MAGIC ROAD 日本橋兜町 2026-10-28（I-Robo 2，[Gourmet Press](https://gourmetpress.net/1490088/)）；味坊「ロボ町中華・炒炒」茨城守谷 2026-08（中國廠商炒菜機約 300 萬日圓、32 席、廚房 1 人外場 1 人，[おなじみ 2026-11-06](https://onaji.me/entry/2026/11/06)）。
- **縮成一段的理由：** 找不到那一家店，展開只會變成「沒找到」的長篇；找得到的同類每個都是一兩家店，正好支持「先問幾家店」，放在頁 05 日本那一小節加一段＋圖 12 時間軸就夠，不另開一節。
- 證據等級：一坪店＝查不到；同類＝已開具名報導／店家新聞稿。

### 2.2 中國 vs 日本 —— **展開成頁 01 的一個 h3 ＋圖 4（不另開一節）**

| 數字 | 中國 | 日本 | 來源 | 判定 |
|---|---|---|---|---|
| 年新裝（2025） | 354,226（+20%，全球 59%） | 36,219（−19%，國內出貨 −18.5%，十年最低） | [IFR 2026-09-24](https://ifr.org/ifr-press-releases/news/five-million-robots-now-operate-in-factories-globally)、[前言 PDF](https://ifr.org/img/worldrobotics/Foreword_WR_2026_-_Industrial_Robots.pdf)、記者會簡報 PDF（pdftotext 抽字） | 已開原文 |
| 運轉存量 | 超過 200 萬（2024） | 450,500（2024，+3%） | [IFR 2025-09-25](https://ifr.org/ifr-press-releases/news/global-robot-demand-in-factories-doubles-over-10-years) | 已開原文；2026 新聞稿無分國存量 |
| 密度舊算法（2023） | 470（第 3） | 419（第 5） | [IFR 2024-11-20](https://ifr.org/ifr-press-releases/news/global-robot-density-in-factories-doubled-in-seven-years) | **已開原文（v1 的「470 未核實」升級）** |
| 密度新算法（2025） | 193（第 19） | 452（第 4） | [IFR 2026-11-12](https://ifr.org/ifr-press-releases/news/robot-density-highest-in-south-korea-singapore-and-germany) | 已開原文；落差原因是推論 |
| 本土品牌市占 | 約 28% → 57%（2024）→ 55%（2025） | — | IFR 2025-09-25、2026-09-24 | 已開原文 |
| 占全球機器人生產 | — | 38% | [IFR 2025-07-15 日文新聞稿 PDF](https://ifr.org/downloads/press_docs/JP-2025-JULY-15-IFR_PRESS_RELEASE_Japanese_language.pdf) | 已開原文 |
| 國家統計局產量（2025） | 工業機器人 77.3 萬套（+28.0%）；服務機器人 1,858.1 萬套（+16.1%） | — | [2025 年統計公報](https://www.stats.gov.cn/sj/zxfb/202602/t20260228_1962662.html) | 已開原文；口徑含出口、家用，不能跟 IFR 比 |
| 服務機器人分國 | IFR 沒公布；人形機器人 174 家一半以上在中國（記者會簡報；摘要寫 171） | — | IFR | — |

- 結論寫法：「裝機量和存量早就超過日本，密度照新算法還沒有；照舊算法 2023 年已超過」。
- **不另開一節的理由：** 主軸是門市，工業機器人的中日比較是背景；放進頁 01「工廠那一邊」最順，一個 h3＋一張圖＋三段。

### 2.3 遠端操作補貨（Telexistence）—— **展開成新的一節（頁 06）＋圖 15、圖 16**

- 規模：2022-08 全家目標 300 家（Bloomberg 經 [The Star](https://www.thestar.com.my/tech/tech-news/2022/08/10/robot-arms-are-replacing-shelf-stockers-in-japans-stores)，含「98% 不需要人」的公司說法、按月付費、全家約 1.6 萬家）；2023-10 約 120 家（[産業タイムズ 2024-01-26](https://www.sangyo-times.jp/article.aspx?ID=13313) 引商業施設新聞，媒體轉述）；Lawson 高輪 2 家（[ロボスタ 2025-06-23](https://robotstart.info/article/2025/06/23/375846.html)）；7-Eleven 東京試用 2025-09（[TX 新聞列表](https://tx-inc.com/ja/press-jp/)，只看到標題）；**東京全家＋Lawson 300 多家**（[Rest of World 2025-10-20](https://restofworld.org/2025/philippines-offshoring-automation-tech-jobs/)，Michael Beltran，已開原文）；**2027-01 起全國「希望店舗」**（[PR TIMES 2026-11-19](https://prtimes.jp/main/html/rd/p/000000045.000027631.html)、[J-CAST](https://www.j-cast.com/2026/11/24519386.html)）。
- 一人顧幾台：約 50 台；約 60 名操作員；約 4% 出錯；月薪 250–315 美元（Rest of World，媒體報導）。
- 自動化比例：先行店飲料補貨一天少約七成、一天最多約 1,800 瓶（新聞稿，公司說法）；先行店數、價格未公布。
- 收資料訓練：新聞稿寫遠端操作的動作資料用來訓練自家機器人基礎模型；Rest of World 寫資料交給 Physical Intelligence，目標轉為完全自主；TX 2025-08-27 宣布機器人動作資料集生成服務（標題）。
- 第三方反方：[SoraNews24 2026-11-18](https://soranews24.com/2026/11/18/familymarts-physical-ai-robot-workers-getting-chilly-reception-in-japan/) 網友反應、加盟主估 120 萬日圓（標未核實）。
- 類似模式的其他公司：沒找到有可核對門市部署數字的；只寫 IFR 簡報把「缺訓練資料」列為人形機器人三大難題。
- **展開的理由：** 這是 v1 漏掉的、規模比煮食機器人大的「門市機器人」，直接修正圖 8 的「補貨還是人」，且是主軸「先接走能隔出來、重複的那一格」的好例子，不離題。

### 2.4 機器人的定義 —— **展開成新的一節（頁 02）＋圖 5**

- ISO 8373:2021 §3.1 robot「programmed actuated mechanism with a degree of autonomy to perform locomotion, manipulation or positioning」、§3.2 autonomy、§3.5 robotic device（例：遠端操作機械手臂）、§3.6 industrial robot（三軸以上）、§3.7 service robot（含 cooking and food handling）——從 [iTeh 公開樣本 PDF](https://cdn.standards.iteh.ai/samples/75539/d229e43cf2da4c9f8e32d68141865244/ISO-8373-2021.pdf) 抽字逐字對過。**注意：題目給的「可程式、多軸」裡的「多軸」只適用工業機器人，一般機器人的定義沒有。**報告照原文寫。iso.org OBP 回 403。
- IFR：[WR 2025 Service Robots 方法說明](https://ifr.org/img/worldrobotics/Sources___Methods_WR_2025_Service_Robots.pdf)——照 ISO；AP8 餐旅＝AP81 食物飲料製備＋AP82 導覽資訊遠端視訊；**送餐機器人歸 AP5**；AGV 是 robotic device；部分類別含 robotic device。2026 年版方法說明沒開到，假設分類沒變（附錄有註）。
- 日本：總務省 2015 年版白書（Shift_JIS 轉碼後逐字）引 NEDO 2014「センサー、知能・制御系、駆動系の3つの要素技術を有する、知能化した機械システム」及 2015「ロボット新戦略」對三要素的保留。經產省 2006 年ロボット政策研究会報告原文沒開到，只用總務省引用的版本。JARA 沒有找到另外的定義文字。
- **報告裡的例子怎麼標（圖 5、頁 05 表加「照定義」欄）：**
  - 機器人：送餐機器人、Flippy、P-Robo、TX 補貨手臂（人接手時＝robotic device）
  - 灰色地帶：I-Robo 2 自動炒鍋（Lawson、花月嵐等）、中國滾筒炒菜機、Sweetgreen／Chipotle 自動產線、整店機器人（各家不同）
  - 自動化設備：點餐平板／點餐機／券售機、自助結帳、7-Eleven 蒸氣拉麵機、自助微波、販賣機；得來速語音 AI＝只有軟體
- **改口徑的數字：** 數字本身沒有被重算（v1 沒有把販賣機或點餐機加進任何「機器人台數」），改的是稱呼與歸類：tile 1 標籤、tile 2 說明、頁 00 文字、圖 10、頁 05 表、頁 01 加 AP5 註。I-Robo 2 是否算 robot 沒有下定論，寫成兩種讀法都說得通（推論）。

## 3. 每個「未核實」的處理結果

| # | 說法（v1） | 結果 | 來源／說明 |
|---|---|---|---|
| 1 | Sweetgreen 自動產線約 35 家、全公司約 287 家（QSR 403） | **已開原文，數字更正** | [Sweetgreen FY2025 10-K](https://www.sec.gov/Archives/edgar/data/1477815/000162828026012520/sg-20251228.htm)：「we utilized the Infinite Kitchen … in 30 of our 281 restaurants」；2025 新店 18 家裝、2024 年 10 家；Spyce 2025-12-29 賣給 Wonder，總對價 1.864 億美元。正文、表、附錄改成 30／281 |
| 2 | Miso「部署在 20 個地點」（只見搜尋摘要） | **已開報導，標廠商說法** | [The Robot Report 2025-06-17](https://www.therobotreport.com/roboworx-aids-miso-robotics-installation-maintenance-flippy-robots/)：「currently deployed in 20 locations」，含 Jack in the Box、White Castle。跟 Fortune 引申報文件的約 14 台並列，註明口徑不同 |
| 3 | 麥當勞與 IBM 結束日期 | **已核實** | [NBC News 2024-06-17](https://www.nbcnews.com/business/business-news/mcdonalds-end-ai-drive-test-ibm-rcna157603)：「no later than July 26」、100 多家。頁 11 那一列刪掉，附錄補日期。NRN 的「年底」是誤讀 |
| 4 | 中國密度舊值 470 | **已開原文** | IFR 2024-11-20。正文改寫成新舊對照（頁 01 新 h3） |
| 5 | 送餐機器人廠商累計 10 萬台 | **升為公司說法** | [投資界 2025-06-11](https://news.pedaily.cn/20250611/108721.shtml)：普渡第 10 萬台下線、累計出貨 10 萬台（含其他機型） |
| 6 | 中國連鎖採購（一家 388 家店；一家 2,000 台、5 萬元） | **部分升級** | 小菜園「824 家裡近 300 家」：[每日經濟新聞 2026-08-15](https://www.mrjjxw.com/articles/2026-08-15/4542940.html)（負責人說法＋中期報告店數）。招股書「3,000 台 × 5 萬元」只見二手報導，和 v1 的 2,000 台不一致，維持未核實；388 家沒找到 |
| 7 | Wendy’s、Taco Bell 語音點餐家數 | **Wendy’s 升級，Taco Bell 維持** | [Restaurant Dive 2025-05-02（Yahoo 轉載）](https://finance.yahoo.com/news/wendy-deploy-drive-thru-ai-103100226.html)：Fresh AI 160 多家，年底含數位菜單板 500 家以上。Taco Bell 只有 CBS「數百家」的搜尋摘要 |
| 8 | 中式快餐約三成用炒菜機 | 維持未核實 | 新華網原頁沒有；其他只見搜尋摘要 |
| 9 | Creator 舊金山店 | 維持未核實 | 搜尋摘要說 SF Chronicle 寫原店無限期關閉、品牌在 Daly City 重開過，原文沒開到 |
| 10 | Clemens 舊版 2.3–3.9%、1.8 萬個工作（VoxEU 403） | 維持 | VoxEU 仍打不開 |
| 11 | 哈佛學者員工調查 | 維持 | 沒有找到原始連結 |
| 12 | 全家主管三句話；「三成以上客人自助結帳」 | 維持 | 公視頁面沒有這些話；沒有其他來源 |
| 13 | 火鍋店送餐機器人肉被拿、食安研究 | 維持 | 沒有原始出處 |
| 14 | 全家自助結帳「超過 1,000 家」另說 | 維持 | — |
| 15 | 台灣 17.7% 的樣本 | 維持 | 中央社、NOWnews 都只有比例，經濟部原表沒找到 |
| 16 | Lawson、7-Eleven 官方新聞稿 | 維持查不到 | lawson.co.jp 沒找到 12 月拉麵新聞稿；激流オンライン 2026-12 報導 3 家，沒提北大塚 |
| 新 | SoraNews24 網友「120 萬日圓」 | 新增，標未核實 | 網友留言 |

統計：v1 標未核實／查不到的 16 項中，升級 7 項（1–7，其中 6、7 為部分），維持 9 項。

## 4. 製作痕跡

- 「這次」全部改寫（頁 04 求人倍率、圖 10 資料表、頁 05 中國、頁 08 台灣、頁 09 第四句、頁 10 反方、附錄說明）。附錄「查詢日都是 2026-12-05」→「2026-12-05 到 2026-12-08」；byline 同步更新、拿掉已能開的 QSR。
- HTML 註解只剩主軸和結構說明（圖數改 21、圖解 4）。leak-check 0 處；另外人工確認沒有「審稿」「研究稿」「補查」「Opus」「Fable」「核實紀錄」。

## 5. 結構

- 頁碼：新增頁 02（定義）、頁 06（補貨），原頁 02–09 改為 03–05、07–11；正文內「頁 02 講的」改「頁 03」。
- 圖號：全部依出現順序重編 1–21（v1 有 11 在 10 前、16 在 14 前的亂序，一併修正）。新圖：4（中日）、5（定義圖解）、12（日本炒鍋機器時間軸）、15（補貨店數）、16（遠端操作圖解）；圖 10（原 8）重畫加一列。每張新圖都有 details.datatable。
- 頁 05 表加「照定義」欄、加補貨一列；頁 10「已經來了」加補貨；頁 11 加 5 列、刪 1 列；附錄加 H（中日）、I（補貨）、J（定義）、K（日本同類機器）四張表。原有有來源的數據都沒刪。
- 390px 寬用 headless Chrome 截圖看過 6 張新／改的圖，沒有文字溢出。

## 6. 還查不到的

- 東京「一坪」炒鍋義大利麵店：完全沒有具名來源。
- エビノスパゲッティ 2022 年之後的店數。
- 全家補貨機器人的先行導入店數、價格；「一人 50 台、4% 出錯」的一手（公司）數字。
- IFR 有沒有把自動炒鍋算進 AP81；WR 2026 方法說明。
- 中國、日本 2025 年分國存量；各國服務機器人數量。
- 經產省 2006 年ロボット政策研究会報告原文；JARA 的定義文字。
- 原本 v1 就列的：中國炒菜機官方數字、Taco Bell、Creator、VoxEU、台灣 17.7% 樣本、加州調薪後點餐機增量、日本餐飲調理職業求人倍率、歐洲。
