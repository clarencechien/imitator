# Q255 · IBM 自己發明了資料庫，為什麼是別人拿去發財？

- 題庫編號：Q255　類別：AI／企業（IBM 說書系列 2／3，前篇 Q137）
- 研究日期：2026-12-22（下文「查詢日」皆為此日）
- 驗證標記：**【原文】** 已開原始頁面或原始逐字稿核對；**【轉述】** 二手整理
- 結論：**建議做成報告**。題目前提有三處要改：（1）IBM 不是沒賺到，2001 年資料庫授權收入還跟 Oracle 打平；（2）SAP 出走的人做的是企業應用軟體，不是資料庫；（3）「Hadoop、HANA 都是同一群人」查不到支持。

## 要回答的一個問題

公司的資料存在資料庫裡，用 SQL 去問。這套東西是 IBM 的研究員想出來的，論文公開登出來。為什麼提到資料庫大家先想到 Oracle？

副問題：
1. IBM 到底想出了什麼？為什麼自己慢了？
2. Oracle 是抄 IBM 的嗎？
3. 原本只有 IBM 會的，後來怎麼變成大家都會：論文，還是人？
4. 「SAP、Oracle、Hadoop、HANA 都是同一群人」是真的嗎？
5. IBM 真的虧了嗎？

## 一段話答案

一般人的直覺：IBM 笨，發明了不賣，被 Oracle 撿走。資料說的不太一樣。IBM 的研究員在 1970 到 1976 年把想法和語法都登在公開論文上；Oracle 1979 年就出貨，IBM 自己的 SQL/DS 等到 1981 年、DB2 1983 年。可是 IBM 並沒有輸光：DB2 在大型主機上，IBM 的人說是「數十億美元的成功」；2001 年 IBM 的資料庫授權收入約 30 億美元，Oracle 約 28 億。IBM 讓出去的是另一塊：小機器、小預算、不同廠牌的電腦。它的資料庫是為了賣自己的大機器，Oracle 的資料庫是賣給所有人的機器。後來電腦變小、變便宜、變雜，長大的是 Oracle 那一塊。

主軸候選：**IBM 發明的東西沒有被偷走，它公開送出去了；讓出去的是「裝在別人機器上」的那個市場。**

## 數據

### A. 時間線：想法、論文、產品

| 時間 | 事情 | 來源 | 驗證 |
|---|---|---|---|
| 1970-06 | Codd（IBM）在 ACM 期刊發表關聯式模型論文 | CHM 2007 Early Years 逐字稿 | 【原文】 |
| 1973 起 | IBM San Jose 研究室 System R 計畫 | IBM 歷史頁 | 【原文】 |
| 1974-05 | Chamberlin、Boyce 發表 SEQUEL（SQL 前身）論文，24 頁 | SQL Reunion 1995 p.15 | 【原文】 |
| 約 1972–75 | 柏克萊 Ingres 起步；1975 年已能跑查詢 | SQL Reunion p.10–11 | 【原文】 |
| 1976-06 | System R 論文（ACM TODS）連語法規則都登出來 | SQL Reunion p.15–16 | 【原文】 |
| 1977 | Ellison、Miner、Oates 成立 Software Development Laboratories（後來的 Oracle） | Oracle 2007 年 30 週年年表 | 【原文】 |
| 1978–79 | System R 在幾個客戶處試用，「不是當作有支援的商業產品」 | System R 回顧論文 1981 | 【原文】 |
| 1979 | Oracle V2 出貨，第一個客戶是 CIA。沒有正式發行過 V1 | Oracle 年表；CHM Oracle 逐字稿（Ken Jacobs） | 【原文】 |
| 約 1981 | IBM SQL/DS 出貨 | CHM IBM 逐字稿（Don Haderle） | 【原文】 |
| 1983／1985 | DB2 有限供應／全面供應 | CHM IBM 逐字稿（Haderle） | 【原文】 |
| 1984 | Sybase 成立（Hoffman、Epstein，前 Britton Lee） | CHM Ingres/Sybase 逐字稿 | 【原文】 |
| 1986 | Oracle 上市（3 月） | Encyclopedia.com 公司史 | 【原文】 |
| 1988 | DB2 第 2 版：處理成本降到老產品 IMS 的 2 倍（剛出時約 6 倍） | CHM IBM 逐字稿（Haderle） | 【原文】 |

