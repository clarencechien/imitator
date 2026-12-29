# Q255 補充研究：SiView、台積電與 DB2、主機資料庫、主機穩定度

查詢日 2026-12-23。給第二篇〈IBM 沒被偷，配方是它自己公開的〉用。
標記：【已讀】= 自己打開頁面讀過；【摘要】= 只看到搜尋摘要，沒有打開原文，不要直接寫進報告；【弱】= 有讀，但來源薄弱。

## 先看結論

| 作者的說法 | 結果 | 一句話 |
|---|---|---|
| 1. SiView 還很多廠在用 | 大致對 | 產品還在賣、2025 年 Rapidus 剛上線、格羅方德 2025 年證書上有。「很多」只有 IBM 出身的當事人講過「約半數 12 吋廠」，沒有第三方市占 |
| 2. 台積電仍用 DB2 | 對一半 | 台積電官網 2026 年 4、5 月兩則職缺寫明要管 DB2，但都在美國子公司，而且和 Oracle 並列。台灣廠區、工廠系統底下用不用 DB2，查不到 |
| 3. 主機上還是 DB2，不全是 Oracle | 對 | 主機上 Oracle 早已退出：10g R2 是最後一版。2002 年 Gartner 同一份統計，含主機 IBM 第一，只看 Unix 和 Windows 是 Oracle 第一 |
| 4. 主機穩到換不掉 | 對一半 | 穩有根據，但漂亮的數字是整套配置的設計目標。「換不掉」不成立，台新、澳洲聯邦銀行都換掉了；應該說「難換、貴、有風險」 |
| 5. 對主軸 | 支持，但要加「早年」 | 「IBM 輸給 Oracle」要改成「看哪一種機器」。同時「IBM 沒去做別家機器」只對 1980 年代成立，後來有做，沒追上 |

---

# A 逐條查證

## A1 SiView

**說法：** SiView 現在還是很多半導體廠在用。
**結果：大致對。** 還在賣、還在開發、還有新客戶。「很多」沒有獨立數字。

### 是什麼
晶圓廠的製造執行系統（MES），管每一批晶圓下一步去哪台機器、用哪個配方。IBM 產品頁現在仍掛著，名稱是 SiView Standard。它不是資料庫。

### 起源
- MONOist，2025-12-19 【已讀】 https://monoist.itmedia.co.jp/mn/articles/2512/19/news051.html
  「1980年代に滋賀県のIBM野洲工場で利用されていた自社向けソリューションを起源とする製造実行システム（MES）だ。約30年にわたり、国内外の半導体工場で導入実績を重ねてきた。」
- 北海道大學課程簡報，服部隆一郎（Rapidus；之前在日本 IBM 帶 SiView 開發），2024-05-14 【已讀】 https://ocw.hokudai.ac.jp/wp-content/uploads/2024/12/social-experience-workshop20240514.pdf
  「'96-'98 IBM SiView製品開発（開発リーダー）」。所以產品化是 1996 到 1998 年，前身是 1980 年代的自用系統。

### 和 POSEIDON 的關係
- RIETI 論文 06-J-043，中馬宏之，2006-05 【已讀】 https://www.rieti.go.jp/jp/publications/dp/06j043.pdf
  「IBM発 Open Object-oriented MES である SuperPoseidon（現 SiView）」
- J-STAGE，三宅賢治，2008 【已讀】 https://www.jstage.jst.go.jp/article/jasmin/2008f/0/2008f_0_73/_pdf 寫法相同。
- 結論：POSEIDON 是 IBM 較早的工廠系統，SuperPoseidon 後來改名 SiView。

### 誰在開發，有沒有賣掉
- 沒有查到賣掉或轉手。IBM 產品頁仍在 【已讀】 https://www.ibm.com/products/siview
- 日本 IBM 2025-07-22 在京都設 SiView Standard 開發據點。EE Times Japan，2025-07-08 【已讀】 https://eetimes.itmedia.co.jp/ee/articles/2507/08/news046.html
- IBM Research 頁（無日期）【已讀】 https://research.ibm.com/topics/intelligent-fab ："our industry leading Manufacturing Execution System, SiView"（IBM 自述）

### 客戶（只列有出處的）

