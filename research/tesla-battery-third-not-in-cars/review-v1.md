# 審稿：Q160〈Tesla 2020 年 Battery Day 說要自己做電池、成本砍半、做兩萬五千美元的車，六年後做到了哪些？〉

查詢日 2026-12-12。

## 結論

**修改後可以**。主張幾乎都落在 Tesla 自己的文件上。這次重開 22 份 SEC 文件（14 封股東信、7 份年報、1 份 8-K）、兩篇 BNEF 新聞稿、Panasonic 決算短信、美國稅法 45X 條文和 17 個二手來源，關鍵數字全部對得上。要改的是三處口徑（自製比例、乾式電極晚幾年、計分怎麼算）和一處證據等級（快充是 YouTube 實測，不能放正文當事實）。

## 1. 立論夠了嗎

- **撐得住**：「製程做到、規模和價格沒做到」。承諾出自 2020Q3 股東信和逐字稿，現況出自 2025Q4–2026Q3 股東信和六年的 10-K，兩邊都是 Tesla 自己寫的。
- **跳太快 1：自製比例「約一成」**。稿子用 2024 年底「最快產速」折成一年（約 16 GWh）除以需求。那是上限，不是估計值。2022–2024Q3 的累計平均只有約 3.4 GWh／年，約 2%。報告改成「已知最快的速度也只夠一成，產能全開三成」，三種算法畫成一張圖。
- **跳太快 2：乾式電極「晚了約四年」**。Musk 當天說「一年到一年半開始見效、三年左右完全實現」。對前者晚約四年，對後者晚兩年多。報告寫「兩到四年」並交代兩種算法。
- **跳太快 3：「11 條做到 3 條」**。第 11 條（會繼續跟供應商買）是但書，不是目標。報告明講「不能讀成達成率 27%」。另外第 9 條（2030 年 3 TWh）還沒到期，稿子判「幾乎不可能」是預測。報告改列「還沒到期」，只給數字（目標的 1.6%、要連四年每年 2.8 倍）。計分變成：做到 3、做了一部分 1、沒做到 4、其他 3（不算數、無法驗證、還沒到期各 1）。
- **等級要降**：
  - 快充（8L 電池組 31% 就從 155 kW 往下掉）原始來源是 Out of Spec 的 YouTube 實測，C 級。移到「流行說法」一節，判「證據不足，先不採用」。正文的「比 2170 差」只靠能量密度和 WLTP。
  - RWTH 的 241 Wh/kg：論文原文和 electrive 沒有打開（擋自動讀取，沒有繞過）。改用 ZME Science 的報導核對到 241、643 和「負極沒有矽」的作者引句。85.56 Wh、355 g、NMC811、「2022 年 Model Y」這幾項只在 electrive，報告標「未開原頁」。
  - 244 對 269：Notebookcheck 原頁沒寫量測單位，而且同一篇寫了「4680 外殼較厚，調整後兩者相當接近」。稿子沒提這個但書，報告補上。
  - 「4680 每 kWh 最便宜」：Notebookcheck 原頁寫的確認者是 Tesla 電芯製造主管 Michael Guilfoy 的 LinkedIn 貼文，不是稿子寫的 Eggleston Munro Live。頁面也沒有「35 美元」這個數字，只說不清楚是不是來自 IRA 抵稅。Eggleston 那句報告不採用。
  - Musk「乾式電極比想像難得多」：原話和場合沒核到，報告不採用，只在「還不知道的」提一句。
  - Cox／FT 的 Cybertruck 銷量、天下的台廠名單、BMW 46 系列、Cybertruck 電池組 123 kWh：都沒開到原頁，報告標「未開原頁」或「未核實」。