自己算的：1970 論文 → 1981 自家產品 11 年；Oracle 比 IBM 早約 2 年（1979 對 1981）。

一個互相矛盾的版本：IBM 歷史頁寫 Ellison 的公司「1977 年」做出第一個商用關聯式資料庫；Oracle 自己和當事人都寫 1979 年出貨。1977 是公司成立年。採 1979。

### B. IBM 為什麼慢

- **老產品太賺**：當時的主力是 IMS（階層式資料庫）。DB2 產品經理 Marilyn Bohl：主管 Jack Bertram 只有一個支援組織，不讓 DB2 搶 IMS 1.3 版的支援資源，「DB2 的推出被限制住，為的是保護 IMS 的客服人力」。【原文，CHM IBM p.17】
- **怕客戶停止升級**：Haderle：一宣布這種東西，「生意就會凍結」，IMS 客戶會等新的，不升級，所以行銷上一直把它講小。【原文，p.18】
- **做大機器的人看不到小機器**：Blasgen 說 IBM 就是以大機器為中心；他 1980 年左右在展覽會看到 Oracle 跑在「一條香菸大小」的 DEC 電腦上，嚇了一跳；System R 自己是在佔滿房間的 158 上開發的。【原文，p.15】
- **怕壞**：Haderle 轉述的標準是 MVS 上一倒就再也站不起來，所以不敢早推（p.17）；Lindsay 說 IBM 的態度是「沒有 bug 之前不能出貨」（CHM Oracle p.13）。同一時間 Oracle 的早期使用者，每天把資料匯出來備著，等資料庫壞了再匯回去（Bamford，SQL Reunion p.49）。【原文】
- **一場意外的掩護**：Bob Jolls 說，公司的注意力全放在要取代 IMS 的大計畫 Eagle，大家才沒空管 SQL/DS，讓它能用 System R 當底子出貨。【原文，SQL Reunion p.31】
- Bruce Lindsay 的總結（CHM IBM p.20）：「如果你的小孩終究要被吃掉，最好是自己吃」（意譯；原文 "if your children are going to be eaten, it's best to eat them yourself"）。

### C. Oracle 是抄的嗎：當事人怎麼說

- Oracle 自己的 30 週年年表：Ellison 例行翻閱 IBM 研發期刊時看到描述可運作原型的論文，拿給 Ampex 同事 Miner、Oates 看，發現沒有公司承諾商品化。【原文】
- SQL 共同發明人 Chamberlin：幾年後接到 Ellison 電話，他讀過那篇 1974 論文；想跟 System R 完全相容，連錯誤代碼都要一樣。主管 Frank King 回：「不行，那是 IBM 機密。」Putzolu 接話：「那是唯一機密的部分。」【原文，SQL Reunion p.15】
- 程式碼：Franco Putzolu（System R 成員，後來去 Tandem）：「看 Oracle 的程式碼，真的沒有 System R 的來源。」Blasgen：他們根本拿不到程式碼，而且時間是平行的。Bamford（IBM → Esvel → Oracle）：「IBM 發明了語言，但 Oracle 先出貨。」像是「有人手上有一篇描述語言的論文、有一台電腦，其他什麼都沒有」。【原文，p.49】
- 為什麼不申請專利：Blasgen 說當時軟體專利基本上是被禁止的（公司和最高法院）。【原文，p.16】
- 結論：抄的是公開的想法和語言，不是程式碼。
- 標準也是送出去的：美國國家標準的 SQL 委員會卡住時，IBM 的 Phil Shaw 把 IBM 寫好的規格交出去，委員會連缺點一起照收。【原文，p.52–53】
- IBM 的人後不後悔？兩派。Putzolu：「我後來覺得什麼都發表是個大錯。」Blasgen：不發表的話 IBM 自己會忽視它，SQL 就死了；他拿自己管過的 801（RISC 晶片）當對照：那個沒發表，結果更難推，等到 Sun 做起來 IBM 才醒。【原文，p.16】

### D. 人怎麼散出去