| 客戶 | 證據時間 | 證據 | 強度 |
|---|---|---|---|
| Rapidus，北海道千歲 | 2025 | 上述 MONOist；IIM-1 試產線 2025-04 起運轉 | 強 |
| 格羅方德 | 2025-03-29 起，到 2028-03-28 | ISO/IEC 27001 證書，發證 BSI 【已讀】 https://gf.com/wp-content/uploads/2026/04/GlobalFoundries-ISO-IEC-27001-2022_2025-03-29.pdf 範圍寫 "customer information and intellectual property for SiView, PROMIS, Replica PROMIS and Historic Data Storage"。Malta、Dresden、Vermont 是 SiView；新加坡 SiView 和 PROMIS 都有 | 強，最硬 |
| 台積電 12 吋 | 2004、2021 | 見下 | 中 |
| 印度 Tata Electronics，Dholera | 2026 | 官方職缺 Senior SiView Engineer，現已補滿 https://careers.tataelectronics.com/job/Dholera-Senior-SiView-Engineer-GJ/56251544/ ；轉載 2026-12-19 【已讀】 https://freehire.me/jobs/senior-siview-engineer-careers-tataelectronics-com-ubm5aat2 要求 IBM SiView 經驗；同一則資料庫寫的是 Oracle | 中 |
| IBM 自家 East Fishkill 12 吋廠 | 2004 前後 | eWeek 【已讀】 https://www.eweek.com/networking/ibms-chip-plant-elevates-automation/ "overseen by SiView, a Linux-based control program"。這座廠後來已不屬於 IBM | 強，但舊 |
| AMD Dresden Fab 36 | 2000 年代 | 個人履歷頁 | 【弱】不要用 |
| 世界先進與恩智浦合資的 VSMC | 不明 | 職缺轉載 | 【摘要】不要用 |

**台積電和 SiView：**
- 專利 US20050192690A1，台積電 2004-02-26 申請，已放棄 【已讀，用擷取工具讀，沒有存全文，引用前再核一次逐字】 https://patents.google.com/patent/US20050192690A1/en "the Silicon View program called SiView, an off the shelf MES program by IBM"。用在 300mm 晶圓針測。
- AEI（日本電波新聞英文版），2021-09-24，報導台積電副總廖德堆在 SEMICON Taiwan 的演講 【已讀】 https://aei.dempa.net/archives/2627 "TSMC will combine its SIView and ASMView technologies to create SiView Plus"。
- 8 吋廠不是：上述 RIETI 論文寫台積電最初的 200mm 廠 1996 年裝的是新版 PROMIS。
- 能說的是「到 2021 年仍有公開證據」。2026 年仍在用的直接證據，查不到。
- 北海道大學簡報寫 2000 到 2002 年在新竹替「台湾T社」導入，是業界第一個 12 吋 SiView 案。原文沒有寫出公司名，不要替它補名字。

### 對手和市占
- 對手：PROMIS、WorkStream、FactoryWorks、FAB300，後來大多歸到應用材料旗下；另有 Siemens 的 Camstar、Critical Manufacturing。應材新竹職缺把這幾套並列（轉載，【已讀】），收購沿革只看到【摘要】。
- 市占：第三方百分比查不到。唯一的數字是上述服部簡報：「全世界の300mm半導体工場の約半数で導入・稼動している世界トップシェアの製品に成長」。講的人是這套產品的前開發負責人，要寫成「前開發負責人的說法」。
- 三星：查到的反而是 1995 年 200mm 廠用 FactoryWorks（RIETI 論文）。中芯、華力、長江存儲：查不到。

### SiView 底下是不是 DB2
**查不到。** 不能從「SiView 是 IBM 的」推到「所以底下是 DB2」。Tata 那則 SiView 職缺寫的資料庫是 Oracle。

## A2 台積電用 DB2

**說法：** 台積電仍在用 IBM 的 DB2。
**結果：對一半。** 有 2026 年的第一手證據，範圍比說法小。

| 日期 | 誰 | 原文 | 網址 |
|---|---|---|---|
| 2026-04-10 | TSMC Washington, LLC，Sr. IT Infrastructure Engineer | "with a strong focus on Oracle/DB2 databases"；"Administer-level proficiency in Oracle and DB2 database administration." 【已讀】 | https://careers.tsmc.com/en_US/careers/JobDetail/Sr-IT-Infrastructure-Engineer/19753 |
| 2026-05-04 | TSMC Arizona Corporation，光罩資料準備與系統管理工程師 | "Windows, Database (e.g., Oracle, DB2), VMWare and Docker/K8S server management" 【已讀】 | https://careers.tsmc.com/en_US/careers/JobDetail/Photomask-Data-Preparation-System-Administration-Engineer/19861 |

