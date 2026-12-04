# Q64 補查紀錄 2026-12-04

檔案：`Q64-report.raw.html`（就地修改；備份 `Q64-report.raw.v3pre.html` 沒動）。工具：WebSearch／WebFetch，Yahoo Finance 歷史股價（自己算）。

## 標記數（全文字串計數）

| 標記 | 補查前 | 補查後 | 說明 |
|---|---|---|---|
| `未核實` | 15 | 6 | 剩下 6 處都是說明文字（修訂註解、頁 13 導言、附錄圖例、補查表標題），**沒有任何一句事實還掛著未核實** |
| `<span class="unv">未核實</span>`（正文標籤） | 3 | 0 | |
| `未核`（含未核實） | 16 | 7 | 多出的一處是 12/3 說明裡的「未核」字樣 |
| `轉述` | 56 | 43 | 拿掉的是能核到原文的（MIT SMR、Kress、Warren、Bloomberg 股價等）；Teter 閉門證詞、Khanna、Moolenaar 等議員轉述**全部保留** |
| `class="unv"` 標籤總數 | 20 | 16 | |

HTML 結構檢查：section 15、details 12/12、table 17/17、svg 12/12 成對，標籤無錯位。圖與 datatable 沒動。

## 逐條

| # | 項目 | 修改前 | 修改後 | 來源 | 判定 |
|---|---|---|---|---|---|
| 1 | Kress 在 CNBC 說董事會不讓他復職（頁 01、頁 13、附錄 ×2） | 只見中時、ETtoday 轉述，CNBC 原訪問沒找到，未核實 | Kress 11/17 晚接受 Jim Cramer 訪問：「The board has determined that they will not reinstate Jensen.」 | CNBC 訪問逐字稿 https://www.cnbc.com/2026/11/18/nvidia-interim-ceo-colette-kress-talks-earnings-china-transcript.html | 已核實 |
| 2 | 黃仁勳說 Blackwell 機櫃走私不了（頁 11、頁 13、附錄） | 原話查無出處，未核實 | 2025-05 台北彭博訪問：「The Grace Blackwell system is nearly two tons」「you're not going to be putting that in your pocket or your backpack anytime soon」 | Fortune 轉載彭博 https://fortune.com/article/nvidia-ceo-jensen-huang-ai-chip-diversion-china-blackwell-diffusion-rule/ | 已核實（話是 2025 年講的，指 Grace Blackwell 系統） |
| 3 | GB300 NVL72 超過 1,500 公斤（頁 11、頁 13、附錄 ×2） | Nvidia 沒公布，未核實 | Dell 的 Blackwell Ultra 整櫃（PowerEdge XE9712）規格「Cabinet wet weight 1590 kg」 | https://www.dell.com/en-ca/shop/ipovw/poweredge-xe9712 | 已核實（OEM 規格，含冷卻液；Nvidia 仍沒公布） |
| 4 | Johnson 等 1985「創辦人過世股價反而上漲」（頁 12、頁 13、附錄） | 只見二手轉述，未核實 | Bennedsen 與 Pérez-González〈Do CEOs matter?〉文獻回顧：「a negative (positive) abnormal return for non-founder (founder) CEOs」。解讀（擺脫難撤換的人）標明是解讀 | NYU 工作論文 https://archive.nyu.edu/bitstream/2451/26388/2/FIN-06-032.pdf | 已核（學術二手引述；1985 原文仍沒開，文中照寫） |
| 5 | MIT SMR 樣本 167、期間 1992–2017（附錄 ×3、頁 13） | 「轉述」「期間為轉述」「顧問公司轉述」 | 拿掉轉述標記，來源加 MIT SMR | https://sloanreview.mit.edu/article/boomerang-ceos-what-happens-when-the-ceo-comes-back/ （Bingham 等，2020-09-17：167 位、S&P 1500、6,000 多位對照、1992–2017、10.1%、創辦人 4%／44%） | 已核實。10.1% 的算法文章本身沒寫，頁 13 照留 |
| 6 | Warren「demonstrably lied to Congress. That is a felony」、要啟動轉介（頁 07、頁 13、附錄） | The Hill 原文 403，只看到轉述 | 加註是對 MS NOW 記者說的，來源改 TechCrunch＋The Hill；仍標媒體報導、仍寫「一位議員的說法」 | TechCrunch（Tim Fernholz, 12/3）https://techcrunch.com/2026/12/03/jensen-huang-lied-to-congress-and-should-be-prosecuted-warren-says/ | 已核實（原話）；轉介本身仍只是 Warren 的意向 |
| 7 | Warren 明年接任委員會主席（頁 13） | Axios 403、AI Weekly 轉述彭博，單一來源等級 | TechCrunch 也寫民主黨 1 月接手後「expected to lead the panel」；仍寫成預期，不寫成事實 | 同上 TechCrunch | 升為主流轉述（兩家），性質仍是預期 |
| 8 | 眾院情報委員會 12/9 機密會議（頁 13） | 只見搜尋摘要，未核 | 主席 Crawford 12/2 去函，請黃仁勳 12/9 到機密聽證；是邀請，有沒有答應沒查到；仍不進時間軸 | 委員會新聞稿 https://intelligence.house.gov/2026/12/02/crawford-requests-nvidias-jensen-huang-appear-for-classified-hearing-before-house-intel-committee/ | 已核實（一手）；出席與否未知 |
| 9 | Nvidia 12/3 聽證後聲明（頁 13、附錄新增一列） | 只見搜尋摘要，不引用 | CNBC 引：「Over the course of the day, Jensen made clear NVIDIA's compliance with export control laws and its new measures to further strengthen our national security safeguards」，標「公司自評」 | CNBC（Shikhar Gupta, 12/3）https://www.cnbc.com/2026/12/04/jensen-huang-nvidia-national-security.html | 已核實 |
| 10 | 川普「貝比魯斯」（頁 11） | ZeroHedge 標題，原始發言沒找到 | 11/29 白宮南草坪對記者：「How would the Yankees have done ... without Babe Ruth? So, we want Babe Ruth on our side」 | Fox News（Alex Nitzberg, 11/30）https://www.foxnews.com/politics/trump-compares-nvidia-jensen-huang-baseball-great-protect-geniuses | 已核實 |
| 11 | 復職當天股價（頁 11、頁 13、附錄） | 「數十年來最大漲幅，幅度沒核到」（Bloomberg 轉述） | 11/23 收盤 +31.5%（125.53→165.05），2003-05-09（+33.1%）以來最大單日漲幅；IPO 以來第三大 | Yahoo Finance 歷史收盤價，自己算 https://finance.yahoo.com/quote/NVDA/history/ | **更正**：「數十年來」改成「2003 年以來（二十三年）」 |
| 12 | 辭職公告日股價（頁 13） | 彙整站版本不一，不採用 | 11/12 收盤 −4.3%，盤中低點 −14.3% | 同上 | 已核（自己算） |
| 13 | Nvidia 對 Teter 作證的回應（頁 08、附錄） | Rizzo「Tim answered ...」標 CNBC | Rizzo 那句出處改 Politico（原文是 Teter「answered ...」，不是「Tim answered」）；CNBC 引的是另一句無具名公司聲明「We appreciate the opportunity to engage with Congress and will continue to do so.」 | Politico（Yahoo 轉載）；CNBC 12/2 | **更正**（出處與引文寫法） |
| 14 | Meeks「really wasn't him」（頁 08 表） | 來源只列 CNBC、Politico（兩篇都沒這句） | 來源加 Al Jazeera（路透、美聯社稿），仍標議員轉述 | https://www.aljazeera.com/economy/2026/12/3/nvidias-top-lawyer-contradicted-ceo-huang-in-testimony-us-lawmakers-say | 出處補正；仍是轉述 |
| 15 | 美超微案審判日期（頁 13） | 「審判日期沒核到」（與附錄「已核實」矛盾） | 從 2026-11 延到 2027-03 | Fortune 2026-10-15 | 已核實，前後對齊 |
| 16 | Vance 那邊怎麼說（頁 13） | 沒查到 | 11/25 Vance 說司法部和國安官員確認黃仁勳「under no investigation」，「I don't think he needs a pardon at all」；沒談電話內容 | 美聯社（ADN 轉載）https://www.adn.com/nation-world/2026/11/25/vance-says-jensen-huang-wont-need-a-pardon-as-scrutiny-of-nvidia-scandal-builds-in-washington/ | 部分補上；電話內容仍未知 |

