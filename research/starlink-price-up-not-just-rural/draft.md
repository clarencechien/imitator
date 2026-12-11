# Q156 · 〈Starlink 在美國偏鄉真的漲價了嗎？偏鄉如果有錢賺，光纖業者為什麼不進來？〉

- 題庫編號：Q156　類別：科技／基礎建設（SpaceX 系列第三篇，接 Q127）
- 研究日期：2026-12-11（下文「查詢日」皆為此日）
- 驗證標記：**【原文】** 已開原始頁面核對；**【轉述】** 只看到二手整理，精煉成報告前要再開原文
- 結論：**建議做成報告**（兩問都答得出來：漲價是真的，但不是「偏鄉漲、城市降」那麼整齊；光纖不進來是因為賺錢的方式不同，Starlink 一戶多收的月費，付不起光纖一戶的挖路錢，2025 年的 BEAD 規則又把「最便宜」寫成第一優先）

---

## 要回答的一個問題

Starlink 在美國偏鄉真的漲價了嗎？如果偏鄉真的有錢賺，光纖業者為什麼不進來？

副問題（報告可以分節回答）：
1. 漲了多少？是全國一起漲，還是只有某些地方漲？有沒有地方降？
2. 「偏鄉漲、城市降」這句話對嗎？
3. 光纖在剩下的偏鄉地點，一戶要花多少錢？Starlink 一戶又是多少？
4. 政府補助（BEAD）怎麼從「光纖優先」變成「誰最便宜誰拿」？Starlink 拿了又放棄補助，對光纖有什麼影響？
5. 台灣的偏鄉網路是怎麼解決的？跟美國有什麼不同？

## 一段話答案

一般人的直覺是兩句：「Starlink 趁偏鄉沒得選在漲價」，以及「真有錢賺，光纖業者早就來了」。第一句大致對，但要修正：2026 年有兩輪漲價，5 月全美所有方案漲 5–10 美元（約 8–10%），10 月底起再依地點上下調最多約 20%；同一套機制下，堪薩斯州小鎮 Marysville 反而是全美最便宜的一級（100 Mbps 每月 44 美元），波士頓新客戶還有 27.5 美元的折扣價，所以真正的分界是「這一區衛星容量擠不擠」和「有沒有別家可選」，不是城鄉。第二句不成立：Starlink 在偏鄉賺的是「多收的月費」，光纖業者要先付的是「挖到每一戶的工程費」，在剩下的偏鄉地點，這筆錢從每戶約 8,500 美元（堪薩斯州平均）到約 2.9 萬美元（北達科他州），一戶每月 80 美元要繳二三十年才回本；而 2025 年 6 月 NTIA 改寫 BEAD 規則，把「BEAD 出最少錢」定為選商第一標準，Starlink 一戶約 1,550 美元，光纖在這把尺上贏不了。不確定的地方：漲價到底多普遍（多少戶漲、多少戶降）沒有公開統計，只有個案和網站價格抽查。

## 數據

> 每一條附來源、資料期間、查詢日（皆為 2026-12-11）。不同版本的數字並列，寫明差在哪。

**第一層：價格**

