# IBM 說書系列：獨立重查（2026-12-23）

對象：Q137 v1.5、Q255 v1.1、Q256 v1.1、Q136 v1.1。四篇報告都沒有改動。
做法：四篇轉成純文字讀完（含附錄），打開來源對原文，重算，再替每篇主論點找反證。
標示：「讀到原文」＝自己打開那一頁或那份 PDF，看到這句；「只看到摘要」＝只看到搜尋摘要。嚴重度分三級：要改、建議改、可補充。

最重要的幾件事：
1. Q256：「IBM 為什麼沒綁住微軟，只有一段未核實引述」不成立。學界有現成說法，而且 1980 年合約在法庭上放出來過。
2. Q256：「IBM 市占從八成掉到兩成」和當年的市調數字衝突，不能再當一張圖的主角。
3. Q136：生鮮 2020 年就轉盈，2021 年的報導已經寫了；「最慢 2026 年轉盈」是錯的。
4. Q137：昆士蘭的 8.399 億是抄錯的數字，也不是修補費；鳳凰的官方數字已經更新到約 51 億。
5. Q255：「IBM 沒做小機器上的資料庫」漏了 System/38 和 AS/400；「出走的 8 個人」漏算，1976 年就有人走。

---

# 一、Q137（IBM 怎麼賣系統）

## 要改

### 137-1 昆士蘭的成本：數字錯，性質也錯
- 位置：頁 05 內文、附錄「成本」列
- 報告原句：「會計師事務所 KPMG 估計總成本 12.5 億澳幣，其中 8.399 億是之後五年的修補費用。」附錄：「其中之後五年修補 8.399 億」
- 問題：調查報告原文是 8.369 億，而且是「營運」成本。8.399 億是 iTnews 當天的誤植。驗算：416.6＋836.9＝1,253.5，用 839.9 就加不起來。
- 來源：Queensland Health Payroll System Commission of Inquiry 報告，結論 7.1（PDF 第 211 頁）。讀到原文。https://documents.parliament.qld.gov.au/tableOffice/TabledPapers/2013/5413T2967.pdf
  > "The cost of operating the system has been estimated by KPMG to be $416.6M for the three years to 30 June 2012 and a further $836.9M for the five years ending 30 June 2017, a total of $1,253.5M."
- 建議改成：「會計師事務所 KPMG 估計，這套系統到 2012 年 6 月的三年要花 4.166 億澳幣，之後五年再花 8.369 億，合計 12.535 億。這是把系統維持運作的錢，不是單純的建置費。」附錄同步改。

### 137-2 「報告原檔沒有打開」已經不成立
- 位置：頁 05、頁 11、頁 08 表「調查報告（經媒體轉述）」、附錄
- 報告原句：「報告原檔這次沒有打開（州議會網站擋下），以下用 iTnews 當天的報導」
- 新發現：兩份原檔都打得開，都讀到原文。
  - 昆士蘭：上面那份州議會存檔 PDF，264 頁。
  - 加拿大審計長 2018 春季報告 1：https://publications.gc.ca/collections/collection_2018/bvg-oag/FA1-27-2018-1-1-eng.pdf（44 頁；入口 https://publications.gc.ca/site/eng/9.855364/publication.html）。審計長官網舊網址 404，要走這裡。
- 建議改成：「以下引自調查報告原文（州議會存檔）。」頁 11 對應那一條刪掉；表格「經媒體轉述」改成「調查報告原文」。

### 137-3 鳳凰的官方花費過時：圖、標題、內文都停在 2023 年底
- 位置：頁 05 圖的標題「後來花掉的錢官員說 35 億、工會說近 50 億」、圖、表、內文「政府這邊講過的數字是 35 億」、附錄
- 新發現：公共服務及採購部的 associate deputy minister Alex Benay 在 2025 年 6 月說約 51 億加幣。官員和工會的數字已經接近，「官員 35 億對工會近 50 億」這個對比不再成立。
- 來源：加拿大通訊社 2025-06-23，讀到原文。https://www.thecanadianpressnews.ca/politics/fixing-problems-with-phoenix-payroll-system-cost-taxpayers-5-1-billion-official/article_6d5c2997-e509-5bac-8b20-06fbd06051db.html
  > "Benay said taxpayers likely spent about $5.1 billion to process the backlog of Phoenix errors"
- 建議改成：圖題「為了守住 1.55 億加幣的預算砍功能，後來官員說大約花了 51 億」。內文：「2023 年底，官員在國會說累計投入 35 億加幣，裡面包含平常發薪水和維運。2025 年 6 月，負責這件事的官員 Alex Benay 說大約是 51 億。工會 2026 年 2 月說近 50 億。三個數字算的範圍不一定相同，但量級已經接近。」
- 註：35 億「含平常發薪」已對過 Western Standard 全文，原話 "it also includes maintaining the system to continue to pay public servants on a regular basis"，這部分沒寫錯。

## 建議改

### 137-4 「只看價格」說得太滿
- 報告原句：「選商的決定下得倉促、只看價格。」（頁 05；頁 08 表、頁 10、附錄同）
- 原文說價格是「主要因素」，並列了不該選 IBM 的三個理由：IBM 員工違反倫理、價格沒有被仔細檢查、州政府的顧問 Burns 介入評選（6.34，PDF 第 89 頁）。讀到原文，同 137-1 的 PDF。
  > "The principal factor in the choice of IBM was its price"（1.17）
  > "The only finding possible is that IBM should not have been appointed."（6.27、6.38）