- **自己多算的一層**（報告已用，標自己算的）：
  - 續航 +54% 裡有 36 個百分點來自電池芯尺寸（16）和矽負極（20），這兩項在現有拆解裡都沒看到。股東信原表寫尺寸那一項的好處來自「pack level energy density」，所以能量密度比 2170 低是直接對不上。
  - 2030 年 3 TWh：從 47 GWh 起算要連續四年每年變成前一年的 2.8 倍。
  - 累計 1 億顆約 8.6 GWh，是 2022 年承諾「單年」100 GWh 的 8.6%。
  - 抵稅反推上限：2025 年汽車業務製造抵稅 5.65 億美元，就算全部是電芯抵稅（每 kWh 35 美元，26 USC 45X，這次開了條文），也只對應約 16 GWh。跟產速估法的上限落在同一個數字。
  - 產能全開的覆蓋率拆兩邊：車用 40／106＝38%，儲能 7／46.7＝15%。
  - 歐洲 Model Y 續航少 7.9%，電池組電量少 3.7%–6.0%。少掉的續航約一半到四分之三可以用電池組變小解釋（假設等比例）。
  - BNEF 2025 年三元電池組平均 128 美元／kWh，只比 2020 年全體平均 137 低 7%。降價的主力是磷酸鐵鋰。
  - Electrek 寫 244 對 269 是「13% worse」，照它自己的數字是 9.3%。
  - 「其他車款」（含 Cybertruck）2025 年交車 50,850 輛，占全年 3%。用這個一手數字取代沒開到的 Cox 數字當主要依據。
  - 儲能裝置量 2021–2025 年從 4.0 變 46.7 GWh，近 12 倍。

## 2. 主軸

最強的一條：**Tesla 把電池做出來了，沒做到當初說的量和價，所以電池大部分還是買的；整場發表會最準的一句是「會繼續跟別人買」。** 讀者用得上的版本：聽到品牌說「自己做電池」，要問一年做多少、占用量幾成。

- 砍掉或縮短：名詞解釋縮成一個小框。「跟已做內容怎麼區隔」「鉤子」不進報告。人事併進「用在哪」一節和時間軸。
- 移到附錄：Panasonic 財報細節、L&F 的換算、各季股東信原句、論文細項。
- 跟 `spacex-impossible-vs-elon-dates` 的關係：導言一句連過去，不重講日期。兩萬五千美元車那條在這篇只對價格。

## 3. 數字對嗎

