# Q325 番外二：各國 SI 轉包與 IBM 交付中心，查證筆記

查證日：2026-12-29。這是素材，不是報告。台灣本地由另一位研究員查，這裡不寫。

**標記**
- 【讀過】：打開來源、看到原文那一句。SEC 頁面和 CTSH 10-K 是用 WebFetch 讀的，由小模型摘句，要逐字引用請再對一次。
- 【轉述】：來源在轉述別人的話或報告。
- 【只看到摘要】：只看到搜尋結果摘要，沒打開原文。
- 【自己算的】：本筆記相除或相減。

---

## 先講結論

1. **「IBM 從下包轉向自有交付中心」有年報撐腰，但沒有「全部收回自己做」的證據。** 2005 年報說那一年把 1.8 萬多名員工移進全球交付中心；2009 年報把利潤率改善歸因於交付中心利用率提高、**下包支出減少**。但 2008 年報寫的是在「本地、全球、下包資源」之間取得平衡；2025 年報仍寫「可能納入下包服務」。
2. **CIC 不是轉捩點，是後段。** 印度大擴張在 2003–2007 年（約 9,000 → 74,000 人）；以「IBM Services Center」之名設在歐美二線城市是 2013 年起；後來才普遍叫 Client Innovation Center。能拿來說「自己包自己」的時間點是 2005 年前後，不是 CIC 掛牌那天。
3. **各國的規則差很多。** 日本由主管機關事後查違法，沒看到層數上限；韓國用法律對公共案設 50% 上限、原則禁止再下包；美國只對部分採購限制比例、另設同意與申報；英國靠縮小合約。共同的是「甲方只認得乙方，責任卻沿鏈條往下掉」這個問題，不是同一個結構。
4. **和台灣最像的對照是澳洲、德國、中國**：澳洲 IBM GSA（合資後 IBM 買回全部）、德國 BWI（合資後政府收回全部）、中國藍色快車（IBM 和鐵道部合資）。
5. **要改掉的說法**：藍色快車不是和長城合資；IBM 沒有「退出中國」；中國國內的研發撤離涉及 1,000 多人或 1,800 人，兩個數字要並列；外包鏈裡被夾掉的不一定是丙方，美國印第安納州是甲方把乙方 IBM 拿掉、直接找丙方。

---

## (a) 各國事實與來源

### A1. IBM 自己：下包 → 交付中心 → CIC

**員工和「補充人力」（年報原表，單位：人）**

| 年底 | IBM 及全資子公司 | 非全資子公司 | 補充人力 | 美國 | 印度 |
|---|---|---|---|---|---|
| 1998 | 291,067 | 21,704 | 36,900 | | |
| 2000 | 316,303 | 21,886 | 25,500 | | |
| 2003 | 319,273 | 18,189 | 17,695 | | 約 9,000【轉述，Redmondmag】 |
| 2005 | 329,373 | 12,377 | 24,595 | | 約 36,000（由 2006 年報增加 16,024 反推，52,000−16,024） |
| 2006 | 355,766 | 10,720 | 28,063 | 約 127,000 | 約 52,000 |
| 2007 | 386,558 | 11,769 | 28,642 | 121,000 | 約 74,000 |
| 2008 | 398,455 | 11,642 | 27,983 | 115,000 | 未單列；金磚四國合計約 113,000 |
| 2009 | 399,409 | 11,421 | 26,946 | 未在讀到的段落列出 | |
| 2010 | 426,751 | 9,334 | 27,784 | | |
| 2017 | | | | 外界估「遠低於 100,000」 | 130,000【轉述 NYT】 |
| 2020 | 345,900 | 10,500 | 18,900 | | |
| 2021 | 282,100（Kyndryl 分拆後） | 9,800 | 15,700 | | |
| 2025 | 264,300 | 8,700 | 13,800 | | |

來源【讀過】：IBM 年報 PDF，網址格式 `https://www.ibm.com/investor/att/pdf/IBM_Annual_Report_YYYY.pdf`（2000、2003–2010、2020、2021）；2025 年：https://www.sec.gov/Archives/edgar/data/51143/000005114326000027/ibmars2025.pdf

> 注意：「補充人力」定義是 "equivalent full-time employees hired under temporary, part-time and limited-term employment arrangements"，是短期、兼職、定期聘僱。**不是下包公司的人數**，不能當「IBM 用多少下包」來畫。IBM 沒有揭露下包人數。

**原文**
- 2005 年報【讀過】："Global delivery centers: The company shifted more than 18,000 employees into these in 2005."
- 2006 年報【讀過】："India experienced the largest growth, up 16,024 to approximately 52,000 employees at year end. The U.S. at approximately 127,000 employees, also increased modestly"
- 2007 年報【讀過】："The U.S. remained the largest country, with 121,000 employees"；"India experienced the largest growth, up 22,200 to approximately 74,000 employees at year end."
- 2008 年報【讀過】："The U.S. remained the largest country, with 115,000 employees"；金磚四國 "employment totals approximately 113,000"。同一份講 GBS："effective balancing of domestic, global and subcontracted resources"。
- 2009 年報，講 GBS 稅前利潤率【讀過】："driven primarily by improved delivery center utilization, **reduced subcontractor spending** and improved cost and expense management"。← 最關鍵的一句。
- 2025 年報會計政策【讀過】："The company may include subcontractor services or third-party vendor equipment or software in certain arrangements." 2020、2021 年報也有近似句。