- 建議改成：「選商下得倉促，價格是主要原因，而且那個低價沒有人仔細檢查。報告另外列了兩個理由：IBM 員工取得對手的資料、州政府請來的顧問介入了評選。」

### 137-5 昆士蘭那段長引文漏掉開頭，會讓責任看起來偏向 IBM
- 原文先點名州政府員工。讀到原文（1.8），同上 PDF。
  > "a failure of State employees in particular properly and diligently to discharge their responsibilities"
- 建議：引文前加一句：「同一段的開頭，報告先點名的是州政府自己的人沒有盡責。」

### 137-6 昆士蘭後來怎麼了：完全沒寫，而且對主軸有用
- 州政府 2013 年 12 月告 IBM，2015-12-07 州最高法院判 IBM 已被 2010 年的補充協議免除責任；州政府還要付 IBM 的訴訟費。2025-10 州政府解除對 IBM 十二年的禁令，薪資類案子再限制三年。
- 來源（都讀到原文）：判決 [2015] QSC 342 https://www.queenslandjudgments.com.au/caselaw/qsc/2015/342
  > "on the proper construction of the Supplemental Agreement… the applicant was released from the claims"
  訴訟費 https://www.itnews.com.au/news/qld-govt-ordered-to-pay-legal-costs-in-ibm-payroll-stoush-417752；解禁 https://www.itnews.com.au/news/qld-lifts-12-year-ban-on-ibm-after-125bn-payroll-failure-620939（這篇寫 2013 年敗訴，以判決書的 2015 年為準）。
- 建議加：「州政府後來告 IBM，2015 年輸了：2010 年雙方簽的補充協議，已經把 IBM 的責任免掉。IBM 被州政府列為拒絕往來十二年，2025 年才解除。」這也是「沒有人因為買 IBM 被開除」那一列的好例子：出事之後，合約怎麼簽決定誰付錢。

## 可補充
- 137-7（支持主軸）昆士蘭報告自己的總結，正好對上「要什麼、什麼時候上線、誰說了算」。都讀到原文，同上 PDF：
  > "the scoping of the system… was seriously deficient and remained highly unstable for the duration of the Project"（1.6a）
  > "The decision to Go Live ought not to have been made when it was. Any rational assessment would have deferred the Go Live"（6.48）
  另有：合約價 619.5 萬澳幣，最後付給 IBM 2,570 萬（7.1）；"front rank of failures in public administration in this country. It may be the worst."（2.15）
- 137-8（支持主軸）加拿大審計長原報告：主管沒有考慮去要更多錢，1.32：
  > "did not consider asking the Treasury Board for more money"
  1.33 砍掉或延後的功能超過 100 項；1.31 "these weaknesses were serious enough that the system should not have been implemented"。讀到原文。

## 反證檢查
- 「失敗在買的人，不在 IBM」：最強的反證是昆士蘭報告直接寫不該選 IBM、IBM 員工有倫理違規，也寫 IBM 對失敗「有部分責任」。報告有寫前者；補 137-4、137-5 後兩邊會更完整。
- 「IBM 案子出事不用負責」：法院 2015 年的判決支持「合約免責」，十二年禁令則是代價。兩邊都該有。

## 核對過沒問題（讀到原文）
- 鳳凰：1.55 億、3.1 億、2.74 億；984、111、30、81 項的 20%；2015-06 取消試辦；"They decided that rather than delaying Phoenix, there would be no pilot."；34＋67 個機關；494,500 件；5.2 億；每年省 7,000 萬；Gartner 2016-02-11；審計長與國會委員會兩句引文。
- 審計長 2026 年報告：換系統初估超過 42 億加幣、不含各機關轉換成本。
- 昆士蘭：約 50 名證人、近三個月。
- MD 安德森：近 4,000 萬、逾 2,100 萬、延 12 次、2016-09-01 停止支援；Cancer Letter 的 6,210 萬（只有付費牆前段）。
- SABRE：約 4,000 萬美元、每小時 7,500 筆、90 分鐘降到幾秒、1976、1996。System/360：50 億美元、頭一個月逾 1,000 台、五條產品線、1989 年過半營收。1956 年和解令引文。IndustryWeek 1999 郭士納引文。

## 再找一次仍查不到
- 第一代戶政系統的主機與廠商。試過：中英文搜尋五組（廠商名、民國年、試辦、採購得標、英文個案）；內政部委託研究兩份、內政部 2009 年分析報告、文山與和美戶政事務所沿革頁全文搜廠牌。只有年份，沒有廠牌。論壇上的說法不採用。國家圖書館論文、立法院公報和舊報紙沒有查。
- 1986 年《天下》「每兩部有一部是 IBM」的第二來源。中英文各試兩組，沒有台灣的數字。只能找到全球對照：Dataquest 1986 年估 IBM 占全球大型主機 70%、中型 45%（讀到原文，https://www.csmonitor.com/1986/1021/fblue-f.html ："IBM controls 70 percent of the world's mainframe market, 45 percent of mid-size systems, and 30 percent of personal computers, according to Dataquest"）。可以拿來當旁證，說明台灣「一半」不誇張。
- 沒有核：華頓書評引的郭士納兩句（網站擋下）；台灣各銀行主機的附錄逐列；IBM 與 Kyndryl 年報數字。

