# Q156 v2 研究筆記：Starlink 美國偏鄉定價與寬頻補助（整篇重寫用）

查詢日：2026-12-12。只列這次自己打開過的來源；「媒體轉述」＝只看到二手報導；「已對原文」＝開過官方文件、公司文件或論文原文。標「PW」的是靠 Playwright 才打開的。
本筆記不寫 HTML，給編輯依此重寫。舊版＝`Q156-report-v1.2.raw.html`。

---

## 開頭

**建議的新主軸（一句話）**
美國政府花 425 億美元補偏鄉上網，2025 年改成「誰跟政府拿最少錢誰得標」以後，最貴的那些地點交給了衛星已經在天上的 Starlink；它後來連補助都不拿，換掉一堆約束，而 11 月起的分區定價，在全美漲價的地點是降價地點的十倍。別的業者不來，是因為在那些地方，只有「衛星已經付過錢」的人算得過來。

**新 h1 候選**
1. 美國偏鄉上網，補助改成「最便宜的得標」之後：Starlink 拿走最難接的地點，不拿錢，還漲了價
2. Starlink 不要美國政府的補助，不是做善事：衛星早就在天上，它要的是少一點規矩
3. 美國偏鄉網路誰來接：光纖一戶上萬美元，Starlink 一戶跟政府要一千多，而它 12 月起漲的地方是降的十倍

**跟舊版相比最大的三個新發現（編輯先看這裡）**
- 舊版說「多少戶漲、多少戶降，沒有任何統計」——**現在有了**。維吉尼亞理工 Shaddi Hasan 的論文（arXiv 2611.34050v2，2026-12-10）普查了全美 16 萬個地址：跟 10 月比，**3,560 萬個地點的第一年費用上升，只有 360 萬個下降**；Starlink 自己得標的 BEAD 地點，**三分之一**付的價格高於標準價。第三方 Navi 12 月 1 日的抽查也是 28% 漲、2.2% 降。（已對原文；PCMag 2026-12-10 報導，PW）
- 舊版「Portland 不知道是哪一州」——**是奧勒岡州的 Portland**（SatellitePlan 2026-11-09 引 PCMag）。
- 舊版缺的「別的業者為什麼不來」有了硬數字：**HughesNet 的母公司 2026-08-02 聲請破產（Chapter 11）**，用戶一年少 22% 到 64.1 萬，法院文件說「LEO satellite competition is structural, not cyclical」。

---

## 1. BEAD 是什麼

**一句話答案**：BEAD 是美國 2021 年基礎建設法撥給各州、補助業者去接沒有好網路的家戶的 424.5 億美元；2025 年 6 月起從「光纖優先」改成「跟政府拿最少錢的得標」，結果全國省下約 210 億，56 州 2026 年 8 月全部核准，但到 2026 年 9 月真正動工的還很少。

**證據**
- 金額與法源：424.5 億美元（42.45 billion），2021 年基礎建設法；NTIA（商務部國家電信暨資訊管理局）管，錢撥給州，州招標選業者。NTIA 政策通知 2025-06-06 https://www.ntia.gov/sites/default/files/2025-06/bead-restructuring-policy-notice.pdf （舊版已對原文）
- 2025-06-06 改規則（Benefit of the Bargain）：刪「光纖優先」、改「technology neutral」、主要標準是「the lowest cost based on minimal BEAD Program outlay」；同一份通知刪了要州訂低價方案金額的那一節。（同上，舊版已對原文）
- Business Insider 2026-12-10 同樣這樣描述：「eliminated the program's "fiber preference"… "benefit of the bargain" that favors low-cost bids」。https://www.businessinsider.com/starlink-dynamic-pricing-raise-costs-rural-americans-internet-elon-musk-2026-12 （PW；頁面同時顯示訂戶限定提示，但全文在載入的頁面裡，沒有做任何繞過）
- 時程：
  - 2021-11 法案；2025-06-06 改規則；2026-02-09 50 份最終提案核准、省約 210 億（NTIA 新聞稿，舊版已對原文）；2026-08-25 56 州與領地全部核准（同上）。
  - 2026-05-04 路易斯安那州宣布全國第一批環評核准，近 5,000 個地點、30 天公告期後開工；州說 2028 年全州接通。https://nolanewswire.com/2026/05/louisiana-and-ntia-process-first-nepa-approvals-in-the-nation/ （州新聞稿轉載）
  - 2026-09-03 NTIA 備忘錄：約 210 億「savings」拿去再辦一輪 BEAD 招標（州 90 天辦完、NTIA 90 天核准），其他非建設用途「will be addressed in subsequent guidance」。Light Reading 2026-09-03 https://www.lightreading.com/broadband/bead-non-deployment-funds-to-be-used-for-deployment-ntia （媒體轉述 NTIA 備忘錄）
  - Ookla 2026-09-15 報告：「when it comes to actual physical builds… it's still in the early stages」。https://www.ookla.com/research/reports/us-broadband-performance-report-h1-2026 （PW，已對原文）
  - 2026-11-23 NTIA 公布低軌業者的「零補助協議」範本（見第 3 節）。
- 選標怎麼選：各州最終提案以「每地點 BEAD 出的錢」為主要標準。堪薩斯 2025-08 草案原文：「Program outlay per location as the Primary Criteria. For applications within 15% of the…」（次要標準才看速度、網路壽命）。https://www.kansascommerce.gov/wp-content/uploads/2025/08/KOBD_Final-Proposal_Draft.pdf （curl 抓 PDF，已對原文；舊版標「未核實」）

**可以畫的圖：BEAD 時間軸**
| 日期 | 事件 | 數字 |
|---|---|---|
| 2021-11 | 基礎建設法設 BEAD | 424.5 億美元 |
| 2025-06-06 | 取消光纖優先，改看 BEAD 出錢最少 | — |
| 2026-02-09 | 50 份最終提案核准 | 省約 210 億 |
| 2026-05-04 | 路易斯安那第一批環評核准、可開工 | 近 5,000 地點 |
| 2026-08-25 | 56 份全部核准 | — |
| 2026-09-03 | 省下的錢拿去辦第二輪招標 | 約 210 億 |
| 2026-11-23 | 零補助協議範本 | Starlink 放棄約 6.36–7.39 億 |