**印度何時超過美國**
- 確定：2008 年底美國仍是最大國（年報）。2017 年 9 月紐約時報報導印度 130,000 人、多於任何國家。
- 所以交叉點在 2009–2017 年之間，**精確年份查不到**。IBM 2008 年之後在我讀到的年報段落不再列美國人數。
- 來源【讀過】轉載版 https://www.business-standard.com/article/current-affairs/ibm-has-more-employees-in-india-than-in-us-117092900019_1.html ："Today, the company employs 130,000 people in India — about one-third of its total work force, and more than in any other country."；美國 "well under 100,000 people ... down from 130,000 in 2007"。
- 打架：紐約時報說 2007 年美國 130,000，IBM 年報說 121,000。以年報為準。
- 2003 年約 9,000 人【讀過】https://redmondmag.com/articles/2007/03/01/ibms-india-hiring-binge-continues.aspx ："Three years earlier, IBM had just 9,000 people there"。

**併購補人**：2004 年 4 月宣布買印度 BPO 公司 Daksh【讀過】https://www.networkworld.com/article/2332025/ibm-acquires-indian-bpo-company-daksh.html 。該文說 IBM 原有 22 個業務轉型交付中心，班加羅爾子公司 9,000 人 "handle software development for IBM and its clients"。Daksh 人數兩說：約 6,000、約 5,000【只看到摘要】。

**CIC（Client Innovation Center）**
- 2013 年歐洲三個、2015 年英國一個【讀過，招募網站上的公司自介】https://magnet.me/en/company/ibm-services-center-groningen ："The IBM Services Centers, are **wholly owned subsidiaries of IBM**. In 2013, IBM opened 3 centers in Europe - France (Lille), Germany (Magdeburg) and Netherlands (Groningen). In January 2015, IBM opened its fourth centre in Leicester, UK."
- 格羅寧根 2013 年起從幾十人到幾百人【讀過】https://www.rug.nl/gdbc/blog/noo-bedrijf-uitgelicht-ibm-client-innovation-center-19-11-2018
- 2021 年 IBM 部落格：荷蘭 250 人，歐洲另有 16 個據點【只看到摘要；網頁現在打開只剩導覽文字】
- 美國：2013-03-27 路易斯安那州宣布 IBM 在巴頓魯治設 800 個職缺的 "IBM Services Center: Baton Rouge"，做應用開發、維護與系統整合，州政府給績效型補助【讀過】https://opportunitylouisiana.gov/news/ibm-announces-creation-of-800-job-technology-center-in-downtown-baton-rouge 。後來用工承諾一度違約、改約後勉強達標【只看到摘要，The Advocate】
- 印度：2022-10 第 11 個 CIC（布巴內斯瓦爾）【讀過】https://business-standard.com/article/companies/ibm-consulting-opens-its-eleventh-client-innovation-center-in-india-122101701243_1.html ；IBM 說設在大城市外是為了 "access to a broader talent pool"【讀過】https://in.newsroom.ibm.com/2022-03-17-IBM-Consulting-new-CICs
- 北美現況：美國 4 處（蘭辛、巴頓魯治、門羅、水牛城），加拿大 5 處（卡加利、哈利法克斯、蒙特婁、魁北克市、加蒂諾）。同一頁把它們稱為 "FutureNow Centers" 和 "cost-effective strategies"【讀過】https://www.ibm.com/careers/blog/discover-your-future-at-ibms-north-america-client-innovation-centers
- 薪水比 IBM 本體低：只找到匿名員工評論和立場鮮明的部落格 Techrights，**不建議當事實寫**。

**判斷：CIC 是不是「收回來自己做」？**
可以說「IBM 把交付工作集中到自己的低成本中心，同一時期年報說下包支出減少」。不能說「CIC 取代了下包」，沒有任何一份文件給出 CIC 接手多少下包工作。CIC 的法律形式在歐洲是全資子公司，所以「自己包自己」作為比喻說得通，作為財務事實查不到。

**IBM 用當地下包的實例**

| 國家 | 案子 | 誰是丙方 | 結果 |
|---|---|---|---|
| 美國 | 印第安納州福利系統，2006 起 10 年約 13 億美元 | ACS 等 | 2009-10 州政府解約，直接找 ACS 等下包 |
| 澳洲 | 2016 網路人口普查 | NextGen，再往下是 Vocus | 網站停擺，三方互推 |
| 日本 | 某地方銀行系統 | 仙台一家中型軟體公司 | 2006 年約 2.5 億日圓接案，追加約 3.5 億日圓遭拒，進入破產 |
| 中國 | 委外開發、在地化 | 文思（VanceInfo） | IBM 曾占其營收兩成以上 |
| 德國 | 聯邦國防軍 HERKULES | IBM 是少數股東，西門子主導 | 2016 年底政府收回 |