---

# 二、Q255（資料庫）

## 要改

### 255-1 「出走的 8 個人」漏算；「1980 年前後才走」不對
- 位置：頁 00 數字磚「0／8」、頁 00 內文、頁 04 標題與圖、頁 09 對帳表
- 報告原句：「人是 1980 年前後才走的，去的多半是另一家公司 Tandem。」「查得到的 IBM 人 1980 年前後才走」
- 新發現：報告引的同一份逐字稿還有其他有名字的人，最早的 1976 年底就走了。讀到原文 https://www.mcjones.org/System_R/SQL_Reunion_95/SRC-1997-018.pdf
  > "Paul McJones went to Xerox in late 1976."（p.37 註 63）
  > "Ron Revelle, who left in 1980, went off to Britton-Lee"（p.44–45）
  > "Jane Doughty, who eventually went to Sybase"（p.29）
  另有 Moshé Zloof（QBE 的作者，p.37，自己開公司，後來到 Ashton-Tate）、John Mortenson 和 Ignatius Ding（p.44–45，去 Esvel）。
- 影響：核心結論不變。這些人沒有一個 1979 年以前在 Oracle，最早進 Oracle 的仍是 1984 年的 Bamford。要改的是人數、時間，和「多半去 Tandem」（Esvel 也有五、六位）。
- 建議改成：數字磚「0 位：Oracle 1979 年出貨時，這一篇查得到的 IBM 出走者沒有一個在 Oracle。最早進去的一位是 1984 年。」內文：「有人 1976 年底就走了，去的是 Xerox；1980 年前後走得最多，去的是 Tandem 和一家叫 Esvel 的小公司。」圖上補一列「其他：Xerox、Britton-Lee、Sybase、自己開公司」。

### 255-2 「IBM 沒去做小機器上的資料庫」漏了 System/38 和 AS/400
- 位置：頁 00 圖「IBM 沒去做的：別家機器、小機器上的資料庫」、頁 07 標題與結論、頁 09、頁 10 反方
- 報告原句：「IBM 留空的是『裝在別家機器、小機器上』的資料庫」
- 問題：IBM 1978 年發表的中型機 System/38 本身就內建關聯式資料庫，比 SQL/DS 早；後繼的 AS/400 也是。這件事在報告引的 2007 年 IBM 場逐字稿裡就有。
- 來源（讀到原文）：
  2007 年 IBM 場 p.25–26 https://archive.computerhistory.org/resources/access/text/2013/05/102702563-05-01-acc.pdf
  > "It was also always called relational, whether or not it was."（Strickland）
  > "They sold 400,000 of those machines or more? Unbelievable."（Grad）
  IT Jungle 2023-10-02 https://www.itjungle.com/2023/10/02/40-years-of-db2-but-even-more-for-that-no-name-database-embedded-in-system-38/ ：System/38 的內建資料庫早於 SQL/DS，但當時沒有 Join。
- 建議改成：「IBM 留空的，是別家機器上的資料庫。小一點的機器它有做：1978 年發表的 System/38 就內建一套關聯式資料庫，後來的 AS/400 也是，一位主持人說賣了四十萬台以上。但那套資料庫跟著機器走，不單賣，也不裝在別家的機器上。」頁 10 反方補一條。頁 00「IBM 自家第一個同類產品」改「IBM 第一個用 SQL 的產品」，「隔了 11 年」同步加這個限定。

## 建議改

### 255-3 Oracle 排名掉下來的時間寫晚了；「四年沒有變過」引錯對象
- 報告原句：「2021 年以後營收排名落到第三」；「AWS、Microsoft、Oracle、Google，四年沒有變過」
- 來源（讀到原文）The Register 2026-04-21 https://www.theregister.com/software/2026/04/21/the-dbms-chart-that-shows-oracles-crown-is-slowly-slipping/5226401
  > "Oracle, the market leader until 2019"
  > "AWS, Microsoft, Oracle, Google Cloud Platform, and IBM have been the top five vendors — in that order — since 2022"
  Cloud Database Report 的原句是 "no change whatsoever among the top nine… over the past three years"，不是四年。
- 建議改成：「照 Gartner 的資料，Oracle 2019 年以前是營收第一，2022 年起排第三，前面是 AWS 和微軟；IBM 排第五。」

### 255-4 R/3 搭 DB2 那句，同一篇公司史後面還有一句沒用上，剛好補上「沒有 Oracle 以外的來源」
- 報告原句：「SAP 客戶有多少跑在 Oracle 上。只有 Oracle 主管 2015 年說的『超過三分之二』。」
- 來源（讀到原文）https://www.fundinguniverse.com/company-histories/sap-ag-history/
  > "Oracle's database product was the program most often used as R/3's database component--making SAP the largest value-added reseller of Oracle products"
- 建議改成：「另一個來源是第三方的公司史，寫 1990 年代 R/3 最常搭的是 Oracle，SAP 因此是 Oracle 最大的加值經銷商，但沒有給比例。」頁 05 寫「最初搭 DB2」時接上這一句，避免讀者以為後來也是 DB2。DB2 這個說法在 SAP 官網歷史頁沒有對到。

