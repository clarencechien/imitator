# Q160 · 〈Tesla 2020 年 Battery Day 說要自己做電池、成本砍半、做兩萬五千美元的車，六年後做到了哪些？〉

- 題庫編號：Q160　類別：電動車／品牌與代工（接 Musk 承諾對帳）
- 研究日期：2026-12-12（下文「查詢日」皆為此日）
- 驗證標記：**【原文】** 已開原始頁面核對；**【轉述】** 只看到二手整理，精煉成報告前要再開原文
- 結論：**建議做成報告**。Battery Day 的承諾有 Tesla 自己的一手文件可以逐條對（2020Q3 股東信的「五大領域」表、Rev 逐字稿、2026 年四季股東信的產能表、歷年 10-K 的供應商句子、Baglino 離職 8-K），「做到／沒做到」有 A 級依據。最弱的是「4680 一年實際做多少」和「每 kWh 成本」：Tesla 從沒公布過，只能用推論給範圍。

---

## 要回答的一個問題

Tesla 2020 年說要自己做電池、成本砍半、做出兩萬五千美元的車，六年後做到了哪些？

副問題（報告可以分節回答）：
1. Battery Day 到底承諾了什麼？哪幾條有數字、有日期？
2. 4680 現在一年做多少、用在哪些車？
3. 4680 跟 Panasonic 的 2170 比，是比較好還是比較差？
4. 既然自己會做，為什麼 2026 年還在跟 Panasonic、LG、中國寧德時代買，還簽了新約？
5. 台灣跟這件事有什麼關係？

## 一段話答案

一般人的直覺有兩種：粉絲覺得「Tesla 已經自己做電池了」，懷疑的人覺得「4680 失敗了」。數字兩邊都不支持。**做出來的是製程**：4680 從 2022 年起量產，2025 年底正負極都改用乾式電極（不用溶劑、直接把粉壓成膜，Battery Day 主打的那一招），德州產能標成 40 GWh 以上（Tesla 2026Q3 股東信）。**沒做到的是規模和價格**：2020 年說「2022 年 100 GWh、2030 年 3 TWh」，現在自家電芯產能加起來約 47 GWh（4680 40 GWh＋內華達磷酸鐵鋰 7 GWh），是 2030 年目標的不到 2%；「約三年內」的兩萬五千美元車沒出現，最便宜的 Model 3 Standard 是 36,990 美元。續航那條也沒兌現：唯一公開的實驗室量測（2022 年那一代的 4680）比它要取代的 Panasonic 2170 輕量能量密度低約一成。所以到 2026 年底，Tesla 的電池大部分還是跟別人買，10-K 裡點名的仍是 Panasonic 和寧德時代，2026 年 3 月還跟 LG 確認了一筆 43 億美元的磷酸鐵鋰新約。成本有沒有砍半不確定：Tesla 從沒公布每 kWh 成本，「4680 是最便宜的」是 Tesla 自己的說法，而且範圍後來縮成「在 Tesla 自己的電芯來源裡最便宜」。

## 數據

> 每一條附來源、資料期間、查詢日（皆 2026-12-12）。正文三張表，其餘放文末「完整數據」。

### 名詞先講清楚

- **電芯**：電池最小的單位，一顆一顆的。**電池組（pack）**：很多顆電芯加外殼、散熱、管理電路裝成一大塊，放在車底。
- **4680、2170**：圓柱電芯的尺寸，前兩位是直徑、後面是長度（mm）。4680 直徑 46、長 80；2170 直徑 21、長 70。4680 體積約是 2170 的 5.5 倍。
- **乾式電極（dry electrode）**：傳統做法是把正負極材料粉末拌溶劑成漿、塗在金屬箔上、用幾十公尺長的烤箱烤乾、再回收溶劑；乾式是直接把粉壓成膜。技術來自 Tesla 2019 年用約 2.07 億美元股票買下的 Maxwell。
- **GWh**：十億瓦時。一台 Model Y 的電池組約 60–80 kWh，1 GWh 大約夠一萬多台車。
- **三元（NMC／NCA）與磷酸鐵鋰（LFP）**：三元能量密度高、貴；磷酸鐵鋰便宜、壽命長、重，儲能櫃和入門車多用它。

### 表一：Battery Day 承諾逐條對帳（正文表 1）

| # | 2020-09-22 承諾 | 六年後（到 2026-12-12） | 判定 | 依據 |
|---|---|---|---|---|
| 1 | 自己做電芯：4680、無極耳（tabless）設計 | 2022 年 4 月德州廠交出第一批 4680 Model Y；2026 年仍在產 | 做到 | Tesla 2022Q1 股東信【原文】、2026Q3 股東信【原文】 |
| 2 | 單顆「5 倍能量、6 倍功率」 | 單顆體積本來就大約 5.5 倍，這條是定義上成立，對車主沒意義 | 做到，但不算數 | Rev 逐字稿【原文】；體積為計算 |
| 3 | 光改尺寸就能「續航 +16%」 | 2022 年那一代 4680 實測 241 Wh/kg，低於 Panasonic 2170 的 269（不同機構量的，見表二）；歐洲 Model Y 換 4680 電池組後 WLTP 從 661 降到 609 公里 | 沒做到（新一代未經獨立量測） | RWTH 論文【轉述】、Electrek 2026-05-07【轉述】 |
| 4 | 乾式電極 | 2025 年底「正負極都在 Austin 用乾式做」；Musk 承認「比想像難得多」 | 做到，晚了約四年 | Tesla 2025Q4 股東信【原文】；Musk 2025 股東會【轉述】 |
| 5 | 矽負極（列為續航 +20%） | 2022 年那顆 4680 拆開，負極沒有矽 | 沒看到 | RWTH 論文【轉述】 |
| 6 | 自己做正極、自己煉鋰 | 德州正極 10 GWh、煉鋰 30 GWh，2026Q3 都還是「Early Ramp（爬坡初期）」 | 做了一部分 | 2026Q3 股東信【原文】 |
| 7 | 每 kWh 成本降 56%、每 GWh 投資降 69% | Tesla 從沒公布；Musk 2026-05-26：「It will not cut battery costs in half」（不會讓電池成本砍半） | 無法驗證（Tesla 自己退了一步） | 2020Q3 股東信【原文】；Musk X 貼文【轉述】 |
| 8 | 2022 年自家 100 GWh | 4680 產能第一次出現在產能表是 2026 年 1 月，40 GWh（是「裝好的產能」，不是產量） | 沒做到 | SlideShare 簡報副本【原文】、2025Q4 股東信【原文】 |
| 9 | 2030 年 3 TWh（=3,000 GWh） | 自家電芯產能合計約 47 GWh，約目標的 1.6% | 幾乎不可能 | Rev 逐字稿【原文】、2026Q3 股東信【原文】 |
| 10 | 「大約三年後」兩萬五千美元、全自動駕駛的車 | 2025-10 推出 Model 3 Standard 36,990 美元、Model Y Standard 39,990 美元；Cybercab 沒公布售價 | 沒做到 | Rev 逐字稿【原文】；Bloomberg 2025-10-07【轉述】 |
| 11 | 「會繼續跟 Panasonic、LG、寧德時代買」 | 2026 年 10-K 仍寫「rely on suppliers such as Panasonic and CATL」；另和 LG 簽 2027–2030 磷酸鐵鋰供貨 | 做到（這條最準） | Rev 逐字稿【原文】、10-K【原文】 |