- 能說：台積電 2026 年仍在找會管 DB2 的人，兩則都在美國子公司，都和 Oracle 並列。第二則寫的是 "e.g."，只是舉例，比第一則弱。
- 不能說：「台積電的工廠系統跑在 DB2 上」「台積電以 DB2 為主」「台灣廠區用 DB2」。IBM 客戶案例、年報、演講都沒有查到具名說法。
- 職缺頁隨時會下架，要引用請先存一份。

## A3 主機上的資料庫還是 DB2

**說法：** 很多主機的資料庫還是 DB2，不全是 Oracle。
**結果：對，而且說得保守了。** 主機上 Oracle 本來就是少數，後來退出。

### 最關鍵的一組數字：同一份統計，換一種機器，第一名就換人
Gartner，2002 年，關聯式資料庫，新授權收入，市場 66 億美元。

- InternetNews，2003-05-21 【已讀】 https://www.internetnews.com/enterprise/study-relational-database-market-dips-7
  "IBM led the vendor pack with its DB2 database, which accounted for 36.2 percent of new license revenue for the RDBMS market in 2002 on the strength of its zSeries mainframe sales for DB2."
  "Oracle maintained its lead in the RDBMS market on the Unix and Windows server platforms, with a 43 percent share. IBM followed, with just over 24 percent."
- eWeek，2003 【已讀】 https://www.eweek.com/database/relational-database-sales-slide/
  "This is the first time IBM has overtaken goliath Oracle in the category of relational databases." 同文寫 Oracle 從 39.7% 掉到 33.9%，IBM 從 34% 升到 36.2%。
- RCPmag，2003-05-21 【已讀】 https://rcpmag.com/articles/2003/05/21/gartner-database-market-contracted-in-2002-sql-server-grew.aspx
  "Oracle still maintains its market share lead (43 percent) in the RDBMS market on Unix and Windows combined, because IBM's strength in mainframe database systems is no longer a factor."（這一句把原因直接講出來，最好用）
- InfoWorld 【已讀】 https://www.infoworld.com/article/2226570/worldwide-rdbms-revenue-drops.html 與 ESJ 2003-05-29 【已讀】 https://esj.com/articles/2003/05/29/database-market-shrinking.aspx 數字相同；ESJ 把這一格寫成 Windows、Unix、Linux 合計。

三個但書，要一起寫：
1. **Unix 不等於「別家機器」。** IBM 自己也賣 Unix 機器（AIX）。所以這一格是「主機和中型機以外」，IBM 真正裝在別家機器上的比例會比 24% 低，低多少查不到。
2. **IDC 同一年排法相反**：Oracle 39.4%、IBM 33.6%（ESJ 同一篇）。兩家算的東西不同。所以「2002 年 IBM 第一」要寫明是 Gartner 的新授權收入。
3. IBM 的數字含 Informix，2001 年買來的，它本來就賣在各家機器上。

### 後續年份（Gartner，新授權收入）

| 年 | IBM | Oracle | 補充 | 出處 |
|---|---|---|---|---|
| 2003 | 35.7% | 摘要寫 32.6%，eWeek 內文寫 33.4%，兩邊不合，不要用 | "IBM's growth was generated by its DB2 on the iSeries and zSeries platforms"；Unix 這一格 Oracle 57.4% | Gartner 新聞稿 2004-05-27 【已讀】 https://www.tmcnet.com/usubmit/2004/May/1044388.htm |
| 2004 | 34.1% | 33.7% | Gartner 說差距太小，分不出勝負；"Much of IBM's growth was generated by its DB2 on the zSeries platform"；Linux 這一格 Oracle 80.5%、Unix 55.9% | RCPmag 2005-05-25 【已讀】 https://rcpmag.com/articles/2005/05/25/gartner-reports-rdbms-market-growth-in-2004.aspx ；eWeek 【已讀】 https://www.eweek.com/database/ibm-oracle-race-for-database-dominance/ |
| 2005 | 22% | 48.6% | **口徑改成軟體總營收**，市場 138 億美元。不能和上面兩列接成一條線 | InternetNews 2006 【已讀】 https://www.internetnews.com/enterprise/compliance-open-source-drive-database-market/ |