### 255-5 SAP 創辦經過有一手來源了
- SAP 官網歷史頁，讀到原文 https://www.sap.com/about/company/history/1972-1980.html
  > "Dietmar Hopp, Hasso Plattner, Claus Wellenreuther, Klaus Tschira, and Hans-Werner Hector left IBM and founded a company called Systemanalyse Programmentwicklung"
- 官網沒有寫「案子被 IBM 轉走」，所以這半句仍要標公司史的說法。頁 11「用的是第三方整理的公司史」可改成「離開 IBM 創業有 SAP 官網；案子被轉走只有第三方的公司史」。

### 255-6 Oracle 台灣分公司：有公司自己的說法
- 報告原句：「看到 1990 和 1991 兩種寫法，都沒有核到原始資料，這一篇不採用。」
- 讀到原文 https://www.cool3c.com/article/109432 （2016）：「甲骨文自1991年於台灣成立分公司，迄今已邁入第25個年頭」。公司登記資料沒有查到（查詢網站回 429）。
- 建議改成：「Oracle 自己 2016 年對外的說法是 1991 年成立台灣分公司；公司登記沒有核到。」

## 可補充
- 255-7 「Ellison 開公司」可寫成「Ellison、Miner、Oates 三個人」。2007 年 Oracle 場 p.9，讀到原文："Larry was not the first employee, actually. He was still working for Amdahl I think, when the company was founded."
- 255-8 如果有人問「Oracle 是不是第一個」：Honeywell 的 MRDS 1976 年就賣了。讀到原文 https://mcjones.org/System_R/mrds.html ："This is believed to be the first relational database management system offered by a major computer vendor"。報告沒有寫 Oracle 是第一，所以沒錯，加註會更穩。

## 反證檢查
- 「IBM 沒被偷，是公開的」：反證一是人才外流（255-1），補完人數後結論仍成立。反證二是柏克萊 Ingres 直接給程式碼，報告有寫。
- 「IBM 留空的是別家機器」：反證是 System/38、AS/400（255-2），報告沒處理。

## 核對過沒問題（讀到原文）
- 報告裡的英文引文全部逐字比對過，都在來源裡。1995 年 SQL 聚會 p.15、16、46、49、55；2007 年 IBM 場 p.11–12、17、18、20；2007 年 Oracle 場 p.13。
- 市占：2007 年 Gartner 48.9／21.9／16.6、IDC 43.5／21.7／19.5；2021 年各家與前五名 80.6%；ClickZ 2001。
- DBTA「超過三分之二」；Fortune 的 Cafarella 引文；iThome 1998；Oracle 年表與 1991 年虧損。
- DB-Engines 2026-12：Oracle 1068.77、MySQL 812.88、SQL Server 689.65、PostgreSQL 689.23、MongoDB 366.21、Db2 101.18 第 9，全部相符。

## 再找一次仍查不到
- Gartner 2024、2025 年各家百分比。Gartner 本站要驗證；The Register、TechTarget 等只有排名或總額。2024 年市場 1,197 億美元、成長 13.4%（只看到摘要）。
- Bob Miner 是否待過 IBM。維基百科、公司史、口述歷史都沒說他待過；1963–1977 只看到摘要提到 Informatics、Ampex 等。不能寫「沒有待過」。
- SAP 客戶用 Oracle 比例的獨立統計。
- 沒有核：Oracle 10-K 1997、Bruce Scott 那句、System R 回顧論文、CIO Taiwan 的銀行案例。

---

# 三、Q256（個人電腦）

## 要改

### 256-1 「合約原文沒有人看過／沒有公開過」不成立：1980 年合約在法庭上放出來過，條號也有
- 位置：頁 00（多處）、頁 02 標題與內文、頁 02 圖與表、頁 09、頁 11 第一條
- 報告原句：「1980 年那份合約的原文，沒有人公開過」；「這一格的合約沒有人看過」；「查過的來源也沒有一份引過條文」
- 新發現：Comes v. Microsoft（愛荷華州波克郡地方法院，CL82311）2006-12-12 開庭，微軟的律師把合約投影給陪審團看，並指出是第 8 條。逐字稿 Volume XVI，p.4228。讀到原文 http://www.edge-op.org/iowa/www.iowaconsumercase.org/VolumeXVI-December122006.txt （當年案件網站的鏡像）
  > "This is the original 1980 contract between IBM and Microsoft. And one of the things that Mr. Gates managed to do in this contract… was to license MS-DOS to IBM on a nonexclusive basis. It's Section 8 of the contract."
  > "Microsoft retained the right to license the same operating system to other manufacturers of personal computers."
- 要注意：這是微軟律師的陳述，不是條文全文；條文全文還是沒找到。但「非專屬」從此不是只有蓋茲一個人說。
- 建議改成：「合約全文沒有找到，但它上過法庭。2006 年愛荷華州的集體訴訟裡，微軟的律師把 1980 年的合約放給陪審團看，說第 8 條寫的是非專屬授權，微軟保有把同一套作業系統授權給別家的權利（法庭逐字稿）。」頁 00 和頁 11「沒有人看過」「沒有公開過」全部拿掉，改「全文沒有找到」。