**還不知道的**：全國已開工或已接通的地點數（NTIA 沒有總表）；第二輪招標的金額和時間；哪些州簽了零補助協議。

---

## 2. 偏鄉上網有哪些手段（比較表）

**一句話答案**：四種。舊式同步軌道衛星（HughesNet、Viasat）便宜但慢、延遲 0.7 秒，用戶正在大量流失；5G 家用固定無線（FWA）每月 50–70 美元，但只賣在基地台有剩餘容量的地方；光纖最好但一個偏鄉地點要一萬到三萬美元；低軌衛星 Starlink 到處都收得到、延遲 45 毫秒，每月 55–156 美元，容量是大家分的。

**可以畫的圖：一張比較表（每格附來源）**

| 手段 | 代表 | 每月價格（美元） | 速度 | 延遲 | 每地點補助或成本（美元） | BEAD 全國占比 |
|---|---|---|---|---|---|---|
| 同步軌道衛星 | HughesNet | Lite 方案促銷 39.99（12 個月後恢復原價，原價頁面要填地址才顯示）；「up to 100 Mbps」 | Ookla 2025Q1 中位下載 47.79、上傳 4.44 | 683 ms | — | 約 0（得標的衛星都是低軌） |
| 同步軌道衛星 | Viasat | 原價 69.99／99.99／179.99；促銷 39.99／69.99／109.99（第一年） | 中位下載 49.12、上傳 1.08 | 684 ms | — | 約 0 |
| 5G 家用固定無線 FWA | T-Mobile | 50／60／70（自動扣款；加門號 35／45／55）；5 年價格保證 | 本次沒抓到官方速度 | — | 不用挖到每一戶 | 地點約 14%（含其他，New Street 估）、金額約 9%；堪薩斯 67.5% |
| FWA | Verizon | 本次未查 | — | — | — | 同上 |
| 光纖 | 各地業者、合作社 | 本次未查全國數字 | 最快 | 最低 | 奧勒岡光纖補助 9,421；北達科他合計 29,314；路易斯安那全州平均 6,796；Cartesian 模型 11,900–13,300 | 地點約 65%、金額 85–86% |
| 低軌衛星 | Starlink | 55／85／130 再乘 0.8–1.2（44–156）；12 月促銷 5 折 | Ookla 1H2026：40% 用戶達 100/20 Mbps | 45 ms（2025Q1） | 向政府要約 1,550（奧勒岡衛星 550） | 地點約 21%（含 Amazon）、金額 4–5% |
| 低軌衛星 | Amazon Leo | 未公布 | — | — | — | Amazon 約 41 萬地點 |

來源（逐格）：
- HughesNet 官網 https://www.hughesnet.com/ （PW，2026-12-12 抓）：「Fast speeds up to 100 Mbps」「$39.99 per month represents a $10 per month savings for 12 months on the Lite plan」。
- Viasat 官網 https://www.viasat.com/home-internet/plans/ （PW）：「Viasat Essentials plan starting at $39.99/mo. with promotion, $69.99/mo. thereafter. Unleashed plan … $99.99 thereafter. Unleashed Max … $179.99 thereafter.」
- T-Mobile 官網 https://www.t-mobile.com/home-internet/plans （PW）：「Monthly price w/ AutoPay … $50 / $35 w/ voice line, $60 / $45, $70 / $55」；「5-year price guarantee」。
- 速度延遲：Light Reading 2025-07-18 引 Ookla 2025 Q1：Starlink 104.71/14.84 Mbps、45 ms；HughesNet 47.79/4.44、683 ms；Viasat 49.12/1.08、684 ms。https://www.lightreading.com/satellite/starlink-smokes-geo-satellite-operators-in-speed-latency-report （媒體轉述 Ookla）
- Starlink 100/20 比例：Ookla 1H2026 報告（2026-09-15）原文「In the first half of 2025 the company delivered 100/20 Mbps to 18.9% of U.S. Speedtest users. In the first half of 2026, that more than doubled to 40%.」相比之下，固網 46 州加 DC 有 60% 以上用戶達標。（PW，已對原文）
- 光纖與 BEAD 占比：舊版附錄 C、E 表（NTIA 各州總覽已對原文；全國占比是 New Street 估計，媒體轉述）。
- Amazon Leo：GeekWire 2026-07-02「Amazon hasn't yet announced pricing」，396 顆運作中，第一代 3,232 顆 2029 年中部署完。https://www.geekwire.com/2026/amazon-leo-atlas-ula-launch-satellites/ （PW；WebFetch 403）。11 月的比價網站仍寫沒有公布月費（媒體轉述，未逐一開）。

補充（給圖說用）
- FWA 只賣在有剩容量的地方：MoffettNathanson 分析 Opensignal 資料，約 96% 的 T-Mobile FWA 用戶住在「low or limited congestion」的郵遞區號；「T-Mobile is being very careful to only take subscribers where their network can handle them」。Light Reading 2023-04-03 https://www.lightreading.com/broadband/t-mobiles-fwa-targets-areas-with-low-or-limited-congestion---study/d/d-id/784179 （媒體轉述；資料偏舊）
- FWA 用戶偏鄉比重高：33% 的 T-Mobile FWA 用戶在鄉下，但鄉下只占它可賣範圍的 6%。Light Reading 2022-04-12 https://www.lightreading.com/5g/t-mobiles-fixed-wireless-sub-base-skews-heavily-rural---study/d/d-id/776745 （媒體轉述；資料偏舊）
- Verizon FWA 規模：2026Q3 FWA 淨增 15.9 萬、總數 636.9 萬（年增 18.1%），寬頻總數 1,744 萬。Verizon 8-K 附件 https://www.sec.gov/Archives/edgar/data/0000732712/000073271226000049/a2026q3exhibit99.htm （WebFetch，已對原文）
- T-Mobile 2026Q3 不再拆寬頻用戶數（搜尋摘要，未開原文）；最後一個拆的是 2025Q3：FWA 800 萬（媒體轉述）。