### 其他佐證
- 歐盟執委會 M.5529 決定書，2010-01-21，第 197 段 【已讀】 https://ec.europa.eu/competition/mergers/cases/decisions/m5529_20100121_20682_en.pdf "With the exception of mainframe and other server systems where IBM's RDBMS are most prevalent"。同段 Oracle 2007 年 Unix 49.7%、Linux 66.5%、Windows 26.2%（IDC）。
- IT Jungle，2007-06-25 【已讀】 https://www.itjungle.com/2007/06/25/tfh062507-story08-2/ "Oracle is still the most popular database on Unix and Linux systems, Microsoft rules Windows, and IBM rules the mainframe."
- 現在的客戶（**IBM 自述**）：IBM 員工 2026 年在使用者大會的簡報 【已讀】 https://assets.noviams.com/novi-file-uploads/idug/AU/AU26/IDUG_AU26_A07_GOKSU.pdf "92 of the top 100 worldwide banks"、"10 out of 10 of the world's largest insurers"、"23 of the top 25 global retailers"。沒有說怎麼算。
- 第三方小調查：CM First，2022-06-01，問的是主機大會 SHARE 的與會者，可複選 【已讀】 https://cmfirstgroup.com/mainframe-software-and-database-survey-results/ "78% are using DB2, with IMS coming in at a distant second at 35.71%"。不是隨機樣本。
- 營收：Db2 for z/OS 單獨數字查不到。The Register 2026-04-21 【已讀】 https://www.theregister.com/software/2026/04/21/the-dbms-chart-that-shows-oracles-crown-is-slowly-slipping/5226401 IBM 整體排第五，2022 年起沒有變。

### Oracle 能不能在主機上跑
- 以前可以。LongEx Mainframe Quarterly，2009-08 【已讀】 https://longpelaexpertise.com.au/ezine/Oracle_zOS.php "it has been available since 1986"；"In January 2008, Oracle Database quietly said goodbye to z/OS."；"Oracle Database 10g R2 is the last release for z/OS"。
- Oracle 官方 10.2 for z/OS 文件存在 【已讀】 https://docs.oracle.com/cd/B19306_01/relnotes.102/b25389/toc.htm 。Oracle 自己的停售公告（note 461234.1）只看到【摘要】。
- 現在還能裝在同一種硬體的 Linux 上：IBM 支援頁 【已讀】 https://www.ibm.com/support/pages/node/6353973 。所以要寫「IBM 主機自己的作業系統 z/OS 上」，不要寫「主機上完全不能跑 Oracle」。

### 台灣
- 沒有查到任何一家銀行或機關公開寫明「核心用 Db2 for z/OS」。以下都是旁證。
- **兆豐銀行（最接近）**：111 年甄選簡章，2022-05-13 【已讀】 https://cdn.public.com.tw//WebFile/testfile/c357b810-20f9-4c8f-8e67-0d4572870da8.pdf 「大型主機程式設計人員」的面試加分條件有 COBOL、「DB2/SQL、VSAM 經驗」、CICS、ASSEMBLY，和「具 IBM 大型主機、AS400、Unix、Linux 系統操作經驗」。112 年簡章，2023-05-13 考試 【已讀】 https://cdn.public.com.tw/WebFile/testfile/c31305d4-6213-4089-b276-eb697c298a7e.pdf 同類項目也是加分。
- 主機還在、資料庫沒寫明：國泰世華，2024-03 底仍有 IBM 主機，iThome 2024-08-16 【已讀】 https://www.ithome.com.tw/news/164534 ；華南銀行 2024 年搬遷 IBM 主機，商周 IBM 贊助內容 【已讀】 https://www.businessweekly.com.tw/business/indep/1006517 。
- **反例**：玉山銀行 2012 年的主機資料庫是 IMS，不是 DB2，iThome 【已讀】 https://www.ithome.com.tw/news/76513 。中華郵政出國報告也寫 IMS 【摘要】。彰化銀行核心是優利主機，不能拿來當 DB2 的例子。

## A4 主機穩定到換不掉

**說法：** IBM 主機穩定性高到換不掉。
**結果：對一半。** 「穩」有根據但要講前提。「換不掉」不成立。

### 可用性數字從哪裡來

| 數字 | 一年停多久 | 誰說的 | 前提 |
|---|---|---|---|
| 99.999999%（八個 9） | 約 0.3 秒 | IBM 產品頁 【已讀】 https://www.ibm.com/products/z/resiliency | "designed to deliver"，是設計目標。註腳寫依據 IBM 內部資料的量測和推估，要三個站點、同步備援、整套軟體。不是買一台就有 |
| 99.9999999%（九個 9） | 約 0.03 秒 | ITIC 問卷 2023 【已讀】 https://itic-corp.com/itic-2023-reliability-survey-ibm-z-results/ | 企業自己填答，只算硬體本身造成的停機。這家公司自稱沒有拿廠商贊助。IBM 自己沒有說到九個 9 |