| 人 | IBM 時做什麼 | 後來去哪 | 來源 |
|---|---|---|---|
| Jim Gray | System R | 1980 年前後離開 → Tandem → DEC → 1995 Microsoft | SQL Reunion p.37；維基 |
| Franco Putzolu | System R、DB2 | 1981 年初 → Tandem；約 1984 年在 Esvel 三個月；離開 Esvel 時面試過 Oracle。1995 年聚會時的對話顯示他當時在 Oracle（被問 Baker「是不是你老闆」） | SQL Reunion p.37、45–46 |
| John Nauman | DB2 | 1981 年中 → Tandem，理由是「想去不用四年才出一個產品的地方」 | p.40 |
| Kapali Eswaran | System R | 創辦 Esvel（產品後來被 HP 買去做 ALLBASE） | p.45 |
| Roger Bamford | IBM | Esvel → 回 IBM → 1984 年 Oracle | p.48–49 |
| Don Slutz | System R | Esvel → Tandem（也面試過 Oracle；Ellison：「來這裡，會發財。」） | p.45–46 |
| Jerry Baker | DB2 | Oracle | CHM IBM p.18；SQL Reunion p.40 |
| Bob Jolls | SQL/DS | Tandem | p.37 |

注意：Putzolu 在 1995 年已在 Oracle 是從對話推論，寫「看起來當時已在 Oracle」，進去年份沒有。

第二個源頭：柏克萊 Ingres。Codd 本人會輪流去 IBM 和柏克萊（Jerry Held）。Ingres 以研究授權寄磁帶，收 75 或 150 美元，1978–79 年約 300 個使用者（Larry Rowe）。Ingres 的首席程式設計 Bob Epstein → Britton Lee → 1984 創 Sybase → 授權給 Microsoft 變成 SQL Server（Hoffman）。IBM 和柏克萊互相懷疑對方抄（Gray：「反過來也是」）。【原文，CHM Ingres/Sybase、SQL Reunion p.11–12】

順序：Oracle 1979 年出貨時，上表的人都還沒去 Oracle（最早的 Bamford 是 1984）。→ **先是論文，後是人。**

### E. 傳言對帳：「都是同一群人」

| 說法 | 查到什麼 | 判斷 | 來源 |
|---|---|---|---|
| SAP 是 IBM 不要的東西變的 | 1972 年五個在曼海姆的 IBM 工程師，手上的企業軟體專案被轉給別的單位，離職自己做。做的是財務、庫存、薪資這類應用軟體 | 對，但不是資料庫 | FundingUniverse 公司史【原文】；SAP 官網對本機 403 |
| Oracle 是 IBM 不要的東西變的 | 讀 IBM 公開論文做的，創辦人沒有證據在 IBM 做過資料庫。Ellison 待過 Amdahl（做 IBM 相容主機）、Ampex | 一半：想法是 IBM 的，人不是 | Oracle 年表、Encyclopedia.com【原文】 |
| Hadoop 同一群人 | Doug Cutting、Mike Cafarella 照 Google 的兩篇論文（2003 GFS、2004 MapReduce）做，從開源搜尋引擎 Nutch 分出來 | 不對；但劇本一樣（大公司發表論文，外面的人照著做） | 維基、MapReduce 論文【轉述／原文】 |
| HANA 同一群人 | SAP 自家的 TREX 搜尋引擎、MaxDB，加 2005 年買的 P*TIME（首爾大學車相均 Sang Kyun Cha 創的 Transact In Memory）。車相均是 HANA 首席架構師之一 | 不對；唯一連回 IBM 的是推動者 Hasso Plattner，他是當年五人之一 | 首爾大學教授頁【原文】、維基【轉述】 |

共同祖先是同一批論文，不是同一批人。

SAP 和 Oracle 的關係：SAP 的軟體要裝在別人的資料庫上。Oracle 主管 2015 年說超過三分之二的 SAP 客戶跑在 Oracle 資料庫上（Oracle 自己的說法，DBTA 報導【原文】）。R/3 起初的資料庫元件是 IBM DB2（FundingUniverse【原文】）。SAP 新一代 S/4HANA 只能跑在自家 HANA 上（維基【轉述】）。

### F. 錢：IBM 真的虧了嗎

Oracle 營收（百萬美元，會計年度 5 月底止，Encyclopedia.com【原文】）：1982 約 2.5；1983 超過 5；1985 約 23；1986 55.4；1987 超過 100；1989 584；1990 916（重編後，原報 970.8）；1991 超過 1,000、首次年度虧損 12.4；1992 1,180；1997 5,680。

IBM 這邊：DB2 單獨營收沒有公開。Haderle：「DB2 on MVS 是巨大的成功，數十億美元的成功」（沒說是單年還是累計）【原文，CHM IBM p.20】。

