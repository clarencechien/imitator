# 審稿：Q255 · IBM 自己發明了資料庫，為什麼是別人拿去發財？（IBM 說書系列 2／3）

審稿日：2026-12-22

## 結論

**修改後可以。** 史料夠硬（兩場當事人座談的逐字稿、Oracle 自己的年表、Gartner 三個年份的市占），主線也清楚。要改的是三個地方的口氣：「IBM 讓出去的是別家機器和小機器」是當事人的解讀，不是帳上對得出來的事實；三個年份的市占口徑不同，不能連成一條線；Haderle 的「數十億美元」沒有說是一年還是累計。另外有五處引文的出處或細節要更正（見第 3 節）。

主軸定為：**IBM 發明的東西沒有被偷，是它自己登在期刊上的；自家大機器上的生意它守住了，留空的是「裝在別家機器、小機器上」的那一塊，後來長大的是那一塊。**（後半句是當事人支持的解讀。）

## 1. 立論夠了嗎

- **「想法和語法是公開給的，程式碼沒有外流」**：夠。System R 自己的人在 1995 年座談上說的（Putzolu、Blasgen、Bamford），加上 Oracle 30 週年年表自己的說法，兩邊對得上。要寫明這是 1995 和 2007 年的回憶。
- **「先是論文，後是人」**：夠，而且是這一篇對使用者第一個問題最乾淨的回答。稿中表列的八個人，最早進 Oracle 的是 Bamford（1984），Oracle 1979 年已經出貨。但書：這是「稿中查得到的人」，不是 Oracle 早期全體員工的清查；創辦人 Miner 有沒有待過 IBM，來源不一致，寫查不到。
- **「IBM 沒有輸光」**：夠。2001 年 Gartner Dataquest 的新授權收入，IBM 34.6%、Oracle 32.0%；扣掉剛買的 Informix，兩家只差約 3,000 萬美元。但這是含非關聯式舊產品的口徑，只算關聯式是 Oracle 39.8%、IBM 34.1%。兩個口徑都要給。
- **「IBM 留空的是別家機器和小機器」**：這是解讀。支持的人是 Jacobs（Oracle）、Bamford（IBM 出身、後來在 Oracle）、Haderle（IBM），都是事後回顧，而且 Oracle 的人講自己為什麼贏。報告要寫成「當事人的說法」，並把反例放進同一節：Ingres 最多時支援約 43 種平台，照樣輸了。可攜是必要條件之一，不是充分條件。
- **推論跳太快的地方**：
  1. 「後來電腦變小、變便宜、變雜，長大的是 Oracle 那一塊」。方向對，但稿中沒有任何一個數字量過「那一塊」多大。報告只寫當事人怎麼說，加上 Oracle 自己的營收（1982 到 1997 年從 250 萬到 56.8 億美元）。
  2. 「2001→2021 IBM 份額 34.6% → 5.6%」。稿子自己標了口徑不同，報告直接不算這個差，四個口徑分四格畫。
  3. Oracle 不同意 2001 年統計的理由，稿子寫「舊主機資料庫也算進去，對 IBM 有利」。ClickZ 原文寫的是 Oracle 另外發布一份「按實際使用量、不按營收」的調查。照原文改；「全部資料庫的口徑含 IMS 這類舊產品」是從兩個口徑的差推出來的，標推論。
- **證據等級**：Hadoop 和 HANA 兩列主要靠維基百科（HANA 的 P*TIME 另有首爾大學教授頁）。報告標「維基百科」，不寫成一手。SAP 官網這台機器開不了，SAP 創辦經過用的是 FundingUniverse 的公司史。「超過三分之二 SAP 客戶跑在 Oracle 上」是 Oracle 主管自己說的，沒有獨立統計。

## 2. 主軸

最強的一條線：**公開的（想法、語法、標準）、沒給的（程式碼、錯誤代碼）、守住的（自家大型主機）、留空的（別家和小機器）**。四格分清楚，使用者兩個問題都落在裡面：

