# Q160 v3 補查：4680 影片進來以後，線上報告的結論要不要改

- 用途：給編輯改線上報告用的筆記，不是報告。對象是 12/13 上線的〈Tesla 的電池有三成沒裝進車裡〉v2。
- 查詢日：**2026-12-26**。以下網址都是這天開的，另有說明的除外。
- 標記：**【一手】** 打開過 Tesla 文件、BNEF 新聞稿、論文、實驗室自己的頁面。**【逐字稿】** 打開過第三方逐字稿網站。**【轉述】** 打開過報導。**【自己算】**。**【未開原頁】** 擋住或要付費，沒有繞過。
- 限制：SEC 文件用 WebFetch 讀，它常只回片段。本檔引的英文是它回的片段，或 v2 筆記已抄的原句。改稿要用長引文時請再對一次原文。
- 影片只看了 intake 的重點摘要，沒有看影片本身。

---

## 1. 一段話答案

**主結論不用改，要改的是周邊事實。** 「電池約三成進儲能、4680 是車用、儲能用的磷酸鐵鋰幾乎都是買的」三句都還站得住，沒有找到推翻它們的新證據。使用者那句話一半要修、一半要拆：Tesla 2026 年的文件把 4680 寫成「多一個供應來源」和增產用的電池，不是寫成降成本的主力，也查不到它替 Tesla 省了多少。「不一定裝進車」對 Tesla 的全部電池成立，對 4680 不成立，查得到的 4680 都在車上。線上報告有 9 處必改，最急的三處是：Cybercab 已經公布售價 29,990 美元（報告寫沒有公布）；財務長 4 月明講當時卡的不是電池芯，是電池組產能（報告寫 Tesla 沒說清楚）；電池價格用的是 2025 年舊數字，2026 年儲能電池漲了 23%。

---

## 2. 兩半驗證

### 2A. 「4680 只是變成壓低成本的一部分」→ 部分成立，「壓低成本」要換成「多一個供應來源」

**Tesla 在 2026 年怎麼寫 4680**