### 256-2 「IBM 為什麼這樣簽，只有一段未核實的引述」不成立：有學術研究，而且指向反托拉斯
- 位置：頁 00、頁 02 標題／內文／圖／表、頁 09、頁 10 反方、頁 11 第二條
- 報告原句：「IBM 這邊為什麼這樣簽，只有一段沒辦法核實的引述」；「IBM 為什麼這樣簽、合約到底怎麼寫，沒有一手資料」
- 新發現：哥倫比亞大學 Tim Wu 的論文整理了這個問題，引兩份研究。IBM 當時正被美國司法部告（1969 年起，1982 年撤案），不想顯得在控制小供應商；另外也不想自己養那套程式。讀到原文，劍橋大學出版社，p.95–97 https://www.cambridge.org/core/services/aop-cambridge-core/content/view/939DB6031A7DFF9DBDDF4845855E01B2/9781108426633c3_81-100.pdf/tech-dominance-and-the-policeman-at-the-elbow.pdf
  > "it does not provide an explanation for everything. It fails to explain certain matters, like the crucial agreement to a nonexclusive license for Microsoft's PC-DOS (an exclusive contract would not have been slower)"
  > （引 Porac 1997, p.137）"Signing a nonexclusive contract with Microsoft that was clearly to Microsoft's benefit was one way of avoiding any future claim that IBM was dominating the personal computer market."
  > （引 Ferguson & Morris 1993）"because of the still-pending antitrust action, IBM was wary of owning operating system software for fear of suits from software writers"
  同頁另引《華爾街日報》：1980 年微軟提議讓 IBM 直接買斷作業系統，IBM 沒有要。
- 影響：這是主論點「最像失算」最強的反證，報告沒有處理。它不推翻「結果上是失去控制」，但「失算」要改成有理由的選擇，理由後來變得很貴。
- 建議改成：頁 02 標題「跟外面買是必要的；沒綁住微軟，有一個常被忽略的理由：IBM 正在打反托拉斯官司」。內文：「IBM 為什麼肯簽非專屬？趕時間解釋不了，簽專屬並不會比較慢。研究這份合約的學者給了兩個理由。第一，IBM 從 1969 年起被美國司法部告壟斷，1982 年才撤案，簽約那時官司還在打，它不想看起來在控制小公司。第二，IBM 自己養這類程式的經驗不好，不想接手。這是學者的解釋，不是 IBM 的公開說明。」頁 09「把金雞母送給比爾蓋茲」那列、頁 10 反方、頁 11 第二條同步改。

### 256-3 「市占從八成掉到兩成」和當年的市調數字衝突，不能單獨畫圖
- 位置：頁 03 圖「IBM 的市占十年從八成掉到兩成」、內文、頁 09、頁 11
- 報告原句：「1982 到 1983 年大約是 80%，十年後是 20%。中間每一年是多少，沒有資料。」
- 問題：兩端都跟當時的統計對不上，中間也不是沒有資料。Cortada 那句（IBM 官網引同一句）沒有講口徑。

| 年 | IBM 市占 | 口徑 | 來源 |
|---|---|---|---|
| 1982→1983 | 18%→26% | Future Computing，售價 1,000–10,000 美元的個人電腦 | Fortune 1984，讀到原文 https://www.fortune.com/article/apple-bites-back-fortune-1984 |
| 1985→1986 | 42.7%→35% | 220 億美元的個人電腦市場，機構沒寫 | 《基督教科學箴言報》1987-04-06，讀到原文 https://www.csmonitor.com/1987/0406/fibm.html |
| 1986 前後 | 35%→不到 29% | 占總銷售 | Time 1986，讀到原文 https://time.com/archive/6673722/ibm-its-not-easy-being-blue |
| 1986 | 30% | Dataquest | 《基督教科學箴言報》1986-10-21，讀到原文 https://www.csmonitor.com/1986/1021/fblue-f.html |
| 1991／1992／1993 | 16.3%／13.1%／13.6% | 全球，營收 | 維基百科整理的表，讀到表格；1992、1993 另見 Tech Monitor 引 Dataquest（只看到摘要）https://en.wikipedia.org/wiki/Market_share_of_personal_computer_vendors |
| 1993／1994／1995 | 10.8%／8.2%／8.0% | 全球，台數 | 同上 |

  另外，Ars Technica 整理的歷年銷量寫，整個 IBM PC 規格（IBM 加所有相容機）到 1986 年底才第一次過半（讀到原文 https://arstechnica.com/features/2005/12/total-share/ ："By the end of 1986, the PC platform had, for the first time, passed the 50 percent market share mark."）。所以 1983 年 IBM 一家占全市場八成不可能。八成可能是指某個較窄的範圍，例如 IBM 規格的電腦，但 Cortada 沒有寫，這是推測。
- 建議改成：圖換成上表，標明口徑不同、不能連成一條線。標題：「IBM 的市占 1985 年前後最高，大約四成，1993 年剩一成多」。內文：「Cortada 和 IBM 官網寫 1982 到 1983 年約 80%、十年後約 20%，沒有交代怎麼算，跟當年市調公司的數字差很多。」頁 11「IBM 市占逐年的數字」那條改寫。

## 建議改

### 256-4 合約金額：8 萬美元是蓋茲的說法，Allen 書裡的數字不同
- 報告原句：「IBM 付的是固定費用，大約 8 萬美元」（多處，頁 05 還拿來對照 1998 年的 4.4 億）
- PCMag 引 Paul Allen 自傳，讀到原文（Allen 的書沒有讀到）https://www.pcmag.com/news/the-rise-of-dos-how-microsoft-got-the-ibm-pc-os-contract
  > "IBM agreed to pay Microsoft a total of $430,000, including $45,000 for what would end up being called DOS, $310,000 for the various 16-bit languages, and $75,000 for "adaptions, testing and consultation.""
  驗算：45＋310＋75＝430。