- **印第安納【讀過】** https://www.ibj.com/articles/10567-indiana-cancels-1-3b-welfare-contract ："Those companies now will work directly for FSSA"；州府發言人："**Basically, we're cutting out the middle man**"。這是整份筆記最好用的一句：甲方跳過乙方找丙方。2016 年州最高法院認定 IBM 重大違約【只看到摘要，判決頁 403】。
- **澳洲普查【讀過】** https://www.itnews.com.au/news/bitter-feud-between-partners-as-ibm-deflects-ecensus-blame-439752 ：NextGen 說曾建議換一組位址，"but this was rejected by IBM"。https://www.itnews.com.au/news/geoblocking-wasnt-enough-to-secure-census-macgibbon-440081 ：總理網安顧問說 "This was a failure to deliver on the contractual obligations IBM had, and a failure by the ABS to check that the contract had been properly delivered"。合約額約 1,000 萬澳幣【讀過】https://fortune.com/2016/11/24/ibm-australian-census-malcolm-turnbull/ 。IBM 賠償超過 3,000 萬澳幣【只看到摘要】。
- **仙台公司【讀過，單一來源、引「関係者」說法】** https://www.j-cast.com/2008/10/04028032.html ："IBMから06年7月に約2億5000万円で受注…約3億5000万円の追加費用の支払いを求めたが、「手のひらを返したように」（関係者）、IBMからこれを拒否されたという"。只有一方說法，寫的時候要標明。
- **文思【讀過】** https://www.sec.gov/Archives/edgar/data/0001417961/000119312508142229/d20f.htm ："Microsoft and IBM, our top two clients, each accounted for over 20% of our net revenues in 2005 and 2006."；兩家合計 57.8%、53.1%、34.6%（2005、2006、2007）。讀到的部分沒說它是替 IBM 的終端客戶做，所以只能說「IBM 是它的大客戶」，不能直接說「丙方」。

### A2. 日本：「ゼネコン型」多重下請

- 公正取引委員會 2022-06-29 公布《ソフトウェア業の下請取引等に関する実態調査報告書》，對象是資本額 3 億日圓以下的 21,000 家。**公取委網站對我回 403，原報告沒讀到**，以下為轉述：
  - 回答者中元請 40% 多、中間下請 38% 多、最終下請 21% 多；最終下請對最大客戶的依存度五成以上者約占五成【轉述，讀過】https://it-biz.jp/news-and-topics/4948.html 。精確值 40.4／38.2／21.3%【只看到摘要】。
  - 「感覺到有中抜き業者」：全體 25.9%、元請 18.5%、中間下請 29.2%、最終下請 33.5%（n=4,346）【轉述，讀過】https://qasica.com/column/tajuu-shitauke ；IT Leaders 也有 25.9% 和 33.5% https://it.impress.co.jp/articles/-/23838
  - 遇過買いたたき 15.7%、不當變更給付內容 14.2%、減額 13.5%【轉述，同上兩處】
  - 層數：有個人業者說自己是**第 6 層**；準委託契約中間最多夾 5 家；當初估 100、最後契約額剩 50 的例子【轉述，it-biz.jp】。這些是個案，**不是平均值**。
- 注意：中間下請和最終下請的比率是「回答者的位置」，不是「案子平均幾層」。
- **「下請法」已改名**：2026-01-01 起為「取適法」【讀過，轉述】同 qasica 頁。
- 野村總研（NRI）自己揭露的外包比率【讀過】：2025 年 3 月期外注實績 2,249.5 億日圓，占生產實績 47.4%（前期 47.5%）；"生産実績に占める外注実績の割合は約5割"。https://disclosure2dl.edinet-fsa.go.jp/searchdocument/pdf/S100VZKL.pdf 。這是我找到唯一公司自己申報的乙方外包比率，很適合畫圖。
- NTT Data【讀過】有價證券報告書說靠外部夥伴，把協力公司分三級認定（核心、商業、準會員夥伴）；讀到的部分沒有外注金額。https://disclosure2dl.edinet-fsa.go.jp/searchdocument/pdf/S100VWR9.pdf
- **日本 IBM 的子公司整併【讀過】** https://www.ibm.com/jp-ja/about/subsidiaries/isol ：IJDS 2020-07-01 由 ISC-J、ISOL、IBIT 三家合併，日本 IBM 100% 持股；2022-07-01 併入 CSOL、IGSCH；**2026-04-01 再併入地銀ソリューション・サービス、地銀ITソリューション**。發表時稱「數千人規模」https://it.impress.co.jp/articles/-/19819 。有百科網站把 2020 年合併寫成兩家，以公司沿革三家為準。
- NEC：這次沒查到要用的資料。

### A3. 韓國：財團內 SI ＋ 法律限制

