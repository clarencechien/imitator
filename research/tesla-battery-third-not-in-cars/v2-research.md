# Q160 v2 研究筆記：把 Tesla 當能源公司看

- 用途：給編輯整篇重寫 Q160 用。這份只是筆記，不是報告。
- 查詢日：**2026-12-13**（下面每一條都是這天查的，不再逐條重寫）
- 標記：**【一手】** 自己打開的原始文件（SEC 文件、公司新聞稿、監管文件）；**【媒體轉述】** 自己打開的二手報導；**【自己算】** 用一手數字算出來的；**【未開原頁】** 只看到搜尋摘要，或原頁擋了沒開到（都沒有繞過）。
- 回應 Clarence 2026-12 的回饋：寫得不夠深、4680 是哪種化學、看電池要看什麼、單位、圖 7 供應商不完整、Semi 和儲能的量、重新立論（能源公司）、Musk「全部都要」、自製還是外購、Dojo 類比。

---

## 建議的新主軸（一句話）

**Tesla 一年用掉大約 150 GWh 的電池，其中將近三成裝進儲能櫃，不是裝進車；它缺的是電池組產能和美國製的磷酸鐵鋰，不是 4680。所以「自己做還是買」要照化學和用途分開回答：車用高鎳電池它自己做一部分，儲能的磷酸鐵鋰到 2026 年幾乎全部用買的，而且正在把買的來源從中國換到韓國廠的美國工廠。**

### h1 候選

1. Tesla 一年用的電池，三成裝進了儲能櫃：它自己做的是哪一種，買的又是哪一種
2. 把 Tesla 當成電池公司來看：4680 是高鎳三元，儲能用磷酸鐵鋰，後者幾乎全部用買的
3. Musk 說過「電池能做多少我們就買多少」，六年後 Tesla 還在買，因為缺的不是 4680

（第 1 個最貼新主軸；第 3 個最貼 Clarence 的「全部都要」那一問。）

### 舊版和新版的差別（一段話，給編輯定調）

舊版問的是「Battery Day 承諾做到幾條」，計分對象是 4680。新版把鏡頭拉遠：4680 只是 Tesla 電池裡的一種（高鎳三元、車用），而 Tesla 成長最快、毛利率最高的電池用途是儲能（磷酸鐵鋰）。從這個角度看，「自製比例一成」這句話要拆成兩半：車用高鎳有自製、儲能磷酸鐵鋰的自製到 2026Q3 才出第一批。Tesla 自己 2024 年就講明 4680 的「最便宜」是「算進補貼和關稅之後」。舊版的 11 條計分可以縮成一個小框，或放附錄。

---

## 1. 4680 的化學：高鎳三元，不是磷酸鐵鋰

**一句話答案：目前查得到的每一版 4680 都是高鎳三元（2022 年 Model Y：NMC811；Cybertruck：NCM；2026 年 Semi：NCMA），沒有任何一版是磷酸鐵鋰。Tesla 的磷酸鐵鋰在別處：入門車、Megapack、Powerwall 3。**

### 證據