- 建議改成：「蓋茲說固定費用大約 8 萬美元，另有一些特別工作的錢。共同創辦人 Paul Allen 的書算得更細：整份合約 43 萬美元，其中作業系統 4.5 萬，程式語言 31 萬，改寫和測試 7.5 萬。兩個人的切法不同，都說沒有按台數抽成。」頁 05 的對照改用「幾萬到四十多萬美元」。

### 256-5 Jack Sams：另一段說法有書籍出處，可以取代那段「需要引用」
- PCMag 同一篇引 Paul Carroll《Big Blues》，讀到 PCMag 原文：
  > "The question was: Do you want to buy it or do you want me to buy it?" … "If we'd bought the software, we'd have just screwed it up."
- 維基百科那段「常被人告」的話，現在仍標「需要引用」，條目沒有給出處。PBS 逐字稿第 2 集裡 Sams 的話我全部看過，沒有這段，也沒有上面這段。
- 建議：頁 02 把維基那段拿掉或降成一句，改用：「IBM 負責軟體的 Jack Sams 後來對《華爾街日報》記者 Carroll 說，蓋茲問過他：你要買，還是我來買？IBM 選了讓微軟買。Sams 的理由是：『如果是我們買下那套軟體，只會把它搞砸。』（PCMag 引 Carroll 的書）」

### 256-6 Micro Channel 授權費：找到 IBM 自己的說法
- 報告原句：「IBM 自己的授權條件沒有看到」；「1988 年報導寫營收的 5%，維基百科寫 1%–5%」
- InfoWorld 1988-11-21 頭版，讀到原文（掃描檔）https://www.infania.net/misc1/ibmart/InfoWorld_1988_11_MCA_Licensing_and_EISA.pdf
  > "According to an IBM spokeswoman, this means that vendors building MCA machines would currently pay approximately 3 percent royalties for IBM patents held in basic PC and AT technology; this amount would likely increase to 5 percent — IBM's self-imposed fee "ceiling" — when PS/2-related patents are finally granted."
  > "Until patents are issued, no patent royalities will be collected"（Bill Lowe）
  《紐約時報》1988-04-24，讀到轉載全文 https://ardent-tool.com/docs/web/NYT_1988_04_Introducing_the_First_PS2_Clones.html ："between 1 percent and 5 percent of sales for patent and licensing rights; lawyers are still negotiating the exact numbers"。
  1988 年 1 月 Lowe 還說不授權（Microprocessor Report 回顧，讀到原文 https://www.cecs.uci.edu/~papers/mpr/MPR/19970825/111107.pdf ）："I have no intent to license the Micro Channel."
- 建議改成：「IBM 的立場變過。1988 年 1 月，主管 Bill Lowe 說不打算授權。4 月有廠商開始談，費率在營收的 1% 到 5% 之間。11 月，IBM 自己說目前大約 3%，等 PS/2 的專利核准以後最多 5%。那時對手已經宣布另推 EISA 了。」頁 11 那條刪掉。

### 256-7 1986 年蓋茲賣股：10% 那個說法現在有學術出處
- 報告寫 30%，並說「10%…只看到轉述，這裡不採用」。Wu 論文 p.97 引 Waldman（1998）寫 10%，並引 Carroll 書裡 Lowe 的話："IBM didn't want to be seen as dominating the PC market too thoroughly."（讀到 Wu 原文）
- 建議：保留 30%（蓋茲自己的書），加一句「另有學者的書寫 10%」。並補 Lowe 這句話，跟 256-2 是同一個理由。

## 可補充
- 256-8 1994 年虧損：Tech Monitor 轉述《華爾街日報》，IBM 個人電腦公司 1994 年在約 100 億美元營收上虧了約 10 億，其中約 6 億是庫存跌價。**只看到摘要**（網站對我回 403）https://techmonitor.ai/?p=144474 。頁 11「1981 到 1995 年的損益」可加註「報紙報導 1994 年虧約 10 億美元，IBM 沒有證實」，發佈前要有人讀到原文。
- 256-9 1984 年 IBM 個人電腦營收約 40 億美元（維基百科 IBM Personal Computer 條目，讀到，C 級）。可平衡「IBM 沒賺到錢」的印象：它賣得很好，只是沒留住。
- 256-10 台灣：宏碁 1988 年 4 月和 IBM 簽了專利授權；神通（Mitac）答應補付過去銷售額的 1%，之後付 1% 到 5%。**只看到摘要**，Tech Monitor https://techmonitor.ai/technology/acer_technologies_signs_patent_licence_agreement_with_ibm 。若讀到原文，頁 07 可多一個有費率的台灣例子，也說明 1989 年那次是版權，和專利授權是兩件事。

## 反證檢查
- 「IBM 沒留下非買不可的東西」：反證是反托拉斯壓力讓它不能留（256-2），沒處理。
- 「市占八成掉到兩成」：反證是當年的市調（256-3），沒處理。
- 「硬要獨家微軟也會簽」：Wu 論文註 50 提到相反的理論，專屬可能拖慢這個平台擴散，或讓 CP/M 翻身。報告的反方已有類似的話。