- 財團內 SI：2025 年**單獨**報表，三星 SDS 營收 5 兆 4,646 億韓元，關係企業占 84.17%；LG CNS 5 兆 4,493 億，占 57.34%（前一年 65.50%）【讀過，CEO Score 整理】https://m.ceoscoredaily.com/page/view/2026062316245296286 。韓國的乙方多半就是甲方的兄弟公司，和日本、美國不同。
- SK C&C：2025 年數字查不到。
- 大企業參與公共軟體案：現行法對大企業依金額限制，對「相互出資限制企業集團」所屬公司原則上全部禁止【讀過】https://opinion.lawmaking.go.kr/gcom/nsmLmSts/out/2219069/detailRP （2026-05-27 提出的修正案，提案理由摘要寫明現行制度）。
- 放寬還沒過：2024-01 政府提議 700 億韓元以上開放；到 2026-07 國會有 4 個法案待審【讀過】https://m.ddaily.co.kr/page/view/2026072414372745250 。2026-07 之後的進展沒查到。
- 下包上限：2014-12-09 國會通過，公共軟體案下包限 50%、再下包原則禁止【讀過】https://m.etnews.com/20141209001496 。2015-12-31 施行【讀過】https://www.inews24.com/view/914241
- **IBM、HP 反對這條**【讀過，同上 inews24】2015-08 報導，標題即「'하도급' SW산업진흥법 개정안에 IBM-HP 등 반발」；理由是外商靠在地合作夥伴賣進公家機關，一律限制會打壞通路。這條直接對上本題。
- 提案議員說 SI 下包比重超過 60%、三層以上不少見、第三層工資不到標準單價七成【讀過；是議員主張，非官方統計】https://www.inews24.com/view/774826

### A4. 中國

- **藍色快車：投稿的「和長城合資」不成立。** 藍色快車是 IBM 和**鐵道部**合資：
  - "蓝色快车是IBM和铁道部的合资公司"（公司負責人說法，2006）【讀過】https://finance.sina.com.cn/roll/20060913/0813922024.shtml
  - 1996 年成立【讀過，公司自介轉載】https://www.baijing.cn/m/people/33138 ；IBM 49%、鐵道部 51%【只看到摘要，單一非官方來源】
  - 長春藍快是 IBM 中國 51%、北京華鐵弘達合資【讀過，法院調查轉述】http://tech.sina.com.cn/it/m/2003-01-09/1006160264.shtml?from=wap 。股比和總部那筆不同，不要混用。
  - 做的是售後維修，不是 SI。
- **和長城合資的是製造**：長城國際 IIPC，1994 年初成立，IBM 70%、長城電腦 30%（2000 年報導）【讀過】https://finance.sina.com.cn/2000-10-20/17771.html ；後續伺服器廠 ISTC，IBM 80%、長城 20%【讀過】https://www.eweek.com/networking/ibm-forms-server-joint-venture-with-chinas-great-wall-computer 。eWeek 說 IIPC 也是 80/20，和 2000 年的 70/30 不同，可能中間變動過，未查明。
- 浪潮商用機器：2017-09 公告，浪潮 51%（5.1 億人民幣）、IBM 49%（4.9 億），做 POWER 伺服器【讀過，券商報告轉述公告】https://pdf.dfcfw.com/pdf/H3_AP201709120877931926_1.pdf 。IBM 從控股變少數，方向和台灣相近。
- 去 IOE【讀過】：阿里 2009–2013 年推動；2013-05-17 最後一台 IBM 小型機在支付寶下線 https://www.tmtpost.com/499712.html 。2014-05-27「中國政府呼籲銀行棄用 IBM 伺服器」的新聞被熱炒 https://www.tmtpost.com/499672.html ，這是報導，沒找到中國官方文件。去 IOE 打的是硬體，不是 IBM 的顧問服務。
- **2024 年研發關閉**
  - 8 月 26 日通知。IBM 對第一財經的聲明："IBM会根据需要调整运营，为客户提供最佳服务，这些变化不会影响我们为大中华区客户提供支持的能力。"【讀過，RFA 轉述】https://www.rfa.org/mandarin/yataibaodao/jingmao/ql-ibm-cut-1000-jobs-china-08262024012600.html
  - 內部說法：副總裁 Hergenrother 說中國基礎設施業務下滑，要轉到其他國家，"目前正在撤出中国所有的研发工作"【讀過】https://m.jiemian.com/article/11611585.html
  - 人數：媒體「一千多人」；2025-03 另有「1,800 人」，來自前員工，說是同一波的延續，並說中國投資公司 2025-03-01 起停止運營，但 "IBM（中国）有限公司作为业务实体，其运营不受影响"【讀過；自媒體平台內容，可信度較低】https://finance.ifeng.com/c/8hQZujvh1Uu
  - 移往哪裡：財新頁面的 **AI 摘要**寫 "shifting focus to India"，正文讀到的部分只說「其他地區」。不要直接寫「移到印度」。https://www.caixinglobal.com/2024-09-07/weekly-preview-ibm-announces-swift-layoffs-business-faces-challenges-but-opportunities-in-china-persist-102234548.html
  - 中國研究院（CRL）2021 年關閉【只看到摘要】。