**還不知道的**：T-Mobile、Verizon FWA 在偏鄉的實際覆蓋；光纖偏鄉月費的全國中位數；HughesNet 原價（要填地址）；GEO 業者 2026 年的 Ookla 數字。

---

## 3. Starlink 為什麼說不要補助也能做

**一句話答案**：不是善心，也不只是怕文書。它的衛星本來就蓋得到這些地點，多接一戶的成本主要是一組天線；補助每地點只有一千多美元，卻綁著信用狀、稽核、罰則、容量保留、十年義務。它爭取放寬沒成功，就改成「錢不拿、地點留著、約束換成比較少的版本」。

**證據**
- SpaceX 自己的說法（只有間接）：Business Insider 2026-12-10「SpaceX did not respond… It also argues that declining BEAD funding allows it to move more quickly with private capital and avoid red tape.」（PW；記者轉述，沒有引號）
- 批評者的說法（同一篇，有引號）：Greta Byrum「They said we don't really want to deal with the bureaucracy…」；記者寫「The company didn't do this out of the goodness of Elon Musk's heart. Opting out of the money means Starlink and SpaceX can also opt out of the program's financial reporting and penalty provisions.」Gigi Sohn「NTIA looks foolish, and Starlink gets a monopoly.」（PW）
- 它先爭取放寬，沒成功：
  - 2026-01 SpaceX 給各州寬頻辦公室的信：「a number of issues remain that, if unaddressed, could render LEO participation in the program untenable」；要改的包括付款與撥款時程、罰則、報告與稽核、勞工與保險、低價方案。Telecompetitor 2026-01-29 https://www.telecompetitor.com/spacex-hints-at-abandoning-bead-without-new-exemptions-for-leo-providers/ （媒體轉述 SpaceX 信件）
  - 它還要求不必「保留容量」（說保留著不用是浪費）、每地點最多三套設備；外洩的附約草案要求先撥 50% 補助（約 7.335 億的一半）。NTIA 2026-02-04 FAQ：「Every subgrant agreement must comply with all BEAD program requirements」。StateScoop 2026-02-04 https://statescoop.com/spacex-starlink-bead-state-exemptions-ntia/ （媒體轉述）；50% 先撥一項只在搜尋摘要（Fierce 原文 PW 也被擋）。
  - 它也對州開火：2025-08-13 給維吉尼亞州的信說該州計畫「a massive waste of federal taxpayer money」，自稱 6,000 萬美元就能服務幾乎全州 BEAD 家戶，州的光纖與地面方案是 6.13 億。Wireless Estimator 2025-08-15 https://wirelessestimator.com/articles/2025/spacex-blasts-virginias-613m-broadband-plan-as-wasteful-biased-against-starlink/ （媒體轉述 SpaceX 信件）
- NTIA 自己承認簽約卡住：零補助協議公告原文「especially in the case of large national LEO providers, some states have been slow to sign contracts, imposing a patchwork of obligations beyond BEAD programmatic requirements.」https://broadbandusa.ntia.gov/waivers-policies/BEAD_Model_Zero_Outlay_Agreement （PW，已對原文）
- 零補助協議換到什麼：
  - 保留的義務（NTIA 原文）：BEAD 速度、設備免費、效能測試、低價方案、每半年報告。
  - 免掉的（Telecompetitor 2026-11-24）：「Providers would not need to post letters of credit or carry insurance」；稽核只查服務義務；州「not to enforce rate regulation, net neutrality, or open access rules」；義務 10 年、4 年內認證。放棄約 6.36 億。https://www.telecompetitor.com/starlink-gives-up-636m-in-bead-funding-keeps-locations-in-some-states/ （媒體轉述）
  - 不簽的州：要另找業者，「at a cost comparable to the cost approved under the state's original Final Proposal」（NTIA 原文）。
  - 維吉尼亞理工論文的解讀：協議假設 Starlink 已有足夠容量，「disallowing a state from requiring review of the provider's network capacity planning」，且「bars the state from regulating the provider's rates, including the price of the low-cost option」。（已對原文）
- 低價方案多少：PCMag 2026-12-10 說州文件顯示可能在 50 到 80 美元之間；2026 年 6 月一位 SpaceX 主管說 55 美元方案「will be available to all eligible subscribers in areas where Starlink was awarded BEAD funds」。（PW；媒體轉述）
- 對 SpaceX 的帳：
  - 衛星已經在天上：論文原文「Starlink already claims to serve the locations where it has received BEAD awards, since it claims service at nearly every location in the United States」；FCC 地圖上 Starlink 是近 380 萬戶唯一的寬頻選項。（已對原文）
  - 補助規模對它很小：Starlink 2026Q3 一季營收 52.48 億美元（消費型 31.21 億），BEAD 全部約 7.39 億、分十年服務。SpaceX 10-Q https://www.sec.gov/Archives/edgar/data/1181412/000162828026066880/spcx-20260930.htm （WebFetch，已對原文）。比例是自己算的：7.39 億約為一季營收的 14%。
  - 它和補助的舊帳：2020 年 RDOF 拍賣 Starlink 得標 8.855 億美元，FCC 2022-08-10 駁回，主席說不能用近 9 億的普及服務基金補一個要用戶自己買 600 美元天線的「still developing technology」。FCC 新聞稿 https://docs.fcc.gov/public/attachments/DOC-386140A1.pdf （已對原文）
- 每地點：Starlink 約 1,550（7.388 億 ÷ 47.6 萬，舊版自己算的）；論文寫截至 2026-10 約 46.8 萬個 BEAD 地點。

**可以畫的圖：補助換約束（兩欄對照）**
| 拿 BEAD 補助的版本 | 零補助協議版本 |
|---|---|
| 每地點約 1,550 美元，總計約 6.4–7.4 億 | 0 |
| 要信用狀、保險 | 免 |
| 財務稽核、報告、罰則 | 稽核只查服務義務；每半年報告 |
| 容量保留（SpaceX 想刪） | 協議假設已有容量，州不能審容量規劃 |
| 低價方案 | 仍要，但金額未訂；州不得管費率 |
| 10 年義務 | 10 年，4 年內認證 |