- 「本事是不是 IBM 的人帶出去的」→ 先論文、後人。人走是 1980 年以後的事，去的多半是 Tandem，不是 Oracle。
- 「SAP、Oracle、Hadoop、HANA 是不是同一群專家」→ 不是。SAP 是人出走，做的是應用軟體；Oracle 是讀論文；Hadoop 是讀 Google 的論文；HANA 是 SAP 自家加收購。重複的是劇本，不是人。

砍或縮：Transformer 對照留一句；現在的 Oracle（AI 資料中心）留一句，另篇處理；Postgres 只在熱門度那張圖裡出現。Oracle 台灣分公司成立年（1990／1991 兩個說法，都沒核到）不寫進正文，放「查不到」。

## 3. 數字對嗎

| 數字 | 稿中寫法 | 查到的 | 來源 | 判定 |
|---|---|---|---|---|
| 要錯誤代碼的電話 | SQL Reunion p.15，King 回「IBM 機密」，Putzolu「唯一機密的部分」 | 原文相同（“No – those are IBM Confidential.”／“That was the only part that was confidential.”） | [1995 SQL Reunion](https://www.mcjones.org/System_R/SQL_Reunion_95/) | 對 |
| 香菸盒大小的機器 | CHM IBM p.15；System R 在 158 上；1980 年左右 | 兩個版本。2007 年（CHM IBM p.14–15）：1980 年前後、拉斯維加斯全國電腦會議、System R 在 158 上開發。1995 年（SQL Reunion p.50–51）：「大概 1979 或 1980」、像 SIGMOD 的會議、System R 多半跑在 168 上。原文是 carton of cigarettes，一整條菸，不是一包 | [CHM IBM](https://archive.computerhistory.org/resources/access/text/2013/05/102702563-05-01-acc.pdf)、SQL Reunion | 有出入：兩個版本並列，譯成「一條香菸」 |
| 「真的是 Larry」 | Bruce Scott，CHM Oracle | 這句在 Oracle 30 週年年表，不在 CHM 逐字稿 | [Oracle 年表](https://www.oracle.com/us/corporate/profit/p27anniv-timeline-151918.pdf) | 有出入：改出處 |
| 「Ingres 技術較好、Oracle 行銷較強」 | CHM Oracle | Jerry Held 說的，p.34（他先在 Ingres 那邊，後來進 Oracle） | [CHM Oracle](https://archive.computerhistory.org/resources/access/text/2012/12/102746581-05-01-acc.pdf) | 對，補說話的人 |
| 「沒有 bug 之前不能出貨」 | Lindsay 說 IBM 的態度 | 是 Lindsay 在 Oracle 那一場轉述 Haderle 的話（p.13） | 同上 | 對，寫成轉述 |
| DB2 成本是 IMS 的 6 倍→2 倍 | 1983 剛出約 6 倍，1988 第 2 版 2 倍 | 原文相同（p.11）；Haderle 沒說「成本」怎麼算 | CHM IBM | 對，補但書 |
| SQL/DS 定價綁 4300 | Haderle p.11–12 | 在 p.12。Haderle 說 4300 是「1980 年代中」推出的，跟一般記載（1979）不合，報告不寫年份 | CHM IBM | 對 |
| 2001 年市占 | IBM 34.6%、Oracle 32.0%、MS 16.3%；關聯式 Oracle 39.8%、IBM 34.1%；Informix 2.644 億；差 3,000 萬 | 相同；另有關聯式 Microsoft 14.4%、市場 88 億美元年增 1.4% | [ClickZ](https://clickz.com/ibm-tops-oracle-in-database-market/76777/) | 對（媒體引 Gartner） |
| 2007 年市占 | Oracle 48.9%、IBM 21.9%、MS 16.6% | 相同；同一段另列 IDC：43.5%、21.7%、19.5% | [歐盟執委會 M.5529](https://ec.europa.eu/competition/mergers/cases/decisions/m5529_20100121_20682_en.pdf) | 對 |
| 2021 年市占 | MS 24.0%、AWS 23.9%、Oracle 20.6%、IBM 5.6% | 相同；另有 Google 6.5%、市場近 800 億美元、雲端占 49% | [Cloud Database Report](https://clouddb.substack.com/p/gartner-microsoft-1-in-database-revenue) | 對（轉述 Gartner） |
| Oracle 營收 1982–1992 | 2.5、5、23、55.4、100+、584、916（原報 970.8）、1,000+、1,180 | Encyclopedia.com 相同 | [Encyclopedia.com](https://www.encyclopedia.com/social-sciences-and-law/economics-business-and-labor/businesses-and-occupations/oracle-corp) | 對（二手公司史） |
| Oracle 1997 年營收 | 5,680 | 10-K：56 億 8,433.6 萬美元。另補 1993–1996：15.03、20.01、29.67、42.23 億 | [Oracle 1997 會計年度 10-K](https://www.sec.gov/Archives/edgar/data/777676/0001012870-97-001543.txt) | 對，改用 10-K 的數字 |
| DB-Engines 2026-12 | Oracle 1068.77、MySQL 812.88、SQL Server 689.65、PostgreSQL 689.23、MongoDB 366.21、Db2 101.18（第 9） | 相同 | [DB-Engines](https://db-engines.com/en/ranking) | 對 |
| SAP 三分之二跑在 Oracle 上 | Oracle 主管 2015 | 2015-04-03，Oracle 副總裁 Sohan DeMel 原話 | [DBTA](https://www.dbta.com/Editorial/News-Flashes/Oracle-and-SAP-Move-Quickly-to-Certify-Database-12c-with-SAP-Products-for-Joint-Customers-103115.aspx) | 對，是 Oracle 自己的說法 |
| 聯邦銀行 | 運作 30 年的系統，2026 年找 IBM | 2026-05-29，文章分類是贊助內容；做法是把部分查詢從大型主機移到 IBM Power11 上的中台，主機留著記帳 | [CIO Taiwan](https://www.cio.com.tw/111717/) | 對，標贊助內容 |
| SAP 台灣 | 1997 年 6 月成立 | 相同；同篇另有「台灣目前約有三十多家廠商為 SAP 的用戶」含台積電 | [iThome 1998-02-11](https://www.ithome.com.tw/news/5215) | 對 |

**沒核到的**：SAP 官網（403）；DB2 歷年營收（IBM 沒公布過）；Haderle「數十億美元」是單年還是累計；Miner 是否待過 IBM；Oracle 台灣分公司成立年（104 擋自動瀏覽）；Gartner 2025 年排名只有 Redgate 轉述，沒有份額數字；Oracle 1991 會計年度營收的確切數字（公司史只寫「超過 10 億」）；Chamberlin 說 1974 年那篇論文 24 頁，逐字稿註腳的頁碼是 249–264（16 頁），報告不寫頁數；Hadoop、HANA 的沿革主要靠維基百科。

## 4. 反方與台灣連結

- 反方夠，而且要放大：（1）Ingres 也可攜，還是輸，所以「可攜」解釋不了全部；（2）Oracle 自己的人說贏在 Ellison；（3）這些都是贏家和當事人事後的回憶；（4）IBM 早點推會不會贏，沒辦法驗證；（5）Oracle 1990 年重編財報、1991 年首次年度虧損，不是一路順。
- 還有一條 IBM 內部的反方值得留：Putzolu 後悔「什麼都發表」，Blasgen 說不發表的話 IBM 自己會把它丟著，並拿沒發表的 801 當對照。
- 台灣這一格偏弱但站得住兩件：SAP 台灣 1997 年 6 月成立、1998 年初約三十多家客戶；聯邦銀行 2026 年還在大型主機上（贊助內容）。台灣企業資料庫市占查不到，直接寫查不到。

## 5. AI 味與 FOMO 檢查

- 「IBM 笨，發明了不賣，被 Oracle 撿走」保留當成被檢驗的直覺，不當結論。
- 「拿去發財」只在題目的問句裡用；標題改成答句。
- 「每一代都重演」是大話，手上只有資料庫和 Hadoop 兩個例子，改成「同一種劇本出現過不只一次」。
- Lindsay「小孩終究要被吃掉」那句很搶眼，只引一次，放在講 IMS 那一節，不當全篇結論。

## 6. 修改清單

1. 主軸後半句寫成當事人的解讀；Ingres 反例放進同一節。
2. 市占四個口徑分四格畫，圖和內文都不連線、不算跨年差。
3. Haderle「數十億美元」加但書；寫明 IBM 沒公布過 DB2 營收。
4. 香菸盒故事兩個版本並列；Bruce Scott、Held、Lindsay 三句改出處或說話的人。
5. 使用者兩個問題在頁 00 各給一句答案，再各自一節（頁 04、頁 05）。
6. Oracle 營收補 1993–1997（10-K），用對數刻度畫並寫明；1997 年用 10-K 的 56.84 億。
7. Hadoop、HANA 標維基百科；「三分之二」標 Oracle 自己說的；聯邦銀行標贊助內容。
8. Transformer、現在的 Oracle 各留一句。

## 報告實際改了什麼

- **標題**：〈IBM 沒被偷，配方是它自己公開的〉。稿子的三個候選都偏描述，這個是答句，沒有術語。
- **開場**：用要錯誤代碼那通電話（1995 年逐字稿 p.15），香菸盒的場面放頁 02 開頭。
- **降級**：「IBM 讓出去的是別家機器」整節標成當事人的解讀，h2 直接寫「解釋不了全部」；Ingres 約 43 種平台的反例（Ingres／Sybase 場逐字稿 p.13，稿子沒有的數字）放進同一節。
- **市占**：四個口徑各一格直排，每格旁邊寫範圍和算的東西；補了 2001 年關聯式的 Microsoft 14.4%、2021 年的 Google 6.5%、2007 年 IDC 的另一組估計。內文明寫不能把 34.6% 和 5.6% 接起來。
- **更正出處**：香菸盒故事兩個版本並列（158／168、兩個會議）；Bruce Scott 那句改標 Oracle 年表；「Ingres 技術較好」標 Jerry Held；「沒有 bug 不能出貨」寫成 Lindsay 轉述 Haderle；Putzolu、Baker 的頁碼從 p.39 改 p.40；Oracle 對 2001 年統計的反駁照 ClickZ 原文寫。
- **補的數字（都開過來源）**：Oracle 1993–1997 營收與淨利、「超過 85 種作業系統」（1997 會計年度 10-K）；SAP 台灣 1998 年初約三十多家用戶含台積電（iThome）；聯邦銀行的做法與「贊助內容」標示（CIO Taiwan）；PostgreSQL「用了 Ingres 的想法、沒用程式」（維基百科）；DB2 成本倍數出自 IBM 內部沒發表的比較（IBM 場 p.11）。
- **沒放進報告的稿中數字**：題號（137、191、194、255）、2,630（另一篇的題目）、2027（對帳日）、403（網站錯誤碼）、104（人力銀行頁，沒核到）、5,680（改用 10-K 的 5,684.3）。
- **圖**：9 張。時間線、給了／留著／空著、成本倍數、人的去向、三支家譜、市占四格、Oracle 營收（對數刻度）、兩種賣法、熱門度。每張把主要內容排在左邊約三分之二，手機上不用橫向捲動就看得到，右邊放補充說明。
- **各留一句**：Transformer 對照、現在的 Oracle。

## 自己多算的一層（報告裡標「自己算的」）

- 1970 論文 → 1981 年 IBM 第一個產品：11 年；Oracle 早約 2 年。
- Oracle 營收 1982→1997：250 萬 → 56.84 億美元，約 2,270 倍，15 年平均每年約 67%；1986（上市那年）→1997 約 103 倍。
- 2001 年：88 億 × 34.6% ≈ 30.4 億、× 32.0% ≈ 28.2 億，跟報導的「30 億」「28 億」對得上；扣掉 Informix 的 2.644 億，IBM 約 27.4 億。
- 2021 年前五名合計 80.6%（報導自己也寫 80.6%）。
- DB-Engines：Oracle 分數是 Db2 的約 10.6 倍。
- DB2 相對 IMS 的成本倍數五年從約 6 降到 2，降了三分之二。

## 一年後可以對帳的點（不進報告）

| 要對的東西 | 現在的值 | 來源 | 對帳日 |
|---|---|---|---|
| DB-Engines Oracle 名次與分數 | 第 1，1068.77 | DB-Engines | 2027-12-22 |
| DB-Engines PostgreSQL 與 SQL Server 的名次 | 第 4（689.23）對第 3（689.65），只差 0.42 | DB-Engines | 2027-12-22 |
| DB-Engines IBM Db2 名次 | 第 9，101.18 | DB-Engines | 2027-12-22 |
| Gartner 資料庫營收前四 | AWS、Microsoft、Oracle、Google（2025，Redgate 轉述） | Redgate | 2027-06-30 |
| SAP 客戶跑在 Oracle 上的比例有沒有獨立統計 | 只有 Oracle 2015 年自己說的「超過三分之二」 | DBTA | 2027-12-22 |

## 系列檢查

1. **配色和版型**：沿用第 1 篇（Q137 v1.1，還在等核可、未發佈）的全部設定：紙 hsl(20 40% 92%)、強調色 hsl(176 64% 21%)、Noto Serif TC 標題、IBM Plex Mono 欄位、切角數字磚、卡頭和 80 欄數字列、系列導覽的寫法。eyebrow 是「IBM 說書 · 第 2 篇」。因為是同系列，紙色和強調色跟最近三篇裡的 20°、28°、168° 相近是刻意的，CSS 的 RECENT 那行有寫。
2. **內文口徑**：第 1 篇講過的 1969 年拆開計價只用一句帶過（「第 1 篇講過」），年份照第 1 篇用 1969；大型主機照樣用一句白話解釋，沒有重講 System/360。這一篇沒有用到第 1 篇的財務數字，沒有口徑衝突。第 1 篇的結論沒有被這一篇推翻。
3. **要不要更新前文**：
   - 一定要改（上線時）：第 1 篇頁首和頁尾「這個系列」把「第 2 篇 資料庫（還沒發佈）」換成這一篇的標題和連結。這一篇頁首頁尾寫了第 1 篇的標題，沒有放連結（它還沒發佈）；兩篇上線時要互相補連結。如果這一篇比第 1 篇先上線，要把第 1 篇那一行改成「還沒發佈」。
   - 視情況改：沒有。第 1 篇頁 03「原本只有 IBM 包辦的事，拆開以後大家都能做」跟這一篇是同一條線的兩段，不衝突。
   - 這次沒有動第 1 篇的任何檔案。

## 2026-12-23 全系列重看（v1.1）
- 新增：Hadoop 作者受訪原話（Fortune 2014）、SAP 五人來自 IBM 的兩個旁證、P*TIME 來歷、2025 排名。
- 仍缺：SAP 官網（403）、Gartner 百分比、Miner 1963–77 經歷。

## 2026-12-23 第二輪獨立重查（詳見 IBM-series-recheck-2026-12-23.md）
- v1.2：System/38 補入；出走者 13 人、最早 1976；Oracle 排名時間。

## 2026-12-23 第三輪查核（詳見 IBM-series-recheck2-2026-12-23.md，附錄逐列）
- v1.3：System/38 舊說法清掉（SQL/DS 改為第一個用 SQL 的產品）；Oracle 2021 已第三；補 Ding，不報總數。

## 2026-12-23 讀者 補料
- v1.4：Gartner 2002 兩格圖、主機 Db2 現況、台積電職缺、SiView、換掉與當機反例。研究：Q255-siview-db2-research.md。