- 本土外包：文思的 20-F 把 Achievo、中軟國際、東軟、海輝、SinoCom 等列為中國國內對手【讀過】。中軟國際、東軟與 IBM 的往來金額查不到。

### A5. 印度：從下包到對手

- 1978 年離開【讀過】https://www.businesstoday.in/current/corporate/ibm-india-george-fernandes-history-in-india/story/16367.html ："It shut its operations in June 1978"；同一篇說不是單純被部長趕走，問題早就開始。外資 40% 上限與 1977-11 IBM 回覆無法遵守【只看到摘要，國會文件連線失敗】。
- 回來【讀過，同上】："It was back in operation in **February 1992 as Tata Information Systems Ltd**, which eventually became Tata IBM and finally IBM India in 1997"。改名與收回年份有兩說：上文 1997；Dataquest 2000 年說 "The joint venture from 1992 became IBM India last September"（即 1999）【讀過】https://www.dqindia.com/ibm-purer-blue-brighter-e ；IBM 印度主管專訪也說 1999。**股比各半沒找到來源，不要寫。**
- 有意思的一條【讀過，同 Business Today】：IBM 走後，接手維護 IBM 機器的 CMC，在 1980 年後反過來成為 IBM 的第一個印度客戶。
- TCS 起家就是丙方【讀過】https://www.theregister.com/2020/11/30/tcs_founder_fc_kohli_in_memorian/ ："sub-contracted to Burroughs on applications destined for UK building societies"；公司年表：1974 "on behalf of Burroughs"，1978 "Parts ways with Burroughs Computers; pivots as an independent software entity"【讀過】https://www.tata.com/newsroom/heritage/tata-consultancy-services-tcs-timeline-1968
- 不是替 IBM 做下包，是替 Burroughs。Infosys、Wipro 的早期下包史沒查。
- 到 2026-03 TCS 584,519 人，是 IBM 全公司 264,300 人的 2.2 倍【自己算的】。

### A6. 美國、英國、澳洲、德國

**美國**
- 公司洗牌：HP 以 139 億美元買 EDS【讀過】https://www.theregister.com/2008/05/13/hp_buys_eds/ ；2017-04-03 HPE 企業服務和 CSC 合併成 DXC【只看到摘要】。
- 聯邦規則【讀過】
  - FAR 52.219-14：服務類合約 "will not pay more than **50 percent** of the amount paid by the Government ... to subcontractors that are not similarly situated entities"。**這是小型企業等優惠採購的條款，不是所有聯邦案都適用。** https://www.acquisition.gov/far/52.219-14
  - FAR 52.244-2：承包商沒有經核准的採購制度時，特定類型或超過門檻的下包要合約官同意 https://www.acquisition.gov/far/52.244-2
  - FAR 52.204-10：達門檻的**第一層**下包要申報，第二層以下不在這條內 https://www.acquisition.gov/far/52.204-10
  - 上面讀到的是 2026 年底網站現行頁面；FAR 近年在大改版，寫的時候附日期。

**英國**
- 稅務海關總署 Aspire：Capgemini 主包，Fujitsu、Accenture 是主要下包。2004-07 至 2014-03 付了 **79 億英鎊**，供應商利潤 12 億（16%），占該署 ICT 支出 84%【讀過，國家審計署】https://www.nao.org.uk/wp-content/uploads/2014/07/Managing-and-replacing-the-Aspire-contract-summary.pdf 。稅署的拆約做法之一："to agree a direct contract with Capgemini's main subcontractors, Fujitsu and Accenture"，和印第安納同一招。下包約 300 家【只看到摘要】。
- 2014-01-24 紅線【讀過】https://www.gov.uk/government/news/government-draws-the-line-on-bloated-and-wasteful-it-contracts ："no IT contract will be allowed over £100 million in value – unless there is an exceptional reason"；提供服務的公司不得在同一機關兼做系統整合。
- SIAM：把大合約拆成桌面、機房、網路等，再由一家整合。2015-02 內閣辦公室官員公開否定 "the Tower Model is **not condoned** and not in line with government policy"，The Register 記下的批評是 "outsourcing IT again, 'but in pieces'"【讀過】https://www.theregister.com/2015/02/24/gov_shuns_tower_support_model_contracts/ 。所以**不能寫「英國政府推 SIAM」**，是各部會照做、中央後來否定。
- 執行有例外：國防部 15 億英鎊 Atlas 超過紅線【只看到摘要】。

**澳洲**：普查案見 A1；合資見 A7。

**德國**：見 A7。

**Atos、CSC**：沒另外查。

### A7. IBM 和當地機構合資（對照台灣資策會案）

