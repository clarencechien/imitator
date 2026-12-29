# Q137 · 大公司買系統，為什麼有人越買越強，有人付了錢還是一場空？

- 題庫編號：Q137　類別：AI／企業（IBM 說書系列 1／3）
- 研究日期：2026-12-22（下文「查詢日」皆為此日）
- 驗證標記：**【原文】** 已開原始頁面核對；**【轉述】** 二手整理
- 結論：**建議做成報告**。題目前提有一處要改：「統一超商靠 IBM 做 POS 起家」查不到證據，查得到的都指向日本。

## 要回答的一個問題

IBM 靠「替大公司把系統裝起來」吃了六十年。同樣是花大錢買系統，為什麼美國航空成了、統一超商成了，全聯 17 個月喊停，加拿大政府連薪水都發錯？

副問題：
1. IBM 賣的到底是什麼？從大型主機、顧問到 AI，哪裡變、哪裡沒變？
2. 這門生意後來被誰學走？IBM 自己現在靠什麼賺錢？
3. 統一超商真的是靠 IBM 起家嗎？
4. 全聯那個「30 億」案子查得到多少？
5. 成功和失敗差在哪？

## 一段話答案

一般人的直覺：系統做壞是廠商不行，或買錯產品。資料不這樣說。IBM 賣的一直是「有人幫你把一堆東西兜起來，出事找他就好」，機器、軟體、顧問只是不同年代的收費方式。但能外包的只有組裝；「要解決哪個問題、哪些功能不能砍、什麼時候可以上線」外包不出去。美國航空和統一超商把這些留在自己手上，分好幾年一段一段做；加拿大鳳凰系統是客戶自己砍功能、取消試辦、照樣上線，IBM 還建議過慢慢來；昆士蘭是客戶倉促選了 IBM，兩邊都不肯面對問題。全聯停得早，公開資料只夠說老闆和總裁對「值不值得」看法不同。不能說 IBM 沒責任，昆士蘭調查報告直接寫「不該選 IBM」。

主軸候選：**系統可以叫別人裝，要什麼得自己想清楚。**

## 數據

### A. IBM 賣什麼：四個年份的營收組成（百萬美元）