| 日期 | 文件 | 說法 | 重點 | 標記 |
|---|---|---|---|---|
| 2026-01-28 | [2025Q4 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828026003837/exhibit991.htm) | 「We have begun to produce battery packs for certain Model Ys with our 4680 cells, unlocking an additional vector of supply to help navigate increasingly complex supply chain challenges caused by trade barriers and tariff risks.」 | 供應、關稅 | 【一手】全句另見 [Electrek](https://electrek.co/2026/01/28/tesla-puts-4680-battery-cells-back-in-model-y/) |
| 2026-01-28 | [2025Q4 法說會](https://www.fool.com/earnings/call-transcripts/2026/01/28/tesla-tsla-q4-2025-earnings-call-transcript/) | 財務長：最大限制在電池組，團隊「have been creative in trying to resolve the situation by now putting 4680 cells in nonstructural packs」 | 補產能 | 【逐字稿】 |
| 2026-04 | [2026Q1 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828026026551/exhibit991.htm) | 產能表：德州 4680 40 GWh，Production | 產能 | 【一手】 |
| 2026-04-22 | [2026Q1 法說會](https://remount.co/transcripts/tesla/2026-q1) | Moravy：柏林用自製 4680 做 Model Y 電池組，「ramping up nicely, adding to Berlin's output」 | 增產 | 【逐字稿】 |
| 2026-07 | [2026Q2 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828026049213/exhibit991.htm) | 增產 4680，支援 Cybercab、Semi 和更多 Model Y | 增產 | 【一手】 |
| 2026-10 | [2026Q3 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828026066738/exhibit9914.htm) | 「We continue to increase production of our 4680 cells to support the ramps of both Cybercab and Tesla Semi along with higher Model Y volumes.」 | 增產 | 【一手】全句另見 [Drive Tesla](https://driveteslacanada.ca/news/tesla-4680-battery-chief-bonne-eggleston-leaves/) |

- 這四封股東信都沒有「cost per kWh」這幾個字，也沒有一句說 4680 讓成本下降【一手，WebFetch 全頁比對】。
- 2026Q2、Q3 法說會和 [12/3 股東會](https://remount.co/transcripts/tesla/2026-annual-meeting) 的逐字稿裡，「4680」出現 0 次【自己算，全文搜尋】。股東會上 Musk 點名的是自製磷酸鐵鋰、鋰精煉、正極廠和德州 Megapack 廠。
- 2025 年報讀到的段落沒有「4680」這個詞。它寫的是長期用自家電池芯補充供應商的電池芯【一手】。

**成本的說法，出處都在別的地方**

| 日期 | 誰 | 說法 | 限制 |
|---|---|---|---|
| 2024-10-23 | Musk，2024Q3 法說會 | 扣掉補貼和關稅以後，4680「is tracking to be the most competitive」；「not quite there yet」 | v2 已核。範圍是運到美國落地的電池組 |
| 2025-04 | 當時的 4680 主管 Eggleston，Munro Live 訪談 | 4680 已是 Tesla 每度電最便宜的電池芯（[Not a Tesla App](https://www.notateslaapp.com/news/2658/teslas-senior-director-for-the-4680-cell-interviewed-development-manufacturing-and-whats-next)、[Electrek](https://electrek.co/2026/12/08/tesla-4680-battery-chief-bonne-eggleston-leaves/)） | 【轉述】沒有給數字，沒說含不含抵稅，也沒說跟磷酸鐵鋰比了沒有 |
| 2026-05-26 | Musk，X | 「It will not cut battery costs in half, but it will significantly reduce the cost of battery cathode production」（[The Driven](https://thedriven.io/2026/05/27/elon-musk-confirms-tesla-dry-cathode-tech-could-significantly-reduce-battery-costs/)） | 【轉述】講的是正極生產，不是整顆電池 |

**成本下降有多少歸給 4680：拆不出來**

- 2025 年報：每輛車平均成本下降，原因是銷售組合和「lower material costs」，被固定成本攤提變差和關稅抵掉一部分。儲能單位成本下降，原因是「lower raw material costs」和上海廠增產，被關稅抵掉一部分【一手】。沒有點名 4680。
- 2026Q1 股東信寫「lower material costs」。2026Q2 寫「primarily due to lower inbound duties」，也就是進口關稅變少【一手】。
- 2026Q3 法說會，財務長反而說原物料漲價「continue to add to our cost」【逐字稿】。
- 沒有公開的 4680 每度成本，也沒有各種電池的用量占比。**能寫的只有：Tesla 自己列的原因是材料、關稅、產品組合和工廠增產，4680 沒有被列進去。不要給比例。** 沒有列進去，也不等於 4680 沒有貢獻。

**給編輯的一句話**：4680 從 2020 年的主角，變成好幾個電池來源裡的一個。它的用處有一部分是躲關稅、補產能。它有沒有更便宜，只有 Tesla 自己說過，而且沒給數字。

### 2B. 「都不一定裝進車子裡」→ 要分兩句寫

**Tesla 的電池不一定進車：成立。** 2025 年儲能裝了 46.7 GWh，約占用量三成。2026 年前三季是 36.0 GWh，約 29%。這是報告原本的主張，數字沒有更新的版本，2026Q4 要等 2027 年 1 月。2026Q1 法說會財務長再次說，儲能的電池芯「most of the battery cells are procured from China」【逐字稿】，2026 年也適用。

**4680 不一定進車：目前沒有證據。**

| 產品 | 用不用 4680 | 依據 |
|---|---|---|
| Cybertruck、部分 Model Y、Semi、Cybercab | 用。四種都是車 | 2025Q4、2026Q3 股東信【一手】；Cybercab 另見 [The Next Web](https://thenextweb.com/news/tesla-cybercab-lfp-battery-pack)【轉述】 |
| 新款 Roadster | 還沒量產。報導說會用一種新的 4680 | Drive Tesla 提到【轉述】；細節報導只看到搜尋摘要【未開原頁】 |
| Megapack | 用磷酸鐵鋰。2026Q3 出貨第一批全用自家磷酸鐵鋰的 | 2026Q3 股東信【一手】 |
| Powerwall 3 | 磷酸鐵鋰，供應商沒公開 | v2 已核【轉述】 |
| Optimus 人形機器人 | **Tesla 沒公布。** 韓國媒體寫第二代用 LG 新能源的 2170 三元電池，第三代曾想用自家電池、量產有困難 | [韓國媒體，Daum](https://v.daum.net/v/8RFqQLmjWO)【轉述】，沒有 Tesla 或 LG 的證實 |

- **有過計畫，沒看到產品。** 2023 年 1 月 Musk 在內華達說「we'll also be using 4680 for stationary storage as well」（[Teslarati](https://www.teslarati.com/tesla-elon-musk-confirms-4680-battery-cells-stationary-storage/)【轉述】）。到現在沒有查到任何儲能產品用 4680，內華達後來做的是磷酸鐵鋰。
- 這一條可以放進報告：使用者的直覺有來歷，只是沒有發生。

---

## 3. 影片逐項核對

| # | 影片說法 | 判定 | 查到什麼 | 原始出處 |
|---|---|---|---|---|
| 1 | 第一代 4680 是 232–244 Wh/kg | **成立** | 都是量電芯。論文拆 2022 年車上的電芯：232.5。About:Energy 實驗室：244.0。亞琛工業大學：241。差距來自放電速度和樣本 | [IOP 期刊論文](https://iopscience.iop.org/article/10.1149/1945-7111/ad14d0)【一手】；[About:Energy](https://www.aboutenergy.io/post/tesla-4680-battery-cell-performance-analysis)【一手】；[electrive](https://www.electrive.com/2025/03/07/pem-researchers-analyse-byd-and-tesla-batteries/)【轉述】 |
| 2 | 2170 是 253–269 Wh/kg | **部分成立** | 253 是 About:Energy 量 Model 3 用的 Panasonic 2170，和 4680 的 244 同一個實驗室。269 只見於媒體，沒寫誰量的 | 同上；[Notebookcheck](https://www.notebookcheck.net/First-Cybertruck-4680-battery-teardown-shows-how-Tesla-managed-to-increase-its-energy-density.875816.0.html)【轉述】 |
| 3 | 第二代（Cybertruck）約 270 Wh/kg | **部分成立** | 有兩條來源。推算：244 × 1.1 ＝ 268，1.1 是 Tesla 說的提升 10%。拆解：25.73 Ah × 3.7 V ÷ 350 公克 ＝ 272，來自 The Limiting Factor 的第二代拆解；搜尋摘要說 272 最早出現在 Munro 的畫面。不是 Tesla 公布的，也沒有找到論文。負極是石墨、沒有矽 | [Battery Design 第二代](https://www.batterydesign.net/tesla-4680-cell-generation-2/)、[推算頁](https://www.batterydesign.net/tesla-cybertruck-and-battery-pack/)【轉述】；X 原文【未開原頁】 |
| 4 | Cybercab 電池約 48 度 | **成立** | 美國環保署文件：326 V，約 48 度，InsideEVs 寫是可用容量。326 V × 146 Ah ＝ 47.6 度【自己算，146 Ah 只見搜尋摘要】 | [Not a Tesla App](https://www.notateslaapp.com/news/4300/tesla-reveals-cybercab-specs-in-new-epa-filings)、[InsideEVs 經 Yahoo](https://autos.yahoo.com/ev-and-future-tech/articles/epa-documents-reveal-full-tesla-173001345.html)【轉述】；環保署原檔沒開 |
| 5 | Cybercab 用自產 4680，預留空間換磷酸鐵鋰 | **成立** | 工程師 Sumpf 原話：「we protected this pack to go to an even lower energy dense chemistry as we scale and need to bring LFP into the platform」。Moravy 補了另一個原因：需要的電池比原本想的少 | The Next Web【轉述】 |
| 6 | 2026 年 1 月乾式正極跑通量產 | **部分成立** | 1/28 股東信確認正負極都在 Austin 用乾式做。但沒公布產量、良率、速度。「跑通量產」是外界的說法 | 2025Q4 股東信【一手】 |
| 7 | 德州鋰精煉廠投產 | **成立，但要加「爬坡」** | Musk 1/14 說開始運轉；1/28 股東信寫的是試產（pilot production）；到 2026Q3 仍是 30 GWh、Early Ramp | 2025Q4、2026Q3 股東信【一手】；[Electrek](https://electrek.co/2026/01/15/tesla-rare-look-lithium-refinery-confirms-production-start/)【轉述】 |
| 8 | 省下的錢被報廢率抵掉 | **查不到** | 講者自己的推測。Tesla 沒公布良率 | — |
| 9 | Eggleston 約一個月前離職 | **成立（只有媒體）** | 彭博 12/7 引知情人士。Drive Tesla 寫 10/30。本人和 Tesla 都沒有回應 | Electrek、Drive Tesla【轉述】；彭博【未開原頁】 |
| 10 | 沒有繼任者，部門撤銷，製造歸朱曉彤、工程歸 Moravy | **部分成立，各家不一致** | 見下方小表 | — |
| 11 | 電池日：成本 −56%、三年、25,000 美元 | **成立，但要補條件** | Baglino：「56% reduction in dollars per kilowatt hour at the battery pack level」，是**電池組**層級的預估。Musk：「about three years from now, we're confident we can make a very compelling $25,000 electric vehicle that's also fully autonomous」 | [Rev 逐字稿](https://www.rev.com/transcripts/tesla-2020-battery-day-transcript-september-22)【逐字稿】 |
| 12 | 電池組均價 2020 年 137、2025 年 108（中國 84）、2026 年 117（中國 88） | **成立，但不能直接相減** | 見下方價格表 | BNEF 三份新聞稿【一手】 |
| 13 | 磷酸鐵鋰「電芯 58 美元」 | **成立** | 是電芯，是全球各用途平均。電池組是 88。中國製的最低價另計：電芯 38、電池組 44 | [BNEF 2026](https://about.bnef.com/insights/clean-transport/battery-pack-prices-rise-5-to-117-per-kilowatt-hour-as-storage-demand-and-policy-changes-push-up-costs-bloombergnef/)【一手】；38／44 見 [ESS News](https://www.ess-news.com/2026/12/07/battery-pack-prices-rise-5-in-2026-as-storage-costs-jump/)【轉述】 |
| 14 | 11/6 宣布 Cybertruck 逐步停產 | **成立，但後來鬆口** | 11/6 原話：「Tesla will be winding down production of the Cybertruck at Gigafactory Texas around the middle of next year to make room for increased Cybercab production」。之後延到 2027 年夏末；12/3 股東會說產線還沒停，「we'll see」 | [Statesman](https://www.statesman.com/business/article/austin-tesla-cybertruck-production-ends-22516292.php)、[Electrek 12/3](https://electrek.co/2026/12/03/musk-cybertruck-door-open-shareholder-meeting/)【轉述】；股東會【逐字稿】 |
| 15 | 北美累計約 7 萬輛，目標每年 25 萬 | **部分成立** | 70,788 輛是**美國**，不是北美；期間 2024 年 1 月到 2026 年 9 月，不含 2023 年底；是 Cox／KBB 的估計，Tesla 沒公布。25 萬是 Musk 2023 年的預測 | [Finbold](https://finbold.com/tesla-cybertruck-sales-top-70700-since-2024/)、[Fox Business](https://www.foxbusiness.com/markets/tesla-wind-down-cybertruck-production-texas-factory-next-year-make-room-cybercab)【轉述】 |
| 16 | 內華達磷酸鐵鋰廠：濕式、方形、中國寧德時代產線 | **部分成立** | 設備買自中國寧德時代、做方形：有報導。**濕式是推論**，依據是設備來源；Tesla 沒有說過 | [ESS News 2025-07](https://www.ess-news.com/2025/07/08/tesla-deploys-9-6-gwh-of-battery-storage-in-q2-10-gwh-nevada-cell-factory-nears-completion/)【轉述】；[NextBigFuture](https://www.nextbigfuture.com/2025/06/tesla-wet-process-iron-lfp-battery-factory-for-megapacks-initially.html)【部落格推論】 |
| 17 | 磷酸鐵鋰不可能用乾式 | **不成立** | LG 新能源說乾式效果最明顯的就是磷酸鐵鋰，Ochang 試產線已完成，目標 2029 年量產。德國 ProLiT 計畫也做出乾式磷酸鐵鋰正極。準確的說法是：做得出來，還沒查到大規模量產 | [首爾經濟日報 2026-04-28](https://en.sedaily.com/finance/2026/04/28/lg-energy-solution-targets-chinas-battery-dominance-with)、[Battery-Tech](https://battery-tech.net/battery-markets-news/dry-coating-cuts-energy-use-in-li-ion-cathode-production/)【轉述】 |
| 18 | 曾毓群 2024 年說 4680 會失敗、Musk 不懂做電池 | **成立** | 路透 2024-11-13 專訪：「is going to fail and never be successful」；「He doesn't know how to make a battery. It's about electrochemistry.」他是競爭對手，也是供應商。同一篇他稱讚 Musk 的自動駕駛方向 | [TimesLIVE 刊路透稿](https://www.timeslive.co.za/motoring/news/2024-11-13-china-battery-giant-catl-would-build-us-plant-if-trump-allows-it/)、[The Drive](https://www.thedrive.com/news/worlds-largest-battery-maker-says-elon-musk-doesnt-know-how-to-make-batteries)【轉述】；路透原頁【未開原頁】 |
| 19 | 全極耳把電子路徑從 250 縮到 50 mm | **成立（Tesla 自己說的）** | Baglino 電池日原話 | Rev【逐字稿】 |
| 20 | 重資產新投入挪到 Terafab | **部分成立** | 晶圓廠是新重點，但 4680 沒有停止投資。2026 年 5 月柏林 4680 規畫從 8 增為 18 GWh，加碼 2.5 億美元 | [electrive 2026-05-13](https://www.electrive.com/2026/05/13/tesla-expands-grunheide-battery-cell-plans-to-18-gwh-annually/)【轉述】 |

沒有逐項查：Cybertruck 在 V3、V4 充電站的充電時間，以及原因是不是散熱和析鋰。使用者沒有點名，報告也沒用。

### 誰接手 4680：各家寫法

| 來源 | 寫法 |
|---|---|
| 彭博 12/7（經 Electrek、[TeslAnt](https://teslant.com/en/rumors/tesla-4680-cell-production-chief-bonne-eggleston-leaves-bloomberg-2026-12) 轉述） | 只講離職。原因不明，繼任者沒有報導 |
| 中國電池業帳號「Jipian Lab」（經 [Electric Vehicles](https://eletric-vehicles.com/tesla/tesla-folds-4680-battery-unit-into-manufacturing-engineering-teams-report/)） | 獨立團隊解散，人併到朱曉彤和 Moravy 底下，沒有繼任者；不知道計畫本身有沒有結束 |
| [Automotive World](https://www.automotiveworld.com/news/teslas-4680-battery-production-chief-leaves-the-company/) 12/8 | 同上寫法，文中引彭博。團隊解散這一段看起來不是彭博的內容（推論，彭博原文沒開） |
| 《紐約時報》記者 Grace Kay 在 X，引三位知情人士（經 Electric Vehicles；InsideEVs 版經 [Tesla Newswire](https://teslanewswire.com/articles/tesla-4680-battery-chief-bonne-eggleston-leaves-scott-kohn-model-y-cells-dec-2026)、[Digital Today](https://www.digitaltoday.co.kr/en/view/136977/tesla-loses-executive-leading-4680-battery-production)） | **有人接手**：Scott Kohn 帶團隊，直接向 Moravy 報告。沒有提朱曉彤 |

Tesla 沒有證實任何一版。兩版的共同點是：併到 Moravy 的車輛工程底下。

### BNEF 價格表（美元／度）

| 項目 | 2020 年報告 | 2025 年報告 | 2026 年報告 | 2026 年漲跌（BNEF，實質） |
|---|---|---|---|---|
| 全球電池組均價 | 137 | 108 | 117 | +5% |
| 中國電池組 | — | 84 | 88 | +2% |
| 北美電池組 | — | 比中國高 44% | 145 | +16% |
| 歐洲電池組 | — | 比中國高 56% | 130 | −4% |
| 純電車電池組 | 126 | 99 | 104 | +2% |
| 儲能電池組 | — | 70 | 89 | **+23%** |
| 磷酸鐵鋰電池組／電芯 | — | 81／— | 88／58 | 沒寫 |
| 三元電池組 | — | 128 | 新聞稿沒寫 | — |

- **每年報告會把舊年份換成當年幣值。** 2026 年 117 是漲 5%，倒推 2025 年約 111，不是當年報告的 108。中國倒推約 86，不是 84。儲能倒推約 72，不是 70【自己算】。
- 所以「108 漲到 117」算成 8% 是錯的。「2020 年 137 到 2026 年 117」也不能當實質跌幅。
- 來源：[2020](https://about.bnef.com/insights/commodities/battery-pack-prices-cited-below-100-kwh-for-the-first-time-in-2020-while-market-average-sits-at-137-kwh/)、[2025](https://about.bnef.com/insights/clean-transport/lithium-ion-battery-pack-prices-fall-to-108-per-kilowatt-hour-despite-rising-metal-prices-bloombergnef/)、2026（連結見第 13 項）【一手】。

---

## 4. 線上報告要改的地方

### 必改（寫錯、過期，或會讓人誤會）

**1. Cybercab 已經有售價**
- 頁 04 圖 7 第 10 條，原句：「Cybercab 沒有公布售價」。頁 04 內文：「25,000 美元的車沒有出現。2025 年 10 月推出的平價版 Model 3 是 36,990 美元，貴 48%」。
- 事實：11/13 開放受邀下單，29,990 美元，另加每月 299 美元的強制訂閱；12/23 交出第一台給外部客戶（[Not a Tesla App](https://www.notateslaapp.com/news/5012/tesla-opens-orders-for-the-cybercab-for-personal-use-costs-29990-and-requires-a-299-monthly-subscription)、[Electrek 12/23](https://electrek.co/2026/12/23/tesla-first-cybercab-delivery-mkbhd-bet-stunt/)）。**報告上線時就已經過期。**
- 建議：「最接近的是 Cybercab。2026 年 11 月開放受邀下單，29,990 美元，比 25,000 貴兩成，每月還要付 299 美元訂閱才能開。只有兩個座位，只能在特定區域行駛。12 月 23 日交出第一台。」判定維持「沒做到」：價格沒到，也晚了三年。「11 條做到 3 條」不變。

**2. 「電池組產能」卡在哪，Tesla 4 月講過**
- 頁 06，原句：「卡在哪一段，Tesla 沒有說清楚。」頁 09：「可能是電池芯，也可能是組裝產線。」頁 00 也列在「還不知道的」。
- 事實：4/22 法說會，分析師問會靠自製還是採購解決，財務長答：「at the moment, I think the limiter is not the cells itself, it's the battery pack capacity.」兩份逐字稿一致（[Remount](https://remount.co/transcripts/tesla/2026-q1)、[Platform Aeronaut](https://transcripts.platformaeronaut.com/transcripts/TSLA-1Q26-transcript)）。7 月他改說限制包括電池和電子零件。10 月股東信才寫「電池供應」。
- 建議：「4 月財務長講明，當時卡的不是電池芯，是電池組產能。10 月的股東信改寫成『電池供應』，沒有說是不是換成電池芯不夠。」頁 09 改成「10 月以後卡在哪一段」。頁 06 圖 10 可加這一句。

**3. 電池價格換成 2026 年版**
- 頁 03，原句：「彭博新能源財經調查的 2025 年電池組均價，三元是每度 128 美元，磷酸鐵鋰是 81，儲能用的是 70」。附錄 L：「BNEF 預期 2026 年電池組價格再降」。附錄 C、附錄 N 同步。
- 事實：2026 年版 12/1 就發布了。2026 年是漲，不是降。
- 建議：「2026 年的電池組均價，磷酸鐵鋰是每度 88 美元，儲能用的是 89，一年漲了 23%。三元 2026 年沒有公布在新聞稿裡，2025 年是 128。」附錄 L 補「結果 2026 年漲 5%，預測沒有中」。附錄 N 的跌幅要註明兩年幣值不同。
- 頁 06 或頁 07 補一句：買儲能電池變貴了，北美的電池組漲 16%。這讓「自己做磷酸鐵鋰」的理由變強，是推論。

**4. 「新一代沒有人獨立量過」漏掉第二代**
- 頁 03，原句：「這些講的都是 2022 年那一代。新一代沒有人獨立量過。」頁 00、頁 04 圖 7 第 3 條、頁 09 有同樣的寫法。
- 事實：中間還有 Cybertruck 用的第二代，拆解數字約 272 Wh/kg，和 2170 的 253 到 269 差不多或略高。沒有獨立量測的是正負極都用乾式的那一版。
- 建議：「第二代裝在 Cybertruck 上，拆解者算出來大約每公斤 272 瓦時，已經追上 2170。正負極都改乾式的最新版，還沒有人量過。」第 3 條的判定從「沒做到」改成「第一代沒做到，第二代追平；沒有查到『光改尺寸就多 16%』的證據」。第 5 條補「第二代負極也沒有矽」。
- 同頁補一個比較乾淨的對照：About:Energy 同一個實驗室量到 4680 是 244、2170 是 253，只差 3.6%【自己算】。原本用沒寫來源的 269，差距會變成 9%。

**5. 中國欣旺達有第二個來源了，而且是車用**
- 頁 05 圖 9 的表：「沒有資料…只在 CnEVPost 那一篇的供應商名單裡，未核實」。內文：「中國欣旺達只在同一篇報導的名單裡出現過」。附錄 D：「沒有第二個來源」。
- 事實：36 氪 2026-04-09 報導，中國欣旺達從義烏廠供第三代磷酸鐵鋰電池芯，裝在上海做、銷往海外的車（[36 氪](https://www.36kr.com/p/3759598959969030)、[IT 之家](https://www.ithome.com/0/937/576.htm)、[Electrek](https://electrek.co/2026/04/10/tesla-adds-sunwoda-fifth-global-battery-supplier-cost-pressure/)）。消息來自匿名業界人士，兩家公司都沒有證實。
- 建議：表格改成「磷酸鐵鋰｜上海做、賣到海外的車｜2026 年 4 月報導｜媒體轉述，公司沒有證實」。家數不變，仍是「只有報導的四家」。

**6. 「新合約買的都是儲能用」要縮小範圍**
- 頁 00：「2025 年以後新出現的大合約，買的都是儲能用的磷酸鐵鋰」。頁 05 結尾：「看新簽的合約，它補的是儲能用的磷酸鐵鋰，而且產地在美國。」
- 理由：第 5 點那一筆是車用、中國製。
- 建議：「2025 年以後金額有公開的合約，買的都是儲能用的磷酸鐵鋰，產地在美國。另外有報導說，上海廠的車也多了一家中國的磷酸鐵鋰來源。」

**7. 能源部門三成毛利，財務長自己說不是常態**
- 頁 07 標題和結尾寫毛利率「走到三成」「毛利也比賣車好」。頁 00 的條件只提抵稅和關稅退款。
- 事實：7 月法說會財務長說「Long term, we believe the energy business should normalize at a gross margin rate in the mid to low 20% range」（[Remount Q2](https://remount.co/transcripts/tesla/2026-q2)，Longbridge 版一致）。2026Q1 的 39.5% 含超過 2.5 億美元的一次性關稅認列；Q2 扣了約 2.4 億美元保固費用。10 月他和 Musk 又說之後毛利會再改善。
- 建議在頁 07 補：「財務長 7 月說，長期的正常毛利率是二成出頭到二成五左右，不是三成。」

**8. Cybertruck 的停產時間**
- 附錄 I：「Cybertruck 2027 年中前在德州逐步停產」。
- 事實：原話是「around the middle of next year」，不是「年中前」。後來延到夏末，12/3 又說「we'll see」。
- 建議：「2026 年 11 月 6 日宣布 2027 年年中前後逐步停產。之後說延到夏末，12 月 3 日股東會上說再看看。」

**9. 頁 04 開頭的引註掛錯文件**
- 原句：「2022 年要做到一年 100 GWh，大約三年後會有 25,000 美元的車（Tesla 2020 年第三季股東信 已對過原文）」。
- 事實：那封信有 56% 和 25,000 美元，但 WebFetch 讀回來沒有「三年」，也沒有「2022 年 100 GWh」。這兩個出自發表會逐字稿。
- 建議：56% 和 25,000 美元引股東信，「三年」和「100 GWh」改引 Rev 逐字稿。

### 可改（補了會更好）

- 頁 02 加一句回應使用者：「Musk 2023 年說過 4680 也會用在儲能，到現在沒有查到這樣的產品。目前查得到的 4680 都在車上。」
- 頁 02 圖 4 或附錄 B：Cybercab 電池約 48 度。可以順便提醒：一台只有 Model Y 的六成，這種車變多，「每輛 65 度」的假設會偏高。
- 頁 06「自己做划算的證據」：加上「Tesla 2025 年報和 2026 年股東信列的成本下降原因，是材料、關稅和工廠增產，沒有點名 4680」。
- 頁 04「第二任離開以後，有報導說獨立的 4680 團隊被拆掉」：原句沒錯，補上另一版「由 Scott Kohn 接手，向 Moravy 報告」。附錄 I 的「（引彭博）」要拿掉或加註；附錄 N 的「單一網站」改成「《紐約時報》記者引三位知情人士，另有 InsideEVs」。
- 頁 05 或附錄 I：柏林 4680 規畫 18 GWh，2027 年開始生產。德州加柏林約 58 GWh，會提高「自製上限」，現在還沒有。
- 頁 05：Samsung SDI 印第安納廠 2026 年 10 月開始量產儲能用磷酸鐵鋰（[GCBC](https://www.goodcarbadcar.net/battery-pack-prices-2026-rise-117-kwh-north-america-145/)【轉述】）。客戶是不是 Tesla 仍沒證實。
- 頁 05「買的也會出事」：LG 新能源 12/6 遭網路攻擊，全球 15 座廠一度停工，包括供上海 Tesla 的南京廠（[Korea JoongAng Daily](https://www.koreajoongangdaily.com/business/tesla-gm-face-possible-battery-supply-disruption-as-lg-energy-solution-plants-go-offline/13009898)【轉述】）。對 Tesla 產量的影響沒查到。
- 頁 07：美國對中國儲能電池的 301 條款關稅 2026-01-01 從 7.5% 升到 25%，德州 Megapack 廠拿到外貿區資格也免不掉（[Electrek 11/3](https://electrek.co/2026/11/03/tesla-megapack-texas-foreign-trade-zone-china-tariffs/)【轉述】）。

### 不用改

- 標題、三成、6% 到 31%、46.7 和 36.0 GWh、7 對 110 GWh。
- 「4680 是車用的高鎳電池，沒有磷酸鐵鋰的版本」。
- 「11 條做到 3 條」，計數不變。
- 「4680 的便宜要算進補貼和關稅」「Tesla 沒有公布過 4680 的成本」。
- 亞琛工業大學的 241、643、35 歐元對 25 歐元。註明材料價格是 2024 年 8 月的更好。
- 「Cybercab 用含鎳的 4680，預留改磷酸鐵鋰」。

### 12/13 之後的新消息

- 跟報告直接有關的只查到一件：12/23 第一台 Cybercab 交給外部客戶。它坐實必改第 1 點。
- 沒有查到新的電池供應合約、4680 規格或 Tesla 對人事的說明。
- 下一個會動到數字的日期是 2027 年 1 月：第四季交車量、儲能裝置量和股東信。

---

## 5. 沒查到的

1. 4680 每度電的成本，以及它在 Tesla 降成本裡占多少。
2. 正負極全乾式的最新版 4680：能量密度、配方、良率、產量。
3. 272 Wh/kg 是誰、用什麼方法量的。原始影片和 X 貼文沒有打開，只看到整理頁。
4. Optimus 量產版用哪一種電池芯。Tesla 沒公布。
5. 內華達磷酸鐵鋰是不是濕式。沒有 Tesla 的原文。
6. 誰接手 4680。彭博、《紐約時報》記者的 X 貼文、Jipian Lab 的原文都沒有打開。
7. 10 月股東信的「電池供應」指的是電池芯還是電池組。
8. BNEF 2026 年的三元電池組價格，以及換成同一年幣值的 2020 年數字。完整報告要付費。
9. LG 新能源 15 座廠是不是全部恢復。
10. Cybertruck 在美國以外賣了幾台。
11. 2026Q3 季報的管理階層討論這次 WebFetch 讀不到（頁面在附註 8 就斷了），沿用 v2 抄的句子。

**打不開、沒有繞過**：彭博、路透原頁、X 貼文、InsideEVs、AlphaStreet、MarketBeat、energy-storage.news、TechSpot、Construction Review Online、autoevolution、聯邦公報（要求驗證）、清研電子官網。electrive 和 Automotive World 用 Playwright 被擋，WebFetch 讀得到。

---

## 6. 來源表

| 來源 | 用在哪 | 等級 |
|---|---|---|
| Tesla 2025Q4、2026Q1、Q2、Q3 股東信（SEC） | 4680 定位、產能、磷酸鐵鋰、精煉廠 | 一手 |
| [Tesla 2025 年報](https://www.sec.gov/Archives/edgar/data/1318605/000162828026003952/tsla-20251231.htm)（SEC） | 成本變動原因、供應商 | 一手（分段讀） |
| [Tesla 2020Q3 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000156459020047108/tsla-ex991_57.htm)（SEC） | 56%、25,000 美元 | 一手 |
| BNEF 2020、2025、2026 新聞稿 | 電池價格 | 一手 |
| IOP 期刊論文；About:Energy | 第一代 4680、2170 的量測 | 一手 |
| Remount 2026Q1、Q2、Q3、12/3 股東會；Platform Aeronaut Q1；[Longbridge Q2](https://longbridge.com/news/294985240)；Motley Fool 2025Q4、[2026Q3](https://www.fool.com/earnings/call-transcripts/2026/10/22/tesla-tsla-q3-2026-earnings-call-transcript/)；Rev 電池日 | 法說會、股東會原話 | 逐字稿 |
| Electrek 1/15、1/28、4/10、11/3、12/3、12/8、12/23 | 4680、中國欣旺達、關稅、人事、Cybertruck、Cybercab | 轉述 |
| 36 氪、IT 之家 | 中國欣旺達 | 轉述，匿名消息 |
| Not a Tesla App（三篇）、InsideEVs 經 Yahoo、The Next Web | Cybercab 規格、售價；4680 訪談 | 轉述 |
| Battery Design（三頁）、Notebookcheck | 第二代 4680 | 轉述 |
| Automotive World、Electric Vehicles、Drive Tesla、TeslAnt、Digital Today、Tesla Newswire | 離職和重組 | 轉述，互相不一致 |
| Statesman、Fox Business、Finbold | Cybertruck 原話、銷量 | 轉述 |
| 首爾經濟日報、Battery-Tech | 乾式磷酸鐵鋰 | 轉述 |
| ESS News（兩篇）、GCBC | 內華達廠；BNEF 細項、Samsung SDI | 轉述 |
| TimesLIVE（路透稿）、The Drive | 曾毓群原話 | 轉述 |
| electrive（兩篇）、The Driven、Teslarati、Daum、Korea JoongAng Daily | 柏林 18 GWh、亞琛量測、Musk 5 月和 2023 年的話、Optimus、LG 停工 | 轉述 |
| NextBigFuture | 內華達濕式 | 部落格推論，不宜單獨引用 |