| 國家 | 合資 | 對象性質 | 股權 | 結局 |
|---|---|---|---|---|
| 澳洲 | IBM Global Services Australia（前身 ISSC） | Lend Lease（1994）、Telstra（1997 加入，當時官股仍在） | 2003 年 IBM 54.4%、Telstra 23%、Lend Lease 22.6% | 2003 年 IBM 以 3.135 億澳幣買下其餘 |
| 德國 | BWI（國防軍 HERKULES） | 聯邦政府 | 西門子 50.05%、IBM 0.05%、政府 49.9% | 2016-12-28 起政府 100% |
| 中國 | 藍色快車 | 鐵道部 | IBM 49%、鐵道部 51%（只看到摘要） | 2006 年傳聯想收購，雙方否認 |
| 中國 | 長城國際 IIPC／ISTC | 國有背景電腦廠 | IBM 70–80% | IIPC 隨 PC 業務 2005 年賣聯想 |
| 中國 | 浪潮商用機器 | 山東國資背景企業 | 浪潮 51%、IBM 49% | 現況未查 |
| 印度 | Tata Information Systems | 民營財團 | 未查到 | 1997 或 1999 年成為 IBM India |
| 日本 | MI Digital Service（2020） | 瑞穗金融集團，民營 | IBM 65%、瑞穗 35% | 2020-07 開業 |

- 澳洲【讀過】https://idm.net.au/node/5015 。年份、股比、價格都在這一頁。IBM 2003 年報也寫 "services subsidiary in Australia being converted to a wholly owned status"。Telstra 1997 年部分民營化是我的背景知識，沒查來源，要用請補。
- 德國【讀過】股比 https://www.computerwoche.de/article/2657982/herkules-nimmt-letzte-huerde.html ；政府打算收回、因內部方案是 "wirtschaftlichste Modell" https://www.computerwoche.de/article/2767644/bundeswehr-soll-it-projekt-herkules-allein-uebernehmen.html ；2016-12-28 起全歸聯邦【只看到摘要，BWI 2020 年報】。
- 日本【讀過】https://it.impress.co.jp/articles/-/20034
- 長城、浪潮的「國有背景」是背景知識，沒另查。

**對照用的句子**：合資最後的歸屬有三種：IBM 收回（澳洲、印度）、政府收回（德國）、賣給第三方（IIPC 給聯想）。台灣那筆落在哪一種，看另一位研究員的結果。

---

## (b) 各國轉包層數與規則對照

| 國家 | 典型乙方 | 查到的層數或比例 | 規則 | 規則管誰 |
|---|---|---|---|---|
| 日本 | 廠商系、使用者系 SI（NTT Data、富士通、NRI、日本 IBM） | 個案到第 6 層；NRI 外包占生產 47.4%；回答者 38% 是中間下請 | 下請法（2026 起取適法）、優越地位濫用。未見層數上限 | 民間、公共都管，事後查 |
| 韓國 | 財團內 SI | 議員稱下包超過 60%、三層以上不少見 | 公共案下包 50% 上限、再下包原則禁止、大集團原則不得參與 | 只管公共案，事前擋 |
| 中國 | 外商＋本土外包公司 | 沒找到統計 | 沒查到專門規定 | — |
| 印度 | TCS、Infosys 等，自己就是交付端 | Cognizant 稱下包人數 "immaterial" | 沒查 | — |
| 美國 | IBM、Accenture、DXC 等 | 沒找到統計 | 小企業優惠案 50% 上限；部分下包需同意；第一層要申報 | 聯邦案 |
| 英國 | Capgemini、Fujitsu 等 | Aspire 主包下約 300 家（只看到摘要） | 2014 紅線 1 億英鎊、服務商不得兼整合商 | 中央政府案，政策非法律 |
| 澳洲 | IBM、Telstra 等 | 普查案 3 層：ABS → IBM → NextGen → Vocus | 沒查 | — |
| 德國 | 政府與廠商合資公司 | 不適用 | 改為政府自有公司 | — |

> 層數欄全是個案或主張，**沒有任何國家有「平均幾層」的官方數字**，不能畫成層數長條圖。

Cognizant 原文【讀過】："Historically, subcontractor usage has been immaterial relative to our overall headcount." https://www.sec.gov/Archives/edgar/data/1058290/000105829026000008/ctsh-20251231.htm

---

## (c) SI 規模表（最近會計年度）

每人營收＝年度營收 ÷ 期末人數，**全部自己算的**。幣別不同不能直接比，沒有換匯。