五個 9 是這類系統常見的行銷門檻，沒有找到可以當出處的原始文件，不列。

### 為什麼難換
- 舊程式多：Reuters 2017，Oman Observer 轉載 【已讀】 https://www.omanobserver.om/ampArticle/84157 "an estimated $3 trillion in daily commerce flows through COBOL systems"
- 向下相容：IBM 文件 【已讀，用擷取工具讀，沒有存全文，引用前再核一次逐字】 https://www.ibm.com/docs/en/linuxonibm/liaag/wehs/l0wehs00_overview.htm "The IBM Z family maintains full backward compatibility." 又寫是 1964 年 System/360 的直系後代。「五十多年後很多程式仍可不改就跑」這一句只看到【摘要】，而且是「很多」，不是全部。
- 還在用的大銀行：SiliconANGLE 2025-04-08 轉述 IBM 自述，全球前 50 大銀行裡有 45 家 【已讀】。IBM 另有 43 家的版本【摘要】，算法沒有公開。

### 換掉的，和換出事的
**換成功：**
- 澳洲聯邦銀行：iTnews 2026-02-24 【已讀】 https://www.itnews.com.au/news/how-cba-unlocked-90-percent-of-its-customer-and-transaction-data-623796 "completed its move off an on-premises SAP R/3 core running on IBM DB2 databases and mainframe infrastructure"，2025 年 10 月完成，搬到雲端的 S/4。**同時換掉大型主機和 IBM DB2，是最直接的反例。**（原文只寫 mainframe，沒寫廠牌）
- 台新銀行：iThome 2006-05-16 【已讀】 https://www.ithome.com.tw/tech/37185 臺灣第一家把核心系統換到開放架構的銀行，花了四年，自稱一年省一億元。

**換出事：**
- 台北富邦：2020 年 10 月從 IBM S/390 和 AS/400 換到開放式主機，上線後大塞車，金管會 2020-12-01 糾正。中央社 【已讀】 https://www.cna.com.tw/news/afe/202012010341.aspx ；原平台 iThome 【已讀】 https://www.ithome.com.tw/voice/140585 。最後還是換成了。
- 英國 TSB 2018：罰 4,865 萬英鎊、賠客戶 3,270 萬英鎊，FCA 2022-12-20 【已讀】 https://www.fca.org.uk/news/press-releases/tsb-fined-48m-operational-resilience-failings 。**只能當「換核心很難」的例子**：公開文件沒有寫舊平台是 IBM 主機。
- 台灣中途放棄換主機的具名案：查不到。

### 當機大事件，逐件看是不是主機的錯

| 事件 | 是不是 IBM 主機的錯 | 出處 |
|---|---|---|
| **丹麥 Danske Bank 2003-03** | **是 IBM 磁碟加 DB2 自己的錯。** 磁碟維修時斷電，之後連續碰到四個 DB2 沒人發現過的錯誤，一週才恢復。沒有掉資料 | 銀行新聞稿 2003-04-03 【已讀】 https://danskebank.com/news-and-insights/news-archive/press-releases/2003/pr03042003 "This first software error … had existed in all similar installations since 1997, without IBM's knowledge." |
| 新加坡星展 2010-07-05 | IBM 主機的儲存設備，IBM 人員維修時用了過時的程序，停約七小時。不是主機本體 | 新加坡金管局 2010-08-04 【已讀】 https://www.mas.gov.sg/news/media-releases/2010/mas-takes-supervisory-action-against-dbs-bank-ltd-for-breakdown-of-the-bank-mainframe-storage-area-network |
| 日本瑞穗 2021-02-28 | 不是。出事的定存系統是富士通做的，用富士通的資料庫。調查報告主要怪人的運用 | 日經 xTECH 【已讀】 https://xtech.nikkei.com/atcl/nxt/mag/nc/18/020800017/061700562/ |
| 英國 RBS 2012 | 跑在主機上，原因是批次排程軟體升級不相容；文件沒有寫是 IBM | 英國 PRA 2014-11-20 【已讀】 https://www.bankofengland.co.uk/-/media/boe/files/prudential-regulation/enforcement-notice/en201114.pdf |