| 事實／數字 | 資料期間 | 來源 | 驗證 |
|---|---|---|---|
| 2026 年 5 月全美漲價：Residential 100 Mbps 50→55 美元、200 Mbps 80→85、Max 120→130、Standby 5→10；既有客戶自 6 月帳單起適用。Starlink 給客戶的信說價格「has remained unchanged for most Residential customers for the past several years」 | 2026-05 公告，2026-06 起 | [SatelliteInternet.com 2026-05-28](https://www.satelliteinternet.com/resources/starlink-2026-price-increase/)；[Benton 摘要](https://www.benton.org/headlines/starlink-raises-prices-across-satellite-internet-plans) | 【轉述】（Starlink 官網價格頁抓不到文字，未能核對） |
| 10 月 29 日起依地點「動態定價」：Starlink 信件寫「Starlink prices are dynamic, based on supply of capacity and demand from customers」（翻譯：價格是動態的，依容量供給和客戶需求決定）；約每季檢討 | 2026-10-29 起 | [SatelliteInternet.com 2026-10-29](https://www.satelliteinternet.com/resources/starlink-introduces-dynamic-pricing/) | 【轉述】（PCMag 原文未開到） |
| 上下限約 ±20%：PCMag 從官網程式碼推得，不是公司公告 | 2026-10 | 同上；[neoteo 引 PCMag](https://www.neoteo.com/en/starlinks-reported-us-price-changes-vary-by-location) | 【轉述】 |
| 漲：密蘇里州客戶 100 Mbps 50→60.50、Max 130→156；Rolla（密蘇里）網站 Max 156、Warsaw（密蘇里）143 | 2026-10/11，11-30 後帳單 | 同上 | 【轉述】 |
| 降：Marysville（堪薩斯，小鎮）網站 100 Mbps 44、200 Mbps 68、Max 104；Kansas City（密蘇里）100 Mbps 49.50、Max 117 | 2026-10 | [neoteo 引 PCMag](https://www.neoteo.com/en/starlinks-reported-us-price-changes-vary-by-location) | 【轉述】 |
| 自己算的：60.50＝55×1.1；156＝130×1.2；44＝55×0.8；104＝130×0.8；49.50＝55×0.9；117＝130×0.9。動態定價是在 5 月新基價上乘 0.8–1.2 | — | 由上兩列推得 | 自己算的 |
| 新客戶折扣：波士頓、舊金山、紐約新客戶 30–50% off，波士頓 100 Mbps 結帳頁 27.50 美元；Navi 抽查約 4,396 個美國地址，約三分之二的新地點拿到明顯折扣 | 2026-10/11 | [MLQ 彙整（引 SatellitePlan、Light Reading）](https://mlq.ai/news/starlinks-demand-pricing-lifts-rural-bills-as-cities-get-discounts/) | 【轉述】（SatellitePlan、Light Reading 原文未開到） |
| 20% 漲幅出現的地點包括 Portland、Spokane（都不是偏鄉）、Murphy（北卡）、El Dorado（阿肯色）、Lafayette（路易斯安那）；東南部部分地點只能買 Max（143–156） | 2026-11 | 同上 | 【轉述】 |
| BI 個案：阿拉巴馬州 Anniston（約 2.1 萬人）退休者 Curtis Lewis，80→105 美元（+31%） | 2026，BI 2026-12-10 刊出 | Business Insider（網站擋抓取），[MLQ 轉述](https://mlq.ai/news/starlinks-demand-pricing-lifts-rural-bills-as-cities-get-discounts/) | 【轉述】；80→105 套不進上面的乘數（推論：可能含 5 月漲價、動態調整、稅或硬體月租，原文沒拆） |
| 華盛頓郵報個案：內布拉斯加州 Dunbar 的 Julie Slama，原本每月 90 美元，漲 44%，一年多付近 500 美元；她說「it's the only real option we have」（翻譯：這是我們唯一真正的選擇） | 2026-06 | [Benton 摘要 WaPo 2026-06-11](https://www.benton.org/headlines/musk%E2%80%99s-starlink-hooked-rural-customers-then-came-price-increases) | 【轉述】（44% 怎麼來的，摘要沒寫方案） |
| Starlink 全球消費型訂戶 1,360 萬（一年前 720 萬）；每戶每月營收 69 美元（一年前 83 美元，−17%） | 2026 Q3 | [SpaceX 10-Q 2026 Q3](https://www.sec.gov/Archives/edgar/data/1181412/000162828026066880/spcx-20260930.htm)（前篇 Q127 已核） | 【原文】（前篇核對；本次未重開） |
| 美國 Starlink 訂戶約 400 萬（估計） | 2026-04 前後 | New Street Research，經 [Moneywise](https://moneywise.com/news/top-stories/amazon-leo-satellite-internet-elon-musk-starlink-launch-date) 轉述 | 【轉述】 |
| 速度：Ookla 資料，除阿拉斯加外各州中位下載速度都過 100 Mbps；2025 Q4 只有 44.7% 的使用者同時達到 FCC 的 100/20 Mbps | 2025 H2–2026 Q1 | [Benton 摘要](https://www.benton.org/headlines/starlink-hits-new-highs-us)、[Tesla North 2026-05-05](https://teslanorth.com/2026/05/05/starlink-performance-reaches-new-heights-across-the-united-states/) | 【轉述】（Ookla 原報告未開） |

**第二層：BEAD 與光纖成本**

| 事實／數字 | 資料期間 | 來源 | 驗證 |
|---|---|---|---|
| BEAD 總額 425 億美元（42.45 billion），2021 年基礎建設法 | 2021 | [NTIA BEAD Restructuring Policy Notice（2025-06-06）](https://www.ntia.gov/sites/default/files/2025-06/bead-restructuring-policy-notice.pdf) | 【原文】 |
| 2025 年 6 月重整：「NTIA hereby eliminates the "Fiber Preference" section」，改「technology neutral」；選商第一標準是「the lowest cost based on minimal BEAD Program outlay」（翻譯：BEAD 出錢最少） | 2025-06-06 | 同上，第 3、3.1、3.3 節 | 【原文】 |
| 同一份通知也刪掉原本的「Affordability and Low-Cost Plans」一節，低價方案改由業者提 | 2025-06-06 | 同上，第 7 節 | 【原文】 |
| NTIA 稱「Benefit of the Bargain」省下約 210 億美元，約為 BEAD 一半 | 2026-02-09 | [NTIA 新聞稿](https://www.ntia.gov/press-release/2026/assistant-secretary-arielle-roth-announces-50-bead-final-proposals-approved) | 【原文】 |
| 56 個州與領地最終提案全數核准 | 2026-08-25 | [NTIA 新聞稿](https://www.ntia.gov/press-release/2026/closing-digital-divide-once-and-all-ntia-announces-all-56-bead-final-proposals-now-approved) | 【原文】（新聞稿沒有全國技術分配） |
| Montana：68,498 個地點，低軌衛星 43,662（63.7%）、光纖 14,362（21.0%）、固定無線 10,474（15.3%）；BEAD 平均每地點 4,434、業者配合款 2,119；原配額 6.29 億只用 3.04 億 | 最終提案，2025-11-14 更新 | [NTIA Montana Overview](https://broadbandusa.ntia.gov/sites/default/files/2026-01/BEAD_FP_Overview_MT.pdf) | 【原文】 |
| Kansas：26,613 個地點，固定無線 17,954（67.5%）、光纖 7,863（29.5%）、低軌衛星 796（3.0%）；BEAD 平均每地點 6,260、配合款 2,303 | 最終提案，2025-12-05 更新 | [NTIA Kansas Overview](https://broadbandusa.ntia.gov/sites/default/files/2026-01/BEAD_FP_Overview_KS.pdf) | 【原文】（BI 寫「68% 給固定無線」，原文是 67.5%） |
| Kansas 草案（2025-08）是光纖 46%、固定無線 51%、衛星 3%，最終版光纖比例反而下降 | 2025-08 草案 | [Kansas 草案](https://www.kansascommerce.gov/wp-content/uploads/2025/08/KOBD_Final-Proposal_Draft.pdf) 經搜尋摘要 | 【轉述】 |
| North Dakota：只剩 279 個地點，光纖 277（99.3%）；BEAD 平均每地點 21,986、配合款 7,328 | 最終提案，2025-11-25 更新 | [NTIA North Dakota Overview](https://broadbandusa.ntia.gov/sites/default/files/2026-01/BEAD_FP_Overview_ND.pdf) | 【原文】 |
| 全國：衛星約占 BEAD 地點的兩成（21%–22.5%，約 89 萬個），但只占金額約 4–5%；光纖約占金額 85–86%、地點約 65% | 2025 末–2026 | [Wireless Estimator 2026-09-25](https://wirelessestimator.com/articles/2026/did-musk-and-bezos-hijack-bead-billions-the-satellite-awards-add-up-to-about-1-billion/)（引 New Street、Quilty）；[isstracker 彙整](https://isstracker.pl/en/news/ostatnie-oferty-wykazuja-ze-spacex-i-amazon-uzyskuja-4-z-20-miliardow-dolarow-na-szerokopasmowy-internet-dla-terenow-wiejskich,4T_T9q) | 【轉述】（NTIA 沒公布全國加總，找不到 A 級） |
| Starlink 的 BEAD 得標：476,000 個地點、7.388 億美元（最多的一家） | 2026-04 | [Benton 摘要 Opensignal](https://www.benton.org/headlines/opensignal-can-starlink-make-grade-bead-provider) | 【轉述】 |
| 自己算的：7.388 億 ÷ 47.6 萬 ≈ 每地點 1,550 美元 | — | 由上一列 | 自己算的 |
| 版本差：BI 寫約 7.38 億、約 46.4 萬地點；NTIA 官員對 Broadband Breakfast 說約 7.38 億；Policyband／Telecompetitor 說約 6.36 億；NTIA 對外說「超過 7 億」。推論：差在是否扣掉 NTIA 2026 年地圖更新後對衛星得標的刪減（Dawson 估 Starlink 加 Amazon Leo 至少少 3.54 億） | 2026-11 | [Telecompetitor 2026-11-24](https://www.telecompetitor.com/starlink-gives-up-636m-in-bead-funding-keeps-locations-in-some-states/)、[MLQ 彙整](https://mlq.ai/news/spacex-gives-up-about-738-million-in-bead-broadband-grants-but-will-still-serve-its-starlink-locations-ntia-says/)、[Light Reading 2026-11-24](https://www.lightreading.com/broadband/ntia-spacex-agreement-undermines-goal-of-bead-fba) | 【轉述】 |
| 11 月 23 日 NTIA「Model Zero Outlay Agreement」：低軌衛星業者不拿 BEAD 錢、照 BEAD 速度與測試要求服務；不簽的州要另找業者，而且成本要「comparable to the cost approved under the state's original Final Proposal」（翻譯：跟原本核准的成本相當）；NTIA 說可能替納稅人省「hundreds of millions of dollars」 | 2026-11-23 | [NTIA BroadbandUSA 公告](https://broadbandusa.ntia.gov/waivers-policies/BEAD_Model_Zero_Outlay_Agreement) | 【原文】（公告沒點名 SpaceX） |
| 協議細節：100/20 Mbps、95% 延遲 ≤100 ms、10 個工作天內開通、設備免費（運費另計）、要有低價方案（金額未定）、義務 10 年；免財務稽核與信用狀；業者做不到，州唯一的手段是把地點收回重招 | 2026-11 | [Telecompetitor 2026-11-24](https://www.telecompetitor.com/starlink-gives-up-636m-in-bead-funding-keeps-locations-in-some-states/) | 【轉述】（協議 PDF 未逐條開） |
| 補助不收，但月費照收 | 2026-11 | [MLQ 彙整](https://mlq.ai/news/spacex-gives-up-about-738-million-in-bead-broadband-grants-but-will-still-serve-its-starlink-locations-ntia-says/) | 【轉述】 |
| Cartesian 替 ACA Connects 的模型：以每地點 9,000 美元為高成本門檻，約 71% 的 740 萬合格地點可以拉光纖；6 個州光纖會低於一半（含 Kansas、Montana、Nebraska） | 2023–2024 | [Lightwave](https://www.lightwaveonline.com/broadband/article/55030890/version-30-of-aca-connects-bead-study-reaffirms-fiber-should-stretch-far-enough)、[Telecompetitor](https://www.telecompetitor.com/bead-impact-analysis-21-states-could-get-100-fiber-six-will-see/) | 【轉述】 |

**圖的方向（給精煉用）**

- 圖 1（價格階梯）：同一個 Max 方案，5 月前 120 → 5 月 130 → 動態後 104（Marysville）／117（Kansas City）／143（Warsaw）／156（Rolla）。一眼看出「乘 0.8–1.2」，而且最便宜的是小鎮。
- 圖 2（一戶要先花多少錢）：Starlink BEAD 約 1,550｜Montana 平均 4,434＋2,119｜Kansas 6,260＋2,303｜North Dakota 光纖 21,986＋7,328｜Cartesian 門檻 9,000。旁邊標「每月 80 美元的帳單，要繳幾年」。
- 圖 3（三州技術分配長條）：Montana 衛星 64%、Kansas 固定無線 68%、North Dakota 光纖 99%。
- 圖解（錢怎麼流）：2021 光纖優先 → 2025-06 改成 BEAD 出錢最少 → Starlink 得標約兩成地點 → 2026-11 放棄補助、保留地點 → 不簽的州要用「相當的成本」重招 → 光纖在這個價位進不來。

### 台灣這一格

- **Starlink 沒在台灣落地**：2026 年 7 月立法院放寬衛星業者外資限制後，Starlink 仍未申請，報導說它堅持全資子公司；數發部長 11 月說對方不友善。台灣家戶付給 Starlink 的月費是零。出處見前篇 Q127：[Taipei Times](https://www.taipeitimes.com/News/taiwan/archives/2026/05/17/2003857478)、[INSIDE](https://www.inside.com.tw/article/42868-starlink-taiwan-clause-passed-moda-minister-unfriendly-emails-unanswered)【轉述，前篇已引】。
- **台灣的偏鄉網路用「指定業者」解決，不是招標比價**：數發部 115 年 2 月 26 日公告，指定中華電信在 116 年度於 7 個偏遠地區建設點提供「不經濟地區數據通信接取普及服務」【原文】（[數發部公告](https://moda.gov.tw/digital-affairs/communications-cyber-resilience/broadband-to-every-village/18680)）。錢來自電信普及服務基金，由各電信業者分攤。
- **一個縣的規模**：數發部 115 年 9 月 24 日說，屏東偏遠地區用普及服務提供約 8,500 戶寬頻、1.6 萬戶電話；小琉球有 2 條海纜，容量是尖峰流量的 20 倍【原文】（[行政院轉載數發部新聞稿](https://www.ey.gov.tw/Page/88F151FFCE5C741E/931f1de5-0727-43bc-b226-502eb666cd87)）。
- **低軌衛星國家隊**：中華電信代理 Eutelsat OneWeb，定位是企業與政府備援，2026 年 3 月約 700 多個站點，上架政府共同供應契約；**沒有找到公開的家戶月費**，無法和 Starlink 美國價格對照【轉述】（[優分析](https://uanalyze.com.tw/articles/2091648940)、[鏡週刊 2026-10-27](https://www.mirrormedia.mg/story/20261027fin005)）。
- **找過但沒找到**：數發部 2026 年全國偏遠地區 100 Mbps 或光纖到戶涵蓋率（data.gov.tw 舊資料集已停更，NCC 移撥數發部後沒看到新序列）。
- **扣回聽眾**：台灣的偏鄉問題規模小、距離短，用「指定中華電信、基金分攤」就能拉光纖或海纜；美國剩下的是「一戶兩三萬美元」的地點，才會出現衛星與光纖搶補助。推論：台灣聽眾不會遇到 Starlink 動態定價，但會遇到同一個問題的另一面：普及服務基金由誰出、出多少。

## 大家怎麼說（溫度計）

1. **「Starlink 趁偏鄉沒得選，一直漲價。」**（Facebook、Reddit 的 Starlink 用戶社團，2026-10～11，SatelliteInternet.com 引用的貼文）
   對的：5 月全面漲、10 月底起部分地點再漲 20%，密蘇里、堪薩斯、東南部都有個案。不對的：同一套機制也在降價，小鎮 Marysville 是最便宜的一級；Portland、Spokane 這種城市也被漲 20%。分界是容量，不是城鄉。
2. **「Starlink 根本就是壟斷。」**（BI 引 Benton 的 Garner，X 上大量轉貼，2026-12）
   對的：在只剩衛星可選的地方，它是唯一的高速選項，Amazon Leo 還沒有家戶服務。不對的：在有其他業者的地方它反而降價（Farrar 舉鹽湖城約 7 家業者），這是「在沒有對手的地方定價權大」，不是全國壟斷。
3. **「放棄 7 億補助，Musk 是在做好事。」**（Teslarati 等 Tesla 社群，2026-11）
   對的：BEAD 確實少付這筆錢，NTIA 也這樣說。不對的：月費照收，免掉財務稽核與罰則，不簽的州要用「相當的成本」重招，等於把光纖擋在外面（FBA 的說法）。
4. **「衛星網路解決數位落差。」**（NTIA、衛星業者支持者，2025–2026）
   對的：一戶 1,550 美元、10 個工作天開通，速度中位數已過 100 Mbps。不對的：2025 Q4 只有約 45% 使用者同時達到 100/20 Mbps，容量是共享的，用的人一多就要靠漲價配給，這正是動態定價在做的事。

## 反方

- **動態定價是配給，不是剝削**：Starlink 信件寫「as we expand capacity, service pricing in your area may be lowered」（翻譯：容量增加後，你這區的價格可能會降）。Benton 的 Garner 也承認它是「在壅塞的地方限制需求」。容量有限的網路不漲價就只能變慢或排隊（Starlink 以前用候補名單和一次性「需求附加費」），漲價是三種配給方式之一。影響：「漲價」本身不構成剝削的證據，要看容量增加後價格有沒有回落（對帳點）。
- **新客戶多數變便宜**：Navi 抽查約 4,396 個地址，約三分之二的新地點拿到明顯折扣【轉述】。若屬實，「漲價」主要落在既有、壅塞區的客戶。影響：答案要寫成「部分人漲、更多新客戶降」，不能寫成全面漲。
- **全球每戶營收在降**：10-Q 每戶每月 69 美元，一年前 83 美元。推論：國際低價市場和便宜方案拉低平均，美國本身的每戶營收公司沒拆，無法用來證明美國漲或沒漲。
- **光纖在極偏遠地區真的太貴**：North Dakota 光纖每地點 BEAD 加配合款約 2.9 萬美元；Cartesian 模型以 9,000 美元為門檻都還有約三成地點拉不到光纖。NTIA 稱重整後省下約 210 億美元。影響：「光纖業者不進來」有一部分是理性的，不全是政策偏袒。
- **另一邊的反方（替光纖講話）**：FBA 執行長 Bolton 說協議「risks up to 14 years of dependence on a single provider, with limited accountability」（翻譯：可能讓地方依賴單一業者長達 14 年，而且問責有限），並說「comparable cost」讓重招在很多地方不可行。Opensignal 說 Starlink 在有其他技術可選的地方表現較差。

## 一年後可以對帳的點

| 要對的東西 | 現在的值／說法 | 來源 | 對帳日 |
|---|---|---|---|
| Rolla（MO）與 Marysville（KS）Residential Max 網站價格 | 156 與 104 美元（2026-10） | PCMag 經 neoteo | 2027-12-11 |
| Starlink 說「容量增加後可能降價」：V3 衛星上線後，漲價區有沒有回落 | 只有公司說法；Farrar「非常懷疑」 | Starlink 信件、BI | 2027-12-11 |
| 簽 NTIA 零補助協議的州數、拒簽而重招的地點數 | 2026-11-23 公告，尚無州名單 | NTIA、Telecompetitor | 2027-06-30 |
| Starlink 全球消費型訂戶與每戶月營收 | 1,360 萬；69 美元（2026 Q3） | SpaceX 10-Q | 2027-11-15（2027 Q3 10-Q） |
| Amazon Leo 美國家戶服務與價格 | 尚無家戶服務、未公布價格 | Moneywise、Broadband Breakfast | 2027-12-11 |
| BEAD 全國衛星地點占比 | 約兩成（21%–22.5%）；NTIA 未公布全國加總 | Wireless Estimator、isstracker | 2027-12-11 |

## 鉤子和標題方向

1. **一個具體畫面**：「同一個 Max 方案，Rolla 156 美元，Marysville 104 美元，兩地開車四小時。」成立的原因：價格是網站上查得到的，差 50%，而便宜的那個是小鎮，直接推翻「偏鄉漲、城市降」。
2. **流行說法對上資料**：「真有錢賺，光纖早就來了？一戶 2.9 萬美元的挖路錢，要繳 30 年月費。」成立的原因：直接回答 Clarence 的第二問，數字來自 NTIA 官方提案。
3. **聽眾自己的處境**：「你家的網路是怎麼來的？台灣是指定中華電信、大家分攤；美國是誰便宜誰來。」成立的原因：把美國的爭議扣回台灣讀者看得到的制度，不用 Starlink 在台落地也能連結。
4. **一年後對帳**：「Starlink 說加衛星就降價，明年此時回來看 Rolla 的價格。」成立的原因：公司自己的承諾，可以核對。

## 跟已做內容怎麼區隔

查了：`docs/series-map.md`、`archive/report/` 檔名含 spacex／starlink 者、本週 run 資料夾。查詢日 2026-12-11。

- `spacex-earns-on-starlink-spends-on-ai`（Q127 v1.1，2026-12-11）：重疊在 Starlink 訂戶 1,360 萬、每戶月營收 69 美元、台灣未落地。區隔：前篇講 SpaceX 整體的錢從哪來（Starlink 賺、AI 花），這篇只講 Starlink 的價格怎麼定、偏鄉補助怎麼分。財報數字只引一行並連回前篇，不重講。
- `spacex-impossible-vs-elon-dates`（Q100 v2.2，2026-12-07）：重疊在 Farrar 2019 年「衛星寬頻市場很小」的質疑與衛星數。區隔：前篇問「做不做得到」，這篇問「做到了之後誰付錢、付多少」。可以接一句：Farrar 當年錯在市場大小，今天他質疑的是定價。
- `small-money-on-spacex`、`spacex`（舊報告）：投資與行事曆，沒有 BEAD 或動態定價內容，無重疊。
- 這篇是系列第三篇，主軸：「Starlink 的價格看的是容量和對手，不是城鄉；光纖不進來是因為一戶的錢對不上，2025 年的規則又讓最便宜的贏」。

## 還沒查到的

1. **Business Insider 原文**：網站擋抓取，Lewis 的 80→105、7.38 億／46.4 萬、Montana「近三分之二」等都經 MLQ 轉述。重要：個案是報告的開場畫面。建議：用瀏覽器開 BI 原文核對，或找 Yahoo 轉載版。
2. **PCMag 原文**：±20% 和各地網站價格都經二手轉述。重要：是「漲多少、哪裡漲」的主要依據。建議：開 PCMag 10/29 文章，再自己在 Starlink 官網用幾個地址查價截圖。
3. **漲價有多普遍**：沒有任何公開統計說多少戶漲、多少戶降。Navi 的約 4,396 個地址抽查是唯一的量化資料，原文沒開到。重要：決定標題能不能說「偏鄉漲價」。建議：Light Reading 的 Navi 報導，或自己用 BEAD 地點清單抽樣查價。
4. **Starlink 美國的每戶營收與美國訂戶數**：10-Q 只有全球數字。重要：可以直接回答「美國平均是漲是降」。建議：2026 年 10-K（預計 2027 年 2 月）或法說會逐字稿問答。
5. **BEAD 全國技術分配的官方加總**：NTIA 只有各州 Overview，沒有全國表。重要：「衛星兩成地點、4% 金額」目前是 B 級。建議：自己把 56 份 NTIA Overview PDF 加總（每份格式相同，可程式化）。
6. **Zero Outlay 協議簽約狀況**：哪些州簽、哪些拒簽、重招幾個地點。建議：NTIA BroadbandUSA 公告、Broadband Breakfast、各州寬頻辦公室。
7. **北達科他為什麼只剩 279 個地點**：推論是當地電信合作社早年已用聯邦普及服務補助鋪光纖，這次沒有核對。重要：是「光纖在偏鄉也做得到，看補助怎麼設計」的反例。建議：NTCA 或 North Dakota Broadband Office 的資料。
8. **台灣偏遠地區 100 Mbps／光纖涵蓋率的最新序列**、**中華電信 OneWeb 對家戶的價格**：沒找到。建議：數發部年度施政報告、立法院業務報告、中華電信法說會。

## 自我檢查

- [x] 一個 A 級可核對數字：NTIA Montana／Kansas／North Dakota Overview 的技術分配與每地點成本；BEAD 重整通知原文「eliminates the "Fiber Preference"」與「minimal BEAD Program outlay」。
- [x] 一個有份量的反方：Starlink 信件（容量增加可能降價）、Navi 抽查（約三分之二新地點降價）、North Dakota 每地點約 2.9 萬美元；另一邊 FBA 執行長 Bolton。
- [x] 台灣／聽眾連結：數發部普及服務指定中華電信、屏東 8,500 戶；Starlink 未在台落地。
- [x] 一年後對帳點：Rolla／Marysville 價格、零補助協議簽約數、10-Q 訂戶與每戶營收、Amazon Leo。
- [x] 三個數字重新核對過：Montana 低軌衛星 43,662（63.7%）與 BEAD 平均 4,434（重抽 NTIA PDF 文字）；Kansas 固定無線 17,954（67.5%）與 6,260（同）；North Dakota 279 個地點與 21,986（同）。另外 BEAD 重整通知日期 2025-06-06 與「Fiber Preference」原句也從 PDF 文字確認。
- [x] 禁用詞檢查過（無「不只是…更是」「值得注意的是」「總的來說」「顛覆」「革命性」、驚嘆號、表情符號）。
- [x] C 級來源只出現在「大家怎麼說」：Facebook／Reddit 用戶貼文只在溫度計一節；數據表裡的價格個案都標【轉述】並指向有署名的報導。