| 公司 | 會計年度止 | 營收 | 期末員工 | 每人營收 | 來源狀態 |
|---|---|---|---|---|---|
| Accenture | 2026-08-31 | 741.8 億美元 | 約 814,000 | 9.1 萬美元 | 讀過 [1] |
| TCS | 2026-03-31 | 2 兆 6,702 億盧比（公司稱超過 300 億美元） | 584,519 | 457 萬盧比 | 讀過 [2] |
| Capgemini | 2025-12-31 | 224.65 億歐元 | 423,400（簡報寫 423,000） | 5.3 萬歐元（WNS 併入未滿一年，偏低） | 讀過 [3]，423,400 只看到摘要 |
| Cognizant | 2025-12-31 | 211.08 億美元 | 351,600，其中印度 256,900 | 6.0 萬美元 | 讀過 [4] |
| Infosys | 2026-03-31 | 201.58 億美元 | 328,594 | 6.1 萬美元 | 營收讀過 [5]，人數只看到摘要 |
| NTT Data 集團 | 2026-03-31 | 5 兆 46 億日圓 | 201,140 | 2,488 萬日圓 | 讀過，徵才網站的公司資料 [6]；前一年有價證券報告書為 4 兆 6,387 億、197,777 人（讀過） |
| DXC | 2026-03-31 | 126.4 億美元 | 約 115,000 | 11.0 萬美元 | 讀過 [7] |
| 富士通 服務解決方案 | 2026-03-31 | 2 兆 3,469 億日圓 | 73,100 | 3,211 萬日圓 | 讀過 [8]，營收含部門間交易與否未確認 |
| 富士通 全集團 | 2026-03-31 | 3 兆 5,030 億日圓 | 99,203 | 3,531 萬日圓 | 讀過 [8] |
| Kyndryl | 2026-03-31 | 151 億美元 | 約 72,000（10-K）；媒體寫 73,000 | 21.0 萬美元 | 讀過 [9] |
| 三星 SDS（合併） | 2025-12-31 | 13 兆 9,299 億韓元，**其中物流 7 兆 3,864 億**，IT 服務 6 兆 5,435 億 | 合併人數未查到 | 不算 | 讀過 [10] |
| 三星 SDS（單獨） | 2025-12-31 | 5 兆 4,646 億韓元 | 11,219 | 4.9 億韓元 | 營收讀過，人數只看到摘要（第三方整理申報） |
| LG CNS（合併） | 2025-12-31 | 6 兆 1,295 億韓元 | 未查到 | 不算 | 讀過 [11] |
| LG CNS（單獨） | 2025-12-31 | 5 兆 4,493 億韓元 | 6,890 | 7.9 億韓元 | 同三星 SDS 單獨 |
| **IBM Consulting** | 2025-12-31 | 210.55 億美元 | **IBM 沒揭露部門人數**；坊間 160,000 這個數字查不到來源 | 不能算 | 讀過 [12] |
| IBM 全公司（參考） | 2025-12-31 | 675.35 億美元 | 264,300（全資） | 25.6 萬美元，含軟硬體，不可和純服務業比 | 讀過 [12] |

[1] https://newsroom.accenture.com/content/4q-full-fy26-earnings/accenture-reports-fourth-quarter-and-full-year-fiscal-2026-results.pdf
[2] https://nsearchives.nseindia.com/corporate/TCS_CORPCS_09042026155806_PressReleaseletter_signed.pdf
[3] https://investors.capgemini.com/file/12613?download=1
[4] 見 (b) 的 10-K 網址
[5] https://www.sec.gov/Archives/edgar/data/0001067491/000106749126000018/exv99w01.htm
[6] https://job.mynavi.jp/28/pc/search/corp39280/outline.html ；前一年 https://disclosure2dl.edinet-fsa.go.jp/searchdocument/pdf/S100VWR9.pdf
[7] https://www.sec.gov/Archives/edgar/data/0001688568/000168856826000022/dxc-20260331.htm ；營收 https://finviz.com/news/352340/dxc-technology-reports-fourth-quarter-and-full-fiscal-year-2026-results
[8] https://www2.jpx.co.jp/disc/67020/140120260428512997.pdf ；人數 https://edinetdb.jp/company/E01766/text?fy=2026 （有價證券報告書文字轉載）
[9] https://www.sec.gov/Archives/edgar/data/0001867072/000110465926067881/kd-20260331x10k.htm ；營收 https://siliconangle.com/?p=747987
[10] https://www.samsungsds.com/en/news/financial-260126.html
[11] https://byline.network/2026/01/27-545/
[12] 2025 年報，網址見 A1

**可比的小結（只比用美元申報的五家）**：每人營收 Cognizant 6.0 萬、Infosys 6.1 萬、Accenture 9.1 萬、DXC 11.0 萬、Kyndryl 21.0 萬美元。這反映的是人力在哪裡、業務是否含設備與轉售，不是誰比較能幹。

> 陷阱：韓國單獨營收除以本社人數特別高，和大量外包、轉售一致，但沒有直接證據，不要寫成因果。

---

## (d) IBM：下包 → 自有交付中心年表