**還不知道的**：SpaceX 自己對「為什麼放棄」的逐字說法（沒找到新聞稿或 X 貼文原文）；Starlink 接一戶的真實邊際成本（天線製造成本、每戶攤到的衛星與發射成本）——留給 Q162；哪些州簽了。

---

## 4. 新聞說漲了，是真的漲了嗎

**一句話答案**：是真的，而且舊版低估了。5 月全美漲 5 到 10 美元；10 月底起分區調 ±10–20%，到 12 月 1 日，跟 10 月比第一年費用上漲的地點有 3,560 萬個、下降的只有 360 萬個；漲的集中在東南部和中西部，降的只有堪薩斯和密蘇里北部。11 月底的五折促銷把漲價蓋住了。

**證據**
- 5 月第一輪：100 Mbps 50→55、200 Mbps 80→85、Max 120→130、暫停費 5→10（舊版，SatelliteInternet.com 引客戶信，媒體轉述）；Business Insider 也寫「raised its base prices by $5 to $10 for existing US subscribers in the spring」（PW）。PCMag 2026-10-29 也寫「SpaceX raised fees for the Residential and Roam plans and for Standby Mode by $5 and $10 in May」。
- 10 月第二輪（PCMag 2026-10-29，原文，PW）https://www.pcmag.com/news/starlink-tests-dynamic-pricing-bills-20-percent-higher-depending-on-location
  - 客戶信：「Starlink prices [are] dynamically based on supply of capacity and demand from customers」「As our constellation grows and network capacity changes, service pricing may change from time to time.」
  - 官網：Rolla, MO 預設 Max 156；Warsaw, MO 143；Kansas City, MO 49.50／76.50／117；Marysville, KS 44／68／104。
  - 「The computer code on Starlink's website also suggests the pricing differences are currently limited to a max 20% increase and 20% decrease.」
  - 舊版這些全是「媒體轉述」，現在可以改成「PCMag 原文」。
- 全國有多少地點漲、降（新）：Shaddi Hasan, "A National View into Starlink's Evolving Pricing and Affordability", arXiv:2611.34050v2，2026-12-10 https://arxiv.org/pdf/2611.34050 （curl 抓 PDF，已對原文）
  - 方法：Starlink 價格在 H3 第 6 級六角格（約 36 平方公里）內一致；10、11、12 月三輪，全美每個有人住的格子、超過 16 萬個地址。只量新客戶看到的價格。
  - 結果：「compared to October, the first-year cost of Starlink service rose for 35.6 million locations and fell for 3.6 million.」
  - 12 月：17,967 格（11.1%）、2,240 萬個地點三個方案都 +10% 或 +20%；只賣 Max 的格子從 15,928 增到 18,432；受限價格（漲價、只賣 Max、附加費）的地點占比從 10 月 14.2% 升到 12 月 35.9%（3,850 萬）。
  - 降價：「The only areas where Starlink lowered its monthly prices are Kansas and northern Missouri, where 7,460 cells (1.8 million locations) received a 10% or 20% discount.」（這解釋了舊版的 Marysville 最低價）
  - 促銷：11-26 起「Black Friday/Cyber Monday」前六個月五折；12-02 又上了一個看起來一樣的限時促銷。
  - 負擔得起：以月收入 2% 為門檻，12 月 1 日約 2,700 萬戶負擔不起，比 10 月多 140 萬；其中 590 萬戶是因為限制、附加費或漲價。漲最多的州：密蘇里 44.6 萬戶、德州 27 萬、喬治亞 10.3 萬、路易斯安那 6.2 萬。
  - BEAD 地點：可對上的約 44.6 萬個裡，約 14.8 萬（1/3）在受限格子：9.3 萬（20.9%）只賣 Max 或有附加費，5.5 萬（12.3%）三方案都高於標準價；10 月是 1/5。
- 第三方 Navi：12 月 1 日黑五促銷結束後，28% 的美國地點漲 10% 或 20%，2.2% 降，70% 原價。PCMag 2026-12-10 https://www.pcmag.com/news/starlinks-holiday-discounts-are-hiding-the-true-impact-of-surge-pricing （PW；媒體轉述 Navi）
  - 舊版引的 Navi「約三分之二新地點拿到明顯折扣」出自 Light Reading 2026-11-23（4,396 個地址），是促銷期間的數字，跟 12 月 1 日的數字並列時要說清楚。https://www.lightreading.com/satellite/most-new-starlink-subs-can-score-better-deals-under-dynamic-pricing-model-navi （WebFetch，已對原文；舊版標「未核實」）
- 漲兩成的名單：SatellitePlan 2026-11-09 引 PCMag：Portland, **Oregon**、Spokane, WA、Murphy, NC、El Dorado, AR、Lafayette, LA 都 +20%；Boston 新客戶 100 Mbps 27.50。https://satelliteplan.com/news/starlink-dynamic-pricing-goes-nationwide-what-your-bill-means/ （WebFetch；媒體轉述 PCMag）
- 官網現況（2026-12-12，PW）https://www.starlink.com/residential ：「HOLIDAY OFFER 50% off Residential service In select areas.」「STARTING AT $27.50 IN SELECT AREAS」。PCMag 引官網在漲價區顯示：「Every satellite launch expands our network, and as capacity grows in your area, we lower prices where we can. Any increases help keep service available and fast, and we'll give you a month's notice.」
- 個案：Business Insider 原文確認 Anniston 的 Curtis Lewis 80→105、Anniston 約 21,000 人、「It's either pay it or buy a newspaper.」（PW，已對原文；舊版是中文轉載）
- 每戶營收（季報）：全球消費型 1,360 萬戶、ARPU 69（一年前 83），PCMag 兩篇也引同數字；10-Q 附註：消費型營收 2026Q3 31.21 億、2025Q3 19.86 億（+57%，自己算的）。美國沒有拆。（已對原文：營收；ARPU 用系列第二篇已對過的數字）