| 年 | 硬體類 | 軟體 | 服務類 | 融資／租賃 | 其他 | 總營收 | 來源 |
|---|---|---|---|---|---|---|---|
| 1993 | 30,591（硬體銷售） | 10,953 | 9,711（服務）＋7,295（維護）＝17,006 | 4,166（租賃與融資） | — | 62,716 | [1993 年 10-K](https://www.sec.gov/Archives/edgar/data/51143/0000950112-94-000794.txt)【原文】 |
| 2001 | 33,392 | 12,939 | 34,956（全球服務，含維護） | 3,426 | 1,153 | 85,866 | [2001 年 10-K405](https://www.sec.gov/Archives/edgar/data/51143/0000912057-02-009402.txt)【原文】 |
| 2011 | 18,985（系統與科技） | 24,944 | 40,879＋19,284＝60,163 | 2,102 | 722 | 106,916 | [2011 年報](https://www.ibm.com/investor/att/pdf/IBM_Annual_Report_2011.pdf)【原文】 |
| 2025 | 15,718（基礎設施，含部分支援服務） | 29,962 | 21,055（顧問） | 737 | 63 | 67,535 | [2025 年第四季財報](https://newsroom.ibm.com/2026-01-28-IBM-RELEASES-FOURTH-QUARTER-RESULTS)、[2025 年報](https://www.ibm.com/downloads/documents/us-en/15db52348fc203a4)【原文】 |

占比（自己算的）：
- 1993：硬體 48.8%、軟體 17.5%、服務＋維護 27.1%、租賃與融資 6.6%
- 2001：硬體 38.9%、軟體 15.1%、服務 40.7%、融資 4.0%、其他 1.3%
- 2011：硬體 17.8%、軟體 23.3%、服務 56.3%、融資 2.0%、其他 0.7%
- 2025：基礎設施 23.3%、軟體 44.4%、顧問 31.2%、融資 1.1%、其他 0.1%

口徑警告：四個年份的分類不同。1993 年把維護分開列；2025 年的「基礎設施」包含硬體維護支援，「顧問」不含 2021 年分拆出去的 Kyndryl；軟體部門也重分類過。只能看大方向，不能逐點相減。

### B. 毛利率：裝系統的人工，二十幾年都賺差不多

| 年 | 軟體 | 服務／顧問 | 硬體／基礎設施 |
|---|---|---|---|
| 2001 | 82.5% | 27.5%（全球服務） | 27.7% |
| 2011 | 88.5% | 35.0%（GTS，含維護與外包）、28.8%（GBS，顧問與系統整合） | 39.8% |
| 2025 | 83.5% | 28.1%（顧問） | 58.6% |

（來源同 A。）2025 年各部門毛利（自己算的，營收 × 毛利率）：軟體約 250 億美元、顧問約 59 億、基礎設施約 92 億；公司整體毛利率 58.2%，總毛利約 393 億，軟體約占 64%。顧問占營收 31%，只占毛利約 15%。
推論：替人裝系統是進門的方式，賺錢的是裝進去的軟體。這是推論，不是 IBM 寫的。IBM 自己的說法是「組合整合」帶動彼此。

### C. IBM 的幾個轉折

- **1953–1960 年代，SABRE**：IBM 業務員 R. Blair Smith 在飛機上坐在美國航空總裁 C.R. Smith 旁邊。美國航空後來投入約 4,000 萬美元和 IBM 共同研發。1960 年代中期每小時處理 7,500 筆訂位，單筆處理時間從平均 90 分鐘降到幾秒。1976 年開放給旅行社，1996 年推出 Travelocity。[IBM 歷史：Sabre](https://www.ibm.com/history/sabre)【原文，IBM 自己寫的】
  原句：“committing roughly USD 40 million to a joint research and development effort with IBM”
- **1956 年和解令**：美國司法部 1952 年告 IBM 只租不賣；1956-01-25 的和解令要 IBM 也開放購買，而且「租用者免費拿到的服務，買機器的人也要免費拿到」（第 VI 條 (a)）。這條反過來證明：當時服務是包在租金裡的。[和解令全文](https://ibm1401.computerhistory.org/RealWorldPhotos.html)【原文】、[司法部檔案](https://www.justice.gov/atr/page/file/1437726/dl)
  原句：“to offer to render, without separate charge, to purchasers … the same type of services, other than maintenance and repair services, which it renders without separate charge to lessees”
- **1964 年 System/360**：花 50 億美元、四年；發表頭一個月訂出超過 1,000 台；換掉五條不相容的產品線；1989 年這個架構和後代仍占 IBM 一半以上營收。[IBM 歷史：System/360](https://www.ibm.com/history/system-360)【原文，IBM 自己寫的】
- **1969 年拆開計價（unbundling）**：之前程式都免費，還是 IBM 工程師和客戶一起寫的。參與者 Hugh Williams 1985 年受訪：四類程式 “were all free prior to 1969”；“the majority of programming that was going on was by systems engineers working with customers”。硬體降價 3%，外界罵聲很大。原本動機是反托拉斯壓力。[電腦歷史博物館訪談](https://archive.computerhistory.org/resources/access/text/2013/05/102658225-05-01-acc.pdf)【原文】。後果：獨立的軟體和服務業有了生存空間，[History of Information](https://historyofinformation.com/detail.php?id=873)【轉述】。
  → 這就是系列主軸在第一篇的樣子：原本只有 IBM 一家包辦的事，拆開後變成一整個產業。
- **1993 年**：三年連虧 28.61 億、49.65 億、81.01 億美元（1991、1992、1993；含重整費用與會計變動）。員工從 1992 年底 301,542 人減到 1993 年底 256,207 人。[1993 年 10-K](https://www.sec.gov/Archives/edgar/data/51143/0000950112-94-000794.txt)【原文】
- **郭士納決定不拆公司**：他說這是「我做過最重要的決定，不只在 IBM，是整個職業生涯」。理由來自他當過客戶：“At the end of the day, in every industry, there’s an integrator.” [華頓商學院書評](https://knowledge.wharton.upenn.edu/podcast/knowledge-at-wharton-podcast/lou-gerstners-turnaround-tales-at-ibm/)【轉述書中句子】。IndustryWeek 專訪：“customers valued integration over [fragmentation], that they value total solutions over raw technology.” [IndustryWeek](https://www.industryweek.com/leadership/companies-executives/article/21963777/driving-success-at-new-blue)【原文訪談】。IBM 2025-12-28 發文悼念他，[IBM Newsroom](https://newsroom.ibm.com/2025-12-28-Remembering-Lou-Gerstner)【原文】。
- **2021 年分拆 Kyndryl**：把「替客戶顧機房」的生意拆出去，2021-11-03 完成。Kyndryl 營收 2019 年 202.79 億、2020 年 193.52 億、2021 年 186.57 億美元；淨損 9.43 億、20.11 億、23.19 億。[Kyndryl 2021 年 10-K 損益表](https://sec.gov/Archives/edgar/data/1867072/000155837022003291/R2.htm)【原文】。2026 會計年度（到 2026-03）營收約 151 億美元。[Kyndryl 2026 會計年度財報](https://www.kyndryl.com/us/en/about-us/news/2026/05/annual-and-fourth-quarter-2026-earnings-results)【轉述，搜尋摘要】。
  → 郭士納當年堅持不拆，靠的就是這一塊；28 年後拆掉的也是這一塊。
- **AI**：生成式 AI「累計承接金額」到 2025 年底超過 125 億美元（從頭累計，含軟體交易營收、新增 SaaS 年約值和顧問簽約額，不是一年營收）；IBM 說之後不再單獨公布。[2025 年第四季財報](https://newsroom.ibm.com/2026-01-28-IBM-RELEASES-FOURTH-QUARTER-RESULTS)、[致投資人信](https://www.ibm.com/downloads/documents/us-en/15db1aa422b5a2d8)【原文】。
- **2026 年第三季**：營收 171 億美元（＋5%）；軟體 78 億（＋8%）、顧問 53 億（持平）、基礎設施 37 億（＋4%），大型主機 IBM Z −20%。[財報](https://newsroom.ibm.com/2026-10-21-IBM-RELEASES-THIRD-QUARTER-RESULTS)【原文】。AI 熱了三年，賣人力的顧問部門沒有跟著長。
- 員工：2025 年底 IBM 及全資子公司 264.3 千人。[2025 年報](https://www.ibm.com/downloads/documents/us-en/15db52348fc203a4)【原文】

### D. 失敗的案子，錯在哪一段

**加拿大聯邦薪資系統 Phoenix**（廠商 IBM，套裝軟體 PeopleSoft）。來源：[國會公共帳目委員會第 53 號報告](https://www.ourcommons.ca/Content/Committee/421/PACP/Reports/RP10186708/pacprp53/pacprp53-e.pdf)，引審計長 2018 年春季報告【原文】
- 2011-06 公開招標後由 IBM 得標。
- 2012 春，IBM 說要做到政府要的功能得花 2.74 億加幣；2009 年核定預算是 1.55 億。主管沒去要錢，改砍功能。
- 要有 984 項功能；審計抽 111 項，30 項上線時根本不在系統裡（27%，自己算的）；剩下 81 項有 20% 上線前沒通過測試，也沒重測。
- 2015-06 取消試辦，因為重大缺陷太多、時間不夠；決定不延期，改成不試辦。
- 委員會列出的錯誤之一：沒有理會 IBM 和 Gartner 建議的延後、逐步上線（“They did not heed the recommendations from IBM or the Gartner report regarding a delayed, gradual implementation of Phoenix”）。
- 之後的帳：工會 PIPSC 2026-02 說 2017 年以來為了善後花近 50 億加幣。[PIPSC](https://ca.finance.yahoo.com/news/ten-years-phoenix-pipsc-warns-160000801.html)【轉述，工會說法】

**澳洲昆士蘭衛生廳薪資系統**（主承包商 IBM）。來源：[iTnews 報導 2013 年調查報告](https://www.itnews.com.au/news/ibm-should-never-have-been-appointed-finds-qld-payroll-inquiry-352362)【轉述，引用報告原句】
- 調查委員 Chesterman 結論：不該選 IBM 當主承包商；選商倉促、只看價格。
- 兩邊都有份：IBM 「做得很少去補救州政府的缺失」；州政府「花大筆公帑卻沒有紀律」；雙方「幾乎完全不願面對」早就看得出來的問題。
- KPMG 估總成本 12.5 億澳幣，其中未來五年修補 8.399 億。含長期營運，不是單純的建置費。
- IBM 員工取得競爭對手 Accenture 的資訊，報告認為足以排除 IBM 投標資格。

**MD 安德森癌症中心＋Watson**。來源：[Network World](https://www.networkworld.com/article/961254/texas-hospital-struggles-to-make-ibms-watson-cure-cancer.html)、[The Cancer Letter](https://cancerletter.com/the-cancer-letter/20170217_1)【轉述，引用德州大學系統稽核】
- 花掉 6,210 萬美元：付給 IBM 近 4,000 萬、PwC 逾 2,100 萬，幾乎都沒經董事會核准。
- 2012-06 簽約，延了 12 次；到 2016-09 沒有用在臨床，也沒在院外試辦。
- 醫院中途換了病歷系統，沒接上。
- 稽核只看採購，沒評斷 Watson 的科學效力；IBM 說試辦是成功的。
- 2022-06-30 Francisco Partners 買走 Watson Health 的資料與分析資產，成立 Merative；價格沒公布，媒體報導約 10 億美元。[公告](https://www.nasdaq.com/press-release/francisco-partners-completes-acquisition-of-ibms-healthcare-data-and-analytics-assets)【轉述】

**整體機率**：1,471 個 IT 專案，平均超支 27%；但每六個有一個是「黑天鵝」，平均超支 200%、時程超過近 70%。[Flyvbjerg 與 Budzier 2011](https://arxiv.org/abs/1304.0265)【原文摘要】。2022 年擴大到 5,392 個，超支分布是冪次律：多數小超支、少數大爆炸，可能的原因是元件互相牽連，一個壞了帶倒一串。[Flyvbjerg 等 2022](https://arxiv.org/abs/2210.01573)【原文摘要】

### 台灣這一格

**統一超商：查不到「靠 IBM 起家」，查得到的是日本。**
- 東京大學丸川知雄 1996-09-10 訪問統一超商的紀錄：「野村総合研究所を通じてPOSシステムを日本から吸収した」（透過野村總合研究所從日本引進 POS）。當時全台 1,268 店，POS 只裝了 500 店；先做電子訂貨（EOS）再做 POS，因為一開始商品沒有條碼。系統最早由公司內部處理，資料量變大後才交給外部資訊公司。[訪談紀錄](https://web.iss.u-tokyo.ac.jp/~marukawa/tongyi.htm)【原文，一手】
- EOS 是 1987 年和王安電腦合作開發；1995 年花 10 億元從日本導入 POS，徐重仁回憶董事會多有疑慮；1997 年再加圖像訂貨機 GOT。[2003 年報導轉載](http://m.linkshop.com/bbs/show.aspx?id=253352&from=web)【轉述】
- 1989-08 EOS 全台連線、1995-11 開始導入 POS、1997-01 導入 GOT、2003 年二代 POS。[屏東商業技術學院課程講義](http://www.ais.nptu.edu.tw/ais/1002%20materials/7-11SCM_20120502.pdf)【轉述】
- 金額和年份各家不同：遠見寫「1994 年斥資十億開發 POS」（[遠見](https://www.gvm.com.tw/article/5940)），講義寫 1996 年初期投資 12 億元，謝健南說 1994 年建構第一代（[科學人訪談](https://udn.com/news/story/6904/8847980)）。
- 1997 年集團成立統一資訊，後來兩大股東是統一超商和野村總合研究所，支援超商系統二十多年。[關鍵評論網](https://www.thenewslens.com/article/244919)【轉述，業配性質】；野村 2005 年入股【轉述，搜尋摘要：統一資訊官網歷史沿革】
- 結論：不能說 IBM 完全沒參與（總部主機、伺服器可能用過），但找不到任何紀錄支持「靠 IBM 起家」。
- 整理：從 EOS 到二代 POS 花了 16 年（1987–2003），一次加一塊。

**全聯：說法和金額各家不同。**
- 2014-05-13 簽約，五年藍圖；總經理蔡篤昌說資訊系統 15 年沒更新，對金額三緘其口。[中央社／大紀元](https://www.epochtimes.com/b5/14/5/13/n4154517.htm)【原文】
- 金額：簽約當時外界粗估「逾 1 億元」（[工商時報 2014-05-14](https://www.ctee.com.tw/news/20140514700069-439901)）【原文】；2017 年商周寫「五年得花費超過三十億元」（[商業周刊](https://www.businessweekly.com.tw/focus/blog/22200)）【原文】。差 30 倍，全聯沒公布過。30 億只能寫「商周報導」。
- 林敏雄簽約時對徐重仁說：「我想很久了，終於你幫我解決這個問題。」（工商時報，轉述自徐重仁）蔡篤昌：「只許成功、不許失敗」（[鉅亨網](https://news.cnyes.com/news/id/1025362)）【原文】
- 喊停：商周寫「執行不到一年，林敏雄即以『水土不服』為由擱置後續投資」；鏡週刊寫走了 17 個月喊停，並引林敏雄受訪：「IBM 與我們有些水土不服，還好沒有花很多錢就發現！」（[鏡週刊](https://www.mirrormedia.mg/story/20170704fin004)）【原文】。所以 30 億沒有花掉；實際花多少查不到。
- 2016-02 謝健南加入，負責物流和資訊系統（鏡週刊、[工商時報](https://www.ctee.com.tw/news/20160221700023-439901)）。之後先做門市網路、頻寬、備援，把生鮮從下單到到貨由兩天壓到十幾小時，再推 PX Pay（2019-05）。[科學人訪談](https://udn.com/news/story/6904/8847980)【原文，謝自己的說法】
- 謝健南：「IT 是用來服務業務的，不是高高在上的技術單位」，要用懂現場流程的人定需求。[CIO Taiwan](https://www.cio.com.tw/89704/)【原文】
- 目標：2017 年 1,000 店、2020 年營收 2,000 億。結果：2017 年 6 月約 900 店（[數位時代](https://www.bnext.com.tw/article/45147/pxmart-ceo-think-store-quality-is-more-important-than-quantity)）；2025 年營業額突破 2,200 億元、1,250 店（含併入大潤發，[經濟日報](https://money.udn.com/money/story/5612/9433606)）【原文】。停掉 IBM 沒擋住全聯長大，但不能反推停掉是對的。

### 對照表：誰把什麼留在自己手上（自己整理）

| 案子 | 誰定要什麼 | 怎麼上線 | 結果 |
|---|---|---|---|
| 美國航空 SABRE | 總裁親自推、出錢共同研發 | 多年開發後擴大 | 成 |
| 統一超商 | 自己的人＋日本流通業經驗 | EOS → POS（先 500 店）→ GOT → 二代 | 成 |
| 全聯 2014 | 總裁推、董事長喊停 | 五年藍圖 | 17 個月停 |
| 加拿大 Phoenix | 主管砍功能沒重算後果 | 取消試辦、照樣上線 | 敗 |
| 昆士蘭衛生廳 | 倉促選商、需求不清 | 有缺陷仍上線 | 敗 |
| MD 安德森 | 沒走正規採購與 IT 流程 | 延 12 次、沒進臨床 | 停 |

樣本是挑出來的六個案子，不是隨機抽樣，只能說「失敗的案子常見這幾個洞」，不能算成功率。

## 大家怎麼說（溫度計）

- 「沒有人因為買 IBM 被開除」：業界老話，查不到最早出處。對帳：昆士蘭調查報告就是在說買 IBM 出了事。
- 「統一超商靠 IBM 起家」：題目原本的說法，查不到。
- 「全聯被 IBM 坑了 30 億」：30 億是五年總預算的報導數字，案子提早停了。

## 反方

- IBM 該負責：昆士蘭報告直接寫不該選 IBM、還提到不當取得對手資訊。「都是客戶的錯」站不住。
- 幸運說：統一超商有日本 7-Eleven 的現成模式可以抄，全聯沒有。成功可能來自「有現成答案」，不一定是自己掌握需求。
- 包給一家也有理：客戶沒有能力自己兜幾百家供應商，這正是郭士納的論點，IBM 1993–2011 的服務營收成長也支持。

## 一年後可以對帳的點

| 要對的東西 | 現在的值 | 來源 | 對帳日 |
|---|---|---|---|
| IBM 顧問年營收 | 2025 年 210.55 億美元 | 年報 | 2027-02-28 |
| IBM 軟體占營收 | 2025 年 44.4% | 年報 | 2027-02-28 |

## 鉤子和標題方向

1. 買系統，最貴的那一格沒人能幫你填（要什麼）
2. IBM 賣了六十年的，是「出事找他就好」
3. 系統可以叫別人裝，要什麼得自己想清楚

## 跟已做內容怎麼區隔

- Q136（統一超商和全聯的經營，排隊）：徐重仁為什麼離開放那篇；這篇只講系統。
- Q255（資料庫）、Q256（個人電腦）：這篇結尾只預告。
- Q253（IBM 2027 預測）、ai-headcount-ledger：只連過去。
- app-cheap-second-shop-hard（Q69）：全聯小時達的背景可連。

## 還沒查到的

1. 統一超商總部是否用過 IBM 主機；查了統一資訊官網、IBM 客戶案例、新聞，沒有。
2. 全聯實際付給 IBM 多少、喊停的正式理由；全聯未上市，沒有揭露。
3. IBM 在台灣其他大案（銀行核心系統）的成敗，沒有公開調查報告可比。
4. 昆士蘭調查報告原檔打不開（昆士蘭議會網站 403），用 iTnews 引文。
5. 加拿大審計長原報告網址失效，用國會報告的引文。

## 自我檢查

- [x] A 級數字：IBM 年報
- [x] 反方：昆士蘭調查、郭士納
- [x] 台灣：統一超商、全聯
- [x] 對帳點
- [x] 重核三個數字：1993 淨損、2025 部門營收、Phoenix 30/111
- [x] C 級來源沒用在事實