## A5 對第二篇主軸是支持還是挑戰

**支持為主，加一個時間上的修正。**

支持：
1. 主軸說「IBM 守住自家機器，Oracle 從別家機器長大」。原本頁 07 只有當事人回憶。Gartner 2002 年這一組是第一個能對到數字的外部證據：全部算進來 IBM 第一；只算 Unix 和 Windows，Oracle 43% 對 IBM 24%。
2. 反方向也成立：Oracle 1986 年就進了 IBM 主機，沒有做起來，後來退出。兩家在對方地盤都沒贏。

挑戰，要老實寫：
1. **「沒去做」只對早年成立。** 到 2001 年，IBM 在 Unix 上已有 24.7%（Information Age，2002-05 【已讀】 https://www.information-age.com/ibm-overtakes-oracle-in-database-market-in-2001-23239/ ，Oracle 63.3%；IBM 含剛買的 Informix）。2000 年是 14.4%（Computerworld 【已讀】 https://www.computerworld.com/article/1340438/oracle-widens-lead-in-database-market.html ）。IBM 後來有做，沒追上。
2. 這組數字是 2001、2002 年的，證明的是「結果長這樣」，不能證明「1980 年代因為 IBM 沒做，所以 Oracle 贏」。Ingres 那個反例仍然有效。
3. 有一則 2002 年報導說主機只占 IBM 資料庫營收約兩成，只看到【摘要】，TheStreet 原文打不開。若屬實，IBM 那時賺的錢不只來自主機。不要寫進報告，也不要寫「IBM 的資料庫錢主要來自主機」。

「IBM 輸給 Oracle」這個印象，建議改寫成：**「別家機器上，IBM 輸給 Oracle；自家機器上，是 Oracle 進來又走了。」**

---

# B 建議放進第二篇的內容（兩塊）

## 第一塊，最該放。放在頁 07「留空的那一塊」最後，「反例：Ingres 也能搬，還是輸了」之前

配 C 的圖。頁 07 開頭「這一頁沒有帳可以對」要一起改，見 D。

> **有一組數字對得上：換一種機器算，第一名就換人**
>
> 2002 年的統計剛好可以拿來對。研究機構 Gartner 算全世界關聯式資料庫一年的新授權收入，IBM 拿 36.2%，Oracle 拿 33.9%。IBM 第一。
>
> 同一份統計，只算 Unix 和 Windows 的機器，排名就倒過來。Oracle 拿 43%，IBM 只有 24% 多一點。當時的報導直接寫了原因：在這一格裡，IBM 在大型主機上的優勢派不上用場。
>
> Oracle 也試過反方向。它 1986 年就把資料庫搬上 IBM 的大型主機，後來退了出來。給 IBM 主機作業系統 z/OS 用的版本，10g R2 是最後一版。
>
> 所以「IBM 輸給 Oracle」要看是哪一種機器。在自家主機上，它守住了。在外面，它輸了。
>
> 有三件事要一起看。第一，IBM 不是一直沒做。後來它也把 DB2 賣到 Unix 和 Windows 上，只是沒有追上。第二，Unix 這一格也包含 IBM 自己的 Unix 機器，不全是別家的。第三，另一家機構 IDC 算法不同，同一年是 Oracle 39.4%、IBM 33.6%。

出處：RCPmag 2003-05-21、InternetNews 2003-05-21、ESJ 2003-05-29（IDC 數字）、LongEx 2009-08。

## 第二塊。放在頁 08「台灣這一格」裡，「IBM 守住的那一塊，在台灣也看得到」那一段之後

> **守住的那一塊，現在還有多大**
>
> IBM 自己說，全球前 100 大銀行有 92 家用主機版的 Db2。這是 IBM 2026 年簡報上的數字，沒有說怎麼算。台灣沒有公開統計，只看得到零星線索。兆豐銀行 2022 年招考大型主機的程式人員，DB2 經驗列在加分條件裡，IBM 大型主機的操作經驗也是。
>
> 台積電也還在找會管 DB2 的人。2026 年 4 月，它在美國華盛頓州的子公司開了一個職缺，要求能管理 Oracle 和 DB2，兩個並列。台灣的廠區用什麼，沒有公開資料。
>
> 晶圓廠裡還有另一套 IBM 的軟體，叫 SiView。它不是資料庫，是指揮每一批晶圓下一步去哪裡的系統。它的前身是 IBM 日本野洲工廠自己用的。日本的 Rapidus 2025 年開始運轉的新廠用它，格羅方德 2025 年的資安證書上也有它。
>
> 穩，不等於不會倒，也不等於換不掉。2003 年丹麥的 Danske Bank 因為磁碟維修斷電，連續碰上四個 DB2 的錯，花了一週才恢復。其中一個錯在同類系統裡藏了六年，IBM 也不知道。澳洲聯邦銀行則在 2025 年 10 月把跑在大型主機和 DB2 上的核心系統搬走了。