資料庫市占（Gartner，口徑不同，不能畫成一條線）：

| 年 | Oracle | IBM | Microsoft | AWS | 口徑 | 來源 |
|---|---|---|---|---|---|---|
| 2001 | 32.0% | 34.6% | 16.3% | — | 全部資料庫、新授權收入，市場 88 億美元 | ClickZ 引 Gartner Dataquest【原文】 |
| 2001 | 39.8% | 34.1% | — | — | 只算關聯式 | 同上 |
| 2007 | 48.9% | 21.9% | 16.6% | — | 關聯式，營收 | 歐盟執委會 Oracle/Sun 決定書引 Gartner【原文】 |
| 2021 | 20.6% | 5.6% | 24.0% | 23.9% | 全部資料庫含雲端，約 800 億美元 | Cloud Database Report 引 Gartner【原文】 |

2001 年 IBM 約 30 億美元授權收入裡，2.644 億來自剛買的 Informix；扣掉之後 Oracle 只多約 3,000 萬美元。Oracle 不同意這份統計的口徑（舊主機資料庫也算進去，對 IBM 有利）。
2021 年 Oracle 自己也掉到第三。2025 年排名（Gartner，Redgate 轉述）：AWS、Microsoft、Oracle、Google。

熱門度（DB-Engines 2026-12，量的是搜尋、討論、職缺，不是營收）【原文】：Oracle 1068.77（第 1）、MySQL 812.88、SQL Server 689.65、PostgreSQL 689.23、MongoDB 366.21、IBM Db2 101.18（第 9）。

自己算的：Oracle 分數是 Db2 的約 10.6 倍；2001→2021 IBM 份額 34.6% → 5.6%（口徑不同，只能說明方向）。

### G. IBM 讓出去的是哪一塊

- Ken Jacobs（Oracle 第 18 號員工，1981）：IBM 的文化是服務財星 500 大、關鍵任務；IBM 除了沒有 SQL 產品，還「留給我們」另一個新興市場：部門級使用者、沒那麼關鍵、預算小的人。【原文，CHM Oracle】
- Bamford：1984 年起押可移植性。硬體貴，軟體能在各家機器上跑，硬體就變成大路貨，客戶省下的硬體錢流到 Oracle。Tom Price：「錢從硬體廠轉到 Oracle。」【原文，SQL Reunion p.49】
- Jacobs（Oracle 年表）：「以前資料庫是跟硬體廠買的，Oracle 是最早一批能在不同硬體和作業系統上跑的。」【原文】
- Oracle 頭十年移植到約 80 種硬體（Encyclopedia.com【原文】）。
- 對照：SQL/DS 定價綁在 4300 系列主機賣幾台，機器賣不好，資料庫的經費就縮（Haderle，CHM IBM p.11–12）。【原文】

### 台灣這一格

- SAP 台灣 1997 年 6 月成立（iThome 1998-02-11 報導寫「去年六月在台灣成立」）【原文】。台灣企業裝 R/3 時，資料庫要另外選，多半是買 Oracle 等別家（這句沒有台灣數字，只能說「要另外選」）。
- Oracle 台灣：104 公司頁寫 1991 年設分公司，另一公司登記網站寫 1990 年 4 月；未核實，報告可不寫。
- 銀行還在 IBM 主機上：聯邦銀行把運作 30 年的系統現代化，2026 年還是找 IBM（CIO Taiwan【原文】）。說明 IBM 守住的那一塊在台灣也看得到。
- 台灣企業資料庫市占：沒找到公開統計。

## 大家怎麼說（溫度計）

1. 「資料庫、Hadoop、HANA 都是 IBM 出來的同一群專家」：見 E，不對，但源頭論文確實是 IBM 的。
2. 「Oracle 偷了 IBM 的 SQL」：想法是公開發表的，程式碼沒有。
3. 「IBM 發明了卻沒賺到」：2001 年還跟 Oracle 平手。

## 反方

- 會不會只是 Ellison 會賣？Bruce Scott（前三版共同作者）：「有很多別的資料庫被我們打敗，真的是 Larry。」Ingres 被認為技術較好、Oracle 行銷和業務較強（CHM Oracle）。Ingres 同樣能跨機器卻輸了，所以「跨機器」不是充分條件。
- Oracle 不是一路順：1990 年提早認列營收，重編財報，差點出事；1991 年首次年度虧損。
- 當事人回憶有倖存者和事後諸葛的問題：這些逐字稿是 1995、2007 年的回顧。
- 如果 IBM 早點推，是否會贏，不能驗證。