**可以畫的圖**
圖 A：12 月 1 日 vs 10 月，第一年費用變化的地點數（橫條）：上升 3,560 萬｜下降 360 萬（Hasan 論文）
圖 B：Navi 12 月 1 日地點分布（100% 堆疊）：漲 10–20% 28%｜原價 70%｜降 2.2%
圖 C：受限價格占地點比例：10 月 14.2% → 12 月 35.9%
圖 D：Starlink 的 BEAD 地點（約 44.6 萬可對上）：只賣 Max 或附加費 20.9%｜三方案高於標準 12.3%｜標準或更低 約 66.8%（自己算的餘數）
圖 E（沿用舊版）：Max 方案 120 → 130 → 104～156

**還不知道的**：既有客戶（不是新客戶報價）有多少被漲；美國每戶營收；促銷結束後客戶流失。論文只量官網報價。

---

## 5. 這麼好賺，別的業者為什麼不來

**一句話答案**：因為在那些地方不好賺，只有 Starlink 好賺。舊式衛星正被 Starlink 打到破產；5G 家用只在基地台有剩容量的地方賣；光纖一個地點一萬到三萬美元，整筆月費還十年以上；Amazon Leo 到 2026 年底還沒開賣家戶。

**證據**
- 舊式衛星在崩：
  - Hughes Satellite Systems 與 11 家關係企業 2026-08-02 在德州南區聲請 Chapter 11；約 15 億美元債 8 月 1 日到期還不出來；HughesNet 用戶 64.1 萬，一年少約 22%；2020 年底 156 萬。重整官 Del Genio：「LEO satellite competition is structural, not cyclical」「The company does not expect this trend to reverse.」Via Satellite 2026-08-03 https://www.satellitetoday.com/finance/2026/08/03/hughes-files-for-chapter-11-with-plan-to-reorganize-around-enterprise-defense-business/ 、PPC Land 2026-08-03 https://ppc.land/hughes-files-chapter-11-as-starlink-cuts-its-subscribers-to-641-000/ （媒體轉述法院文件）
  - EchoStar 2026Q3 10-Q：7 月 31 日起 Hughes 寬頻業務「deconsolidated」，不再報用戶數；文件提到「the Hughes Chapter 11 Plan」。https://www.sec.gov/Archives/edgar/data/0001415404/000110465926121675/sats-20260930x10q.htm （WebFetch，只讀到前段）
  - Viasat：本次沒打開季報裡的用戶數（investor 頁沒抓到內文）。
- FWA 有容量上限：見第 2 節（96% 用戶在不壅塞區、偏鄉占可賣範圍 6%）。Verizon 執行長 2026-10-27 說新一代 FWA 主打「metro areas」的毫米波 1 Gbps。SDxCentral https://www.sdxcentral.com/news/verizon-ceo-threatens-to-punch-starlink-mobile-teases-faster-fwa-touts-2b-aws-dark-fiber-deal/ （WebFetch；媒體轉述）
- 光纖的帳：沿用舊版（北達科他 29,314、奧勒岡光纖補助 9,421、路易斯安那 6,796；整筆月費 80 美元還要 12 到 30 年）。舊版已對原文的部分不用重查。
- 光纖業者也會跑：RDOF（上一個大補助）到 2025 年，92 億裡有 33 億違約，520 萬個地點裡 190 萬不會被接（Benton 研究，Fierce 2025-02-20 經 Benton 轉載）https://www.benton.org/headlines/rocky-road-lies-ahead-rdof-money-drains-away （媒體轉述；「Starlink 違約 629,831 個地點」其實是 FCC 2022 年駁回它的得標，不是它接了又跑，寫的時候要分清）
- Amazon Leo：2026-07 運作中 396 顆，說「initial service this year」，尚未公布價格；第一代 3,232 顆 2029 年中。GeekWire（PW）。台灣的經銷商遠傳 2026-05 說的是企業級 Leo Ultra（1 Gbps 下、400 Mbps 上）。Business Insider：「Amazon is launching a satellite internet venture, but it's unlikely to meaningfully compete with Starlink in the near term.」（PW）
- 電信業的蓋網成本量級：Verizon 執行長估 SpaceX 要做全國手機網要 4 到 6 年、3,000 億到 5,000 億美元、最多 8 萬個大基地台（SDxCentral 2026-10-27，媒體轉述）。
- Ookla：Montana 一年內固網達標率 41.0%→52.5%，歸功州政府 2 億美元 ConnectMT 光纖補助——也是「有人出錢光纖就進得去」的例子。（PW，已對原文）

**可以畫的圖**
圖 F：HughesNet 用戶數：2020 年底 156 萬 → 2025-06 約 81.9 萬 → 2026-08 64.1 萬
圖 G：Starlink vs GEO 延遲（Ookla 2025Q1）：45 ms｜683 ms｜684 ms
圖 H：補助每地點（沿用舊版圖 5，加奧勒岡光纖 9,421 對衛星 550）

**還不知道的**：Viasat 美國家用用戶趨勢；FWA 偏鄉覆蓋率；光纖業者在 BEAD 地點的實際報酬率（沒有公開資料）。

---

## 6. 頻譜：SpaceX 買頻譜要做什麼

**一句話答案**：三件事要分開。EchoStar 那兩筆（約 196 億）是給「手機直接連衛星」用的，FCC 還特別免掉它蓋地面基地台的義務；Grain 那筆 800 MHz（約 80 億，未核實）兩用：地面基地台和衛星直連都申請了；「沒有光纖的基地台用衛星回傳」目前只有財務長的說法（經記者轉述）和 Verizon 執行長的猜測，沒有任何文件。