| 數字 | 稿中寫法 | 這次查到的 | 來源 | 判定 |
|---|---|---|---|---|
| Battery Day 合計 54%／56%／69% 與五項分拆 | 同左 | 「Projected Total Improvement 54% 56% 69%」，五列分項相符 | [2020Q3 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000156459020047108/tsla-ex991_57.htm) | 對 |
| 4680 產能 | 2026-01 首列 40 GWh；Q2、Q3 為 >40；柏林 Construction | 2025Q4、2026Q1「Texas 4680 40 GWh Production」；Q2、Q3「>40 GWh」；「Berlin 4680 - Construction」 | [2025Q4](https://www.sec.gov/Archives/edgar/data/1318605/000162828026003837/exhibit991.htm)、[2026Q3](https://www.sec.gov/Archives/edgar/data/1318605/000162828026066738/exhibit9914.htm) | 對 |
| 「電池供應仍是限制」 | battery availability remains a limiting factor on the pace of our global vehicle production ramp | 原句相符；同一份另有「battery availability continued to be the limiting factor in increasing auto volumes in the quarter」 | 2026Q3 股東信 | 對，還有更直接的一句 |
| 10-K 供應商句子 | 2020 年報只有 Panasonic；2021–2025 連續五年 Panasonic and CATL；「supplement」 | 六份年報逐份打開，全部相符 | [2025 10-K](https://www.sec.gov/Archives/edgar/data/1318605/000162828026003952/tsla-20251231.htm) 等 | 對 |
| 製造抵稅 | 汽車 3.59／6.25／5.65 億；儲能 2025 年 11.2 億 | 相符；儲能 2024 年 7.56 億、2023 年 1.15 億（稿子沒列，報告補上並畫圖） | 2025 10-K | 對 |
| 2025 年交車與儲能 | 1,636,129 輛；46.7 GWh | 相符；同表有 2021–2025 五年序列 | 2025Q4 股東信 | 對 |
| BNEF | 2020 年 137（純電車 126）；2025 年 108、中國 84、磷酸鐵鋰 81、儲能 70 | 全部相符，兩篇都開了。另有 2025 年純電車 99、三元 128 | [BNEF 2020](https://about.bnef.com/insights/clean-energy/battery-pack-prices-cited-below-100-kwh-for-the-first-time-in-2020-while-market-average-sits-at-137-kwh/)、[BNEF 2025](https://about.bnef.com/insights/clean-transport/lithium-ion-battery-pack-prices-fall-to-108-per-kilowatt-hour-despite-rising-metal-prices-bloombergnef/) | 對。「2026 年略低於 105」在新聞稿上只看到「預期再降」，105 沒核到，報告不寫數字 |
| 244 對 269 Wh/kg；661 → 609 km | 同左 | 相符。Electrek 自己寫「13% worse」，算術應為 9.3% | [Notebookcheck](https://www.notebookcheck.net/Tesla-4680-vs-2170-battery-cell-test-reveals-lower-energy-density-in-the-Texas-made-Model-Y.669162.0.html)、[Electrek](https://electrek.co/2026/05/07/tesla-4680-battery-cell-performance-data-shows-cant-build-own-cells/) | 對（百分比用自己算的） |
| LG 43 億美元合約 | LG 2025-07 揭露；2026-03-16 美國政府確認 | pv magazine 寫「first hinted at in regulatory filings in August 2025」；確認的是美國內政部，文章日期 03-17；起訖日、Lansing、Houston Megapack 3 相符 | [pv magazine USA](https://pv-magazine-usa.com/2026/03/17/u-s-government-confirms-tesla-as-mystery-buyer-in-4-3-billion-lg-energy-solution-lfp-deal/) | 有出入（月份），報告寫「2025 年夏天」「2026 年 3 月」 |
| L&F 合約 | 3.8347 兆 → 9,730,316 韓元 | 亞洲經濟原頁兩個數字都有 | [亞洲經濟](https://view.asiae.co.kr/en/article/2025123009293731468) | 對（DART 原始公告沒開） |
| Model 3／Y Standard 售價 | 36,990／39,990（Bloomberg，搜尋摘要） | Autocar 這次回 402，沒開。改開 Deseret News，兩個價格和 10-07 相符 | [Deseret News](https://www.deseret.com/business/2025/10/08/elon-musk-donald-trump-tesla-electric-vehicle-price-cuts-tax-credit-ev) | 對，來源換成開得了的 |
| 2025Q2、Q3 股東信沒提 4680 | 同左 | 兩份全文「4680」出現 0 次 | [Q2](https://www.sec.gov/Archives/edgar/data/1318605/000162828025035738/exhibit991.htm)、[Q3](https://www.sec.gov/Archives/edgar/data/1318605/000162828025045861/exhibit991.htm) | 對 |
| Panasonic 能源部門 | 9,842 億、698 億（年減 504 億） | 相符；前年 1,202 億；北米工場句相符 | [決算短信](https://www2.jpx.co.jp/disc/67520/140120260512524367.pdf) | 對 |

其他已重開相符的：Baglino 8-K、Rev 逐字稿七句引言、2019 10-K 的 Maxwell 對價、2021Q2／2022Q1／2023Q2／2024Q1–Q4 股東信原句、Electrek 12/08、Automotive World 兩篇、The Driven、KCUR、CBS Austin、Notebookcheck 2025-04、SMM、TVBS 2022-09、民報 2025-12。

沒開成的：RWTH 論文原文、electrive、Autocar（402）、彭博（付費牆）、天下、Tesla 台灣官網、SlideShare 簡報副本、Cox／FT、RTTNews、DART。都沒有繞過。

## 4. 反方與台灣連結

- **反方夠份量**。乾式正負極量產是 Tesla 一手文件，46 系列被同業採用，自製的價值在「第二條供應路」和抵稅，三條都不是稻草人。報告把結論的適用範圍寫清楚：「比 2170 差」只到 2022 年那一代的量測為止，並補上 Notebookcheck 自己的但書。
- **台灣這一格偏弱，只站得住一半**。「台灣的 Model Y 來自柏林」這次開到 TVBS 2022 和民報 2025 兩頁；「柏林部分換 4680」開到 SMM（轉 Teslamac）。「台灣哪些車用 4680」沒有任何來源。報告 h2 直接寫「查不到」，不寫成「你會開到」。台廠那段只能說「供的不是電池芯」，名單標未核實。

## 5. AI 味與 FOMO 檢查

- 「你在台灣買 Model Y，可能開到 4680」→ 改成「台灣的 Model Y 來自柏林，柏林有一部分換了 4680，台灣這邊哪一批是，查不到」。
- 「這是聽眾『明天會遇到』的場景」→ 刪，內部用語。
- 「幾乎不可能」（2030 年 3 TWh）→ 改成數字，讓讀者自己判斷。
- 「Cybertruck 停產」→ 一律寫「2027 年中前逐步停產」，產能表上還在。
- 標題方向「做出了電池，沒做出便宜的電池」：成本其實是「無法驗證」，不是「沒做到」。主標改扣「大部分還是買的」，這句有年報撐。
- 用詞：「電芯」改台灣常用的「電池芯」；中國的公司一律寫「中國○○」。

## 6. 修改清單

1. 自製比例改成「已知最快也只夠一成，產能全開三成」，並加抵稅反推的上限。
2. 計分圖畫出來，寫明最準的一條是但書；第 9 條改列「還沒到期」。
3. 乾式電極寫「晚兩到四年」，交代兩種算法。
4. 快充移到流行說法；RWTH 的數字改用開得了的報導核對，並寫明只代表 2022 年那一代；補 Notebookcheck 的但書。
5. 成本一節加三元 128、純電車 99，講清楚降價的是磷酸鐵鋰。
6. 「最便宜」的確認者改成原頁寫的 Guilfoy；Eggleston 和 Musk 兩句沒核到的話不採用。
7. 台灣一節降調，查不到的地方寫明查了哪裡。
8. 一年後對帳不進報告，留在下面。

## 對帳點（進題庫，不進報告）

| 要對的東西 | 現在 | 對帳日 |
|---|---|---|
| 4680 有沒有公布實際產量 | 只有產能 >40 GWh | 2027-10-31 |
| 10-K 供應商句子 | 連續五年 Panasonic and CATL，自製是 supplement | 2027-02-15 |
| 柏林 4680 | Construction | 2027-10-31 |
| Cybertruck 逐步停產 | Musk：2027 年中前 | 2027-07-31 |
| Cybercab、Semi 用 4680 量產 | 股東信說在增產支援 | 2027-12-12 |
| 新一代乾式 4680 的獨立量測 | 只有 2022 年那一代 241／244 Wh/kg | 2027-12-12 |
| Panasonic 和歌山 4680 | 再度延後 | 2027-05-31 |
| LG 密西根磷酸鐵鋰開始供貨 | 合約 2027-08-01 起 | 2027-08-31 |
| 兩萬五千美元車／Cybercab 售價 | 最便宜 36,990 美元 | 2027-12-12 |
| 自家電芯產能合計 | 約 47 GWh | 2027-12-12 |
| BNEF 電池組均價 | 2025 年 108 | 2027-12-15 |
| 汽車業務製造抵稅（反推自製上限） | 2025 年 5.65 億美元 | 2027-02-15 |

## 規格自查（report-spec.md §5）

用 api_draft.py 的 spec_check、coverage、leak_check 直接跑（沒有跑 report-finish）：規格 10/10；製作痕跡 0 處；圖 10 張，正文表 2 張，p.mark 8 句。資料保留：研究稿 69 個數字，報告沒出現 7 個，都有理由：105（BNEF 2026 預估，原頁沒核到）、144 和 160（題號）、403 和 5101653／5101654（錯誤碼和天下文章編號）、99.1（SEC 附件編號）。375px 和 1440px 都沒有橫向捲動，圖內文字沒有重疊或超出。

## 系列檢查

這題不是編號系列的後篇，是接 `spacex-impossible-vs-elon-dates`（Q100）的獨立篇。

1. **配色**：沒有沿用前篇的藍。最近三篇的 paper 都在 220–222°、accent 在 226–228°，照 STYLE 的 RECENT 規則要避開。這篇用無碳複寫紙的黃聯（paper 50°）配銅箔色（accent 18°），標題改宋體。
2. **口徑**：導言用一句連結帶過前篇，不重講日期對帳。前篇全文沒有 Battery Day、4680、兩萬五千美元車（全文檢索 0 次），沒有要統一的數字。
3. **前文要不要改**：一定要改的沒有（不是同一系列的導覽）。視情況：前篇可以在「準時的六件」附近加一句連到這篇，要先給 Clarence 看。這篇頁 05 已經連到 `power-bank-same-cells-solid-claims`，那一篇可以回連。