出處：IDUG 2026 IBM 簡報、兆豐 111 年簡章、台積電職缺 19753、MONOist 2025-12-19、格羅方德 ISO 證書、Danske Bank 2003-04-03、iTnews 2026-02-24。
「藏了六年」是自己算的，1997 到 2003 年。
如果版面太擠，先刪 SiView 那一段。它是 IBM 的工廠軟體，和資料庫主軸只有間接關係，也許更適合放 Q137 企業系統那一篇。

## 不放

| 內容 | 為什麼 |
|---|---|
| 「台積電用 SiView」 | 證據停在 2021 年，2026 年沒有直接證據。若作者堅持要寫，只能寫「2021 年台積電副總的公開演講還提到 SiView」 |
| SiView「約半數 12 吋廠」 | 只有前開發負責人自己的說法 |
| 八個 9、九個 9 | 前提太長，寫短了會誤導 |
| COBOL 每天 3 兆美元 | 是估計值，和主軸無關 |
| 瑞穗、RBS | 瑞穗不是 IBM 的系統，RBS 文件沒有寫 IBM |
| 星展 2010 | 是維修程序的錯，Danske 更貼近 DB2 |
| TSB | 公開文件沒寫舊平台是 IBM 主機 |
| 台北富邦、台新 | 真有其事，但講的是核心換平台，適合 Q137 |
| Gartner 2003、2004、2005 | 2002 年一組就夠；2005 年換了口徑，容易被誤接 |
| MES 對手沿革 | 離題 |

---

# C 可畫的圖

**圖題：** 同一年、同一份統計：全部算進來 IBM 第一，只算 Unix 和 Windows 是 Oracle 第一
**形式：** 左右兩格橫條，同一刻度 0 到 50%。IBM 用重點色，Oracle 次之，Microsoft 灰色。
**口徑：** Gartner，2002 年，關聯式資料庫，新授權收入。

| 格 | 市場 | IBM | Oracle | Microsoft | 出處 |
|---|---|---|---|---|---|
| 左：全部機器，含 IBM 主機和中型機 | 66 億美元 | 36.2% | 33.9% | 18.0% | RCPmag、InfoWorld、eWeek、ESJ，全部【已讀】 |
| 右：只算 Unix 和 Windows | 沒有查到金額 | 24% 多一點 | 43% | 沒有可用數字 | InternetNews、RCPmag、eWeek 【已讀】 |

- InternetNews 和 eWeek 有一處把 Oracle 寫成 33.8%，eWeek 同一篇後面又寫 33.9%。採 33.9%。
- 左格另有 NCR 2.7%。四家合計約 91%。
- 右格 Microsoft 22.8% 只看到【摘要】，不要畫，圖註寫「Microsoft 這一格沒有查到可靠數字」。
- 圖註要寫：Unix 含 IBM 自己的 Unix 機器；ESJ 說右格也含 Linux；IDC 同年是 Oracle 39.4%、IBM 33.6%；IBM 含 2001 年買來的 Informix。
- 和頁 06 的 2001 年兩格同一家機構，但不要接成趨勢線。頁 06 寫 2001 年 Oracle 39.8%、IBM 34.1%，一年後重編成 39.7%、33.9%，差一點點是正常修正。

備用數字，不進這張圖：

| 年 | 口徑 | 數字 | 出處 |
|---|---|---|---|
| 2000 | Gartner，Unix，新授權 | Oracle 66.2、IBM 14.4、Informix 6.7 | Computerworld 【已讀】 |
| 2001 | Gartner，Unix，新授權 | Oracle 63.3、IBM 24.7 | Information Age 【已讀】 |
| 2001 | Gartner，Windows，新授權 | Microsoft 39.9、Oracle 34（IBM 20.7 只看到摘要） | 同上 |
| 2004 | Gartner，Unix／Linux | Oracle 55.9／80.5（Linux 上 IBM 16.5） | RCPmag、eWeek 【已讀】 |
| 2007 | IDC，Oracle 一家 | Unix 49.7、Linux 66.5、Windows 26.2 | 歐盟決定書 【已讀】 |