## 維持原標記（正確標示，不是錯誤）

- Teter 12/2 閉門證詞的所有內容（Mast、Meeks、Moolenaar、Kim 的說法）：沒有逐字稿，照標**轉述**。
- Khanna 轉述黃仁勳 12/1 閉門說 Vance 願擔保：照標轉述。
- Tesla 12/3 股東會結果：還找不到 8-K 或報導，頁 13 照寫「不寫」。
- Alice Huang 間諜指控：頁 01 照寫「中國外交部否認、司法部沒有結論」，沒動。

## v3 新增內容抽查（12/2–12/3）

對 TechPolicy.Press 逐字稿核對，以下都對得上：「Regretfully, I do believe that computers are being smuggled with our chips in it」（回 Scott）；「I still have great confidence that Nvidia chips are not being diverted」；McCormick「Bloomberg's identified 72 of Nvidia's Blackwell chips ...」；「Yes, we do now」（回 Lummis）；「The board meeting had not even initiated before I resigned」（回 Ricketts）；「outpouring of employees, partners, the industry」（回 Warnock）；Kim「reportedly testified that he had been given direct access to shape rules at BIS」並點名阿里巴巴、字節跳動；「I'm not aware of that」「Tim Teter complied with export control laws」；「No, ma'am」（回 Alsobrooks，問的是川普、副總統或白宮有沒有承諾保護他免於 SEC 調查）；「I don't know if anybody vetted her」「I recall seeing a video, but I did not recall a briefing」「I don't recall, but it was sometime in 2024」；Lutnick 12/17 傳票口頭表決（Tillis 提案）。

- 逐字稿寫「contact Commerce Department」沒有「the」，報告引「the Commerce Department」，屬自動稿差異，沒改。
- CNBC 12/2：Mast「Yes, absolutely」、Meeks「no real person in charge」核到。NBC 12/2：Mast「taken aback and surprised」「opposite of rigorous」核到。
- 股價 12/3：年初至今約 −19%、離職到回任前（11/11→11/20）−27.7%，跟報告的「18–20%」「約 28%」一致。
- 書面證詞 PDF 這一輪下載不到（委員會網站回 HTML），PDF 原句沿用 12/4 intake 的核對結果，沒有重核。

## 對主軸的影響

沒有改變主軸。補上的多是旁證：黃仁勳 2025 年確實說過機櫃太重走私不了，上海那一櫃讓這句話站不住，加強了頁 11 的對照；復職當天 +31.5% 是 2003 年以來最大單日漲幅，比「數十年來」更精確，支持「市場認為價值綁在他身上」那一面。