**證據**
- A. 手機直接連衛星（direct-to-cell / D2D）
  - EchoStar 新聞稿 2025-09-08：AWS-4＋H-block 約 170 億（最多 85 億現金＋85 億股票）；2025-11-06 AWS-3 非成對約 26 億股票，用於新一代 Direct to Cell。（SEC 8-K 附件，舊版已對原文）
  - FCC DA 26-471（2026-05-12，GN Docket 25-302）原文：同意約 65 MHz 轉給 SpaceX，用於「its next generation direct-to-device (D2D) network」；**免除地面建設義務**，理由是「D2D satellite beams and terrestrial base stations cannot effectively serve the same location at the same time on the same spectrum」；改用 SpaceX 自己提的衛星覆蓋指標：從 2027-11-30 起 2 年、4 年、9 年，戶外 90% 面積達 70%／80%／90% 時間可用。https://docs.fcc.gov/public/attachments/DA-26-471A1.txt （curl，已對原文）
  - SpaceX 對 FCC 說的網路設計（同上引其申請）：「The ideal network design will aim to maximize utilization of the MSS system… employing terrestrial base stations to enhance capacity where needed.」
  - 時程：財務長說新一代直連衛星明年初發射（Yahoo Finance 2026-12-09，媒體轉述）；PCMag 說第二代 Starlink Mobile 目標 2028 年初「turn on」（PW，媒體）。
- B. 自建地面基地台
  - Grain 800 MHz：FCC 公告 DA 26-1218（2026-11-10，WT Docket 26-313）原文：546 張成對 800 MHz 執照，「up to 14 megahertz of paired 800 MHz SMRS spectrum in 173 Economic Areas… approximately 100% of the U.S. population」；交易後 SpaceX 最多 89 MHz，其中最多 14 MHz 在 1 GHz 以下。SpaceX 另於 10-27 申請把這段頻譜加進衛星直連（SCS）授權。意見截止 12-01、反駁 12-08。https://docs.fcc.gov/public/attachments/DA-26-1218A1.pdf （curl，已對原文）
  - 這批執照帶著 FCC 給 Grain 的條件（DA 26-653，2026-07-01）：地面網路 8 年內建完（Grain 原本要 12 年）；如果選衛星直連夥伴，可改用衛星指標。SpaceX 接手也適用。https://docs.fcc.gov/public/attachments/DA-26-653A1.pdf （已對原文）
  - 設備：2026-11-04 SpaceX 選 Qualcomm Dragonwing 做「tens of thousands of sites」，2027 年開始在美國布建。Via Satellite https://satellitetoday.com/connectivity/2026/11/04/spacex-strikes-deal-with-qualcomm-for-terrestrial-component-of-starlink-mobile-network （媒體轉述；Qualcomm 新聞稿原文沒開）
  - Musk 在 DealBook 說要量產可以裝在屋頂的「micro cell tower」，明年投產。PCMag 2026-11-19（PW，媒體轉述）https://www.pcmag.com/news/elon-musk-eyes-producing-micro-cell-towers-for-starlink-mobile-next-year
- C. 基地台用衛星回傳（不一定要光纖）
  - 唯一來源：Yahoo Finance 2026-12-09（Brian Sozzi）記者敘述「using space-based connections to backhaul traffic where traditional fiber infrastructure isn't available」，**沒有引號**。https://finance.yahoo.com/markets/article/spacex-says-att-verizon-and-t-mobile-are-freaked-out-by-starlink-mobile-104321167.html （WebFetch）
  - Verizon 執行長形容 SpaceX 的計畫是「fiber and possibly satellite backhaul」（SDxCentral，媒體轉述）。
  - FCC 文件、Qualcomm 合作報導都沒有提衛星回傳。結論：是計畫說法，不是已申請或已建的東西。
- AT&T 的反對（WT Docket 26-313）：ECFS API 確認 AT&T 2026-12-02 遞「Comments of AT&T」、SpaceX 12-09 遞「Opposition」、Grain 12-09 遞回應 AT&T、Frequency Forward 等 12-02 遞「Petition to Deny」。https://publicapi.fcc.gov/ecfs/filings?proceedings.name=26-313 （curl，已對清單）。**文件本體打不開**（www.fcc.gov/ecfs 對 curl、WebFetch、Playwright 都回 Akamai「Access Denied」），內容仍只能用 MLQ、Teslarati 的轉述（stalking horse；「material risk that SpaceX will decide it is too costly to deploy a nationwide terrestrial network」；SpaceX 回「laughable conspiracy theory」）。
- 「卡特爾」原話：Yahoo Finance 原文確認「You're seeing the three existing players freaked out, creating in essence a cartel to try and stop us from working on it.」「But that's not stopping us.」；「Johnsen said SpaceX has now checked the final box in its strategy by acquiring low-band spectrum.」（WebFetch，媒體轉述）

**可以畫的圖：三件事對照表**
| | 手機直連衛星 | 自建地面基地台 | 基地台走衛星回傳 |
|---|---|---|---|
| 用的頻譜 | EchoStar AWS-4／H／AWS-3，約 65 MHz | Grain 800 MHz（最多 14 MHz 成對）；也申請衛星直連 | Starlink 自己的衛星寬頻容量 |
| 錢 | 約 196 億（有原文） | 約 80 億（WSJ，未核實）＋設備 | 沒公布 |
| 監理狀態 | FCC 2026-05-12 核准；免地面建設義務；2027-11-30 起算覆蓋指標 | 等 FCC（26-313）；若核准 8 年內建完地面網 | 沒有任何申請 |
| 一手證據 | FCC DA 26-471、EchoStar 8-K | FCC DA 26-1218、DA 26-653 | 無；只有記者轉述財務長 |
| 時程 | 新衛星明年初發射（轉述）；2028 年初開服務（PCMag） | Qualcomm 設備 2027 起 | 不明 |

**還不知道的**：AT&T、SpaceX 在 26-313 的文件原文；Grain 交易價（WSJ 401 付費牆）；衛星回傳會用掉多少家用容量；800 MHz 在偏鄉是不是會先蓋。

---

## 7. 台灣

**一句話答案**：台灣沒有這張帳單。Starlink 沒來（2026-07-23 修法放寬外資限制後仍無動靜，部長說它嫌台灣市場小）；偏鄉固網是數發部指定中華電信、用業者分攤的普及服務基金做；低軌衛星是中華電信代理 OneWeb、遠傳代理 Amazon Leo，對象主要是企業與政府備援；台灣自己的低軌通訊衛星第一顆要到 2027 年。