## 核對過沒問題（讀到原文）
- 法院事實認定第 46、115、116、118、125 段（2,500 個應用程式、10%、8 美元、4,000–4,800 萬、前 15 分鐘、3,100 萬）。
- PBS 第 2 集：蓋茲的 "IBM had no control over…our licensing to other people"、約 8 萬美元；Sams、Ballmer、Lowe 的經過；IBM 一度五成。報告的英文引文全部逐字比對相符。
- 電腦歷史博物館：1980 年 11 月簽約、1980-12 以 2.5 萬取得授權（授權合約本身簽在 1981-01-06）。
- 《基督教科學箴言報》1982-12-23（2.5 億、每股 40 美元、12%、上限 30%）、1988-09-22（5%、Dataquest 評語）。The Register 1999-03（1998 年虧約 10 億）。

## 再找一次仍查不到
- 1980 年合約全文。Comes 案鏡像站上的 23 份開庭逐字稿全部抓下搜尋，只有律師陳述；案件展示文件的主要鏡像打不開。Caldera、Seattle Computer 兩案沒找到引條文的文件。
- 宏碁 1989 年和解金額。中英文各兩組；施振榮口述歷史沒有講這件事的金額。《天下》寫 IBM 開價 3,000 萬美元（只看到摘要，網站回 403），沒有最後付多少。
- 1981–1993、1995 年 IBM 個人電腦損益。
- 沒有核：IBM 2004 年 12 月申報、1998 年年報的部門數字、聯想的利益率與市占、《西雅圖時報》1995、工研院頁面。

---

# 四、Q136（徐重仁到全聯）

## 要改

### 136-1 生鮮 2020 年就轉虧為盈，不是「最慢 2026 年」
- 位置：頁 06 圖（空心段拉到 2026）、表、內文「一直到 2026 年 6 月，林敏雄才說『生鮮賺錢了』」、頁 07「至少賠了十二年，2026 年董事長才說賺錢了」、頁 08、頁 09、頁 10 第五條、附錄
- 新發現：2021 年就有三篇報導寫 2020 年轉盈，其中一篇是董事長受訪。都讀到原文：
  - 數位時代 2021-05-14 https://www.bnext.com.tw/article/62862/px-mart-2021-goal
    >「去年因疫情大爆發，生鮮業務才有機會轉虧為盈，他提到，之前做乾貨也是做5到6年才打平」
  - 工商時報 2021-05-14 https://www.chinatimes.com/realtimenews/20210514000153-260511
    >「加上去年疫情宅經濟大幅提高民眾『自煮』意願，全聯生鮮不僅在去年轉虧為盈」
  - 中央社（風傳媒刊）2021-12-13 https://www.storm.mg/lifestyle/4097094
    >「全聯過去苦吞10年生鮮事業虧損，去年也終於迎來首次轉虧為盈」
- 和 2020-03 商周「尚未損益兩平」不衝突：那是疫情前寫的。鏡週刊 2026 年「虧損 20 年」的說法跟這三篇衝突，而且從 2008 年算到 2026 年也只有 18 年。
- 建議改成：頁 06「生鮮從 2008 年做起，賠了大約十二年。2020 年疫情，在家煮飯的人變多，才第一次轉虧為盈（林敏雄 2021 年 5 月受訪）。」頁 07「生鮮從 2008 年做起，賠了約十二年，2020 年才轉盈。」圖的實心段停在 2020 年並標「轉盈」，拿掉空心段。頁 10 第五條刪掉，標題「五件事查不到」改「四件事查不到」。

### 136-2 「停掉的只有資訊系統」要補一句：停的是 IBM 的合約，資訊系統後來花得更多
- 位置：頁 00 內文「停掉的只有和 IBM 合作的資訊系統」、圖、頁 08、頁 09
- 新發現：報告引的同一篇鏡週刊（2026-06-18）就寫了。讀到原文 https://www.mirrormedia.mg/story/20260618fin001
  >「全聯花了2年時間重整數位基礎系統，投資金額超過250億元，從收銀、物流、會員到庫存系統幾乎全部重建。」（副總經理林子文）
  > 林敏雄：「至今全支付虧了20億元。」
  商業周刊 2022 https://www.businessweekly.com.tw/focus/indep/6008386 ，讀到原文，林敏雄談全支付：「一年大概要虧5億元」。全支付的董事長也是林弘斌。
- 影響：反而加強主論點，第五筆的方向也留下來了，停的是做法和廠商。也多一個「賠錢的事交給自己人」的例子。
- 小心：「兩年 250 億」只有一人說，和今周刊 2020 年「三座物流園區十年 250 億」數字相同，可能有混淆。引用時要標出處，不要當定數。
- 建議改成：「停掉的是和 IBM 的那份合約。資訊系統本身沒有停：全聯後來自己重做，2026 年副總經理說投了超過 250 億元（鏡週刊，只有這一個來源）；行動支付公司『全支付』到 2026 年虧了 20 億元，董事長是林敏雄的長子。」

## 建議改

### 136-3 IBM 案什麼時候停：多一個更早的報導
- 自由時報 2016-02-15，讀到原文 https://ec.ltn.com.tw/article/paper/957912
  >「由於過去一年來IBM協助全聯建置資訊系統成效並不明顯」
  簽約當天總經理蔡篤昌「對合作案經費三緘其口」（中央社／大紀元 2014-05-13，讀到原文 https://www.epochtimes.com/b5/14/5/13/n4154517.htm ）。