| 版本 | 正極 | 負極 | 依據 | 等級 |
|---|---|---|---|---|
| 2022 年德州 Model Y 的 4680 | NMC811（鎳約八成） | 石墨，**沒有矽** | 德國亞琛工業大學（RWTH）PEM 拆解，*Cell Reports Physical Science* 2025-03-06；[electrive 2025-03-07](https://www.electrive.com/2025/03/07/pem-researchers-analyse-byd-and-tesla-batteries/)（WebFetch 讀得到，Playwright 被 Cloudflare 擋，沒有繞過） | 【媒體轉述】 |
| Cybertruck 的 4680 | NCM（「Nickel-Cobalt-Manganese (NCM) cathode」） | — | 車上的「電池護照」標籤，經 [InsideEVs 2024-07-01](https://insideevs.com/news/724981/tesla-cybertruck-battery-passport-4680cell/)；1,344 顆、123 kWh、800V 級、約 170 Wh/kg | 【媒體轉述】（原標籤是 Tesla 的） |
| 2026 年量產的 Semi | **NCMA**（鎳鈷錳鋁），4680 | — | 加州空氣資源委員會（CARB）認證令 A-374-0095（2026-04-15 簽），經 [Electrek 2026-05-08](https://electrek.co/2026/05/08/tesla-semi-battery-size-822-kwh-548-kwh-carb-official/) | 【媒體轉述】（認證令本身沒開） |
| Cybercab | 4680，「nickel-based」；電池組留了空間以後換磷酸鐵鋰 | — | Tesla 電池模組機構設計負責人 Robert Sumpf 在 Munro Live：「we protected this pack to go to an even lower energy dense chemistry as we scale and need to bring LFP into the platform」，經 [The Next Web 2026-10-27](https://thenextweb.com/news/tesla-cybercab-lfp-battery-pack) | 【媒體轉述】 |
| 2025 年底起的乾式正負極新版 | **沒有公開** | — | Tesla 2025Q4 股東信只寫「dry-electrode for 4680 cells with both anode and cathode made in Austin」，沒寫化學 | 【一手】[2025Q4 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828026003837/exhibit991.htm) |

**Tesla 各產品線用哪種化學**

| 產品 | 化學 | 電池芯從哪來 | 依據 |
|---|---|---|---|
| Model 3／Y 標準版（入門版） | **磷酸鐵鋰（全球方針）** | 中國寧德時代為主；柏林有報導用中國比亞迪 | Tesla 2021Q3 股東信：「For standard range vehicles, we are shifting to Lithium Iron Phosphate (LFP) battery chemistry globally」【一手】[2021Q3 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000156459021051307/tsla-ex991_85.htm) |
| Model 3／Y 長程、Performance | 高鎳三元（NCA／NCM），2170 為主；部分 Model Y 2026 年起用 4680 | Panasonic（美國）、LG 新能源（歐洲、亞太）、Tesla 自製 4680 | 2025Q4 股東信「begun to produce battery packs for certain Model Ys with our 4680 cells」【一手】；LG 那段見第 4 節 |
| **2025-10 美國版 Model 3／Y Standard** | **沒查到一手**。網路上兩派說法互相矛盾（磷酸鐵鋰 vs. 2170 三元） | — | 列進「還不知道的」 |
| Cybertruck | 高鎳三元（NCM），4680 | Tesla 德州 | 見上表 |
| Semi | 高鎳三元（NCMA），4680；822 kWh（長程）／548 kWh（標準） | Tesla | 見上表 |
| Cybercab | 高鎳 4680，預留換磷酸鐵鋰 | Tesla | 見上表 |
| Megapack（含 Megapack 3） | **磷酸鐵鋰** | 2025 年「all … from China」；2026Q3 起有一部分是 Tesla 內華達自製 | 見第 5 節 |
| Powerwall 3 | **磷酸鐵鋰**（「Powerwall 3 is using LFP battery cells, like its Megapack」） | 沒公開 | Tesla 安裝商說明會，經 [Electrek 2024-04-11](https://electrek.co/?p=358258) 【媒體轉述】 |

### 可畫的圖與數字

- **「Tesla 的電池地圖」矩陣圖**：橫軸是化學（高鎳三元／磷酸鐵鋰），縱軸是用途（車／儲能），格子裡放產品和電池芯來源。四格裡只有「三元 × 車」有大量自製。

### 還不知道的

- 乾式正負極新版 4680 的正極配方（NMC811？更高鎳？）與能量密度：沒有獨立量測。
- 2025-10 起美國版 Model 3／Y Standard 的化學和電池芯來源。
- Powerwall 3 電池芯供應商。

---

## 2. 看電池要看哪些指標

**一句話答案：除了化學和封裝，至少還要看七件事：每公斤存多少電、每公升存多少電、是電池芯還是電池組的數字、能多快充放（C 值）、能用幾次（循環壽命）、會不會起火（熱失控）、每度電多少錢，外加原料要不要鎳和鈷。沒有一種電池七項全贏，所以「最強」一定是挑了某一項講。**

### 白話解釋＋手上有一手或可靠量測的典型值

| 指標 | 白話 | 高鎳三元的例子 | 磷酸鐵鋰的例子 | 依據 |
|---|---|---|---|---|
| 重量能量密度 Wh/kg | 一公斤電池芯能存多少電；決定車多重 | 4680（2022 年版）241 Wh/kg；Panasonic 2170 269 Wh/kg | 中國比亞迪刀片電池芯 160 Wh/kg | RWTH 經 electrive【媒體轉述】；2170 是 Notebookcheck 2022-11-18（沒寫誰量的，而且同篇說 4680 外殼較厚，調整後兩者接近）【媒體轉述】 |
| 體積能量密度 Wh/L | 一公升空間能存多少電；決定車底塞不塞得下 | 4680：643 Wh/L | 刀片：355 Wh/L | RWTH 經 electrive【媒體轉述】 |
| 電芯 vs 電池組 | 電池芯要裝外殼、冷卻、線路才能上車，重量會被攤薄 | 4680 電池芯 241 → Model Y「8L」電池組約 177 Wh/kg（79 kWh／447 kg），約剩 73%；Cybertruck 電池組約 170 Wh/kg，約剩 71% | 中國寧德時代麒麟電池宣稱電池組體積的 72% 是電池芯 | 【自己算】，8L 數字出自 Electrek 2026-05-07；Cybertruck 出自 InsideEVs；麒麟 72% 出自 [electrive 2026-04-22](https://www.electrive.com/2026/04/22/catl-renews-its-battery-line-up/)【媒體轉述】 |
| 快充／C 值 | 1C ＝ 一小時充滿，10C ＝ 六分鐘；決定充電站要等多久 | Semi：Megacharger 最高 1.2 MW | 中國比亞迪宣稱「10 C」、1,000 kW；中國寧德時代神行第三代宣稱 10C、10–80% 3 分 44 秒 | [比亞迪新聞稿 2025-03-17](https://media.byd.com/la-super-e-platform-de-byd-ouvre-lere-du-carburant-et-de-lelectricite-a-la-meme-vitesse-grace-a-la-recharge-eclair-par-megawatts-384237/)【一手，廠商宣稱】；寧德時代經 electrive【媒體轉述，廠商宣稱】 |
| 循環壽命 | 充放幾次後容量掉到多少 | （沒找到可比的一手量測） | 神行第三代宣稱 1,000 次後仍 >90% | 同上【廠商宣稱】 |
| 安全（熱失控） | 過熱、刺穿時會不會連鎖起火、往哪裡噴 | RWTH：4680 往下排氣（離開乘客艙，但朝向電路接點） | 刀片往側面排氣；RWTH 說刀片「熱管理比較簡單」 | RWTH 經 electrive【媒體轉述】 |
| 低溫 | 冬天續航和充電速度掉多少 | — | 一般說法是磷酸鐵鋰比較怕冷 | **只找到廠商行銷和部落格，沒有有方法說明的量測，不建議寫進正文** |
| 成本 US$/kWh | 每度電多少錢 | 2025 年三元電池組平均 128 美元；RWTH 估 4680 材料成本 >35 歐元／kWh | 2025 年磷酸鐵鋰電池組平均 81 美元、儲能電池組 70；RWTH 估刀片材料成本約 25 歐元／kWh | [BNEF 2025-12-09](https://about.bnef.com/insights/clean-transport/lithium-ion-battery-pack-prices-fall-to-108-per-kilowatt-hour-despite-rising-metal-prices-bloombergnef/)（前一輪審稿已開）【一手】；RWTH【媒體轉述】 |
| 原料依賴 | 要不要鎳、鈷 | 要（NMC811 鎳約八成） | 不要鎳鈷，要鐵、磷、鋰 | 2025 10-K 原料段寫「lithium, nickel and copper」【一手】 |

**一個好用的對照（自己算）**：同樣是 RWTH 拆的，4680 每公斤比刀片多存約 51%、每公升多存約 81%；但材料成本每度電貴四成以上，熱管理也比較麻煩。所以「哪個強」取決於你要的是車輕、空間省，還是便宜耐用。

### 可畫的圖

- **雷達圖或並排條**：4680（2022）vs 刀片，只放 RWTH 同一篇量的四項（Wh/kg、Wh/L、單顆 Wh、材料成本），兩顆都是同一個實驗室量的，可比。
- **「電池芯 → 電池組」縮水圖**：241 → 177（Model Y 8L），241 → 170（Cybertruck）。

### 還不知道的

- 低溫、循環壽命、熱失控的獨立量測（Tesla 電池芯）。
- 2170 的 269 Wh/kg 是誰量的、怎麼量的。

---

## 3. 單位：Wh/kg、kWh、公里，各說各的

**一句話答案：Wh/kg 是電池「有多密」，kWh 是電池「有多大」，公里是「整台車多省電 × 電池多大 × 用哪套測試」；各家說自己最強時，常常比的是不同層級（電池芯 vs 電池組 vs 系統）、不同測試（中國 CLTC vs 歐洲 WLTP），或根本是「峰值」而不是「實測」。**

### 三者的關係（用 Tesla 自己的數字示範）

- 公里 ＝ 可用 kWh ÷ 每公里耗電（Wh/km）。
  - 歐洲 Model Y 長程後驅「8L」：可用 74 kWh、WLTP 609 km → 約 **122 Wh/km**【自己算，數字出自 Electrek 2026-05-07】。
  - Semi：Tesla 寫「1.7 kWh/mile」【一手，2026Q3 股東信】→ 約 1,056 Wh/km，是 Model Y 的 8.7 倍；822 kWh ÷ 1.7 ≈ 484 英里，和 Tesla 宣稱的 500 英里相符【自己算】。
- 所以同一顆電池，裝在 Semi 上跑 800 公里、裝在 Model Y 上跑 600 公里，都是真的，但不能說哪顆電池「續航比較長」。
- 一台長程 Semi（822 kWh）的電量約等於 **10 台** 79 kWh 的 Model Y【自己算】。

### 各家的「最強」宣稱到底比什麼

| 宣稱 | 層級 | 測試 | 獨立量測 | 依據 |
|---|---|---|---|---|
| 中國寧德時代神行 PLUS：205 Wh/kg、續航「超過 1,000 公里」、10 分鐘 600 km | **系統層級**（「battery system's energy density … 205 Wh/kg」） | 沒寫測試循環 | 沒找到 | [China Daily 2024-04-26](https://regional.chinadaily.com.cn/en/2024-04/26/c_982768.htm)【媒體轉述，廠商宣稱】 |
| 中國寧德時代麒麟：三元最高 255 Wh/kg、磷酸鐵鋰 160；第三代預計 280 Wh/kg、10C | 文章沒寫層級 | 沒寫 | 沒找到 | electrive 2026-04-22【媒體轉述】 |
| 中國寧德時代神行第二代：5 分鐘 520 km | — | **CLTC**（中國測試，數字通常比 WLTP、EPA 樂觀） | 沒找到 | 同上 |
| 中國比亞迪超級 e 平台：1,000 kW、10C、「5 分鐘 400 公里」 | 峰值充電功率 | 新聞稿**沒寫**測試循環 | 沒找到有方法的實測 | [比亞迪新聞稿 2025-03-17](https://media.byd.com/la-super-e-platform-de-byd-ouvre-lere-du-carburant-et-de-lelectricite-a-la-meme-vitesse-grace-a-la-recharge-eclair-par-megawatts-384237/)【一手】 |
| 中國比亞迪刀片 | 電池芯 160 Wh/kg（量測） | — | **有**：RWTH | electrive【媒體轉述】 |
| Tesla 4680（Battery Day）：「5 倍能量、6 倍功率」 | **單顆**比，而 4680 體積本來就大約 5.5 倍 | — | RWTH：241 Wh/kg，比 2170 低 | 前一輪已核 |
| Panasonic 4680：「five times the capacity of the 2170 cell」 | **單顆**比 | — | 沒找到 | [Panasonic 新聞稿 2024-09-09](https://news.panasonic.com/uploads/tmg_block_page_image/file/26531/en240909-7-1.pdf)【一手】 |
| LG 新能源 46 系列：「more than five times the energy and power output of conventional 21700 cells」 | **單顆**比；同一篇自己承認容量變大「doesn't raise energy density by the same proportion」 | — | 沒找到 | [LG 新能源官方部落格 2026-11-25](https://inside.lgensol.com/en/2026/11/why-are-north-american-automakers-taking-notice-of-46-series-cylindrical-batteries/)【一手】 |

**讀法（給編輯）**：「5 倍」是比顆數，不是比密度；「205 Wh/kg」是系統層級，不能拿去和 4680 電池芯的 241 比（電池組層級 4680 只剩約 170–177）；「400 公里」沒說測試循環的話，不能和 WLTP 609 公里比。

### 可畫的圖

- **「同一個數字的三個層級」示意**：電池芯 241 → 電池組 177 → 續航 609 km（WLTP）。
- **宣稱對照表**做成卡片：宣稱／層級／測試／有沒有人量過，四格，第四格大多是「沒有」。

### 還不知道的

- CLTC 與 WLTP 換算的可靠一手來源（這次沒查；要寫比例就要補）。

---

## 4. Tesla 電池芯供應商完整名單（回答「圖 7 除了 Panasonic、中國寧德時代、LG，還有誰」）

**一句話答案：Tesla 年報只點名兩家（Panasonic、中國寧德時代），但可靠報導裡至少還有 LG 新能源、中國比亞迪、中國欣旺達、中國億緯鋰能、Samsung SDI，加上 Tesla 自己；其中 LG 和 Samsung SDI 是 2025–2026 年新簽、專供儲能的美國製磷酸鐵鋰。**

| 供應商 | 化學／尺寸 | 給哪個產品、哪個廠 | 起訖 | 證據等級與來源 |
|---|---|---|---|---|
| **Panasonic**（日本） | 高鎳三元 NCA 2170 | 美國車（內華達廠約 41 GWh；堪薩斯廠 2025-07-14 開始量產 2170，目標 32 GWh） | 2017– | 年報點名【一手】[2025 10-K](https://www.sec.gov/Archives/edgar/data/1318605/000162828026003952/tsla-20251231.htm)；堪薩斯【一手】[Panasonic 新聞稿 2025-07-14](https://news.panasonic.com/uploads/tmg_block_page_image/file/33906/en250714-6-1.pdf)（新聞稿沒寫客戶名）；韓國研究機構 SNE Research：Panasonic「primarily」供 Tesla，2025 年裝車 44.2 GWh【一手，研究機構新聞稿】[SNE 2026-02-04](https://www.sneresearch.com/en/insight/release_view/586/page/0) |
| **中國寧德時代** | 磷酸鐵鋰為主（入門車、Megapack） | 上海車、Megapack；設備授權給內華達 LFP 線 | 2020-07 起；2021-06 延長到 2025-12 | 年報點名【一手】；延約：寧德時代交易所公告，經 [CGTN 2021-06-29](https://news.cgtn.com/news/2021-06-29/Chinese-battery-giant-extends-supply-agreement-with-Tesla-11uKnWS175m/index.html)【媒體轉述】；內華達設備：Bloomberg 經 [electrive 2024-02-01](https://www.electrive.com/2024/02/01/tesla-to-build-battery-plant-in-nevada-with-help-from-catl/)【媒體轉述】。**2025 年 12 月後的合約狀態沒查到** |
| **LG 新能源**（韓國） | 車用三元 2170（上海、柏林 Model Y「5M」電池組）；**儲能磷酸鐵鋰方形**（新約） | 車：歐亞；儲能：密西根 Lansing → 休士頓 Megapack 3 | 磷酸鐵鋰：2027-08 到 2030-07，43 億美元 | 車用：SNE「Tesla models equipped with LG Energy Solution batteries」【一手，研究機構】；新約：美國內政部 2026-03 確認，經 [Electrek 2026-03-17](https://electrek.co/2026/03/17/tesla-lg-energy-solution-4-3-billion-lfp-battery-deal-megapack-confirmed/)【媒體轉述】。**沒有**任何一手證據顯示 LG 供應 4680 給 Tesla；LG 自己 2026-11 的文章沒點名 Tesla 是客戶 |
| **Samsung SDI**（韓國） | 儲能磷酸鐵鋰方形 | 印第安納廠，Megapack（推測） | 3 年、約 3 兆韓元（約 21 億美元），2027 起 | 韓國經濟日報經 [Electrek 2025-11-03](https://electrek.co/2025/11/03/tesla-tsla-reportedly-secures-massive-2-1-billion-battery-deal-with-samsung-sdi-but-not-for-its-cars/)【媒體轉述】；Samsung SDI 當時說「nothing has been finalized yet」，Tesla 沒回應。**客戶身分未確認** |
| **中國比亞迪** | 磷酸鐵鋰刀片 | 柏林 Model Y 後驅入門版 | 2023-05 起（報導） | Teslamag 經 [CarNewsChina 2023-05-04](https://carnewschina.com/2023/05/04/tesla-started-production-of-model-y-with-byd-battery-in-german-gigafactory-according-to-a-report/)【媒體轉述】；文中寫「never an official confirmation」。之後是否持續，沒查到 |
| **中國億緯鋰能** | 儲能電池芯 | 馬來西亞廠，供美國儲能，預計 2026 起 | — | 晚點 LatePost 經 [CnEVPost 2024-12-26](https://cnevpost.com/2024/12/26/eve-energy-tesla-6th-battery-supplier-report/)【媒體轉述】；億緯 2024-12-25 對深交所公告與「美洲客戶」簽約，沒點名，對報導「不否認」 |
| **中國欣旺達** | — | — | — | 只在 CnEVPost 那篇被列為先前五家供應商之一，**沒有開到獨立來源**【媒體轉述，未核】 |
| **Tesla 自己** | 4680 高鎳三元（德州 >40 GWh）；磷酸鐵鋰（內華達 7 GWh，Early Ramp） | 車：Cybertruck、部分 Model Y、Cybercab、Semi；儲能：2026Q3 第一批 Megapack | — | 【一手】[2026Q3 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828026066738/exhibit9914.htm) |

**年報原句**（2025 10-K）：「Currently, we rely on suppliers such as Panasonic and Contemporary Amperex Technology Co. Limited (CATL) for these cells. We have to date fully qualified only a very limited number of such suppliers」【一手】。「such as」表示不是完整名單；「only a very limited number」是 Tesla 自己說合格供應商很少。

**一個側面證據（買的也會出事）**：2026Q2 股東信寫儲能毛利下滑原因之一是「increase in energy warranty-related charges due to vendor cell issue」；Q3 法說會 CFO 說是和供應商談好「certain cell-related costs to be reimbursed by them」【一手】[2026Q2 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828026049213/exhibit991.htm)；[Q3 法說會逐字稿（Motley Fool）](https://www.fool.com/earnings/call-transcripts/2026/10/22/tesla-tsla-q3-2026-earnings-call-transcript/)【媒體轉述的逐字稿】。沒點名是哪家。

### 可畫的圖

- **新版圖 7**：一張「供應商 × 化學 × 用途」表格圖，三種框線區分「年報點名」「供應商自己公告／政府確認」「媒體報導、未確認」。Panasonic、中國寧德時代在第一層；LG（磷酸鐵鋰）在第二層；Samsung SDI、中國比亞迪、中國億緯鋰能、中國欣旺達在第三層。
- **時間軸**：2017 Panasonic → 2020 中國寧德時代、LG（上海）→ 2023 中國比亞迪（柏林）→ 2024-12 中國億緯鋰能 → 2025-11 Samsung SDI → 2026-03 LG 磷酸鐵鋰確認 → 2026Q3 自家磷酸鐵鋰。

### 還不知道的

- 各家占 Tesla 用量的比例：Tesla 不揭露，SNE 也只按供應商列。
- 中國寧德時代 2025-12 到期後的合約。
- LG 有沒有供 4680（只有 X 上的傳聞，不採用）。

---

## 5. 用量：車、Semi、儲能各用多少

**一句話答案：2025 年 Tesla 儲能部署 46.7 GWh，車用估約 106 GWh，儲能約占三成（2021 年只有 6%）；2026 年前三季儲能 36.0 GWh、車用估約 86 GWh，比例差不多。Semi 一台 822 kWh，Nevada 產能 25,000 台，滿載一年約 20 GWh，但 2026 年才剛量產。**

### 一手數字

- **儲能部署（GWh）**【一手】：2021 4.0、2022 6.5、2023 14.7、2024 31.4、2025 46.7（[2025Q4 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828026003837/exhibit991.htm)）；2026Q1 8.8、Q2 13.5、Q3 13.7（[2026Q3 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828026066738/exhibit9914.htm)）→ 2026 前三季 36.0【自己算】。
- **交車（輛）**【一手】：2021 936,222；2022 1,313,851；2023 1,808,581；2024 1,789,226；2025 1,636,129；2026Q1 358,023、Q2 480,126、Q3 486,532（前三季 1,324,681）。
- **Megapack／Powerwall 產能**【一手，2026Q3 股東信】：加州 Lathrop Megapack 40 GWh、上海 Megapack 20 GWh、德州（休士頓）Megapack 50 GWh（2026Q3 開始生產）、內華達 Powerwall >6 GWh。合計 Megapack 110 GWh【自己算】。
  - 注意：2025Q4 股東信寫上海 40 GWh，2026Q1 起改寫 20 GWh，Tesla 沒說明原因。
- **Megapack 3**：每台約 5 MWh（舊款 3.9），用「2.8 公升」磷酸鐵鋰電池芯，休士頓廠 50 GWh（[RenewEconomy 2025-09-10](https://reneweconomy.com.au/tesla-unveils-megapack-3-and-new-megablock-says-they-will-be-40-pct-cheaper-to-build/)【媒體轉述】）。
- **Megapack 用誰的電池芯**：
  - 2025Q1 法說會 CFO Taneja：「The impact of tariffs on the energy business will be outsized since we source LFP battery cells from China. … the equipment which we have can only service a fraction of our total installed capacity」【媒體轉述的逐字稿】[Rev](https://www.rev.com/transcripts/tesla-q1-2025-earnings-call)（用 Playwright 開）。
  - 2026Q3：「shipped the first Megapacks comprised solely of our own LFP cells」【一手】。
  - 2027 起：LG（密西根）、可能 Samsung SDI（印第安納），見第 4 節。
- **Semi**：長程 822 kWh、標準 548 kWh，4680 NCMA（CARB，經 Electrek）；Nevada 產能 25,000 台／年，狀態「Production」【一手，2026Q3 股東信】；「began volume production of Tesla Semi」【一手，同上】。實際交車數沒公布；Electrek 引分析師估 2026 年 5,000–15,000 台【媒體轉述】。
- **自家電池芯產能**【一手，2026Q3 股東信】：德州 4680 >40 GWh（Production）；內華達磷酸鐵鋰 7 GWh（Early Ramp）；柏林 4680（Construction）；另有德州正極材料 10 GWh、煉鋰 30 GWh（都是 Early Ramp）。

### 自己算

| 年 | 交車 | 車用估（每車 65 kWh） | 儲能 | 合計 | 儲能占比 |
|---|---|---|---|---|---|
| 2021 | 936,222 | 61 | 4.0 | 65 | 6% |
| 2022 | 1,313,851 | 85 | 6.5 | 92 | 7% |
| 2023 | 1,808,581 | 118 | 14.7 | 132 | 11% |
| 2024 | 1,789,226 | 116 | 31.4 | 148 | 21% |
| 2025 | 1,636,129 | 106 | 46.7 | 153 | 31% |
| 2026 前三季 | 1,324,681 | 86 | 36.0 | 122 | 29% |

- 65 kWh 是假設（舊版沿用）。換成 75 kWh，2025 年車用 123 GWh、儲能占比 28%，結論不變：**大約三成**。
- Semi 滿載上限：25,000 × 822 kWh ≈ 20.6 GWh／年（假設全是長程；實際遠低於此）。
- 儲能自製比例上限：內華達 7 GWh ÷ Megapack 產能 110 GWh ≈ **6%**；÷ 2025 年部署 46.7 ≈ 15%。
- 車用自製比例上限：4680 產能 40 ÷ 車用約 106（2025）到 115 GWh（2026 前三季 86 換算全年）≈ 35–38%（前提是滿載；Tesla 沒公布產量，前一輪推估實際遠低於此）。

### 可畫的圖

- **堆疊長條圖（主圖候選）**：2021–2026 每年 Tesla 電池用量，分「車（估）」與「儲能（一手）」兩段，上面標儲能占比 6% → 31%。儲能那段是一手，車那段用淺色並註明估算。
- **儲能部署折線**：4.0 → 46.7，五年近 12 倍。
- **產能 vs 自製**：Megapack 產能 110 GWh 旁邊放自家磷酸鐵鋰 7 GWh 的小方塊。

### 還不知道的

- Tesla 車用電池的真實 GWh（Tesla 沒揭露，SNE 也沒按車廠列）。
- Semi 實際交車量。
- 上海 Megapack 從 40 改成 20 GWh 的原因。

---

## 6. Tesla 作為能源公司

**一句話答案：能源部門營收只占 Tesla 一成多，卻賺了兩成左右的毛利；毛利率從 2021 年的負數爬到 2025 年約 30%。按目前速度，儲能不會在近幾年超過車用電池量，但它是 Tesla 電池需求成長最快的一塊，也是自製最少的一塊。**

### 一手數字（SEC 文件）

**能源部門營收與毛利率**

| 年 | 營收（百萬美元） | 毛利 | 毛利率【自己算】 | 依據 |
|---|---|---|---|---|
| 2020 | 1,994 | 18 | 0.9% | [2022 10-K](https://www.sec.gov/Archives/edgar/data/1318605/000095017023001409/tsla-20221231.htm) 分部表 |
| 2021 | 2,789 | −129 | −4.6% | 同上 |
| 2022 | 3,909 | 288 | 7.4% | 同上 |
| 2023 | 6,035 | 1,141 | 18.9% | [2025 10-K](https://www.sec.gov/Archives/edgar/data/1318605/000162828026003952/tsla-20251231.htm)（營收 6,035、成本 4,894） |
| 2024 | 10,086 | 2,640 | 26.2% | 同上（成本 7,446） |
| 2025 | 12,771 | 3,802 | 29.8% | 同上（成本 8,969） |
| 2026 前三季 | 8,428 | 2,546 | 30.2% | [2026Q3 10-Q](https://www.sec.gov/Archives/edgar/data/1318605/000162828026066775/tsla-20260930.htm) 分部表 |

**季度**（2026Q3 股東信損益表，自己算毛利率）：2025Q3 31.4%、Q4 28.6%、2026Q1 39.5%、Q2 20.4%、Q3 33.1%。Q2、Q3 和法說會 CFO 說的「20.4% to 33.1%」一致。

**2026Q3 的 33.1% 要打折**：10-Q 寫該季認列 IEEPA 關稅退款，儲能成本減 5.26 億美元，同時退給客戶 3.39 億美元沖減營收【一手，10-Q】。扣掉兩者，該季儲能毛利率約 **24%**【自己算：(2,881+339)−(1,927+526) ＝ 767；767 ÷ 3,220】。另外還有供應商補償電池芯保固費用，金額沒揭露。

**占全公司比重【自己算】**：2025 年能源營收占 13.5%（12,771／94,827），毛利占 22.2%（3,802／17,094）。2026 前三季營收占 10.7%、毛利占 17.0%。

**製造抵稅**（前一輪已核，2025 10-K）：能源業務 2023 年 1.15 億、2024 年 7.56 億、2025 年 11.2 億美元；汽車業務 2025 年 5.65 億。能源的抵稅已經是汽車的兩倍。

**Tesla 自己怎麼說**
- 2026Q3 股東信：「Demand for our Energy Storage business remained strong in the quarter, with our highest-ever order rate and backlog. Energy storage is the fastest way to add power to the existing grid and is critical to data center uptime.」【一手】
- 2026Q3 法說會 Musk：「We're actually almost sold out of all Megapacks for 2027」【媒體轉述的逐字稿，Motley Fool】。
- 2025 10-K：「As AI infrastructure drives rapid load growth, Megapack helps to … increase utilization of existing generation and transmission capacity」【一手】。

**長期目標**
- **Master Plan Part 3**（Tesla，2023-04）：全球永續能源經濟需要 240 TWh 電池儲存，其中車 112 TWh、固定式電池約 46 TWh；註腳：若 46 TWh 固定式磷酸鐵鋰、壽命 20 年，製造產能要「2.3 TWh/year」。這是全世界的需求，不是 Tesla 自己的目標【一手，Tesla 文件，經 [Electrek 鏡像 PDF](https://electrek.co/wp-content/uploads/sites/3/2023/04/Tesla-Master-Plan-Part-3.pdf)；tesla.com 原址擋自動下載，沒有繞過】。
- **2030 年每年部署 1.5 TWh 儲能**：多處引用 Tesla Impact Report，但 energy-storage.news 原頁 403，Tesla 報告本身沒開到【未開原頁】，不建議寫進正文。
- **2030 年 3 TWh 電池芯**（Battery Day）：自家電池芯產能約 47 GWh，約 1.6%（前一輪已算）。

### 儲能會不會超過車用？【自己算，推論】

- 2025 年儲能 46.7 vs 車用約 106 GWh。儲能 2021–2025 年平均每年成長約 85%（4.0 → 46.7）。
  - 但 2025 前三季是 10.4（Q1）+ 9.6（Q2）+ 12.5（Q3）＝ 32.5（[2025Q4 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828026003837/exhibit991.htm)）；2026 前三季 36.0，**年增只有約 11%**。成長已經明顯放慢。
  - 從 46.7 追到約 106 GWh，以每年 11% 要約 8 年；以 Megapack 產能 110 GWh 滿載算，產能上是做得到的。
- 結論：**產能上儲能已經和車用一樣大（110 vs. 車用約 100）**；部署量還不到一半，2026 年成長放慢，原因 10-Q 寫的是「lower average selling price per Megapack」「decrease in Powerwall deployments」和關稅退款。

### 內華達磷酸鐵鋰廠進度

- 2025Q1：「equipment … can only service a fraction of our total installed capacity」（CFO）。
- 2025Q4：預計 2026 年開始生產【一手】。
- 2026Q1：「Ramp has begun … LFP cells in Nevada」【一手】。
- 2026Q3：7 GWh、Early Ramp；第一批全用自家電池芯的 Megapack 出貨【一手】。

### 可畫的圖

- **能源毛利率折線**：2020 0.9% → 2025 29.8%，2026Q3 標註「含關稅退款，扣掉約 24%」。
- **營收占比 vs 毛利占比**：2025 年 13.5% vs 22.2% 兩根並排。
- **產能 vs 部署**：Megapack 產能 110 GWh、2025 部署 46.7、自家 LFP 7。

### 還不知道的

- 2030 年 1.5 TWh 目標現在是否仍在（Tesla Impact Report 沒開到）。
- Megapod（法說會分析師提到的產品）是什麼：Musk 說「still early days」。

---

## 7. 「市面上的電池都要買」：說過什麼、現在買到了沒、為什麼不全部自己做

**一句話答案：Musk 2020 年說「要增加、不是減少跟 Panasonic、LG、中國寧德時代的採購」，2021 年對供應商說「能做多少就做多少給我們」；到 2026 年 Tesla 的確還在加買（LG、Samsung SDI 的美國製磷酸鐵鋰），而且股東信連三季說電池（電池組）產能是增產的限制。不全部自己做，是因為 Tesla 自己都承認 4680 的「最便宜」是算進補貼和關稅之後，而且它缺的主要是儲能用的磷酸鐵鋰和電池組產能，不是 4680。**

### Musk 原話（時間序）

| 日期 | 場合 | 原話 | 依據 |
|---|---|---|---|
| 2020-09-21 | X（Battery Day 前一天） | 「We intend to increase, not reduce battery cell purchases from Panasonic, LG & CATL (possibly other partners too)」；後半句（見搜尋摘要，未開 X 原文）說即使供應商全速，2022 年後仍會短缺 | [Korea JoongAng Daily 2020-09-22](https://www.koreajoongangdaily.com/business/tesla-to-increase-battery-cell-purchases-from-suppliers-including-lg/11192668)【媒體轉述】；X 原文沒開 |
| 2020-09-22 | Battery Day | 「we will continue to use our cell suppliers, Panasonic and LG and CATL」 | 前一輪 Rev 逐字稿已核 |
| 2021-07-26 | 2021Q2 法說會 | 「Sometimes I get questions from our … suppliers of like, "Oh, are we just going to make all the cells in ourselves?" So then we're like nope, please make as many as you possibly can and supply them to us. We have a significant unmet demand in stationary storage.」 | [Rev 逐字稿](https://www.rev.com/transcripts/tesla-inc-tsla-q2-2021-earnings-call-transcript)（Playwright 開）【媒體轉述的逐字稿】 |
| 2024-10-23 | 2024Q3 法說會 | 「when you consider the fully landed … cost of a battery pack, fully landed in the U.S. **net of incentives and duties**, the 4680 is tracking to be the most competitive … We're not quite there yet … we'll continue to buy a lot of cells from our competitors. Our intent is not to … make cells just internally … most of them will still come from suppliers」 | [Motley Fool 逐字稿](https://www.fool.com/earnings/call-transcripts/2026/04/22/tesla-tsla-q3-2024-earnings-call-transcript/)（Playwright 開；網址日期怪，內文是 2024Q3）【媒體轉述的逐字稿】 |

**Clarence 記得的「市面上買得到的都要」**：最接近的是 2021Q2 那句「please make as many as you possibly can and supply them to us」。沒有找到字面上「全部都要」的原話，報告要用 2021 那句並註明出處。

### 現在有沒有被卡住

- 2026Q1：「Battery pack capacity continues to be the limiting factor on ramping our vehicle production」【一手】[2026Q1 股東信](https://www.sec.gov/Archives/edgar/data/1318605/000162828026026551/exhibit991.htm)
- 2026Q2：「battery pack capacity … remains the limiting factor on ramping our vehicle production globally」【一手】
- 2026Q3：「battery availability continued to be the limiting factor in increasing auto volumes」「battery availability remains a limiting factor on the pace of our global vehicle production ramp」；「we have made additional progress in securing future supply」【一手】
- **注意口徑**：Q1、Q2 寫的是「battery **pack** capacity」（電池組產能），Q3 寫「battery availability」。Q2、Q3 列的關鍵專案是「vehicle pack capacity in Berlin」。**所以卡住的不一定是電池芯，可能是把電池芯組成電池組的產線**。Q3 法說會 CFO 又說交車「constrained primarily by production」【媒體轉述的逐字稿】。報告要照原句寫，不要寫成「買不到電池芯」。

### 自製 vs 外購：公開的證據

**支持「自製划算」**
- Tesla：4680「most competitive」——但條件是「net of incentives and duties」（2024Q3）。
- 美國 45X 抵稅每 kWh 35 美元（前一輪已核條文）；對中國電池芯的關稅：CFO 2025Q1 說儲能「outsized」受關稅影響。
- 4680 是「additional vector of supply … trade barriers and tariff risks」（2025Q4 股東信）【一手】：自製的價值是第二條路。

**支持「自製不一定最好」**
- 同一句話的條件本身：不算補貼和關稅就不一定最便宜。
- RWTH：4680 材料成本 >35 歐元／kWh，刀片約 25【媒體轉述】。
- 韓國 L&F 2025-12 把對 Tesla 的高鎳正極合約從 3.8 兆韓元砍到約 970 萬韓元（前一輪已核，亞洲經濟）。
- Panasonic 4680 量產再延，Nikkei：等「主要客戶」下確定訂單（前一輪已核，Automotive World）。
- 2026 年 Tesla 新簽的都是**買**：LG 43 億美元、Samsung SDI 約 21 億美元（未確認）、中國億緯鋰能（未確認）。

**分析師說法**：這次沒找到有明確方法、可以公開引用的自製 vs 外購成本比較。不要寫「分析師認為」。

### Dojo 類比：一半成立

| | Dojo（訓練晶片） | 電池 |
|---|---|---|
| 自己設計 | 是 | 是（4680） |
| 自己製造 | 否（晶圓代工） | 是（德州 4680、內華達 LFP） |
| 2025 年 | **2025-08 解散團隊**（Bloomberg 首報，經 [Engadget 2025-08-08](https://www.engadget.com/ai/tesla-shuts-down-in-house-dojo-ai-supercomputer-project-155420734.html)【媒體轉述】）；Musk：「It doesn't make sense for Tesla to divide its resources and scale two quite different AI chip designs」；改多用 NVIDIA、AI6 交 Samsung 代工（約 165 億美元） | 自製比例小，但沒停 |
| 2026 年 | **2026-01 Musk 說重啟 Dojo3**，「now that the AI5 chip design is in good shape」（[Engadget 2026-01-19](https://www.engadget.com/ai/musk-claims-tesla-will-restart-work-on-its-dojo-supercomputer-173127863.html)【媒體轉述】）；2026Q1 股東信：「continuing our custom silicon development with Dojo 3」【一手】；更進一步要**自己蓋晶圓廠**（Austin Fab／Terafab，Q3 股東信「start commissioning equipment in 2027」【一手】；Musk Q3 法說會：「tens of billions」【媒體轉述的逐字稿】） | 4680 繼續增產；磷酸鐵鋰自製開始 |

**讀法**：Dojo 的教訓是「同時做兩套不同的東西會分散資源」，不是「自己做一定輸」——Tesla 停了 Dojo 2，保留自己設計的 AI5／AI6，然後又往自己製造晶片走。電池也類似：它沒有在每一種電池都自己做，而是挑高鎳 4680（車）自製，磷酸鐵鋰（儲能）大部分外購，等關稅和抵稅讓美國製划算再慢慢補。所以比較準的類比是「Tesla 每一樣都想自己做，但先買，做得出來再換」，而不是「自製失敗、改買」。

### 可畫的圖

- **引言時間軸**：2020「要增加採購」→ 2021「能做多少給我們多少」→ 2024「最便宜，但算進補貼和關稅；大部分還是買」→ 2026 三季「電池（組）是限制」。
- **Dojo vs 電池 對照表**（上表）。

### 還不知道的

- Tesla 4680 每 kWh 實際成本（不含／含 45X）。
- 「pack capacity」卡的是哪一段（電池芯、模組、還是電池組產線）。

---

## 8. 台灣角度

**一句話答案：查得到可靠來源的只有一件跟 Tesla 直接相關：立凱-KY（5227）2026 年和一家北美客戶簽了約 20 年的磷酸鐵鋰前驅體長約，媒體一致說是 Tesla，但公司以保密為由沒點名。其餘常被稱為「特斯拉概念股」的電池材料廠，沒有找到供貨的一手證據。**

| 公司 | 做什麼 | 和 Tesla 的關係 | 等級 |
|---|---|---|---|
| **立凱-KY（5227）** | 磷酸鐵鋰前驅體 | 2026-06：現增 2.8 億元、投 3 億多元建 5 萬噸前驅體線，客戶是「北美客戶」，約 20 年，公司以保密協議不點名；2026-08-11 董事會再通過約 10 億元設備與租廠，新廠台南或台中，預計 2027 年 7 月貢獻營收。媒體（鉅亨、經濟日報、工商時報、科技新報）都寫是 Tesla，「每年至少 10 萬噸」也只見於媒體 | 投資案與「北美客戶」：[科技新報 2026-06-11](https://finance.technews.tw/2026/06/11/phosphate-based-lithium-battery-materials/)、[鉅亨 2026-08-12](https://news.cnyes.com/news/id/6572660)、[經濟日報 2026-08-12](https://money.udn.com/money/story/5612/9685851)【媒體轉述】；**客戶是 Tesla：業界判斷，公司未證實**；公開資訊觀測站原始重大訊息沒開到 |
| 台塑新智能 | 電池芯（彰濱一期 2.5 GWh；二期加 5 GWh，2028-05 量產） | 主力是工業儲能、UPS、AI 資料中心；**沒有 Tesla 關係** | [工商時報 2026-10-15](https://www.ctee.com.tw/news/20261015700108-439901)【媒體轉述】；化學沒寫 |
| 長園科（8038） | 磷酸鐵鋰正極 | 只見於「特斯拉供應鏈概念股」名單（工商時報 2023），沒有供貨證據 | 【未核】 |
| 美琪瑪（4721）、康普（4739） | 鈷鎳化合物、電池材料 | 同上，只在「概念股」名單 | 【未核】 |
| 長春石化（未上市） | 鋰電池銅箔 | 前一輪：天下雜誌報導是 Tesla 供應鏈合格來源之一，原頁沒開 | 【未開原頁】 |

**跟讀者有關的一手句子**：Tesla 2026Q3 股東信「We achieved record quarterly deliveries in several markets, including Canada, Australia, Japan and **Taiwan**」【一手】。

**讀法**：如果立凱這筆屬實，它剛好落在 Tesla 最缺、自製最少的那一塊（儲能用的磷酸鐵鋰、美國在地化），跟新主軸是同一條線。但要寫成「媒體報導客戶是 Tesla，公司沒證實」。

### 還不知道的

- 立凱重大訊息原文（公開資訊觀測站）。
- 前驅體送到哪裡（Tesla 內華達？德州正極廠？還是 LG／Samsung SDI 的美國廠）。

---

## (a) 舊版要改的說法

| # | 舊版說法 | 新版 | 來源 |
|---|---|---|---|
| 1 | 主軸：Battery Day 11 條做到 3 條、電池大部分是買的 | 主軸改成「Tesla 是電池用戶，三成用在儲能；車用高鎳部分自製，儲能磷酸鐵鋰幾乎全買」。11 條計分縮成小框 | 第 5、6 節 |
| 2 | 名詞框：「三元能量密度高、貴；磷酸鐵鋰便宜、重，儲能櫃和入門車多用」 | 保留，但要明講 **4680 是高鎳三元**（NMC811／NCM／NCMA），Tesla 沒有磷酸鐵鋰 4680；附 Tesla 各產品化學表 | 第 1 節 |
| 3 | 圖 7：年報只點名 Panasonic、中國寧德時代，「LG 沒有出現在這一句」 | 擴成完整名單：Panasonic、中國寧德時代、LG 新能源（車用三元＋儲能磷酸鐵鋰新約）、Samsung SDI（報導）、中國比亞迪（報導）、中國億緯鋰能（報導）、中國欣旺達（只見一篇）、Tesla 自己；分三層證據 | 第 4 節 |
| 4 | 「自製比例約一成」（全部電池一起算） | 拆兩半：車用 4680 產能滿載約三成半到四成、實際遠低於此；儲能磷酸鐵鋰自製上限約 6%（7／110 GWh 產能） | 第 5 節 |
| 5 | 「4680 是 Tesla 最便宜的電池芯」（Tesla 說法，範圍縮成 Tesla 自己的來源內） | 補上 Tesla 2024Q3 自己的條件句：「net of incentives and duties」，以及同一段「most of them will still come from suppliers」 | 第 7 節，Q3 2024 法說會 |
| 6 | 「電池供應仍限制增產」 | 照原句分清楚：Q1、Q2 是「battery pack capacity」，Q3 是「battery availability」；CFO 同季又說「constrained primarily by production」。不要寫成「買不到電池芯」 | 第 7 節 |
| 7 | 能源部門只出現在抵稅 | 新增：能源營收占 13.5%、毛利占 22.2%（2025）；毛利率 −4.6%（2021）→ 29.8%（2025）；2026Q3 的 33.1% 含關稅退款，扣掉約 24% | 第 6 節 |
| 8 | 儲能 46.7 GWh、「近 12 倍」 | 保留，加上 2026 前三季 36.0 GWh、年增約 11%（成長放慢）；加上 Megapack 產能 110 GWh | 第 5、6 節 |
| 9 | 台灣：「供的不是電池芯，名單未核實」 | 加立凱-KY（磷酸鐵鋰前驅體，北美客戶，媒體說是 Tesla，公司未證實）；台塑新智能有電池芯但與 Tesla 無關；「概念股」名單仍未核實 | 第 8 節 |
| 10 | （沒有）單位 | 新增一節：Wh/kg、kWh、公里的關係；各家「5 倍」「205 Wh/kg」「5 分鐘 400 公里」分別是什麼層級、哪種測試 | 第 3 節 |
| 11 | 「46 系列被同業採用」【未核實】 | 改成一手：Panasonic 2024-09 新聞稿（4680，「five times the capacity」）、LG 新能源 2026-11（46 系列，客戶 Rivian 67 GWh；沒點名 Tesla） | 第 3、4 節 |
| 12 | （沒有）Semi | 新增：822／548 kWh、4680 NCMA、產能 25,000 台、滿載上限約 20 GWh／年 | 第 1、5 節 |
| 13 | （沒有）Dojo | 新增對照：Dojo 2025-08 停、2026-01 重啟 Dojo3、要自建晶圓廠——類比只成立一半 | 第 7 節 |
| 14 | 舊版提「Cybertruck 電池組 123 kWh【未核實】」 | 改引 Cybertruck 電池護照（經 InsideEVs）：NCM、1,344 顆、123 kWh、約 170 Wh/kg | 第 1 節 |

---

## (b) 可畫的圖清單與數字

1. **Tesla 電池用量堆疊長條（主圖）**：2021–2026（前三季）車用估 61／85／118／116／106／86 GWh；儲能 4.0／6.5／14.7／31.4／46.7／36.0 GWh；儲能占比 6／7／11／21／31／29%。車用用淺色、註明「每車 65 kWh 估」。
2. **電池地圖矩陣**：化學（高鎳三元／磷酸鐵鋰）× 用途（車／儲能）。三元 × 車：Panasonic、LG、Tesla 4680；磷酸鐵鋰 × 車：中國寧德時代、中國比亞迪；磷酸鐵鋰 × 儲能：中國寧德時代（2025 年全部來自中國）、Tesla 內華達 7 GWh、LG（2027–）、Samsung SDI（2027–，未確認）、中國億緯鋰能（未確認）；三元 × 儲能：舊 Powerwall 2（本次未核）。
3. **新版圖 7：供應商三層證據圖**（第 4 節表）。
4. **能源部門毛利率折線**：0.9%（2020）、−4.6%、7.4%、18.9%、26.2%、29.8%（2025）、30.2%（2026 前三季）；季度 31.4／28.6／39.5／20.4／33.1%，Q3 另標「扣關稅退款約 24%」。
5. **營收占比 vs 毛利占比**：2025 年 13.5% vs 22.2%；2026 前三季 10.7% vs 17.0%。
6. **產能 vs 自製（儲能）**：Megapack 110 GWh（Lathrop 40、上海 20、休士頓 50）vs 自家 LFP 7 GWh；Powerwall >6 GWh。
7. **電池芯 → 電池組 → 續航**：4680 電池芯 241 Wh/kg → Model Y 8L 電池組約 177 Wh/kg → 可用 74 kWh → WLTP 609 km（約 122 Wh/km）；Cybertruck 電池組約 170 Wh/kg。
8. **4680 vs 刀片（同一實驗室）**：241 vs 160 Wh/kg；643 vs 355 Wh/L；85.56 vs 432 Wh／顆；材料成本 >35 vs 約 25 歐元／kWh。
9. **「最強」宣稱卡片**：神行 PLUS 205 Wh/kg（系統）、麒麟 255（層級未寫）、比亞迪 1,000 kW／10C／5 分鐘 400 km（未寫測試）、神行二代 5 分鐘 520 km（CLTC）、Panasonic／LG／Tesla「5 倍」（單顆）。
10. **Semi 換算**：822 kWh ≈ 10 台 Model Y（79 kWh）；1.7 kWh/mile ≈ 1,056 Wh/km，約 Model Y 的 8.7 倍；25,000 台 × 822 kWh ≈ 20.6 GWh 上限。
11. **Musk 引言時間軸**：2020-09-21、2020-09-22、2021-07-26、2024-10-23、2026 三季股東信。
12. **Dojo vs 電池對照表**（第 7 節）。

---

## 打不開或沒開到的來源（都沒有繞過）

- electrive 2025-03-07（Playwright 被 Cloudflare 擋；WebFetch 讀到摘要，數字以此為準）。
- energy-storage.news（403，1.5 TWh 目標那篇）；TechSpot（403）。
- tesla.com Master Plan Part 3 原址（回傳 HTML，改用 Electrek 鏡像 PDF）。
- AGL 網站的 Powerwall 3 安全資料表（回傳 HTML）。
- X 原文（Musk 2020-09-21）、CARB 認證令原文、立凱重大訊息原文、彭博（付費牆）。

## 記給主編的小事

- 前一輪 draft 的 BNEF 2020 數字標【轉述，搜尋摘要】，審稿已改成開過；本筆記沿用審稿的判定。
- 2026Q1 起 Tesla 產能表把上海 Megapack 從 40 改成 20 GWh，引用時用最新的 20。
- 「中國欣旺達」只出現在一篇轉述的供應商清單，畫圖時可以放第三層或乾脆不放。