**證據**
- 修法：立法院 2026-07-23 三讀《電信管理法》部分條文，為 Starlink 來台提供法源；修法前外資直接持股上限 49%、直接加間接 60%、董事長須本國籍，Starlink 長期採 100% 獨資。數發部說「星鏈認為台灣市場太小，商業市場有限」。工商時報旺得富 2026-08-03 https://wantrich.chinatimes.com/news/20260803900376-420501 （PW；WebFetch 403；媒體轉述）
- 中央社 2026-07-13：數發部長林宜敬說 Starlink 認為台灣 4G、5G 人口覆蓋率已達 99.9%、商用市場不大；他不確定是談判技巧還是真實態度；核准權在 NCC。https://cna.com.tw/news/aipl/202607130043.aspx （WebFetch；媒體）
- Taipei Times 2026-05-17：與 NCC 談不攏是因為 Starlink 堅持全資；部長說 Amazon Leo 是有力替代、已和 AST SpaceMobile 簽 MOU（記者轉述，沒有部長直接引語）。https://www.taipeitimes.com/News/taiwan/archives/2026/05/17/2003857478 （WebFetch）
- 舊版「11 月部長說對方不友善」：出處 INSIDE 這次 Playwright 也打不開（Cloudflare 驗證），**本次無法再核實**，建議新版不用這句或標未核實。
- 偏鄉固網：數發部 2026-02-26 公告指定中華電信 116 年度 7 個偏遠地區建設點的數據通信普及服務；屏東 12 個偏遠鄉鎮市約 8,500 戶寬頻（舊版已對原文，沿用）。
- 低軌衛星服務：中華電信代理 OneWeb（舊版，媒體）；遠傳 2026-05-19 成為 Amazon Leo 台灣授權經銷商，介紹的是企業級 Leo Ultra，提到海事、農業、礦業。TechNews https://technews.tw/2026/05/19/fetnet-amazon-leo/ （WebFetch；媒體）
- 台灣自己的衛星：國家太空中心 B5G 低軌通訊衛星，第一階段 6 顆，第一顆 B5G-1A 2027 年、B5G-1B 驗證飛行 2030 年。Taipei Times 2025-06-19 https://www.taipeitimes.com/News/front/archives/2025/06/19/2003838858 （WebFetch；媒體；資料是 2025 年的，2026 年有無再改沒查到）

**可以畫的圖**：沿用舊版圖 12（美國讓業者比價 vs 台灣指定一家），加一列「低軌衛星」：美國＝Starlink 家戶主力；台灣＝OneWeb（中華電）、Amazon Leo（遠傳），企業與備援為主。

**還不知道的**：台灣偏鄉固網 1 Gbps 涵蓋率（搜尋只找到非偏鄉 2Gbps 83.3% 的舊數字，未開原文）；普及服務基金年度規模；OneWeb、Amazon Leo 在台家戶價格；B5G-1A 2026 年最新時程。

---

## (a) 舊版要刪掉的重複說法

1. 「漲價是真的、有兩輪」在 h1、導言、頁 00 三段、結論「站得住的」、頁 01 h2、頁 01 收尾、頁 09 表格各講一次——留一次（第 4 節）＋結論一句。
2. 「第二輪有漲有降、分不出城鄉」講了 6 次以上，而且**已被論文推翻一半**：漲的地點是降的十倍，降價只在堪薩斯和密蘇里北部。改成「多數地方漲、少數地方降」，刪掉「分不出城鄉」的全部變體。
3. 「光纖一個地點一萬到近三萬、整筆月費還十年以上」在 pull、導言、頁 00、結論、頁 04 h2、頁 04 收尾、mark 共 7 次——留圖＋一段。
4. 「26 美元還 29,314 要 94 年」：v1.2 自己都說分母錯、只當旁證，新版可整段刪。
5. 「Starlink 1,550 是跟政府要的錢，不是成本」講了 4 次——留一次。
6. 「蒙大拿 63.7% 給衛星／全國約兩成」tile、頁 05 h2、正文、結論重複——併成第 1、2 節一張圖。
7. 頁 03「容量 vs 對手，兩種說法分不開」整頁：論文顯示降價集中在堪薩斯與密蘇里北部、漲價在東南與中西部，又有「容量」與「對手」以外的地理分布，可縮成一段，不必獨立一頁。
8. 頁 09「流行說法逐句對帳」與頁 10「兩邊的證據」與頁 00「站得住／條件／不知道」三套框架重複——新版只留一套。
9. 頁 07 開頭「誰付得起進場費」的角色對調論述與頁 00「後面的順序」重複——新版第 6 節直接講三件事。
10. 「Portland 報導沒寫哪一州」的所有說明（頁 02、圖 3、頁 11）——已查到是奧勒岡，全刪。
11. 「美國有多少戶漲多少戶降，沒有統計」（tile、頁 00、頁 11）——已有統計，全改。
12. 「台灣沒有這張帳單」在頁 00 和頁 08 各講——留第 7 節。

## (b) 重新核實的結果表