| 年 | 事 | 狀態 |
|---|---|---|
| 1978-06 | 關閉印度業務 | 讀過 |
| 1992-02 | 以 Tata Information Systems 回到印度 | 讀過 |
| 1994 | 澳洲 ISSC（與 Lend Lease） | 讀過 |
| 1996 | 中國藍色快車（與鐵道部） | 讀過 |
| 1997／1999 | 印度合資改為 IBM India（兩說） | 讀過 |
| 2003 | 買回澳洲 GSA 全部；印度約 9,000 人 | 讀過 |
| 2004-04 | 宣布買 Daksh | 讀過 |
| 2005 | 1.8 萬多名員工移入全球交付中心 | 讀過，年報 |
| 2006 | 印度約 52,000 人，一年加 16,024 | 讀過，年報 |
| 2007 | 印度約 74,000 人 | 讀過，年報 |
| 2009 | 年報把 GBS 利潤率改善歸因於交付中心利用率與下包支出減少 | 讀過，年報 |
| 2009-10 | 印第安納州解約，直接找 IBM 的下包 | 讀過 |
| 2013 | 里爾、馬格德堡、格羅寧根、巴頓魯治的 Services Center | 讀過 |
| 2015-01 | 英國萊斯特 | 讀過 |
| 2016 | 澳洲普查停擺，和下包互推 | 讀過 |
| 2017 | 印度 130,000 人，多於美國 | 轉述 NYT |
| 2020-07 | 日本三家子公司合成 IJDS | 讀過 |
| 2021 | 分拆 Kyndryl | 前一篇已寫 |
| 2022-10 | 印度第 11 個 CIC | 讀過 |
| 2024-08 | 中國國內研發關閉，1,000 多人 | 讀過 |
| 2026-04 | IJDS 再併兩家地銀子公司 | 讀過 |

---

## (e) 可以畫圖的數字

1. **IBM 美國 vs 印度人數**：美國 2006 127,000、2007 121,000、2008 115,000；印度 2003 9,000、2005 約 36,000、2006 52,000、2007 74,000、2017 130,000。2008–2017 要畫斷線，標「IBM 沒公布」。
2. **NRI 外包占生產比率** 47.4%：一條 100% 長條切開。
3. **日本「感覺到有中抜き」**：元請 18.5%、中間 29.2%、最終 33.5%。越下游越高。註明轉述公取委。
4. **韓國關係企業營收占比**：三星 SDS 84.17%、LG CNS 57.34%。
5. **甲→乙→丙流程圖，三個真案子**：印第安納（甲跳過乙找丙）、Aspire（英國稅署想照做，2014-07 尚未談成）、澳洲普查（甲→IBM→NextGen→Vocus）。
6. **合資歸屬圖**：澳洲歸 IBM、德國歸政府、中國 IIPC 賣聯想，留台灣一格。
7. **SI 人數長條**：Accenture 814,000、TCS 584,519、Capgemini 423,400、Cognizant 351,600、Infosys 328,594、IBM 全公司 264,300、NTT Data 201,140、DXC 115,000、富士通 99,203、Kyndryl 72,000。IBM 標明是全公司、含軟硬體。

不要畫：各國平均層數、IBM 下包比率、IBM Consulting 每人營收。

---

## (f) 查不到的

- IBM 用多少下包（人數、金額、占比）。IBM 不揭露。
- CIC 全球總數、總人數、何時正式改名；Dubuque 等更早的美國中心沒查證。
- CIC 接手多少原本下包的工作；CIC 與本體薪差的可靠資料。
- 印度人數超過美國的確切年份；IBM 印度現在人數（招聘網站寫約 100,000，無來源）。
- IBM Consulting 員工數。
- Tata 合資股比。
- 公取委原報告（403）、印第安納最高法院判決（403）、印度國會文件（連線失敗）、BWI 年報（403）。
- 中軟國際、東軟和 IBM 的往來；中國國內轉包層數統計；中國官方要求棄用 IBM 的文件。
- IBM 大連等中國國內 CIC 或交付中心的現況。
- SK C&C（現 SK AX）、NEC、Atos、CSC 的細節；Infosys、Wipro 早期下包史。
- 歐洲各國（德國除外）IBM 用當地下包的調查報告。

---

## (g) 能不能撐一條共同主軸

**撐得住的窄主軸**：「中間那一層一直在被重新安排」。每個國家都有人想把中間人拿掉或換位置：
- 甲方跳過乙方：印第安納（"cutting out the middle man"）、英國 Aspire 的方向、德國政府收回 BWI。
- 乙方自己做丙方的事：IBM 2005 年起的交付中心，日本把子公司併成 IJDS。
- 丙方變成乙方：TCS 從 Burroughs 的下包，到人數是 IBM 的 2.2 倍。
- 法律規定中間最多拿多少：韓國 50%。

**撐不住的寬主軸**
- 「全世界都是三層」：韓國的乙方是甲方兄弟公司；印度公司自己就是交付端；德國走到政府自有。
- 「IBM 靠下包 → 全收回自己做」：年報支持方向，沒有比例，下包也沒消失。
- 「所以 IBM 江河日下」：2005–2010 年 IBM 全資員工從 329,373 增到 426,751 人，2009 年報講的也是利潤率改善，那段不是下坡。中國研發撤離，IBM 對內給的理由是當地基礎設施業務下滑，和 CIC 沒有關聯證據。兩件事不要接成因果。

**建議寫法**：以台灣為主線，外國只挑三個對照：印第安納（中間人被拿掉）、澳洲 GSA（合資後 IBM 收回）、日本公取委數字（越下游越覺得被抽成）。韓國 50% 條文與 IBM、HP 的反對可以當一個側欄。其他國家放表。