- 用法：2016 年 2 月的報導寫的是「成效不明顯」，沒有寫已經喊停。停的時間仍只有鏡週刊（17 個月，推算約 2015 年 10 月）和商周（不到一年）兩種。頁 06 圖上「約 17 個月喊停」要標「鏡週刊的說法」。

### 136-4 物流「十年 250 億」和「五、六年 150 億」
- 兩個數字都有出處，沒寫錯。但 136-2 出現第三個「250 億」，附錄最好註明三者的範圍：2012–2017 逾 120 億（基礎建設）、五六年 150 億（2018 年說）、三座物流園區十年 250 億（今周刊）。

## 可補充
- 136-5 鏡週刊 2017-07-05 另有一種離開的說法：林敏雄投資徐重仁兒子的公司 iCHEF，徐重仁後來賣股。這是週刊調查加上不具名說法，不建議當結論；若提，只能寫「週刊另有一種說法，當事人沒有證實」。讀到原文 https://finance.ettoday.net/news/959143
- 136-6 2025 年 7 月徐重仁本人在臉書公開發文，自由時報說「淡出台灣流通業 8 年」，內容與全聯無關（讀到原文 https://ec.ltn.com.tw/article/breakingnews/5115091 ）。

## 反證檢查
- 「錢老闆繼續花，所以不是花錢的問題」：反證是展店和獲利受壓，報告頁 09 已並列。
- 「賠得最久的事由自己人主事」：反證是生鮮 2020 年轉盈後時間變短（136-1）；支持的新例子是全支付（136-2）。

## 核對過沒問題（讀到原文）
- 報告裡約 20 段中文引語逐字比對，全部在來源裡（林敏雄、徐重仁、蔡篤昌、謝健南、中央社、TVBS、鉅亨網轉載）。
- 知新聞 5.9 億、近 900 萬人次；自由時報去年虧 4,000 萬；經濟日報疫情期間自掏腰包逾五億，另寫園區許多公共建設也由他個人出資。
- 重算：760／700＝8.6%；850／760＝11.8%；1,010／850＝18.8%；1,088／1,010＝7.7%；700 到 1,010 三年平均 13.0%；850×2%＝17。都對。

## 再找一次仍查不到
- IBM 案實際付款、確切停止日。試過中文四組和 2014–2017 報導；商周當年那篇只看到摘要（寫「與內部 POS 系統無法整合」，原頁 404）。
- 全聯歷年獲利。只有 2015、2016 年的淨利率 2%；鏡週刊 2026 年仍引業內人士說「林董要求的利潤僅2％」。沒有年度金額。
- 徐重仁離開後具名談全聯的完整訪問。除了橘世代 2020-12 那一句，沒有找到新的。
- 傳藝園區 5.9 億的組成。打開的四篇同日報導都沒拆；5.9 億是基金會的說法，個人捐的逾 5 億是否在內沒有交代。

---

# 五、四篇之間要對齊的

| 事情 | 現況 | 建議 |
|---|---|---|
| 導覽列 | Q137、Q255 還寫第 2、3 篇「還沒發佈」，也沒列番外；Q256、Q136 都列了 | 一起上線前補連結和番外 |
| 謝健南 2016-02 | Q137「加入全聯，負責物流和資訊系統」；Q136「任執行長」 | 統一成「2016 年 2 月到任執行長，負責物流和資訊系統」 |
| 統一超商起點 | Q137：1980 年 2 月開第一批 14 家（訪談紀錄）；Q136：1979 年 14 家統一超級商店，1980 年 2 月第一家 7-ELEVEN | 不矛盾，但讀者會覺得矛盾。Q137 加半句「前一年先用統一超級商店的名字開」 |
| 統一超商虧損年數 | Q137 虧到 1986 年；Q136 連虧 7 年，另有 6 年說 | 一致，不用改 |
| 全聯資訊系統後續 | Q137 只寫到 PX Pay；Q136 說資訊系統停了 | 照 136-2 兩篇一起補 |
| IBM 被告壟斷 | Q137 有 1956 年和解令；Q256 沒提 1969–1982 年官司 | 照 256-2 補，可從第 3 篇連回第 1 篇 |
| Oracle 排名 | Q255 內「2021 年以後第三」和「四年沒變」口徑不同 | 照 255-3 統一 |
| IBM 案金額、17 個月／不到一年、2,200 億、1,250 家 | 兩篇一致 | 不用改 |

---

# 六、沒查完的

- 附錄沒有逐列核對。優先核的是標題、頁結論、圖上數字、引語和自己算的數字。
- Q137 台灣各機關與銀行主機、IBM 和 Kyndryl 年報數字；Q256 的 SEC 申報、聯想財報、工研院頁面：這一輪沒有重開，沿用前幾輪的核對。
- 打不開而換來源的網站：Tech Monitor、天下、Library Technology Guides（403），Tech Insider（410），華頓、Find a Grave（403），Gartner（驗證頁），公司登記查詢（429），Google Books（配額用完）。凡是只靠摘要的都已標明。
- 書本身都沒有讀到：Allen《Idea Man》、Carroll《Big Blues》、Porac 1997、Ferguson & Morris 1993，都是透過 PCMag 或 Wu 論文的引用。