| 舊說法（v1.2） | 新結果 | 來源 |
|---|---|---|
| 多少戶漲、多少戶降，沒有統計 | **推翻**。3,560 萬地點第一年費用上升、360 萬下降（10 月 vs 12 月 1 日）；Navi 12-01：28% 漲、2.2% 降、70% 原價 | arXiv 2611.34050v2（原文）；PCMag 2026-12-10（PW） |
| 第二輪「分不出城鄉」 | 修正：降價只在堪薩斯與密蘇里北部；漲價集中東南部與中西部，西部較少 | 同上（原文） |
| Portland 州別不明 | **Portland, Oregon** | SatellitePlan 2026-11-09 引 PCMag |
| PCMag 原文沒開到，各地價格是二手 | 已開原文，價格、±20%、客戶信引文全部對上 | PCMag 2026-10-29（PW） |
| Business Insider 原文打不開 | 已開原文；Curtis Lewis 80→105、Anniston 約 21,000 人、Montana 近三分之二、Kansas 68%、約 7.38 億／46.4 萬全部對上 | BI 2026-12-10（PW） |
| Notebookcheck 範圍 66、102（未核實） | 論文原文：100 方案可能是 44／49.50／55／60.50／66；Max-only 格子 130／143／156；與舊版推算一致 | arXiv 原文 |
| Navi 4,396 地址、三分之二新地點有折扣（未核實） | 對上（Light Reading 2026-11-23），但那是促銷期間；12-01 後 Navi 數字是 28% 漲 | Light Reading（WebFetch 原文）；PCMag 12-10 |
| Boston 27.50 新客戶價（未核實） | 對上；也是 55 的五折促銷價，官網 12-12 仍寫「STARTING AT $27.50 IN SELECT AREAS」 | SatellitePlan；starlink.com（PW） |
| 「Starlink 官網價格頁抓不到文字」 | 已抓到（PW） | starlink.com/residential |
| 堪薩斯草案光纖 46%、固定無線 51%、衛星 3%（未核實） | 對上原文：46.17%／50.83%／3.00%，26,673 地點、平均每地點 8,540.35 | Kansas 草案 PDF（curl） |
| Ookla 17%→近 45%（媒體轉述） | 那是 2025Q1→Q4 季度數字；Ookla 1H2026 原文是半年度 18.9%→40%，建議改用這組 | Ookla 2026-09-15（PW 原文） |
| 美國訂戶約 400 萬（New Street，經 Moneywise，未核實） | **仍未核實**：Moneywise PW 也被 Cloudflare 擋 | — |
| Grain 80 億（WSJ，未核實） | **仍未核實**：WSJ 回 401 付費牆，沒有繞 | — |
| AT&T 意見書、SpaceX 反駁書（只有媒體） | 已確認文件存在與日期（ECFS API）；內文仍打不開（Akamai 拒絕） | publicapi.fcc.gov |
| 「最多 14 MHz」只有媒體 | FCC 公告原文確認「up to 14 megahertz… approximately 100% of the U.S. population」 | DA 26-1218（原文） |
| EchoStar 頻譜「給手機用」 | 精確化：是給**衛星直連**；FCC 免掉地面建設義務 | DA 26-471（原文） |
| Amazon Leo 未賣家戶、未公布價格（未核實） | 2026-07 仍未公布價格；11 月比價站仍寫未公布（二手）；沒有找到已開賣的證據 | GeekWire（PW）；搜尋摘要 |
| 部長 11 月說 Starlink 不友善 | **無法再核實**（INSIDE 被 Cloudflare 擋）；可查到的是「嫌市場小」「堅持全資」 | 中央社 07-13；Taipei Times 05-17；旺得富 08-03 |
| 2026 年 7 月立法院放寬 | 對上：7 月 23 日三讀 | 旺得富 08-03（PW） |
| 「SpaceX 說不拿補助可以更快、省文書」 | 對上，但只是 BI 記者轉述，沒有引號 | BI（PW） |
| 零補助協議「免信用狀」 | 對上：「would not need to post letters of credit or carry insurance」 | Telecompetitor 2026-11-24 |
| HughesNet、Viasat 狀況（舊版沒有） | 新增：Hughes 2026-08-02 Chapter 11，64.1 萬戶、年減 22% | Via Satellite、PPC Land（媒體轉述法院文件） |

## (c) Playwright 清單

**靠 Playwright 才打開的（WebFetch 拒絕／403，或搜尋工具封鎖該網域）**
1. Business Insider 原文（WebFetch：「unable to fetch」）— 頁面有訂戶提示，但全文在一般載入的頁面裡，沒有繞過。
2. PCMag 2026-10-29 動態定價原文（WebSearch 對 pcmag.com 回 400 封鎖）
3. PCMag 2026-12-10 假期折扣與維吉尼亞理工研究
4. PCMag Musk micro cell tower
5. Ookla 1H2026 報告（WebFetch：「unable to fetch」）
6. GeekWire Amazon Leo（WebFetch 403）
7. 工商時報旺得富 2026-08-03（WebFetch 403）
8. starlink.com/residential（舊版抓不到文字）
9. HughesNet、Viasat、T-Mobile 官網價格頁（直接用 PW，未先試 WebFetch）
10. NTIA 零補助協議頁（PW 讀到全文）
11. 用 PW 抽連結找到原文網址：neoteo、SatelliteInternet、MLQ、rvtravel、driveteslacanada、Broadband Breakfast（找到 PCMag、BI、SatellitePlan、Light Reading、WSJ 的原始網址）

**Playwright 也打不開的**
1. INSIDE（inside.com.tw）— Cloudflare「Performing security verification」
2. Fierce Network — 「security service to protect against malicious bots」驗證頁
3. Moneywise — Cloudflare「Just a moment...」
4. WSJ — HTTP 401（付費牆）
5. www.fcc.gov/ecfs（文件本體與案件頁）— Akamai「Access Denied」（curl 同樣 403）
6. SEC EDGAR（sec.gov）— PW 與 curl 都 403；改用 WebFetch 可讀前段
7. leo.amazon.com — 頁面顯示「Something went wrong」
8. DuckDuckGo 搜尋頁 — 403；Bing 可開但結果無用

**不用 Playwright 就拿到、值得記的**
- arXiv 論文 PDF、Kansas 草案 PDF、FCC docs.fcc.gov 的三份文件（DA 26-1218、DA 26-653、DA 26-471）、FCC 2022 RDOF 新聞稿：curl 直接下載。
- FCC ECFS 公開 API（publicapi.fcc.gov，DEMO_KEY）可以列出案件文件清單，即使網站本體被擋。

**結論給主 session**：Playwright 有用。這次靠它補回了舊版最關鍵的兩個二手來源（PCMag、Business Insider），還找到推翻舊版結論的 PCMag 12-10 報導，以及 Ookla 原文。擋不住的是 Cloudflare／Akamai 的機器人驗證和付費牆，這些照規則沒有嘗試繞過。