計分：11 條裡做到 3 條（1、4、11），其中第 4 條晚了約四年；做了一部分 1 條（6）；沒做到或幾乎不可能 5 條（3、5、8、9、10）；無法驗證 1 條（7）；定義上成立、不算數 1 條（2）。

### Battery Day 原始數字（一手）

- 2020Q3 股東信「Battery Day Highlights」表，把改善拆成五個領域，三欄分別是續航增加／每 kWh 成本降幅／每 GWh 投資降幅：電芯設計 16%／14%／7%；電芯工廠（乾式電極、繞卷、組裝、化成）0%／18%／34%；負極材料（矽）20%／5%／4%；正極材料 4%／12%／16%；車身整合 14%／7%／8%；**合計 54%／56%／69%**，註明「Our current projections」（目前的預估）。股東信同段：「a path to reducing battery pack cost per kWh by 56%, enabling production of a profitable $25,000 vehicle」（一條讓電池組每 kWh 成本降 56% 的路，能做出有利潤的兩萬五千美元車）。來源：[Tesla 2020Q3 股東信，SEC 8-K Ex.99.1](https://www.sec.gov/Archives/edgar/data/1318605/000156459020047108/tsla-ex991_57.htm)，資料日 2020-10-21【原文】
- 逐字稿（[Rev](https://www.rev.com/transcripts/tesla-2020-battery-day-transcript-september-22)，用 Playwright 開）【原文】：
  - Baglino：「we get five times the energy with six times the power and enable 16% range increase, just form factor alone」（5 倍能量、6 倍功率，光是改尺寸就讓續航增加 16%）
  - Musk：「it will take us probably a year to 18 months to start realizing these advantages and to fully realize the advantages probably it's about three years」（大概一年到一年半開始看到好處，完全實現大概三年）→ 照他自己的時間表，2023 年底該全部到位。
  - Musk：「about three years from now, we're confident we can make a very compelling $25,000 electric vehicle that's also fully autonomous」（大約三年後，我們有信心做出很有吸引力、又能全自動駕駛的兩萬五千美元電動車）
  - Musk：「we will continue to use our cell suppliers, Panasonic and LG and CATL. And so this is a hundred gigawatt hours supplemental to what we buy from suppliers」（我們會繼續跟 Panasonic、LG、寧德時代買電芯，這 100 GWh 是買來之外再加的）；「three terawatt hours per year … highly confident that we could do it by 2030」（一年 3 TWh……非常有信心 2030 年前做到）
  - Musk 談乾式電極：「If this was easy, everyone would do it」（要是簡單，大家早就做了）
- 簡報（[SlideShare 上的副本](https://www.slideshare.net/slideshow/tesla-battery-day-presentation/266022201)，用 Playwright 開，非 Tesla 官方網址）【原文】：「The Plan IN 2022 100GWh BY 2030 3 TWh」、「46 MM 80 MM RANGE +16% ENERGY 5X 6X POWER」、「$25,000 PASSENGER CAR」。

### 4680 六年時間軸（Tesla 股東信，全部【原文】，SEC EDGAR）

| 時間 | Tesla 自己怎麼寫 | 出處 |
|---|---|---|
| 2019-05 | 收購 Maxwell（乾式電極），對價約 2.07 億美元股票 | [2019 10-K](https://www.sec.gov/Archives/edgar/data/1318605/000156459020004475/tsla-10k_20191231.htm) |
| 2021-07 | Kato 試產線「validated performance and lifetime」，但還有 10% 製程卡住產量 | [2021Q2 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000156459021037953/tsla-ex991_89.htm) |
| 2022-04 | 德州 Cyber Rodeo 交出第一批 4680＋結構電池組 Model Y | [2022Q1 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000156459022014917/tsla-ex991_151.htm) |
| 2023-07 | 毛利下滑原因之一：「cost of production ramp of 4680 cells」 | [2023Q2 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000095017023033544/tsla-ex99_1.htm) |
| 2024-04 | 「4680 ramp … continues to stay ahead of the Cybertruck ramp」；同月 Baglino 離職（8-K：2024-04-14 生效） | [2024Q1 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000095017024046895/tsla-ex99_1.htm)、[8-K](https://www.sec.gov/Archives/edgar/data/1318605/000095017024044588/tsla-20240414.htm) |
| 2024-07 | Q2 產量比 Q1 多 50% 以上；第一台乾式正極 4680 原型 Cybertruck 進入測試 | [2024Q2 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828024032603/exhibit.htm) |
| 2024-10 | 累計第 1 億顆 4680 | [2024Q3 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828024043432/exhibit.htm) |
| 2025-01 | 產速「exceeding 2.5k Cybertrucks/week」（超過每週 2,500 台 Cybertruck 的用量） | [2024Q4 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828025002993/exhibit991.htm) |
| 2026-01 | 4680 開始做部分 Model Y 的電池組，「unlocking an additional vector of supply … trade barriers and tariff risks」（多一條供應來源，應付貿易壁壘和關稅）；正負極都在 Austin 用乾式做；產能表首次列 4680：40 GWh | [2025Q4 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828026003837/exhibit991.htm) |
| 2026-07 | 4680 >40 GWh；柏林 4680「Construction」；增產 4680 支援 Cybercab、Semi、Model Y | [2026Q2 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828026049213/exhibit991.htm) |
| 2026-10 | 「battery availability remains a limiting factor on the pace of our global vehicle production ramp」（電池供應仍是全球增產速度的限制）；第一批全用自家磷酸鐵鋰電芯的 Megapack 出貨 | [2026Q3 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828026066738/exhibit9914.htm) |

注意：2025 年兩季（Q2、Q3）股東信全文完全沒有出現「4680」（查詢日全文檢索）。

### 4680 一年做多少？（Tesla 沒公布，以下是推論）

Tesla 只公布「裝好的產能」，而且自己在表下註明「Installed capacity ≠ current production rate」（產能不等於產量）。三種估法：

1. **用 Tesla 自己的產速說法**：2024 年底「每週超過 2,500 台 Cybertruck 的量」。Cybertruck 電池組約 123 kWh【轉述】→ 約每週 0.3 GWh，全年照跑約 16 GWh。這是當時最快的速度，不是全年產量。【推論】
2. **用累計顆數**：到 2024Q3 累計 1 億顆；一顆約 85.6 Wh（RWTH 量測）→ 累計約 8.6 GWh，從 2022 年算起平均一年約 3–4 GWh。【推論】
3. **用最大用戶的需求**：Cybertruck 美國 2026 年 1–9 月賣 11,586 台（Cox Automotive，經 FT）【轉述】，換成電池約 1.4 GWh；加上 2026 年起的部分 Model Y、Cybercab、Semi，用量都沒公布。【推論】

推論：2026 年實際產量大概落在每年十幾 GWh 以下，明顯低於 40 GWh 產能。Electrek 同樣認為 Tesla「reports installed capacity, not output」【轉述】。

### 4680 夠不夠用？（推論，數字是原文）

- Tesla 2025 年交車 1,636,129 輛、儲能部署 46.7 GWh（[2025 10-K](https://www.sec.gov/Archives/edgar/data/1318605/000162828026003952/tsla-20251231.htm)、[2025Q4 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828026003837/exhibit991.htm)）【原文】。
- 以每車平均約 65 kWh 粗估，車用約 105 GWh，加儲能約 150 GWh／年。【推論】
- 自家電芯產能約 47 GWh，就算滿載也只夠約三成；照上面估的實際產量，自製比例可能在一成上下。【推論】

### 表二：4680 跟 Panasonic 2170 比（正文表 2）

| 項目 | 4680（Tesla 自製） | 2170（Panasonic） | 來源 |
|---|---|---|---|
| 輕量能量密度（每公斤多少瓦時） | 241 Wh/kg（2022 年 Model Y 拆出，德國亞琛工業大學 RWTH 量測） | — | Gorsch et al., *Cell Reports Physical Science* 2025-03【轉述：Crossref 已確認論文、作者、期刊；內文被 Cloudflare 擋，數字取自 electrive】 |
| 同上，另一版本 | 244 Wh/kg（2022 年「almost new」Model Y 電芯） | 269 Wh/kg | Notebookcheck 2022-11-18，沒寫誰量的【轉述】 |
| 體積能量密度 | 643 Wh/L | — | 同 RWTH【轉述】 |
| 單顆 | 23.1 Ah、85.6 Wh、355 g；正極 NMC811；負極石墨、**沒有矽** | — | 同 RWTH【轉述】 |
| 用在歐洲 Model Y 長續航後驅 | 「8L」電池組約 79 kWh（可用 74），WLTP 609 公里 | 原本的 LG「5M」電池組 82–84 kWh，WLTP 661 公里 | Electrek 2026-05-07【轉述】 |
| 快充 | 8L 電池組在 31% 電量就從 155 kW 往下掉；Out of Spec 評為歐洲 Model Y 各版電池裡最差 | — | Electrek 引 Out of Spec Roaming【轉述，C 級原始】 |
| 成本 | Tesla 說「每 kWh 是我們最便宜的電芯」（Musk 2025 員工大會、Eggleston 2025-04 Munro Live）；沒公布數字、不清楚有沒有算進美國每 kWh 35 美元的電芯製造抵稅 | — | Notebookcheck 2025-04-07【轉述】 |

**更正 intake**：intake 寫「Electrek 2026-05：Austin 4680 約 244 Wh/kg」。244 這個數字 Notebookcheck 2022-11 就報過，是 2022 年那一代；Electrek 2026 年的文章沿用但沒標來源與年份，也寫了「Tesla claims higher density in the latest version, which has not been tested」（Tesla 說新版密度更高，但沒人測過）。報告要寫成「2022 年那一代的量測」，不能寫成 2026 年的 4680。

**更正 intake**：intake 寫「Musk 2026-11-06 宣布停產」。Musk 說的是德州廠的 Cybertruck 會在 **2027 年中前逐步停產**，騰出空間給 Cybercab（CBS Austin 2026-11-06【轉述】）。2026Q3 股東信的產能表上，Cybertruck 仍是「>125,000 Production」【原文】。

**判定**：比 2170 差。能量密度低約一成（2022 年那一代）；同一台車的續航少約 8%（但電池組也小了 3–5 kWh，不全是電芯的問題）；快充比較慢。唯一可能比較好的是成本，但只有 Tesla 自己的說法。

### 為什麼還要靠 Panasonic、LG、寧德時代

- **10-K 怎麼寫（逐年）**【原文】：2020 年報（2021-02 提交）「we rely on suppliers such as Panasonic」；2021 年報起到 2025 年報（2026-01 提交）連續五年都是「we rely on suppliers such as Panasonic and Contemporary Amperex Technology Co. Limited (CATL)」。2025 年報另寫：「In the long term, we intend to supplement cells from our suppliers with cells manufactured by us」（長期來說，我們打算用自己做的電芯**補充**供應商的電芯）。Tesla 自己的用詞是「補充」，不是「取代」。
- **量不夠**：見上面推論，自家產能滿載也只夠約三成。
- **種類不對**：儲能（Megapack）主要用磷酸鐵鋰，Tesla 自己的磷酸鐵鋰線只有內華達 7 GWh、2026Q3 才出第一批全自製電芯的 Megapack【原文】。2025 年儲能就用了 46.7 GWh。
- **關稅與產地**：LG 2025-07 揭露一筆 43 億美元磷酸鐵鋰供貨合約、沒說客戶；2026-03-16 美國政府確認是 Tesla，密西根 Lansing 廠，供貨 2027-08-01 到 2030-07-31，給德州（Houston）的 Megapack 3 用（pv magazine USA 2026-03-17【轉述】）。這是把儲能電芯從中國搬到美國，不是把 Tesla 自己做的比例拉高。
- **4680 的上游也縮了**：韓國正極廠 L&F 2025-12-29 公告，2023 年和 Tesla 簽的高鎳正極合約金額從 3.8347 兆韓元改成 9,730,316 韓元（減少超過 99.9%），理由只寫「供貨量變更」（亞洲經濟、RTTNews 引 Reuters【轉述】；DART 原始公告未開）。
- **Panasonic 這邊**：Panasonic 2025 財年（到 2026-03）能源部門營收 9,842 億日圓、營業利益 698 億日圓（年減 504 億）；車用電池「減收」，原因寫了美國政策讓電動車市況變差、原料降價的價格調整、日本廠電芯需求減少；堪薩斯廠開始量產後「北米工場製セルの販売数量は伸長」（北美廠電芯銷量成長）（[Panasonic 決算短信 2026-05-12](https://www2.jpx.co.jp/disc/67520/140120260512524367.pdf)）【原文】。Panasonic 不公布對 Tesla 的營收占比。另外 Panasonic 自己的 4680 在和歌山兩度延後量產，2026-05 Nikkei 報導原因是「主要客戶」還沒下確定訂單（Automotive World 2026-05-12【轉述】）；堪薩斯廠部分產能改做 AI 資料中心用的電池（KCUR 2026-06-17【轉述】）。

### 人事：4680 兩任主管都走了

- Drew Baglino（Battery Day 跟 Musk 一起上台的動力總成與能源工程資深副總）：2024-04-14 離職生效（[Tesla 8-K](https://www.sec.gov/Archives/edgar/data/1318605/000095017024044588/tsla-20240414.htm)）【原文】。
- Bonne Eggleston（2024-05 接 4680）：彭博 2026-12-07 報導約一個月前離職，Tesla 與本人都沒回應（[Electrek 2026-12-08](https://electrek.co/2026/12/08/tesla-4680-battery-chief-bonne-eggleston-leaves/)【轉述】）。Automotive World 引彭博：Tesla 沒派接班人，而是把獨立的 4680 團隊拆掉，人併進 Tom Zhu 管的製造和 Lars Moravy 管的車輛工程（2026-12-08【轉述】）；另有網站說電池團隊改由 Scott Kohn 帶，兩種說法還沒對上。彭博原文有付費牆，沒開。

### 表三：成本砍半，產業做到了，主要不是靠 4680（正文表 3）

| | 2020 | 2025 | 來源 |
|---|---|---|---|
| 全球電池組平均價（BNEF） | 137 美元/kWh（純電車電池組 126） | 108 美元/kWh | [BNEF 2020-12-16](https://about.bnef.com/insights/clean-energy/battery-pack-prices-cited-below-100-kwh-for-the-first-time-in-2020-while-market-average-sits-at-137-kwh/)【轉述，搜尋摘要】、[BNEF 2025-12-09](https://about.bnef.com/insights/clean-transport/lithium-ion-battery-pack-prices-fall-to-108-per-kilowatt-hour-despite-rising-metal-prices-bloombergnef/)【原文】 |
| 中國平均 | — | 84 美元/kWh；北美、歐洲分別貴 44%、56% | BNEF 2025【原文】 |
| 磷酸鐵鋰電池組平均 | — | 81 美元/kWh；儲能電池組 70 | BNEF 2025【原文】 |

讀法：Battery Day 的「每 kWh 降 56%」若以 2020 年純電車電池組 126 美元當起點，目標約 55 美元。2025 年全產業平均降了約兩成，中國平均降了約四成，最便宜的磷酸鐵鋰儲能電池組降了快一半。**往「砍半」靠近的是中國的磷酸鐵鋰**，不是 4680 這條路。【推論，BNEF 兩年的口徑都是名目平均價，未做通膨調整】

### 台灣這一格

1. **你在台灣買 Model Y，可能開到 4680**：台灣法規不准進口中國製整車，台灣的 Model Y 是德國柏林廠做的（TVBS 2024 開賣報導、Tesla 台灣 2026-02 回應不改產地【轉述】）。柏林廠從 2026-01 起，部分後驅 Model Y 改裝德州運來的 4680（SMM 引 Teslamac 2026-02-26【轉述】），歐洲長續航後驅版的 WLTP 因此從 661 降到 609 公里（Electrek【轉述】）。台灣賣的哪個車型、哪一批用 4680，沒查到；Tesla 台灣官網被擋（Akamai Access Denied）。Electrek 提到歐洲買家交車前沒辦法確認自己拿到哪一種電池。這是聽眾「明天會遇到」的場景：同一個車名，電芯可能不同。
2. **台廠在 Tesla 電池供應鏈裡的位置**：天下雜誌報導長春石化苗栗廠的鋰電池銅箔是 Tesla 供應鏈少數合格來源之一，並列出和大、貿聯、美琪瑪等台廠（天下 5101653／5101654，WebFetch 403，只看到搜尋摘要【轉述】）。和大做減速齒輪、貿聯做線束，**都不是電芯**。沒找到任何台廠供應 4680 材料或設備的一手證據（查了公開資訊觀測站關鍵字的新聞轉述、天下、科技新報）。
3. **台灣自己做電芯**：台泥旗下能元科技（Molicel）做的是高功率圓柱電芯，主要用在電動工具和航空；高雄的三元能源廠 2025-07 發生火災（中時新聞網【轉述】）。鴻海也有自己的電池廠。**沒找到**台廠做 46 系列大圓柱的量產時間表。
4. **對照**：Tesla 自己做電芯做了六年，自製比例還是只有約一成（推論）；台灣品牌車廠要自製電芯，規模和資本門檻只會更高。這點接 Q144「品牌多半不自己做電芯」。

## 大家怎麼說（溫度計）

1. **「4680 失敗了／Tesla 做不出自己的電芯」**（Electrek 2026-05-07 標題就是「…shows Tesla can't build its own cells」；中文媒體轉述中國寧德時代董事長曾毓群說 4680「注定失敗」，科技新報 2024-11-15）。對照：**「失敗」說太滿**。它在量產、2025 年底乾式正負極都上線、產能 40 GWh 以上、2026 年回到 Model Y，還要供 Cybercab 和 Semi。比較準的說法是：做得出來，但沒做到當初說的密度、規模和價格。
2. **「4680 是全世界最便宜的電池」**（Tesla 粉絲在 X 轉述 Musk 2025 年員工大會的話）。對照：Notebookcheck 後續指出，意思比較接近「Tesla 自己的電芯來源裡每 kWh 最便宜」，而且不確定有沒有算進美國每 kWh 35 美元的電芯製造抵稅。全世界最便宜的，依 BNEF，是中國的磷酸鐵鋰。
3. **「5 倍能量、6 倍功率」**（Battery Day 以後常被當成 4680 的規格在傳）。對照：Electrek 留言區有讀者 stetrain 指出，這是「每顆」比，而 4680 體積本來就大約 5.5 倍，所以這句沒有比較的意義。這則留言是對的。
4. **「乾式電極會讓電池成本砍半」**（電動車媒體 The Driven 2026-05 的原句）。對照：Musk 本人在 X 回覆「It will not cut battery costs in half, but it will significantly reduce the cost of battery cathode production」（不會讓電池成本砍半，但會大幅降低正極的生產成本，2026-05-26）。等於他自己把 Battery Day 那張表的「電芯工廠 -18%」縮小到只講正極。

## 反方

1. **製程是真的做出來了，而且別人還沒做到**：Battery Day 時 Musk 說乾式電極「If this was easy, everyone would do it」。到 2025Q4，Tesla 一手寫明正負極都用乾式量產【原文】。這是 Battery Day 最難的一項，現在至少在 Tesla 自己的文件裡是「完成」。如果新一代乾式 4680 的密度和成本真的進步，表二的「比 2170 差」可能已經過時，因為那是 2022 年那一代的量測。影響：報告的結論要寫成「到 2022 年那一代的量測為止」，並把「新一代有沒有獨立量測」列進對帳。
2. **46 系列變成產業標準**：BMW 下一代 Neue Klasse 用直徑 46 mm 的圓柱電芯（高度 95、120 mm），由中國寧德時代、中國億緯鋰能供貨，BMW 說體積能量密度提高 20% 以上（BMW 2022-09 發表，經 bmwblog、carscoops【轉述】）；Panasonic、LG、Samsung SDI 也都在做 46 系列。Tesla 選的尺寸被同業採用，這筆不該算在「失敗」裡。
3. **自製的價值可能不在便宜，而在「有第二條路」**：Tesla 2026-01 自己寫 4680 Model Y 是「additional vector of supply … trade barriers and tariff risks」【原文】。美國對中國電池課關稅、限制「受關注外國實體」（FEOC）以後，在美國做電芯可以拿 45X 製造抵稅；Tesla 汽車業務認列的製造抵稅 2023、2024、2025 年分別是 3.59、6.25、5.65 億美元（2025 10-K）【原文；這是汽車業務全部的製造抵稅，不只 4680】。影響：就算 4680 每 kWh 沒比供應商便宜，對 Tesla 也可能划算，只是這筆帳沒有公開。
4. **自己做正極、煉鋰、磷酸鐵鋰也在推**：德州正極、煉鋰、內華達磷酸鐵鋰都在爬坡，2026Q3 第一批全自製電芯的 Megapack 出貨【原文】。垂直整合的範圍比 4680 一顆電芯大。

整體影響：反方讓結論從「失敗」修正成「製程做到、規模和價格沒做到」，但改變不了「Tesla 主要還是跟別人買電芯」這個事實。

## 一年後可以對帳的點

| 要對的東西 | 現在的值／說法 | 來源 | 對帳日 |
|---|---|---|---|
| 4680 有沒有公布實際產量（不只產能） | 只公布產能 >40 GWh | 2026Q3 股東信 | 2027-10-31（2027Q3 股東信後） |
| 10-K 的電芯供應商句子 | 連續五年「Panasonic and CATL」；自製是「supplement」 | 2025 10-K | 2027-02-15（2026 年報） |
| 柏林 4680 | 「Construction」 | 2026Q3 股東信 | 2027-10-31 |
| Cybertruck 逐步停產 | Musk：2027 年中前 | CBS Austin 2026-11-06 | 2027-07-31 |
| Cybercab、Semi 用 4680 量產 | 「increase production of 4680 cells to support ramps of Cybercab and Tesla Semi」 | 2026Q2、Q3 股東信 | 2027-12-12 |
| 新一代乾式 4680 有沒有獨立實驗室的能量密度量測 | 只有 2022 年那一代（241／244 Wh/kg） | RWTH、Notebookcheck | 2027-12-12 |
| Panasonic 和歌山 4680 量產 | 兩度延後，等客戶下確定訂單 | Nikkei 經 Automotive World 2026-05 | 2027-05-31（Panasonic 2026 財年決算） |
| LG 密西根磷酸鐵鋰開始供貨 | 合約從 2027-08-01 起 | pv magazine USA 2026-03-17 | 2027-08-31 |
| 兩萬五千美元的車／Cybercab 售價 | 最便宜 Model 3 Standard 36,990 美元；Cybercab 未公布 | Bloomberg 2025-10-07 | 2027-12-12 |
| 自家電芯產能合計 | 約 47 GWh（4680 40＋磷酸鐵鋰 7）；2030 目標 3,000 | 2026Q3 股東信 | 2027-12-12 |
| BNEF 電池組平均價 | 2025 年 108；BNEF 預估 2026 年略低於 105 | BNEF 2025-12-09 | 2027-12-15 |

## 鉤子和標題方向

1. **一年後對帳型**：「2020 年 Tesla 說 2022 年自己要做 100 GWh 電池。2026 年它在財報上寫的是 40，而且那是產能、不是產量。」——成立，因為兩個數字都出自 Tesla 自己的文件。
2. **流行說法對上資料**：「4680 失敗了嗎？沒有，它在量產。但它還是沒有取代 Panasonic。」——成立，Tesla 年報連續五年點名 Panasonic 和寧德時代，自製用的字是「補充」。
3. **聽眾自己的處境**：「你在台灣訂的 Model Y 是柏林做的，2026 年起柏林有一部分換成德州的 4680，同一個車名，續航差 52 公里。」——成立但要小心：台灣賣的車型到底有沒有用 4680 還沒查到，用之前要先補。
4. **一個具體畫面**：2020-09-22 特斯拉股東會的停車場，Baglino 說「five times the energy, six times the power」；2024-04-14 他離職，2026 年接手的 Eggleston 也走了，4680 團隊被拆掉。——成立，前兩點有一手，後兩點是彭博轉述。

建議主標方向：「Tesla 的 Battery Day 六年對帳：做出了電池，沒做出便宜的電池」或「Tesla 自己做電池六年，自己做的還是只占一小塊」。

## 跟已做內容怎麼區隔

查詢日 2026-12-12；查了 `docs/series-map.md`、`archive/report/` 內相關檔名與全文關鍵字（4680、Battery Day、電芯、Panasonic）。

- **`spacex-impossible-vs-elon-dates`（Q100 v2.2，已上線）**：對的是 Musk 最有名的九個日期，加上準時的六件。重疊：都是「Musk 說的 vs 實際」。全文沒有 Battery Day、4680。區隔：這篇只對一場活動，而且對的是**數字**（%、GWh、美元），不是日期；開頭用一句話連過去（「上一篇對日期，這篇對一場發表會的數字」），不重講九個日期。兩萬五千美元車那條可以註明「同一套規則下這條也算晚」。
- **Q45（Tesla／SpaceX 合併）**：已併入 Q100，這篇不提合併，最多一句帶過 12/7 合併談判終止那天股價。
- **`power-bank-same-cells-solid-claims`（Q144，品牌與代工系列下篇）**：講「品牌多半不自己做電芯，跟電芯廠買」。這篇是反過來：一個品牌努力自己做電芯，六年後還是主要用買的。可以互連，當成同一個系列的大型版本。
- **`charger-smallest-who-makes-it`（Q129）**：誰在做、差在誰負責，跟電芯無直接重疊；只在系列導覽連結。
- **`founder-came-back`（Q64）**：提過 Tesla 沒有接班人。這篇的人事段（Baglino、Eggleston）只講 4680 團隊，不延伸到公司治理。
- **舊篇 `tesla-story`、`elonmusk`、`tesla-vs-waymo`**：分別是選擇權報酬、CNBC 專訪、Robotaxi 對比，全文都沒有 4680 或 Battery Day，不重疊。

## 還沒查到的

1. **4680 實際年產量**：Tesla 只公布產能。為什麼重要：是「自己做了多少」的核心數字。去哪找：Tesla 法說會逐字稿（Q&A 有時會講）、Benchmark Mineral Intelligence 或 SNE Research 的電池廠產量追蹤（付費）、美國 45X 抵稅的分項（Tesla 沒拆）。
2. **新一代乾式 4680 的能量密度與成本**：現有量測都是 2022 年那一代。為什麼重要：決定表二「比 2170 差」還成不成立。去哪找：RWTH PEM、Munro & Associates 新拆解、Out of Spec 對 2026 Model Y 的實測、學術預印本。
3. **RWTH 論文原文**：cell.com 被 Cloudflare 驗證擋、ScienceDirect 也打不開、Fraunhofer 典藏被 Anubis 擋。Crossref 確認了題名、作者（Gorsch、Kampker 等）、期刊與 2025-03 出版；數字目前取自 electrive。精煉前要換一個網路環境開原文。
4. **彭博 2026-12-07 原文**：付費牆。Eggleston 離職時間、4680 團隊重組、接手的人（Tom Zhu／Lars Moravy 還是 Scott Kohn）要對原文。
5. **Musk「dry electrode 是錯誤、比想像難得多」的原話**：只看到韓國部落格引 Batterynews 和 Electrek 的轉述，場合寫法不一（2025 股東會或 Investor Day）。去哪找：Tesla 2025-11-06 股東會官方影片。
6. **L&F 的 DART 原始公告**：數字來自 Reuters／亞洲經濟轉述。去哪找：韓國金融監督院 DART，L&F 2025-12-29 單一販賣・供給契約變更公告。
7. **台灣賣的 Model Y 哪些用 4680**：Tesla 台灣官網被擋。去哪找：交通部車安中心的車型認證資料（電池容量）、台灣車主社團的交車實測、柏林廠的 VIN 電池代碼。
8. **台廠在 4680 的位置**：沒找到一手。去哪找：公開資訊觀測站年報「主要客戶」段（長春為未上市、看不到）、美琪瑪、康普年報、設備廠法說會。
9. **Eggleston 2025-04 Munro Live 的原話**（「not yet found the fundamental process speed limit」、每 kWh 最便宜）：只有二手引用；精煉前要看影片確認時間碼。
10. **Panasonic 對 Tesla 出貨占比**：Panasonic 不公布。去哪找：Panasonic 有價證券報告書的主要客戶揭露（若超過一成會列）、Tesla 的供應商集中度揭露（目前沒有）。

## 自我檢查

- [x] 一個 A 級可核對數字：Battery Day 54%／56%／69%（Tesla 2020Q3 股東信）；4680 產能 >40 GWh（2026Q3 股東信）；10-K 供應商句子。
- [x] 一個有份量的反方：乾式電極正負極量產（Tesla 一手）、46 系列被 BMW 等採用、45X 抵稅與供應多元化的價值。
- [x] 台灣／聽眾連結：台灣 Model Y 來自柏林，柏林部分換 4680（轉述，車型待補）；台廠位置偏弱，已寫在「還沒查到的」。
- [x] 一年後對帳點：11 條，含對帳日。
- [x] 三個數字重新核對過：(1) 2026Q3 股東信「Texas 4680 >40 GWh Production」，查詢日重新抓 SEC 頁面確認；(2) 2020Q3 股東信「Projected Total Improvement 54% 56% 69%」，重新確認；(3) Baglino 8-K「resigned from Tesla, effective as of April 14, 2024」，重新確認。
- [x] 禁用詞檢查過（不只…更是、讓我們、在這個快速變化的時代、值得注意的是、總的來說、顛覆、革命性、炸裂、驚嘆號、表情符號）：無。
- [x] C 級來源只出現在「大家怎麼說」：Out of Spec 的快充數字在表二標了「C 級原始」，是 Electrek 引用的 YouTube 實測，精煉時要改成只放在溫度計，或找到有方法說明的實測再放正文。

## 圖解建議

1. **對帳記分板（主圖）**：11 條承諾一列一條，四種顏色（做到／做了一部分／沒做到／無法驗證），每條旁邊寫「承諾 → 現在」的數字。
2. **規模圖（對數軸）**：2022 年承諾 100 GWh、2026 年 4680 產能 40 GWh、推論的實際產量（區間）、Tesla 一年用量約 150 GWh、2030 年承諾 3,000 GWh。用對數軸，不然 40 和 3,000 放不進同一張。
3. **電芯從哪來（圓餅或堆疊條）**：Tesla 一年約 150 GWh 需求中，自製（推論約一成）與 Panasonic、LG、寧德時代。標明是推論，不給各家比例（沒有公開數字）。
4. **4680 時間軸**：2019 Maxwell → 2020 Battery Day → 2022 首批 Model Y → 2023 Model Y 拿掉、集中 Cybertruck → 2024-04 Baglino 走 → 2025 乾式正負極 → 2026-01 回到 Model Y → 2026-11 Eggleston 走、Cybertruck 宣布 2027 年中前停產。
5. **成本線**：BNEF 2020 → 2025 全球平均、中國、磷酸鐵鋰儲能，畫一條「Battery Day 目標約 55 美元」的虛線。

## 完整數據

| 事實／數字 | 資料期間 | 來源 | 驗證 |
|---|---|---|---|
| Battery Day 五大領域表：續航 54%、每 kWh 成本 -56%、每 GWh 投資 -69% | 2020-09-22 發表、2020-10-21 股東信 | [Tesla 2020Q3 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000156459020047108/tsla-ex991_57.htm) | 【原文】 |
| 5 倍能量、6 倍功率、續航 +16%（改尺寸） | 2020-09-22 | [Rev 逐字稿](https://www.rev.com/transcripts/tesla-2020-battery-day-transcript-september-22) | 【原文】 |
| 「about three years from now … $25,000」 | 2020-09-22 | 同上 | 【原文】 |
| 100 GWh 是向供應商買之外再加的；2030 年 3 TWh | 2020-09-22 | 同上 | 【原文】 |
| 試產線 10 GWh，約一年達產 | 2020-09-22 | 同上 | 【原文】 |
| 簡報「IN 2022 100GWh BY 2030 3 TWh」 | 2020-09-22 | [SlideShare 副本](https://www.slideshare.net/slideshow/tesla-battery-day-presentation/266022201) | 【原文】（非官方網址） |
| Maxwell 收購：2019-05-16，對價 2.07 億美元（902,968 股） | 2019 | [Tesla 2019 10-K](https://www.sec.gov/Archives/edgar/data/1318605/000156459020004475/tsla-10k_20191231.htm) | 【原文】 |
| 4680 Model Y 首批交車 | 2022-04 | [2022Q1 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000156459022014917/tsla-ex991_151.htm) | 【原文】 |
| Q2 產量比 Q1 多 50% 以上；乾式正極原型 Cybertruck 測試 | 2024Q2 | [2024Q2 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828024032603/exhibit.htm) | 【原文】 |
| 累計第 1 億顆 4680 | 2024Q3 | [2024Q3 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828024043432/exhibit.htm) | 【原文】 |
| 產速超過每週 2,500 台 Cybertruck | 2024Q4 | [2024Q4 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828025002993/exhibit991.htm) | 【原文】 |
| 4680 回到部分 Model Y；乾式正負極；4680 產能 40 GWh | 2025Q4 | [2025Q4 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828026003837/exhibit991.htm) | 【原文】 |
| 4680 40 GWh（2026Q1）；>40 GWh、柏林 4680 Construction（2026Q2、Q3） | 2026Q1–Q3 | [Q1](https://www.sec.gov/Archives/edgar/data/1318605/000162828026026551/exhibit991.htm)、[Q2](https://www.sec.gov/Archives/edgar/data/1318605/000162828026049213/exhibit991.htm)、[Q3](https://www.sec.gov/Archives/edgar/data/1318605/000162828026066738/exhibit9914.htm) 股東信 | 【原文】 |
| 2026Q3：內華達磷酸鐵鋰 7 GWh、德州正極 10 GWh、煉鋰 30 GWh（皆 Early Ramp）；Cybertruck >125,000、Cybercab >125,000、Semi 25,000 | 2026Q3 | 2026Q3 股東信 | 【原文】 |
| 2026Q3：電池供應仍限制增產速度；第一批全自製磷酸鐵鋰 Megapack | 2026Q3 | 同上 | 【原文】 |
| 2026Q3 交車 486,532 輛（2025Q3 為 497,099，年減約 2%） | 2026Q3 | 同上；2025Q4 股東信 | 【原文】 |
| 2025 年交車 1,636,129 輛；儲能部署 46.7 GWh | 2025 | 2025Q4 股東信、2025 10-K | 【原文】 |
| 10-K 電芯供應商句子：2020 年報只有 Panasonic；2021–2025 年報為 Panasonic and CATL | 2021-02 至 2026-01 提交 | Tesla 歷年 10-K（SEC EDGAR） | 【原文】 |
| 汽車業務製造抵稅：2023 年 3.59 億、2024 年 6.25 億、2025 年 5.65 億美元；儲能業務 2025 年 11.2 億 | 2023–2025 | 2025 10-K | 【原文】 |
| Baglino 離職生效 2024-04-14 | 2024 | [8-K](https://www.sec.gov/Archives/edgar/data/1318605/000095017024044588/tsla-20240414.htm) | 【原文】 |
| Eggleston 約一個月前離職（彭博 2026-12-07） | 2026-11 | [Electrek](https://electrek.co/2026/12/08/tesla-4680-battery-chief-bonne-eggleston-leaves/)、[Automotive World](https://www.automotiveworld.com/news/teslas-4680-battery-production-chief-leaves-the-company/) | 【轉述】 |
| 4680（2022 Model Y）241.01 Wh/kg、643.3 Wh/L、23.125 Ah、85.56 Wh、355 g、NMC811、無矽 | 2022 車、2025-03 發表 | RWTH，Cell Rep. Phys. Sci.，DOI 10.1016/j.xcrp.2025.102453；數字經 [electrive](https://www.electrive.com/2025/03/07/pem-researchers-analyse-byd-and-tesla-batteries) | 【轉述】（Crossref 已確認書目） |
| 4680 244 Wh/kg vs Panasonic 2170 269 Wh/kg | 2022 | [Notebookcheck 2022-11-18](https://www.notebookcheck.net/Tesla-4680-vs-2170-battery-cell-test-reveals-lower-energy-density-in-the-Texas-made-Model-Y.669162.0.html) | 【轉述】 |
| 歐洲 Model Y 長續航後驅：LG 5M 661 km → 4680 8L 609 km；8L 約 79 kWh（可用 74）、447 kg | 2026 | [Electrek 2026-05-07](https://electrek.co/2026/05/07/tesla-4680-battery-cell-performance-data-shows-cant-build-own-cells/) | 【轉述】 |
| 柏林部分後驅 Model Y 自 2026-01 改用德州 4680 | 2026 | [SMM 2026-02-26](https://news.metal.com/ru/newscontent/103779131-German-Built-Tesla-Model-Y-to-Adopt-4680-Batteries-from-Gigafactory-Texas) | 【轉述】 |
| Cybertruck 2027 年中前在德州逐步停產 | 2026-11-06 | [CBS Austin](https://cbsaustin.com/news/nation-world/tesla-to-wind-down-production-of-cybertruck-elon-musk-says-electric-vehicle-truck-ev-texas) | 【轉述】 |
| Cybertruck 美國 2026 年 1–9 月 11,586 台，年減 28% | 2026-01–09 | Cox Automotive 經 FT（搜尋摘要） | 【轉述】 |
| Musk：「It will not cut battery costs in half…」 | 2026-05-26 | [The Driven 2026-05-27](https://thedriven.io/2026/05/27/elon-musk-confirms-tesla-dry-cathode-tech-could-significantly-reduce-battery-costs/) | 【轉述】 |
| Musk：4680 每 kWh 最便宜（員工大會）；範圍是 Tesla 電芯來源內 | 2025-03／04 | [Notebookcheck 2025-04-07](https://www.notebookcheck.net/Tesla-confirms-it-now-makes-the-cheapest-battery-per-kWh.994716.0.html) | 【轉述】 |
| Model 3 Standard 36,990、Model Y Standard 39,990 美元 | 2025-10-07 | [Bloomberg](https://www.bloomberg.com/news/articles/2025-10-07/tesla-unveils-39-990-model-y-to-counter-loss-of-us-tax-credits)（搜尋摘要） | 【轉述】 |
| L&F 對 Tesla 正極合約 3.8347 兆韓元 → 9,730,316 韓元 | 2025-12-29 | [亞洲經濟](https://view.asiae.co.kr/en/article/2025123009293731468)、[RTTNews](https://www.rttnews.com/3606761/l-f-cuts-tesla-battery-materials-contract-value-from-2-9-bln-to-just-7386-reuters.aspx) | 【轉述】 |
| LG 43 億美元磷酸鐵鋰，Lansing，2027-08-01～2030-07-31 | 2026-03-16 確認 | [pv magazine USA](https://pv-magazine-usa.com/2026/03/17/u-s-government-confirms-tesla-as-mystery-buyer-in-4-3-billion-lg-energy-solution-lfp-deal) | 【轉述】 |
| Panasonic 能源部門 2025 財年營收 9,842 億日圓、營業利益 698 億日圓（前年 1,202 億） | 2025-04～2026-03 | [Panasonic 決算短信](https://www2.jpx.co.jp/disc/67520/140120260512524367.pdf) | 【原文】 |
| Panasonic 4680 和歌山量產二度延後，等客戶確定訂單 | 2026-05 | Nikkei 經 [Automotive World 2026-05-12](https://www.automotiveworld.com/news/panasonics-4680-mass-production-pushed-back-yet-again/) | 【轉述】 |
| Panasonic 堪薩斯廠部分改做資料中心電池 | 2026-06 | [KCUR 2026-06-17](https://www.kcur.org/housing-development-section/2026-06-17/panasonics-de-soto-plant-ai-data-center-batteries) | 【轉述】 |
| BNEF 電池組均價 2020 年 137 美元/kWh（純電車 126） | 2020 | BNEF 2020-12-16 新聞稿（搜尋摘要） | 【轉述】 |
| BNEF 2025 年 108 美元/kWh；中國 84；磷酸鐵鋰 81；儲能 70 | 2025 | [BNEF 2025-12-09](https://about.bnef.com/insights/clean-transport/lithium-ion-battery-pack-prices-fall-to-108-per-kilowatt-hour-despite-rising-metal-prices-bloombergnef/) | 【原文】 |
| BMW Gen6 圓柱電芯直徑 46 mm、高 95／120 mm，中國寧德時代、中國億緯鋰能供貨 | 2022-09 | bmwblog、carscoops（搜尋摘要） | 【轉述】 |
| 台灣 Model Y 來自柏林；台灣禁止進口中國製整車 | 2024、2026-02 | TVBS 汽車（搜尋摘要） | 【轉述】 |

打不開的來源與原因（查詢日）：cell.com、ScienceDirect（Cloudflare 驗證）；Fraunhofer publica（Anubis 擋爬蟲）；tesla.com 台灣頁（Akamai Access Denied）；天下雜誌（403）；彭博（付費牆）。都沒有繞過。