## 一年後可以對帳的點

| 要對的東西 | 現在的值 | 來源 | 對帳日 |
|---|---|---|---|
| DB-Engines Oracle 名次與分數 | 第 1，1068.77 | DB-Engines | 2027-12-22 |
| Gartner 資料庫營收前三 | AWS、Microsoft、Oracle（2025） | Redgate 轉述 | 2027-06-30 |

## 落到讀者身上

- 自己發明、教會別人不等於會賺到；要看賣給誰、綁著什麼賣。
- 可以連到現在：2017 年 Google 發表 Transformer 論文，後來 ChatGPT 是 OpenAI 做的。只當一句對照，不展開（未另查）。

## 鉤子和標題方向

1. 〈IBM 把配方登在期刊上，Oracle 照著煮〉
2. 〈IBM 發明的，賣給所有人的是 Oracle〉
3. 〈那通電話：能不能把錯誤代碼給我？〉

## 跟已做內容怎麼區隔

Q137 講 IBM 替企業裝系統；這篇講 IBM 發明的東西怎麼散出去。現在的 Oracle（AI 資料中心、2,630 億租賃）是 Q191，另寫，這篇只留一句。Postgres 的故事是 Q194，只提一句。

## 還沒查到的

- DB2 歷年營收；Miner 是否待過 IBM（來源不一致）；台灣企業資料庫市占；SAP 客戶跑在 Oracle 上的獨立統計；「IBM 1980 年代因為保護 IMS 少賺多少」沒有人算過。

## 來源網址

- SQL Reunion 1995：https://www.mcjones.org/System_R/SQL_Reunion_95/
- System R 回顧 1981：https://people.eecs.berkeley.edu/~brewer/cs262/SystemR.pdf
- CHM IBM：https://archive.computerhistory.org/resources/access/text/2013/05/102702563-05-01-acc.pdf
- CHM Oracle：https://archive.computerhistory.org/resources/access/text/2012/12/102746581-05-01-acc.pdf
- CHM Ingres/Sybase：https://archive.computerhistory.org/resources/access/text/2013/05/102702565-05-01-acc.pdf
- CHM Early Years：https://archive.computerhistory.org/resources/access/text/2013/05/102702562-05-01-acc.pdf
- Oracle 30 週年年表：https://www.oracle.com/us/corporate/profit/p27anniv-timeline-151918.pdf
- IBM 歷史頁：https://www.ibm.com/history/relational-database
- Encyclopedia.com Oracle：https://www.encyclopedia.com/social-sciences-and-law/economics-business-and-labor/businesses-and-occupations/oracle-corp
- FundingUniverse SAP：https://www.fundinguniverse.com/company-histories/sap-ag-history/
- ClickZ 2002：https://clickz.com/ibm-tops-oracle-in-database-market/76777/
- 歐盟執委會 M.5529：https://ec.europa.eu/competition/mergers/cases/decisions/m5529_20100121_20682_en.pdf
- Cloud Database Report：https://clouddb.substack.com/p/gartner-microsoft-1-in-database-revenue
- Redgate 2026：https://www.red-gate.com/simple-talk/databases/what-are-the-top-database-platforms-in-2026-a-look-at-the-latest-data/
- DB-Engines：https://db-engines.com/en/ranking
- 首爾大學車相均：https://gsds.snu.ac.kr/people-post/sang-kyun-cha/
- 維基 SAP HANA：https://en.wikipedia.org/wiki/SAP_HANA ；Hadoop：https://en.wikipedia.org/wiki/Apache_Hadoop
- MapReduce 論文：https://research.google.com/archive/mapreduce-osdi04.pdf
- DBTA 2015：https://www.dbta.com/Editorial/News-Flashes/Oracle-and-SAP-Move-Quickly-to-Certify-Database-12c-with-SAP-Products-for-Joint-Customers-103115.aspx
- 維基 Jim Gray：https://en.wikipedia.org/wiki/Jim_Gray_(computer_scientist)
- iThome 1998：https://www.ithome.com.tw/news/5215
- CIO Taiwan 聯邦銀行：https://www.cio.com.tw/111717/