---

# D 現有句子要改的

主軸不動。改的是「沒去做」的時間範圍，和多了一組可以對的數字。

| 頁 | 原句（逐字） | 新句 |
|---|---|---|
| 00 | 沒去做的，是裝在別家機器上的那一塊。 | 早年沒去做的，是裝在別家機器上的那一塊。 |
| 00 圖 | IBM 沒去做的 | IBM 早年沒去做的 |
| 06 | 能說的只有：2001 年 IBM 還在最前面，2021 年不在了；而 2021 年 Oracle 也不是第一了。 | 能說的只有：2001 年 IBM 還在最前面，2002 年只算關聯式它也排第一（Gartner，新授權收入），2021 年不在了；而 2021 年 Oracle 也不是第一了。 |
| 07 | 先講清楚：這一頁沒有帳可以對，靠的是兩邊當事人事後的說法。 | 先講清楚：1980 年代沒有帳可以對，靠的是兩邊當事人事後的說法；能對的數字要到 2002 年才有，放在這一頁後面。 |
| 07 圖 | 資料庫只裝在這上面 | 1980 年代只裝在這上面 |
| 07 | IBM 自己不做這一塊，Oracle 押了 IBM 的語言又押了可攜，再加上一個很會賣的人。 | IBM 早年自己不做這一塊，Oracle 押了 IBM 的語言又押了可攜，再加上一個很會賣的人。 |
| 07 結語 | 比較站得住的講法：照當事人的說法，IBM 的資料庫是為了賣自家機器，別家機器上的客戶它沒有去做，Oracle 從那裡長大；但同樣能搬的 Ingres 輸了，所以這只是原因之一。 | 比較站得住的講法：IBM 的資料庫是為了賣自家機器，別家機器上的客戶它早年沒有去做，後來去做了也沒追上，Oracle 從那裡長大；但同樣能搬的 Ingres 輸了，所以這只是原因之一。 |
| 08 結語 | 比較站得住的講法：Oracle 的名氣留到現在，營收第一已經換人；IBM 當年守住的大型主機，在台灣的銀行裡還在跑。 | 可以不改。放了第二塊的話，句尾加「，也有大銀行已經搬走」。 |
| 09 | IBM 在自家機器上賺到了；長得最快的那一塊它沒有去做 | IBM 在自家機器上賺到了；長得最快的那一塊它早年沒有去做，後來也沒追上 |
| 10 | IBM 沒有輸光。2001 年它還在最前面；說它「讓出去」，是拿後來的結果回頭看。 | IBM 沒有輸光。2001 年它還在最前面，2002 年只算關聯式也排第一；說它「讓出去」，是拿後來的結果回頭看。 |

頁 09 可考慮加一列（非必要）：常聽到的說法「IBM 輸給 Oracle」；查到什麼「2002 年含主機 IBM 36.2%、Oracle 33.9%；只算 Unix 和 Windows，Oracle 43%、IBM 24%」；改成「別家機器上輸了，自家主機上守住了」。加了的話，頁 09 標題的「四句」要改成「五句」。

---

# E 查不到的

1. 台積電台灣總部、廠區或 MES 底下是不是 DB2。
2. SiView 底下固定用哪一種資料庫。
3. 台積電 2026 年還在用 SiView 的直接證據；最近一次公開證據是 2021 年。
4. SiView 的第三方市占、完整客戶名單。三星、中芯、華力、長江存儲用 SiView 的出處也查不到。
5. Db2 for z/OS 的單獨營收，和主機資料庫各家的市占百分比。
6. 台灣任何銀行或機關明文寫「核心用 Db2 for z/OS」。
7. IBM「92 家」「45 家」這些數字怎麼算出來的。
8. TSB 舊平台是不是 IBM 主機。
9. 台灣中途放棄換主機的具名案。
10. DB2 第一次裝到 HP、Sun 機器上的確切年份。只看到摘要，落在 1990 年代中期，報告裡寫「後來」就好。
11. 「主機占 IBM 資料庫營收約兩成」的原文。

打不開的網站：report.nat.gov.tw 不在允許網域，report.ndc.gov.tw 擋機器人，EE Times、EDN、TheStreet、Gartner 原稿的存檔也打不開。都換了來源，沒有繞過驗證。
