# 系列地圖

更新：2026-12-19。目的：進 thread 讀一次就知道該開哪幾個 slug，不用在三百多個檔名裡 grep。
每筆報告一句話只是主軸，細節看原文。**標「推測」的是從標題與 debugafterdark 的
`docs/report-candidates.md` 對出來的，沒有逐篇讀過，用之前先確認。**

## 原檔在哪（先讀這段）

- 線上清單：`GET /v1/a`（要 `$IMITATOR_TOKEN`）給出 380 篇的 slug、標題、`updatedAt`；內容在 `/r/<slug>`。
- **原檔放在兩個地方，不是都在 repo：**
  - repo `archive/report/<slug>.html`：v1 遷移來的 272 份，加上經 `inbox/` 發佈的。目前 338 份在這。
  - **只在 R2（bucket `imitator`）的 42 份**：用 curl 直接 PUT 的（例如 `ai-headcount-ledger`、`jevlike-tw-script`、`gb10-typed-decisions`、`bysq-report-tw-case`）。repo 裡沒有，要讀就 `curl https://imitator.ai-apps.work/r/<slug>`。
  - R2 沒有 versioning，同 slug 覆寫就是覆寫（CLAUDE.md「營運現況」）。
- 發佈後的 slug 不改名；重製或二校用新 slug 或同 slug 覆寫，下表標明。

## 少子化（3 篇 + 番外，製作中）

**分工：本檔只記「已發佈」的報告；規劃中的順序、題目、進度以研究專案的
`research/questions.md`「少子化系列」為準**（在專案共用資料夾，不在 repo，
不要在這裡重抄一份）。順序（Clarence 11/25 改定）：1 總論 Q25 → 2 誰來付錢（年金＋健保）Q26 →
3 房子 Q27（〈熄燈的窗〉重做，原 R14）→ 番外〈工作的人少了，AI 補得了嗎〉Q28。學校（原 Q19）不單獨成篇，併進總論的時刻表第一站。

目前已發佈、將被取代的舊版與素材：

| 狀態 | slug | 主軸 |
|---|---|---|
| 1 總論（2026-11-25） | `population-timetable` | 別照偏樂觀的推估過日子：出生跌破 10 萬早了十四年，照實際出生數排，人生三站約在 2032、2041、2061 年 |
| 現行（將被 Q27 新版取代） | `birthrate-vs-housing` | 〈熄燈的窗〉：生的人變少了，房價為什麼還在漲 |
| 舊素材（Q25 可參考） | `tsunami-at-taiwan-v2`（較新）、`tsunami-at-taiwan`（2025-08） | 人口海嘯：延遲到來的危機 |
| 舊素材（Q19 可參考） | `high-school`（2025-06） | 台灣升大學多元入學導覽 |
| 相關現行（Q26 要先讀） | `three-pensions-plain` | 三筆退休金，只有一筆寫著你的名字 |
| 相關排隊 | 未發佈（Q196 送 GPT，2026-12-16 收） | 勞保紓困貸款 12/18 又開辦，沒還的從老年給付扣：救急還是預支自己的退休金 |
| 相關排隊 | 未發佈（Q203 送 GPT，2026-12-17 收） | 23 萬外籍看護不適用勞基法，加薪、放假、空窗期誰來付：家庭端的照顧成本（接 Q26 誰來付錢，退休系列 R09 只引用） |
| 相關排隊 | 未發佈（Q262 送 GPT，2026-12-22 收） | 簽了「不要插管」，醫院真的會照做嗎：查得到簽了多少人，查不到照做了多少（老後照顧，跟 Q203、R09 相鄰不重疊） |
| 相關排隊 | 未發佈（Q251 送 GPT，2026-12-22 收） | 0–18 歲每月 5,000 元、一年約 1,850 億：會不會讓人多生、6 歲以上一半存專戶算不算強迫儲蓄；接總論 Q25 |

**發佈新篇後**：在上表加一行實際 slug，舊版那列改成「已被 `<新 slug>` 取代」。
Q19 第一版稿（`research/runs/2026-W47/api/Q19-report.html`）不會發佈（學校併進總論）。

## 台灣人財商（規劃中，2026-12-08 開）

小資的個人財務題。**順序、題目、進度以研究專案 `research/questions.md`「台灣人財商系列」為準**，本檔只記已發佈的篇目。
主線照一個小資家庭的帳走一圈（Clarence 12/8 定）：1 存 Q126 → 2 稅 Q96 → 3 借 Q109 → 4 保險 Q17 → 5 美元保單 Q16 → 6 免稅帳戶 Q97（TISA）→ 7 抽新股 Q82 → 8 傳承 R10；番外一 Q54（理專賣你的東西：FCN）、番外二 Q280（員工持股信託：公司補錢買自家股票）。Q223（社會保險費列舉扣除）併入第 2 集。Clarence 12/24 定案 8 集＋2 番外。

| 篇 | slug | 主軸 |
|---|---|---|
| 1–8、番外一、番外二 | 未發佈 | |

**防守篇**（已上線，不改標籤，新篇發佈時互相連結）：`sms-otp-who-pays`（盜轉誰賠）、`death-bet-mutual-aid`（往生互助會）、`meta-lawsuit-1`／`-2`（詐騙）、`rate-hike-principal-month`（房貸，Q109 引用）。

**防守篇候選（送 GPT，2026-12-20）**：Q246 交易所被駭、幣誰來賠（接 `sms-otp-who-pays` 盜轉誰賠、Q202 個資外洩賠償；跟 R12 不同，不談幣價）；Q247 預測市場是投資還是賭博（番外，台灣首次談賭博／運彩；接 Q112 民調）。

**舊素材與要取代的舊版**：`tisa-0050`（2025，Q97 的素材）、`inheritance`（2025，R10 重製後取代）、`5m1y`／`5m1y-info`／`yp-intro`（2025 小資理財，推測可當總論素材）。

**跟其他系列的界線**：保險課三篇講保險公司端，Q17／Q16 講保戶端；退休系列 R09 只講退休後失能和長照，Q17 講整體保障缺口；R11 講怎麼投，Q97 講帳戶制度；R10 接 R08（以房養老）；Q126 引用 `taiwan-money-again`；Q54 和 FOMO、ETF 系列互相引用，不重講。 相關（只放連結）：Q196 勞保紓困貸款（接第 3 集）、Q154 零股開盤（接第 7 集）；R10 只講一般家庭，企業家族在家族傳承系列（Q122、Q123）。 Q260（排隊，2026-12-22 收：「40 歲靠投資退休」的故事漏掉什麼、換成台灣要準備多少）是系列外的相關題，接 R11 與 `three-pensions-plain`。 相關排隊：Q275（送 GPT，2026-12-23 收，手術不用住院了，「住院才賠」的醫療險還賠嗎；接 Q17 保障缺口，只講這個條款遇上醫療進步）。

## ETF（3 篇，製作中）

順序以 `research/questions.md`「ETF 系列」為準（Clarence 11/23 定）：1 被動市值型 Q13 → 2 主動式 Q29 → 3 槓桿型 Q30。 相關排隊：Q276（送 GPT，2026-12-23 收，債券 ETF 免稅為什麼政府說會多收 157 億；講免稅的帳怎麼算，不列入系列順序，另接 Q175 稅收超徵）。

| 篇 | slug | 主軸 |
|---|---|---|
| 1 被動市值型 | `etf-passive-market-cap`（2026-11-24；v4.1 2026-12-11 更正「新錢九成是單筆買進」，見 `research/etf-passive-market-cap/fix-v4.1.md`） | 外資在賣，本國投資人在接，市值型 ETF 的新錢幾乎都進了 0050（2026-12-25 改標題：「散戶」是倒推的，證據不夠） |
| 2 主動式 | `active-etf-beat-0050`（2026-12-07，Q29 v1.2；舊版 `research/active-etf-beat-0050/report-v1.1.html`） | 主動式 ETF 贏 0050 嗎？換個起算日，答案就反過來（含 00981A 年初短暫持有 0050／0052；v1.2 更正 11/24 溢價、違約交割改引證交所公告、刪違約金推算） |
| 2 主動式 | 未發佈 | |
| 3 槓桿型 | 未發佈 | |
| 番外 指數快速納入 | 未發佈（Q169 送 GPT 12/13） | Anthropic 上市一個月就快速進 Nasdaq-100：追蹤指數的 ETF（00662、QQQ）被迫買新股；0050 的臺灣 50 指數有沒有同樣規則；接 Q82 抽新股 |

**發佈新篇後**：在上表填 slug，並回頭更新前面幾篇的「這個系列」一節（加連結、把「尚未發布」換掉）。內文觀點要跟著調整的話，先給 Clarence 看。

## FOMO：追高的人後來怎麼了（規劃中，2026-12-24 定案 4 集＋1 番外）

都還沒發佈；**題目和進度以研究專案 `research/questions.md`「FOMO 系列」為準**。共同問題：同一段漲幅，後來才追進去的人，拿到的為什麼常常比較少？

| 篇 | slug | 主軸 |
|---|---|---|
| 1 金價 | 未發佈（R13） | 3,500 漲到 5,589 又回到 3,600 美元，誰賺到、誰受傷 |
| 2 比特幣 | 未發佈（R12） | ETF 賺錢，買的人平均是虧的 |
| 3 AI 股 | 未發佈（Q37） | 0050 這麼抖，是 AI 股變成迷因股，還是整個台股都在抖 |
| 4 借錢追高（收尾） | 未發佈（Q22） | 一樣買在高點，有人等得到回本，有人先被賣掉 |
| 番外 穩定幣 | 未發佈（Q287） | 一顆 USDT 憑什麼值一美元 |

**跟其他系列的界線**：0050 誰在買引用 `etf-passive-market-cap`；槓桿 ETF 留在 ETF 3（Q30）；FCN（Q54）、抽新股（Q82）留在台灣人財商；國安基金、庫藏股（Q151／Q176）留在台股護盤；後量子密碼引用 `crypto-lock-change-has-a-date`；交易所被駭（Q246）不收。

## 台灣房子怎麼算（8 集＋2 番外，規劃中，2026-12-07 開）

題目與順序以 `research/questions.md`「台灣房子怎麼算系列」為準。

| 篇 | slug | 主軸 |
|---|---|---|
| 1 公設比 | 未發佈（Q133 排隊） | 同一間房，用台灣和其他城市的算法各是幾坪；換成室內面積後，台北排第幾 |
| 2 預售屋 | 未發佈（Q134 排隊，2026-12-22 併入 Q174 解約） | 先賣後蓋的制度怎麼來；交屋時貸款不足要補多少、解約賠多少。解約件數引用 `rate-hike-principal-month`，履約保證引用雙北建商系列第 3 集 `builder-failed-buyers` |
| 3 受薪家庭買得起嗎 | 未發佈（Q186 排隊） | 用中位數所得算頭期款要存幾年、月付占幾成，「數學上不可能」成立的條件；買得到的人錢從哪來 |
| 4 買房穩贏？ | 未發佈（Q168 排隊，2026-12-13 收） | 以前買房被說成穩贏、像股市單押一檔：扣掉利息、稅和持有成本後跟 0050、定存比；有沒有賠的年代和地區；漲的那幾段靠利率、信用管制、新青安還是需求 |
| 5 量縮價不跌 | 未發佈（Q170 送 GPT 12/13） | 成交量掉到近十年低、房價只跌兩三趴：量先價行在台灣準不準、屋主撐不撐得住 |
| 6 信用管制 | 未發佈（Q205 排隊，2026-12-18 收） | 央行同天升息半碼又放寬第 2 戶、豪宅、餘屋貸款：不動產貸款集中度降到 33.73%，是房貸少了還是 AI 企業放款撐大分母；接 `rate-hike-principal-month` |
| 7 囤房稅 | 未發佈（Q188 GPT 初稿） | 囤房稅 2.0 上路兩年，空屋只少 2 萬件、出租多 17%：用稅逼空屋出來有沒有效、出租是真的租出去還是報稅報出來；明年豪宅線收緊打到誰 |
| 8 社會住宅 | 未發佈（Q183 排隊，2026-12-15 收） | 興辦 12.8 萬戶、住進去約 3 萬戶：興辦→完工→入住的漏斗，包租代管和租金補貼去重後誰在撐百萬租屋家庭；跟新加坡、香港、日本、韓國、維也納比 |
| 番外一 租 | 未發佈（Q227 排隊，2026-12-19 收） | 東京 23 區單身套房 4 年大減、租金漲、住戶不搬（日經 12/17）：蓋得少加搬家貴把人鎖在原地，台北租屋市場拿來對照；接 8 社宅、7 囤房稅 |
| 番外二 台灣特有的房子 | 未發佈（Q135 排隊） | 老公寓、國宅、合宜住宅、地上權住宅、騎樓各是怎麼來的 |
| 相關 | 尋租系列〈一樓的帳〉（店面租金，見下節）`ground-floor-1`～`ground-floor-10`，另有 `ground-floor-3-5`、`ground-floor-5-5` | 談的是一樓店面；Q227 談住宅租屋。共通是租金黏著：EP1 房東寧可空著不降租，Q227 是房客寧可不搬；發佈時互連 EP1 |
| 相關 | 少子化系列 3 房子 Q27（現行 `birthrate-vs-housing`）、`rate-hike-principal-month`（Q58 升息房貸）、雙北建商系列（〈這條街是怎麼蓋的〉）`yonghe-who-built-it`、`builder-failed-buyers`、Q146 台積電建廠擠營建；單押 vs 大盤接 podcast EP34；家庭資產配置接台灣人財商系列 | |

## 尋租：一樓的帳（12 篇，2026-12-23 全部上線）

店面租金是誰定的、為什麼城市分類講不清楚、園區高薪有沒有變成店租，最後收在一句：價錢大漲的地方，錢先進了土地和房子，一樓店租只沾到一點，生意的起落由開店的人自己扛（把握中）。起點是臺中：百貨一直開、餐廳越蓋越大、公益路這麼熱鬧。
大綱與驗收表（起點題＋四題，每區一列答案）在 debugafterdark 專案檔 `Moved chats/房租經濟租尋租-25e6e0d8/rent-series-outline.md`（v0.5）；每集導言下有「回答哪一題、答案、把握」三行小框。
原檔：全系列用 curl 推（owner bot），`archive/report/ground-floor-*.html` 是同版副本；改版先抓 `/r/<slug>` 當底。

| 集 | slug | 主軸 |
|---|---|---|
| 1 | `ground-floor-1`（v0.4.4，2026-12-23） | 房東寧可空著：開價和店家付得起的對不上時，房東為什麼不降（買方的除法、銀行是放大器） |
| 2 | `ground-floor-2`（v0.3.3，2026-12-23） | 買家的除法：近年用市價買進的房東，守的是買價乘以投報率（永和一間店） |
| 3 | `ground-floor-3`（v0.5.4，2026-12-23） | 店家的帳：上市櫃餐飲直營店房租占營收 7% 到 12%；百貨抽成跟著營業額走，街邊固定 |
| 3.5 | `ground-floor-3-5`（v0.3.4，2026-12-23） | 不是在跟定存比：房東賭的是地，店家賭的是自己 |
| 4 | `ground-floor-4`（v0.3.4，2026-12-23） | 一個便當裡的地租：竹竹的高薪大部分沒變成店家營業額，第一站是房子 |
| 5 | `ground-floor-5`（v0.7，2026-12-23） | 同一座城，五種商圈：城市只占店租差距兩成多，差距在區裡面；五型沒對上店租 |
| 5.5 方法附錄 | `ground-floor-5-5`（v0.5，2026-12-23） | 同一間店，再量一次：同門牌再租三分之二變動在一成以內，漲多於降 |
| 6 臺中 | `ground-floor-6`（v0.1.2，2026-12-23） | 百貨抽一成二，街邊的房租不跟著走：房租在營業額一成上下；公益路是大資本大店；台糖、鐵道局地上權 |
| 7 竹竹苗 | `ground-floor-7`（v0.4.1，2026-12-23） | 房價漲一倍多，店租只多兩成五：竹北同一間房子賣價 2.3 倍，錢落在比較早買的屋主 |
| 8 北部 | `ground-floor-8`（v0.4.1，2026-12-23） | 貴的是五個區，不是整個臺北：店租照地段的價錢排，市界看不出差別；離捷運越遠越便宜 |
| 9 南部 | `ground-floor-9`（v0.4，2026-12-23） | 人往北走，舊市區的店租沒有掉：高雄老市區租出去的店沒有降；空了多少店查無 |
| 終 | `ground-floor-10`（v0.6，2026-12-23） | 錢先進了土地，店租只沾到一點：36 區對房價和店租；商業區地貴 46%、店租多 23%；大直、內湖誰去爭改規則 |
| 相關 | `gdp-service-ledger`（2026-11-20） | 〈平均數幫不了單店〉：11% 成長底下的服務業對帳；EP5 延伸閱讀 |
| 相關 | 台灣房子怎麼算系列（上節）番外 租 Q227 東京租房 | Q227 談住宅租屋、房客寧可不搬；EP1 是房東寧可空著。共通是租金黏著，Q227 發佈時互連 EP1 |
| 相關 | 雙北建商系列第 4 集 `urban-renewal-five-checkpoints` | 跟終集互連：都更審議管不到的容積與分區規則 |
| 相關 | 經濟成長有感嗎系列：餐飲集團財報 Q213、薪資占比 Q210 | 店家那一頭的利潤和分配，接 EP3 的租金占比 |

**改版後**：上表改版本，同時更新大綱的「目前的答案」和驗收表。

## 這條街是怎麼蓋的：雙北建商（4 集，2026-12-23 全部上線）

雙北的房子是幾套規則蓋出來的：誰出地、誰出錢、怎麼分、出事誰先拿。規則換過，街景跟著換；每一套規則裡，簽字那天都有幾件看不到的事。題號 Q105–Q107。
原檔：用 curl 推（owner bot），`archive/report/` 是同版副本；改版先抓 `/r/<slug>` 當底。

| 集 | slug | 主軸 |
|---|---|---|
| 1 | `yonghe-who-built-it`（v2.3，Q105） | 永和是誰蓋的：使照上看不出誰包辦，看得出的是大案子的做法換了 |
| 2 | `mrt-joint-development-who-builds`（v2.3，Q106 上） | 捷運聯合開發：分幾成，從建商先開價改成市府先畫底線（雙北 124 處） |
| 3 | `builder-failed-buyers`（v2.5，Q106 下） | 建商倒了：有履約保證，買方拿回的仍是專戶裡剩下、沒被先扣押的那一段。履約擔保修正草案公告後要改頁 06 |
| 4 | `urban-renewal-five-checkpoints`（v2.3，Q107） | 都更的五道關卡：條文規定要留紀錄的有五處，實際打開的是審議會紀錄 |
| 相關 | `taipei-urban-renewal-math-queue`（Q66） | 都更的算術；第 1、2、4 集引用 |
| 相關 | 尋租系列終集 `ground-floor-10` | 容積與分區規則寫的錢；跟第 4 集互連 |
| 相關 | 台灣房子怎麼算系列 2 預售屋（Q134） | 履約保證引用第 3 集 |

## 品牌與代工

題目與關聯記在 `research/questions.md`（各列問題欄的「相關：…」）。Clarence 12/8：Q129 與 R07、Q39、Q40 相關。

2026-12-22 定 4 集＋2 番外，順序 R07 → Q264 → Q39 → Q40；由系列自己的 thread 負責，不走每日自動研究。2026-12-24 四篇一起上線。原本的假設是「錢留在哪一邊，要看誰換得掉誰」，四篇看完只撐得住比較小的結論：只看有沒有牌子，猜不出誰賺得多；只看原本賺得厚不厚，也猜不出大客戶少買的那一年，營收撐不撐得住（只能說看不出關係）。

| 篇 | slug | 主軸 |
|---|---|---|
| 1 Apple 在中國 | `iphone-last-stop-moves`（2026-12-24，R07 v1.6） | 最後組裝搬得動，零件廠多半是多開一間，最難做的摺疊機還在中國；延伸 `ziyan-guangpu` 的三問 |
| 2 宏碁、華碩分家 | `acer-asus-split-who-earned`（2026-12-24，Q264 v1.6） | 同樣把代工切出去，緯創累計賺得比宏碁多，華碩比和碩多；「客戶抽單所以分家」只對一部分。台灣相容機的起家在 IBM 系列 Q256 |
| 3 HTC | `htc-three-customers-fell`（2026-12-24，Q39 v1.6） | 2012 年少掉的營收近八成出在前一年的三個大客戶；為什麼跌要看產品、iPhone 和三星；早年替 Compaq 和電信商做機器 |
| 4 台積電和台達電（完結） | `tsmc-top-customer-left-grew`（2026-12-24，Q40 v1.5） | 最大客戶三年少買六成，營收還多 28%；台達電獲利主要還是電源；四篇總結在頁 05、頁 06 |
| 番外 1 充電器（上） | `charger-smallest-who-makes-it`（2026-12-08，Q129 v2.2；v1 未上線，原稿與 v1 在 `research/charger-smallest-who-makes-it/`；延伸 `power-makers-keep-the-money`） | 最小的充電器誰都做得出來，差在熱和誰負責；台灣品牌牆插充電器查得到的幾乎都是中國製，差在自己的廠還是代工 |
| 番外 2 行動電源（下） | `power-bank-same-cells-solid-claims`（2026-12-08，Q144 v2.1；同日 v2.2 更正標檢局新制已正式公告、搭機規定分 2026／2027；舊版 `report-v2.1.html`；原稿在 `research/power-bank-same-cells-solid-claims/`） | 牌子不同、電芯同一家；片狀、磁吸、插頭、大廠電芯、「固態」哪個標籤都不保證不燒，能比的只有 Wh |
| 相關：同一車名各地做 | 未發佈（Q167 排隊，延伸 Q160 `tesla-battery-third-not-in-cars`） | Model Y 三廠、台灣組裝的 Toyota／Honda／Ford 跟進口同名車一不一樣；福特六和外銷；車的安全看什麼 |

## SpaceX（製作中）

| 篇 | slug | 主軸 |
|---|---|---|
| 1 日期對帳 | `spacex-impossible-vs-elon-dates`（Q100 v2.5，12/25 更正台灣修法還沒施行等四處；12/24 補星艦兩節都接回；12/18 加 Grok 寫程式模型「兩到三個月最強」沒兌現） | Elon 說做得到的多半成真，他說的日期九件準時零件 |
| 2 營收與花錢 | `spacex-earns-on-starlink-spends-on-ai`（Q127 v1.2，12/25 更正台灣段落的時序和出處） | 賺錢靠 Starlink，花錢蓋 AI 機房，AI 營收三分之二來自同一個房客 |
| 3 Starlink 偏鄉 | `starlink-price-up-not-just-rural`（Q156 v2.2，12/24 更正台灣三讀日期為 7/21、衛星例外還沒生效；12/14 衛星回傳改為財務長親口說過；v2 在 `research/starlink-price-up-not-just-rural/report-v2.html`） | BEAD 改成最低價得標後，最難接的地點交給 Starlink；它不拿補助換少一點約束，分區定價後變貴的地點是變便宜的十倍；別的業者不來；頻譜三件事證據強弱不同；台灣最後 |
| 4 發射成本 | `spacex-cheapest-still-raising-price`（Q162 v1.3，12/25 更正頁碼與 34 次的日期；2026-12-24 補星艦兩節都接回；舊版 v1、v1.1 在 `research/spacex-cheapest-still-raising-price/`） | Falcon 9 牌價四年漲兩成，每公斤還是全世界最便宜；對手的售價、有的連成本都在它的牌價之上；回收省下的錢留在公司養 Starlink 和星艦。財務長會議摘要查過：第 2 篇不用改，第 3 篇的衛星回傳可出 v2.1（等 Clarence） |
| 5 Wi-Fi 直連衛星 | 未發佈（Q178 排隊，2026-12-14 收） | SpaceX 12/7 向 FCC 要求多開 205 MHz（5.8、7 GHz）讓一般 Wi-Fi、藍牙裝置直連衛星；接第 3 篇頁 06 頻譜那段，講免執照頻段和手機直連差在哪 |
| 6 自家 AI 晶片 | 未發佈（Q198 排隊，2026-12-17 收） | 路透：SpaceX 找博通做自家 AI 晶片、最快 2028 年中生產、設計可能到 2029、台積電代工，Elon 回「Not true」，報導真假列為第一件要查的；大公司自研晶片真的比買輝達省嗎、要幾年；接第 2 篇 AI 花錢，2028 日期進第 1 篇對帳 |
| 7 太空 AI 機房（收尾） | 未發佈（Q288 排隊，2026-12-24 收） | FCC 核准最多 100 萬顆、星艦兩節都接回來了，帳算不算得過來；接第 2 篇 AI 花錢、第 4 篇星艦 |
| 番外 美國政府 | 未發佈（Q289 排隊，2026-12-24 收） | 政府是客人也是裁判：占營收比例縮小，頻譜、執照、補助規則還是它給的；接第 3、4 篇 |
| 延伸 一股 SpaceX | `ownership-token`（2026-10；podcast EP19） | 買一股拿到什麼：分錢的一半拿得到，作主的一半拿不到（Musk 股權 42%、投票權 82%） |
| 背景（舊篇，不重製） | `rocket`、`from-oceans-to-orbits`（接第 4 篇）；`elon-on-allin-podcast`（接第 1、5 篇）；`elon-interview`（接第 7 篇）；`xai-will-win`（接第 2、6、7 篇） | 訪談整理和 2025 年的比較頁，數字多半過時，只當背景 |
| 相關 | 未發佈（Q258 排隊，2026-12-22 收） | OpenAI 說 GPT-Ada 重寫底層程式，1 億美元硬體最低只要 2,800 萬：不買新晶片也能變快，輝達的軟體優勢剩多少；接 Q198 自研晶片、`ai-rack-taiwan-share`（Q32） |
| 相關排隊 | 未發佈（Q207 排隊，2026-12-18 收） | 美國先進製程（EUV 世代）晶圓廠到 2030 年誰最多：網傳台積電亞利桑那 5 座、三星 2 座、Intel 3 座，Tesla 也說要自己蓋；用產能（片／月）而不只座數比。接第 6 篇自研晶片找誰代工；台積電這一面另見 Q113（矽盾，送 GPT） |
| 舊篇（2025） | `spacex`、`small-money-on-spacex` | 第 1 篇已連「小額資金怎麼買 SpaceX」；視為背景，不重製 |
| 相關 | Tesla 電池 `tesla-battery-third-not-in-cars`（Q160 v2，2026-12-13）：Tesla 一年用約 150 GWh 電池，三成進儲能；自己做的 4680 是車用高鎳三元，儲能用的磷酸鐵鋰幾乎都是買的；「能源公司」只成立三成。合併案 Q45 併入第 1 篇 | |

## 一般人 + AI（做軟體、用 agent）

| 篇 | slug | 主軸 |
|---|---|---|
| 做出來之後 | `ai-built-it-few-users`（Q24 v3.1；podcast EP73 12/12） | 方法夠你做出來，少了什麼要等用的人變多才看得到（帳單、基本功） |
| 賣給第二家店（上） | `app-cheap-second-shop-hard`（Q69 v1.5） | 懂產業的人下場做軟體，成功率多高：下場換到的是知道賣給誰、錢從哪裡收，成功率還是千分之幾；頁 08 才講 AI，連到「做出來之後」 |
| 自己用 vs 拿去賣（下） | `ai-apps-more-made-few-paid`（Q131 v1.1） | AI 讓一般人做得出來之後：做的變多了，收得到錢的還是少數；接上集結論 |
| 相關 | Q254 AI 真的是寫程式的印刷機嗎，抄寫員後來去哪了（排隊，Lex Fridman 507 的 Boris Cherny） | 拿印刷術的歷史驗「以後寫最多軟體的不是工程師」；接上面三篇和 `musk-code-ends-typing-shrinks`，只連不重寫 |
| 相關 | Q265 AI 的品味真的比多數人好嗎（排隊，2026-12-22 收，X 上 signüll 改口） | 盲測常贏、標示 AI 就扣分：把「品味」拆開看哪一塊還值錢；接 `freelancers-lose-clients-first`（Q208）的接案價格，跟 Q197（AI 寫的書）、Q148（AI 歌）只互相引用 |
| 相關 | Q266 AI 公司為什麼都在教模型蓋 3D 世界，會蓋就代表懂嗎（排隊，2026-12-22 收） | 看起來像和物理上對是兩把尺；接 `ai-plays-diablo-hand-or-brain`（Q79）和 Q190 的電腦操作，那兩題是操作，這題是蓋出來 |
| 自架 agent | `self-hosted-agent-side-job`（2026-12-17，Q50 v2；12-19 v3 台灣四家付費能用、少了付款和簡訊） | 五家現成的全天候助理 12 月都上線；自己架是多一份兼差，在家或在雲都一樣；台灣的理由是 LINE；多開 agent 是拿 token 換時間。連 `agent-arch-3`、`loop-engineering`、`agent-survival-2026h2`、`agent-guide-2026h2` |
| 用 agent 管生活 | `life-system-most-dont-need`（2026-12-18，Q161 v1.3） | 多數人不必替人生再建一套系統：要當正本的錢、病歷、稅已經有機構在管；AI 代理人用不用得上，看你有沒有固定、重複、錯了能取消的雜事；台灣付錢那一步官方還沒開（Stripe Link 名單沒台灣），有人繞得過去。接 `self-hosted-agent-side-job` |
| 一人部門（上篇） | `one-for-ten-agents-fill-gaps`（Q152 v1.2，2026-12-22） | 一個人管 23 個 agent 抵十人：agent 補的是空位，省掉的是門外和還沒進門的人；高曝險職業清單在這篇頁 09 |
| 介紹的人不介紹了（下篇） | `freelancers-lose-clients-first`（Q208 v1.1，2026-12-22） | 會賣的人自己帶 agent 把事做完，靠介紹接案的資深顧問、設計師、代理商案子變少變便宜；是一人部門的另一端（被省掉的外包、代理商）。連 Q171 AI 裁員理由、Q204 求職信 |
| 相關 | JetBrains `jetbrains-first-loss-spends-faster`（Q140 v1.2）、寫程式消失 `musk-code-ends-typing-shrinks`（Q143 v1.1）、前端已死？`frontend-dead-only-the-title`（Q195 v1.1，2026-12-19；頁 08 講 AI 即時生成介面，連回 `layers-melting` 第 11 節）、Shopify PR 變 4 倍事故率反降 Q199（排隊，接 Q42 誰把關、Q24 `ai-built-it-few-users` 的 DORA）、Claude Code 最佳實踐轉向環境配置 Q212（排隊，接 Q42 誰把關、agent-arch 架構系列）、Anthropic 內部 195 倍提速 Q214（排隊，接 Q80 省了時間更忙、Q36 內部模型、Q42 誰把關）、Rattle 用數學證明 AI 的 code Q216（排隊，Rattle＋12/20 併入 GitHub Next×MSR PDD Kit 當對照組；接 Q42 誰把關、Q199 事故率、Q212 護欄） | 偏「做工具的公司／工程師」，不算在這區，只互連 |
| 相關 | Q248 台灣一半人用 AI，誰還沒用（送 GPT，2026-12-20；TWNIC 年齡、學歷落差） | 跟 Q226 同一份 TWNIC 52.45%：Q226 問用了流程為什麼沒變，Q248 問誰沒用；接 Q245 職場表態落差、Q138 付費率 |
| 系列「AI 變快了，工作呢？」第一部「快多少」第 1 篇 | `anthropic-195x-what-it-measures`（Q214 v1.1，2026-12-22） | 195 倍是 AI 做的量、AI 估的工時；Clarence 12/22 定：一個系列分兩部 |
| 第一部第 2 篇 | `ai-10x-work-not-faster`（Q226 v1.1，2026-12-22） | 同一份 Anthropic 12/15 報告：用過 AI 和改了流程的落差；Theo swarm 案例在頁 08；接 Q80 |
| 第一部第 3 篇 | `code-many-times-shipped-tens-percent`（Q272 v1.2，2026-12-23） | 寫的多好幾倍，正式交出去的多半只多幾成；有的在等人看，有的寫了又丟。接 Q226；工時連 Q80、事故率連 Q199、做出來沒人用連 `ai-built-it-few-users` |
| 系列番外（預測記分板） | `ibm-2027-predictions-three-piles`（Q253 v1.4，2026-12-22） | IBM 2027 八項 agent 預測：三項今天量得到、兩項 IBM 在賣、三項真的要等；講者原話對逐字稿 |
| 第二部「一群 agent 怎麼用」1 | `one-hard-task-many-agents`（Q221 v1.1，2026-12-22） | 額度一樣時一群多半換不到更好的答案；多付的換到同時做很多件、長的工作早點做完；接 Q226 的重排流程 |
| 第二部 2 | `agents-checks-not-titles`（Q44＋Q55 v1.1，2026-12-22） | 職責要寫、檢查要做，頭銜可以省；含自家 podcast 工廠的數字；接 `one-for-ten-agents-fill-gaps` |
| 系列番外（失控與把關） | `ai-wedding-break-in-not-stopped`（Q249 v1.4，2026-12-25） | OpenAI EIM1 婚禮、Hugging Face 入侵都是真的；代理做了沒人交代的事，看到了沒停住；Anthropic 四起當時沒人看到。接 Q42 誰把關、`ai-lab-internal-models`（Q36）、`agents-checks-not-titles`；v1.4 已照 OpenAI 12-23 完整報告更新 |
| 系列候選（排隊） | Q279 AI 代理的影子公司 | 代理互相下指令、自己訂規定，平常沒出事時人讀不讀得懂；接 `ai-wedding-break-in-not-stopped`（出事時誰沒擋）、`agents-checks-not-titles`（誰檢查）、`ai-lab-internal-models`（METR） |
| 相關 | Q228 Brin 親自分算力、Gemini 三位技術負責人走光（排隊，FT 轉述） | 接 `ai-lab-internal-models`（Q36）的算力分配、Q214／Q226 的加速說法；Google 押遞迴自我改進，對照 Q127 xAI 把算力當生意 |
| 相關 | Q245 老闆裝懂、員工裝嗨（排隊，BCG 76% 對 31%、Pluralsight 91%／79%、Hahow 台灣白皮書） | 接 Q226 的「用過 AI ≠ 改了流程」：Q226 看個人，Q245 看組織裡上下的認知落差；也接 Q80 省下的時間去了哪 |
| 相關 | Q282 AI 老是抓錯檔，該換更貴的模型還是先寫下公司規則（排隊，2026-12-24 收） | 接 Q226 的「用過 AI ≠ 改了流程」和 Q212 的說明檔研究：Q212 講寫程式的用法，Q282 講不寫程式的團隊 |
| 相關 | Q283 AI 控制的機械手臂會不會拒絕危險指令（排隊，2026-12-24 收，RoboHarm 2.0） | 聊天會拒絕、動手就常照做；接 `ai-wedding-break-in-not-stopped`（Q249）的把關，跟 Q269（人型機器人誰領先）分開：那題講商業進度，這題講安全 |
| 相關 | Q252 OpenAI 第一份公益報告（送 GPT） | 12 億週活躍、沒有第三方查核：公益公司被要求什麼、誰在查；跟 `ai-wedding-break-in-not-stopped`（Q249）同屬「AI 公司自己交的報告」 |
| 相關 | agent 帳單與架構：Q217 快取斷點、清 context 帳單差 3.4 倍（送 GPT，2026-12-19）；多 agent 是否比單一 agent 強見 `one-hard-task-many-agents`（Q221） | 接 agent 團隊與架構系列，發佈時互連 |

系列區只當索引，每篇的完整紀錄仍在下面「自動研究」區。

## IBM 說書：IBM 先會的，後來都是誰的（規劃中，2026-12-22 開）

| 篇 | 題 | 主軸與關連 |
|---|---|---|
| 1 | Q137 IBM 怎麼把「系統」賣給企業（排隊） | 大型主機、顧問到 AI；接 Q136（統一超商和全聯，排隊），那題的 IBM 案子在這篇講完 |
| 2 | Q255 IBM 發明的資料庫，為什麼是別人發財（排隊） | SAP 是人從 IBM 出走，Oracle 是讀 IBM 的論文；論文公開加人才流動，原本只有 IBM 會的變成大家都會。Q194（拔掉 Postgres，排隊）只連過去 |
| 2 的下篇 | `oracle-17-year-rent`（Q191 現在的 Oracle） | 舉債蓋 AI 機房，第四大雲端商還是算力房東。不算 IBM 系列；是「AI 機房的錢」系列第 4 篇（見下節） |
| 3 | Q256 IBM 做出個人電腦，為什麼是微軟和 Intel 賺走（排隊） | 定標準的人不一定賺到錢；台灣相容機的部分接「品牌與代工」系列 |

IBM 2027 agent 預測（Q253）歸「AI 變快了，工作呢？」系列，不在這裡。

## AI 機房的錢（2026-12-23 開）

2026-12-23 定正篇 5＋番外 1，照一筆債的一生走；由系列自己的 thread 負責，不走每日自動研究。主軸：機房的債，最後都要靠某個人一直付錢；價錢看那個人是誰、他的錢到這筆債之間還隔著什麼、他答應付的時間有沒有比債長。2026-12-24 六篇全部上線並互連；整個系列的總結論在第 5 篇頁 12。

| 篇 | slug | 主軸 |
|---|---|---|
| 1 借錢 | `ai-datacenter-debt`（2026-11-24，Q18；2026-12-24 v2.7：更正 6,800 億是 2026 年前十個月、補反例「租客同樣是 Meta，還沒蓋好的機房要 9.6%」） | 誰替誰作保；podcast EP61 講過 |
| 2 換長債 | `datacenter-364-day-loans`（2026-12-24，Q267 v1.4） | 蓋到一半先借一年期短債，換不到便宜的長債時，差額誰補；「誰先賠」只引用第 1 篇 |
| 3 付利息 | `gpu-rent-vs-interest`（2026-12-24，Q08 v1.4；原稿在 `research/gpu-rent-vs-interest/`） | 租金漲了五成七，出租晶片的公司賺的還不夠付利息：差在有沒有別的生意一起付，和買機器的錢是自己賺的還是借的（雲端巨頭、SpaceX、CoreWeave 對照）；租金分化的原因引用 Q115 |
| 4 甲骨文 | `oracle-17-year-rent`（2026-12-24，Q191 v1.5） | 約 1,100 億美元由別人先墊，需求轉弱時哪一塊回到甲骨文身上；是 IBM 說書 Q255 的下篇，兩篇互連 |
| 5 市場打幾分 | `ai-debt-cds-vs-ratings`（2026-12-24，Q56 v1.7） | 收尾，含系列總結論：評等沒什麼動、市場價格先掉，該信哪一個 |
| 番外 台灣 | `nvidia-backs-rent-not-loan`（2026-12-24，Q268 v1.4） | 14 家銀行借 140.5 億元買晶片，輝達包租算不算保障；補第 1 篇台灣那一節 |
| 相關 | Q172 輝達會不會倒、Q115 算力品質與租金、Q182 算力怎麼分（都未發佈） | 只互相連結，不列入 |

## 家族傳承（規劃中，2026-12-24 開）

2026-12-24 定 5 集；由系列自己的 thread 負責，不走每日自動研究。主軸（暫定）：留給家人的是兩樣東西，錢和說了算的那一票，看各去了誰手上。題目與進度以 `research/questions.md`「家族傳承系列」為準。

| 篇 | slug | 主軸 |
|---|---|---|
| 1 三星 | 未發佈（Q122 排隊） | 12 兆韓元遺產稅繳完，李在鎔的持股為什麼反而變多；對照韓美藥品 |
| 2 巴菲特與豐田 | 未發佈（Q284 排隊） | 錢和投票權分開傳：股票幾乎全捐，三個孩子手上還有近三成投票權 |
| 3 台灣前 50 大 | 未發佈（Q285 排隊） | 哪些是家族在控制、用什麼抓住股份、公開資料看得到哪裡 |
| 4 爭產 | 未發佈（Q123 排隊） | 長榮有遺囑、台塑王家有信託，為什麼還是吵 |
| 5 失去公司 | 未發佈（Q286 排隊） | 大同、新光、大塚家具：沒傳好，還是本業先壞；查「富不過三代」的數字出處 |
| 相關 | R10 海外券商繼承（台灣人財商第 8 集）、`founder-came-back`（Q64）、Q51 豐臣秀長、`tsmc-top-customer-left-grew`（Q40，台達電）、Q280 員工持股信託 | 只互相連結，不列入 |

## 能源與碳：電費最後誰付（規劃中，2026-12-12 開）

都還沒發佈，先記關連；順序和進度以研究專案 `research/questions.md` 為準。四題共用「成本最後會不會進到電費和物價」這條線，發佈時互相連結，不重講。

| 題 | slug | 主軸 |
|---|---|---|
| 電價補貼 | 未發佈（Q31 排隊） | 台灣電價便宜嗎、凍漲的錢誰付 |
| 核電重啟 | 未發佈（Q153 送 GPT） | 核電重啟會讓電費變便宜嗎 |
| 碳費與碳交易 | 未發佈（Q164 送 GPT） | 每噸 300 元的碳費會不會讓工廠減碳、會不會轉嫁到電費物價 |
| 碳排揭露 | 未發佈（Q108 GPT 初稿 B） | 要公司揭露碳排，會不會真的減碳（Q164 講價格、Q108 講揭露） |
| 封鎖時的天然氣 | 未發佈（Q209 送 GPT） | 被封鎖時天然氣撐幾天（中油 8 天、法定 11→14 天、環團情境 81 天），差在分母；核電重啟是其中一個情境，接 Q153 |

## 經濟成長有感嗎（規劃中，2026-12-18 開）

都還沒發佈，先記關連。三題共用「GDP 很漂亮，為什麼一般人沒感覺」這條線，發佈時互相連結，不重講。

| 題 | slug | 主軸 |
|---|---|---|
| 景氣燈號 | 未發佈（Q59 GPT 初稿 A） | 連續紅燈為什麼沒感覺，燈號在量什麼 |
| 人均 GDP（日台韓 上集・總經） | 未發佈（Q270 排隊） | 戰後日本怎麼站起來、台韓怎麼追上，反超是哪一年、用哪把尺；產業轉移順序只連 `flying-geese-servers-back` |
| 人均 GDP（日台韓 下集・個經） | 未發佈（Q57 GPT 初稿 B） | 人均 GDP 超過日韓，台灣人真的比較有錢了嗎；加企業怎麼升級 |
| 薪資占比 | 未發佈（Q210 送 GPT） | GDP 成長 13.5%，受僱人員報酬占 GDP 卻掉到 41.27% 歷年最低，錢去了哪 |
| 相關 | 餐飲集團財報 Q213（排隊） | 六家上市餐飲集團每千元只賺約 61 元；分配的另一面，接 Q210，也接 Q99 餐飲自動化 |
| 相關 | 無薪假 Q220（送 GPT） | 減班休息剩 2,060 人、四分之三在金屬機電：景氣分化的另一個指標，接景氣燈號 Q59 |
| 相關 | 最低工資 Q250（送 GPT） | 明年漲到 30,900 元、說 261 萬人受惠：受惠人數怎麼估、小店有沒有少請人；底層薪資那一頭，接 Q210、Q213 |
| 相關 | 普發一萬第二輪 Q241（送 GPT） | 去年那一萬有多少變成消費：主計總處季資料、日本 2020 特別給付對照；接 Q175 稅收超徵（該不該發），這題只問發下去之後 |
| 相關 | 缺工缺在哪 Q257（排隊） | 29.6 萬個職缺分三種缺法：製造業最多、住宿餐飲職缺率最高、醫療照護補最久；接 `export-boom-jobs`（出口創高、工廠國人就業反而少）、`population-timetable`（人口）、Q28（AI 補不補得了）、Q250（最低工資） |
| 相關 | 客運找不到司機 Q277（送 GPT） | 只算客運一行的整本帳：票價、補貼、司機薪水，缺的是人還是錢；接 Q257「缺額不等於勞力短缺」 |
| 相關 | 交通罰單 265 億去哪 Q290（送 GPT，2026-12-24 收） | 罰款改成全數用在道安之後，總支出有沒有真的增加、車禍有沒有變少；跟 Q155（高齡換照）、Q261（輔助駕駛）只互相引用 |
| 相關 | 廚餘不能餵豬 Q291（送 GPT，2026-12-24 收） | 養豬場這條免費出路沒了，清運費落在店家、營養午餐還是垃圾費；接 Q213 餐飲集團的成本 |
| 相關 | 觀光逆差 Q292（送 GPT，2026-12-24 收） | 出國的人遠多於來台的人，對國家整本帳和對花蓮、墾丁店家是兩回事；Q81（新台幣為什麼貶）只當旁支 |

## 台股護盤：誰在撐盤（規劃中，2026-12-14 開）

都還沒發佈，先記關連；順序和進度以研究專案 `research/questions.md` 為準。兩題配成上下篇：政府護盤對公司護盤，發佈時互相連結。

| 篇 | slug | 主軸 |
|---|---|---|
| 上 國安基金 | 未發佈（Q151 GPT 初稿 A） | 國安基金第十次進場，護盤有沒有用、錢從哪來 |
| 下 庫藏股 | 未發佈（Q176 送 GPT，2026-12-14 收） | 12/11 上百家公司宣布買庫藏股，公告上限和實際買回差多少 |
| 相關排隊 | 未發佈（Q263 送 GPT，2026-12-22 收） | 台灣主權基金的錢從哪來、賠了算誰的：長期海外投資，不是護盤，跟 Q151 對照 |
| 相關排隊 | 未發佈（Q273，2026-12-23 收） | 證交所、期交所是民營公司，董事長慣例由官派董事接任，跟各國交易所比正不正常：講的是交易所歸誰，不是護盤；另接 Q247（預測市場自稱期貨交易所） |
| 相關（台灣人財商番外二） | 未發佈（Q280，2026-12-24 收） | 員工持股信託是福利、護盤，還是好公司的指標：講員工那一邊，跟 Q176（庫藏股對股東）對照；光寶「買回轉讓員工」兩題都用得到 |

## 2026 系列（已發佈）

**保險課**
- `japan-insurer-bailout-report-1`（上篇，11-21 二校 v0.2）：中國政府補錢給保險公司，等於要爆炸嗎？不是，墊子變薄先加厚
- `japan-insurer-bailout-report-2`（下篇）：保險公司倒了帳單寄給誰（保戶、同業、接手公司、納稅人四種分攤）
- `japan-insurer-bailout-report-extra`（番外）：活太久誰來保，國家開的保險不會倒、只會改數字

**Meta 詐騙**（取代 5 月版 `meta-lawsuit`，該篇已過時）
- `meta-lawsuit-1`（上，v0.4）：一筆被騙的錢經過幾隻手
- `meta-lawsuit-2`（下，v0.1）：知道這批有假算不算知道，各國蓋了四種章

**不讀之後**（取代 `uncle-bob`）
- `no-read-1`：Uncle Bob 不讀程式碼，改讀規格
- `no-read-2`：Lauren Tan 審查壓到最底，改看證據
- `no-read-3`：檢查交給機器，校正量具（Claude Code 團隊）

**分層讀法**
- `layers-of-llm`（上）：不是誰追上誰，而是哪一層（美中 AI 與半導體）
- `no-exchange-rate`（下）：AI 支出的三本帳、四種單位。同時是「AI × 企業軟體」那條線的第三篇。12-02 頁首加一行 NEXT 連到續篇，原文未動
- `who-is-using`（番外一）：貨到哪、票開給誰、誰在用
- `who-is-using-micro`（番外二，v0.4 2026-12-07 加各家訂閱倍數表 16 列、聊天與企業方案；舊版 `research/who-is-using-micro/`）：月租沒變，單價在改
- `who-reads-the-meter`（續篇，接 `no-exchange-rate`，12-02 v0.2.1）：錶還沒校，度數已經加在一起。token 當計費單位成立，當度量衡還不成立；從《Token經濟》一書出發，中國、美國、歐洲對照。對讀 `who-is-using-micro`

**AI × 企業軟體**（紀錄系統這條線）：`incumbents-are-coming`（主篇，工作比紀錄大：a16z 四級梯子與既有大廠往上爬，12-02 v0.2.4，第 13 節有一則 12 月補記，含 Wilkinson 長文的對讀，連到 `wealth-ladder-6`）→ `layers-melting`（番外，分層融化：SoR／SoE 這些詞的來歷，哪幾層先融，12-02 v3.1）→ `no-exchange-rate`（第三篇，見上）。對讀 `ai-platform-2026-12`：剩下的紀錄層怎麼開門，四家廠商怎麼對外部 agent 計費。三篇頁首都有「這個系列」連結，12 月的補記只加不改原文

**財富階梯**（Debug 人生，以《財富階梯》的六階當索引）：`wealth-ladder-6`（第六階個案，12-02 v0.3：還在梯子上的人說，梯子要斷了。Andrew Wilkinson 與 Tiny 的帳按年份拆開）。對讀 `incumbents-are-coming` 第 13 節（他那篇軟體末日長文的論點查核）、`winners-win-themselves`（集中與分散）。其餘各階還沒寫

**知行筆記**：`dankoe-one-day`（有效成分三樣）→ `knowing-is-dear`（行變便宜、知還貴）→ `practice-on-purpose`（實作篇：順便學會的要另外練） → `learning-styles-teach-the-content`（第四篇，Q78：「你是哪一型」的測驗，教法跟著要學的東西走；2026-12-08 上線，practice-on-purpose 文末同時加「下一篇」連結）

**Slotbound 案卷**：`slotbound-case`（玩法好改也好抄）→ `slotbound-case-2`（一句話的遊戲，八小時帳單）

**韓劇中間層**：`credit-line-changed`（製作著作換了名字）→ `nameless-made-famous`（手藝帶得走，版權帶不走）

**分散筆記**：`winners-win-themselves`（贏家會自己贏）→ `not-extra-money`（股息不是多出來的錢）。後續 `winners-on-the-list`（11-22 v0.2）：贏家是名單上的台積電

**AI 平台地形**：`ai-platform-2026-10`（上，Zeabur 之後每一層都要能說不）→ `ai-platform-2026-11`（下，帳單印著誰的名字）→ `ai-platform-2026-12`（第三篇，12-02 v0.3.3：抄本人手一份、正本只有一扇門，既有系統的讀與寫分兩個窗口；對讀 `incumbents-are-coming`、`layers-melting`）。上、下篇頁首有 NEXT 連到後面幾篇；`ai-platform-2026-11-cf`、`workers-ai-appendix` 是選 Cloudflare 的實戰帳與番外

**驗收筆記**：`unlimited-token-report`（無限的是 token、有限的是驗收）→ `million-cores-report`（下篇：百萬 CPU 是用來驗的）→ `fomo-flyer`（番外，推測）

**LLM 使用者差異／鏡子**：`ai-mirror-1`（上篇，同一個工具為什麼結果差這麼多）→ `ai-mirror-2`（下篇，鑑別力寫成 repo 裡可執行的工件）→ `ai-mirror-3`（第三篇，測試在測什麼）；延伸一 `agent-survival-2026h2`（2026H2 Agent 生存指南）→ 延伸二 `everyone-an-architect`（人人都是建築師，原本自標第三篇，11-24 改標）；相關 `no-read-1`。2026-11-24 改 v3 後換新 slug 發佈，`ai-amp-or-mir`、`ai-amp-or-mirror-2`、`llm-testing-essence` 是 v1 舊版（owner 是別組，inbox 改不了），已被 `ai-mirror-1`／`-2`／`-3` 取代

**退休**：見上面「退休」一節。

**架構系列**（工程師向）：`agent-arch` → `agent-arch-2` → `agent-arch-3` → `agent-arch-4` → `agent-arch-5` → `agent-arch-6`；平行：`test-agent-arch`、`actor-to-durable-objects-v2`（最新版，同題舊版 `actor-to-durable-objects*`）

**jevlike**：`jevlike-tw-script`（繁簡字形，只在 R2）、`jevlike-primer`、`jevlike-audio`（這條線收了）

**91APP**：`91app-breach-findings` → `91app-inner-doors`（續報）

**外送專法**：`delivery-pay-floor`；`second-read`（二校，更正說明欄）

## 退休（三部曲已上線；續篇 3 集＋1 番外，規劃中，2026-12-24 定）

題目、順序以 `research/questions.md`「退休系列」為準。三部曲算「錢夠不夠」，續篇講「要用的那天拿不拿得出來」。

| 篇 | slug | 主軸 |
|---|---|---|
| 三部曲 1 | `three-pensions-plain` | 三筆退休金，只有一筆寫著你的名字 |
| 三部曲 2 | `retire-floor-basics` | 一千萬夠不夠，先問地板有多硬 |
| 三部曲 3 | `retire-floor-playbook` | 實戰篇：退休金的用法用量 |
| 三部曲 番外 | `rent-ratio-or-scale` | 租與買，差的是盤子 |
| 續 1 錢一次到手 | 未發佈（R11） | 60 歲領出勞退那一大筆，一次買還是分批買；要不要再平衡 |
| 續 2 身體先倒 | 未發佈（R09） | 失能險、長照險、政府長照三把尺，同一場病為什麼有的賠有的不賠 |
| 續 3 錢卡在房子裡 | 未發佈（R08） | 以房養老：每月拿多少，人走了以後債誰還 |
| 番外 提早不上班 | 未發佈（Q260） | 「40 歲靠投資退休」的故事漏掉哪幾行，換成台灣勞健保怎麼算 |

**相關**：`bysq-report-tw-case`（只在 R2）、`bysq-report-twvt`、`forties`、`four-percent-rule`、`japan-insurer-bailout-report-extra`（四國年金、長照和退休帳戶比較）。

**跟台灣人財商的分工**（2026-12-24 兩邊對過，兩個系列不合併）：失能與長照歸 R09，父母留下的債、三個月期限和查遺產歸 R08，怎麼投和再平衡歸 R11；美國遺產稅歸 R10；Q97 只講誰開 TISA、錢是不是新存的，自提試算連 `three-pensions-plain`，各國帳戶比較連 `japan-insurer-bailout-report-extra`。只連結不列入：Q203、Q262、Q196、Q26。

## 自動研究（bot 發佈）

- `ai-headcount-ledger`（2026-11-23，Q02；v0.3 起走 inbox，原稿在 `research/ai-headcount-ledger/`）：AI 省了人，年報裡對得到哪一格（七家公司對帳）。是 W47 第一批公開的自動研究。 相關排隊：Q171（裁員說「因為 AI」是真的還是藉口，送 GPT 12/13）。 相關排隊：Q192（勞動部 AI 指引沒有新義務：AI 參與錄取、考核、解僱出錯時責任落在哪條法律，2026-12-16 收）。 相關排隊：Q206（AI 高曝險產業生產力快 6 個百分點、使用者說能做 44%、失業率和薪資沒變：三組數字的分母）。
- `ai-datacenter-debt`（2026-11-24，Q18；原稿在 `research/ai-datacenter-debt/`）：借得到的，替借不到的作保（AI 機房的錢有多少是借的，含 Nvidia 的循環融資）。 相關排隊：Q172（輝達會不會倒：自由現金流扣回購與投資客戶、表外承諾、台灣出貨調查；12/16 併入「Amazon 付款期限延到一年、交貨認列但晶片沒電、再拿晶片抵押借錢」的循環說法，排隊 12/13）。；Q181（Cloudflare 四條生意與 86 億 CPU 長約：供應方用自有現金先蓋，單一客戶集中；給 agent 跑的 CPU、非人類流量過半、AI 爬蟲收費） 相關排隊：Q191（甲骨文 7 GW：自己籌 200 億、其餘 1,100 億靠客戶預付、客戶自帶硬體、供應商借款，需求轉弱誰先扛，2026-12-16 收）。；Q267（364 天過橋貸款蓋機房：Core Scientific、TeraWulf，短債換不到長債時誰先賠；跟 Q56 信用定價、Q08 租金收入分工，排隊 2026-12-23）。
- `ai-power-which-segment`（2026-11-26，Q41 v2；12/4 v2.1 補 NVIDIA 800V 名單兩個版本（6 或 7 家）；原稿在 `research/ai-power-which-segment/`）：說「AI 缺電」之前，先問缺的是哪一段電（電網到晶片七段，機房外用年算、機房內用季算；含 NVIDIA DSX Ready、固態變壓器）。v1 以台達為主角，Clarence 要求主軸重來，v1 留在原稿資料夾沒上線。
- `power-makers-keep-the-money`（2026-12-04，Q67；同日 v1.1 更正（光寶 800V 規格時程、董監質押等）；v1.2 補三家 5.5 kW 效率實測、80 PLUS 型號、標檢局 30–750 kW 公告、104 職缺、飛宏專利、康舒現增；v1.4（12/5）補新一代 80 PLUS 實測、康舒 OmniOn 價格分攤、飛宏保固準備與召回查詢、反例新巨；v1.5 2026-12-07 拿掉製作痕跡；舊版在 `research/power-makers-keep-the-money/`）：都做電源，差在賺來的錢留不留得住（台達、光寶、康舒、飛宏三率與 EPS、康舒費用拆解、部門別、技術階梯、充電樁門檻、財報之外的領先指標）。接 `ai-power-which-segment`。
- `ai-19-percent-40-hours`（2026-11-26，Q23 v2；原稿在 `research/ai-19-percent-40-hours/`）：「AI 讓工程師慢 19%」和「AI 能做 40 小時的工作」是同一家說的（METR 兩把尺、2025–2026 改過幾次數字、你的工作先問是哪一種題）。v1 沒上線，留在原稿資料夾。 相關排隊：Q179（英國稅務局 Copilot 試驗：自填省時換算成 7,500 萬英鎊，對照 METR 實測）
- `ai-built-it-few-users`（2026-11-27，Q24 v3；2026-12-08 v3.1 收窄三處：5.4 萬只有九月、四個公開案例沒交代事前有沒有算、Firestore 是超過免費額度後付費（硬上限分組改成一對三），舊版 `research/ai-built-it-few-users/report-v3.html`；原稿在 `research/ai-built-it-few-users/`）：AI 幫你做出來了，一開始很順是因為人還少（方法夠你做出來，省不掉的是驗證、權限、回復、上限四件事；有背景的人都會撞）。接 `ai-19-percent-40-hours`（METR）、`funclass-cost-case-study` 和 `reef-chart`（撞礁案例）。v1、v2 沒上線，留在原稿資料夾。
- `ai-rack-taiwan-share`（2026-11-29，Q32；原稿在 `research/ai-rack-taiwan-share/`）：一台 AI 機櫃賣 100 元，台灣賺約 9 元（中間情境；鴻海、廣達、緯創毛利率 4.75%–6.02%，五家台灣大廠的營業利益近八成在台積電）。 相關排隊：Q165（管制變嚴對台灣伺服器廠接單的影響，送 GPT 12/12）；Q166（AI 晶片走私有沒有用、多貴、貨從哪一段流出，排隊 12/13）。 相關排隊：Q172（輝達財務義務對台灣供應鏈的影響，排隊 12/13）。 相關排隊：Q207（美國先進製程晶圓廠座數，台積、三星、Intel、Tesla 比產能，排隊 12/18）。
- `export-boom-jobs`（2026-11-29，Q33；v2 2026-12-11 改用勞動部表 12-2／12-4、主計總處薪資與生產力表 2／表 20 的官方數字，工廠國人 −2.2 萬、移工 +4.5 萬；舊版 `research/export-boom-jobs/report-v1.html`，改動在 `verify-v2.md`；原稿在 `research/export-boom-jobs/`）：出口多了快六成，多出來的工作大半不在新聞裡（國人製造業就業在減，增加的是移工和常住口徑）。下篇是 Q60（AI 把工廠帶回台灣了嗎），排隊中。
- `ai-fewer-junior-bootcamps`（2026-11-29，Q01；原稿在 `research/ai-fewer-junior-bootcamps/`）：轉職班少近七成，大半掉在 ChatGPT 之前（產業新尖兵數位資訊類、訓後就業率、資策會 Java 班的 AI 時數、AppWorks School 與 ALPHA Camp 收場）。 相關排隊：Q204（AI 代寫求職信之後雇主改看信譽，沒評價的新人吃虧）。 相關排隊：Q278（資工系只剩天才能念？這篇講非本科的轉職班，Q278 講本科的資工、電機畢業生，並把美國和台灣、軟體和半導體分開看；另接 Q257 缺工）。
- `quartz-ai-work`（2026-11-29，R06；原稿在 `research/quartz-ai-work/`）：別拿瑞士錶活回來這件事安慰自己（量剩一半、價錢兩倍半、人剩七成，長大的只有最貴那一段）。取代 2025 的 `quartz-crisis`、`paradigm-shifts`。 相關排隊：Q204（AI 代寫求職信之後雇主改看信譽，沒評價的新人吃虧）。
- `ai-earns-money-sim`（2026-11-29，Q35 v2；原稿在 `research/ai-earns-money-sim/`）：別把模擬裡的一萬趴當成 AI 會賺錢（FoodTruck／Vending-Bench 是模擬，真錢帳戶 38 個賠 31 個；v2 補 X 上 12 則「AI 自己賺錢」貼文，能驗證的進帳都來自賣指南、代管、代幣）。v1 沒上線，留在原稿資料夾。
- `ai-lab-internal-models`（2026-11-29，Q36 v2；12/3 v2.1 更正 63 天口徑、拿掉「領先兩到四個月」；原稿在 `research/ai-lab-internal-models/`）：AI 公司藏的模型只早你幾個月，差的是用量和名單（METR 對 Anthropic 的評估、METR 是誰；v2 補 OpenAI、Google 內部模型的時間差和分級存取）。METR 相關口徑見研究專案 `research/topics/METR.md`；接 `ai-19-percent-40-hours`（METR 兩把尺）。v1 沒上線，留在原稿資料夾。 相關排隊：Q182（AI 公司算力有多少給外部用：Anthropic、Google、OpenAI、SpaceX／xAI 內外部分配；12/17 併入 Anthropic 12/15〈Evidence from scaling agents at Anthropic〉：內部約 4.3 萬個 agent、員工的 8 倍）；Q184（迴圈式模型：Grok「1.7T 勝 2.5T、1.8T 迴圈版更好」這種沒推出的模型宣稱怎麼看；跟 `loop-engineering` 名字像但無關）
- `claude-sabotage-slower-not-worse`（2026-12-07，Q72；原稿在 `research/claude-sabotage-slower-not-worse/`）：Claude 暗中破壞 AI 研究？實驗量到的是變慢（Fable 5 上市頭兩天的隱形限制已撤回、Fable 5.2 訓練時壓低兩項研究能力、預研究「做得更多、更慢」；揭露本節目用 Claude）。接 `ai-lab-internal-models`；podcast EP44、EP54。
- `vietnam-goods-not-money`（2026-12-01，Q61，上篇；原稿在 `research/vietnam-goods-not-money/`）：都說去越南設廠，貨去了，錢沒有跟上（越南占美國進口比重八年近四倍，到位外資每年只多一成上下；外資工廠每出口 100 元同時進口 94 元；馬來西亞、泰國接到資料中心，越南接到組裝）。下篇 `flying-geese-servers-back`。
- `flying-geese-servers-back`（2026-12-01，Q62，下篇；原稿在 `research/flying-geese-servers-back/`）：日本→台灣→東南亞的轉移鏈只在成衣和鞋成立，電子從一開始就沒排隊，伺服器的進口來源往回走（2025 年美國進口的處理單元 HS 8471.50，按金額九成來自墨西哥和台灣，越南 0.8%；東南亞接到的是零件）。只補了 `ai-rack-taiwan-share` 的進口來源；AI 整櫃最後在哪裡組裝仍待查。2026-12-01 修正措辭：進口金額占比不等於整櫃組裝占比，舊版存 `research/flying-geese-servers-back/report-v1.html`。 相關排隊：Q259（泰國電動車贏過傳統車了嗎，日系車廠靠油電和出口撐著；也接 `china-subsidy-builds-through-losses`）。 相關排隊：Q271（車子的王座輪到中國了嗎、全世界都是比亞迪嗎：產地、品牌、資本、獲利四把尺；開場接 `japan-white-goods-transfer`／EP15 的白電，泰國一國只連 Q259，補貼只連 `china-subsidy-builds-through-losses`，2026-12-23 收）。
- `sms-otp-who-pays`（2026-12-01，Q49；原稿在 `research/sms-otp-who-pays/`）：換掉簡訊驗證碼，補到的是最小的那個洞：網銀的錢被轉走誰賠（盜轉、木馬、被騙轉三條路各對到哪條法規、誰舉證；11 月 165 財損 52.7 億、假投資約四成；英國被騙轉退款 61% 對照；金管會 14 項自評與簡訊 OTP 退場時程）。 相關排隊：Q202（台壽 54 萬人個資外洩、新壽跳過 OTP，外洩後能賠多少，送 GPT 2026-12-17；跳過 OTP 那段引用這篇）。 相關排隊：Q215（1Password 被駭 post-mortem，選 Google／Apple 內建密碼管理是不是比較安全，只解釋取捨；接 Q68 帳號被鎖、Q202 個資外洩）。 相關排隊：Q281（2026-12-24 收，cloudfront.net 在台灣被 DNS 封鎖：防詐封鎖誰下令、誰查核、錯了誰負責；跟下面兩篇密碼學不同）。
- `ai-crypto-one-missing-bit`（2026-12-02，Q71；12/3 v2 加 NSA／八家公司後量子聲明更新，標題改「AI 還沒公開算開你的網銀，但換鎖的時鐘撥快了」；12/8 v2.1 加「12 月 5 日之後」、Cloudflare 提前到 2027、連到續篇；原稿在 `research/ai-crypto-one-missing-bit/`）：AI 沒算開你的網銀，逼台灣換證的是少 1 個位元（Anthropic 格密碼論文與 CIRG 評估：對 ML-KEM／ML-DSA 不實用；RSA 公開紀錄 896 位元；TWCA 5.3 萬張憑證撤換；後量子遷移時程；三個網路說法查證）。延伸 `zkp-report`。 相關排隊：Q189（AI 駭客打進美國約 80 個機關：漏洞公布到被打的時間是不是被 AI 壓到比修補還快，送 GPT 12/15）。
- `crypto-lock-change-has-a-date`（2026-12-08，Q120 v1.2，Q71 續篇；原稿在 `research/crypto-lock-change-has-a-date/`）：沒有人說哪一把鎖破了，但換鎖有了日期（Anthropic／OpenAI 12/5 聲明、NSA 公告排除法、Chrome 與 Windows 2027 封鎖 P-256 憑證機構、台灣 24 家銀行憑證鏈、比特幣 12/5 急跌、憑證效期縮短、IoT 換演算法的成本）。 相關排隊：Q189（攻擊方用 AI 之後的修補時鐘）。 相關排隊：Q200（網傳 GPT-6.3 Astra 猜骰子、聽鍵盤側錄密碼是真是假；講偷看偷聽的側通道，不是破解加密）。
- `founder-came-back`（2026-12-03，Q64 v2；12/4 v3 補法務長 Teter 閉門作證與 12/3 參院公開聽證；原稿在 `research/founder-came-back/`）：創辦人回來了，不等於沒事了（黃仁勳辭職 11 天又復職、回鍋執行長平均成績比新人差、Nvidia 年報不點名、Tesla 點名 Musk 卻沒有接班人、SpaceX 招股書、被踢走回不去的 CEO、12/1 證詞的 EAR「知情」分階、美超微與上海機櫃案）。 相關排隊：Q165（AI 伺服器轉運到中國，台灣廠商的責任與管制工具，送 GPT 12/12），發佈時互連。 相關排隊：Q242（輝達改成只租不賣、BIS 12/18 把 10 家台灣公司列入實體清單，送 GPT 12/19），接 Q165、Q166。 相關排隊：Q166（百度 GitHub 報告疑露出 B300 集群：走私有沒有用、成本高多少、靠輝達客戶還是台灣供應鏈，排隊 12/13）。 相關排隊：Q172（輝達 10-Q 的內控與台灣出貨調查，排隊 12/13）。
- `spacex-impossible-vs-elon-dates`（2026-12-07，Q100 v2，併入 Q45 Tesla／SpaceX 合併；同日 v2.2 加 Tesla 8-K 合併談判終止（舊版 `research/spacex-impossible-vs-elon-dates/report-v2.1.html`）；v2.1 回應 Musk「會遲到但一定交付」，加準時／提早 6 件，九件改稱「最有名的九個日期」；原稿在 `research/spacex-impossible-vs-elon-dates/`）：Elon 說做得到的多半成真，他說的日期九件準時零件；「12 月合併」不是他說的。接 `founder-came-back`；Robotaxi 對帳（`elonmusk`、`tesla-vs-waymo`、`ray-on-robotaxi`）待 R02 重製。
- `spacex-earns-on-starlink-spends-on-ai`（2026-12-11，Q127 v1.1，Q100 下篇；原稿與 v1 在 `research/spacex-earns-on-starlink-spends-on-ai/`）：SpaceX 賺錢靠 Starlink，花錢蓋 AI 機房，AI 營收三分之二來自同一個房客（2026Q3 10-Q：AI 部門營收 51.9%、Customer B 34.5%、營業利益 85% 在 Starlink、資本支出 84% 在 AI；Colossus 2 進度與 30 天翻倍；Grok 日期；Anthropic 利益揭露）。12/11 上篇補「這個系列」與兩處下篇連結。
- `starlink-price-up-not-just-rural`（2026-12-11 首發 v1.2，2026-12-12 v2 整篇重寫，SpaceX 系列第 3 篇；原稿、v1–v1.2 與 v2 研究筆記在 `research/starlink-price-up-not-just-rural/`）：照 Clarence 的順序重排：BEAD（424.5 億美元，2025-06 改最低價得標）→ 四種手段 → 不拿補助的原因 → 漲價是真的（Hasan 普查：新客戶報價變貴 3,560 萬地點 vs 變便宜 360 萬）→ 別的業者為什麼不來（HughesNet 破產）→ 頻譜三件事 → 台灣。附錄 I 是對 v1.2 的更正表。發射成本留給第 4 篇 Q162。slug 沿用首發。
- `ai-plays-diablo-hand-or-brain`（2026-12-07，Q79 v1.2；原稿與舊版在 `research/ai-plays-diablo-hand-or-brain/`）：AI 會打暗黑 4 了，先問它是手還是腦。Grok 看畫面打遊戲 vs Tesla FSD 端到端（v12 換掉 30 萬行 C++、v15 Reality View、25 倍是 Tesla 自己的說法、仍要人監督）。接 `spacex-impossible-vs-elon-dates`。 相關排隊：Q190（OpenAI Skydive 打英雄聯盟 44 分鐘贏了：已上架的通用電腦操作產品，同樣問手還是腦，2026-12-15 收）。
- `ai-money-in-dc-anthropic-nvidia`（2026-12-04，Q87；原稿在 `research/ai-money-in-dc-anthropic-nvidia/`）：13 萬美元查得到，買通查不到（`founder-came-back` 的下篇：Anthropic 員工捐款給三位眾院主席 134,250 對上 FEC 原始申報、Public First Action 與 super PAC、三家遊說、Nvidia 的就職捐款和宴會廳、參院聽證問到的錢；執行者是 Claude，有利益揭露）。 相關排隊：Q173（Amodei 那些爭議言論是原話還是媒體改寫，逐條回原文，排隊 12/14）。
- `taipei-urban-renewal-math-queue`（2026-12-04，Q66；同日 v2 加危老 vs 都更對照表和圖，v3 補公辦都更三段門檻，v4 改寫成入門版（TLDR＋圖解、建商那一半、大陳 vs 頂溪、送件到動工流程）；v5 算例改正（室內只看抵給建商幾成，台北個案 31–54% 範圍）、主軸改「多數也不好湊」、新增「225% 從哪來」；原稿在 `research/taipei-urban-renewal-math-queue/`）：都更不必全體同意，卡在算術和排隊（雙北都更同意門檻、225 與容積上限算術、危老 vs 都更、雙北地方獎勵辦法與自治條例、大街廓 300%、5099、頂溪公辦都更、選後政見）。接 `chunghe-yonghe-story`；Q27 老屋口徑見附錄。
- `starbucks-15-dollar-still-there`（2026-12-05，Q70；同日 v1.1；v1.2 2026-12-07 拿掉製作痕跡；舊版 `research/starbucks-15-dollar-still-there/`）：罵了七週，那 15 元還在（去冰補滿收費沒改、常態優惠早就綁在統一集團的卡和點數、統一超營收照不到星巴克、股價沒有證據）。 相關排隊：Q185（金星買一送一是不是業績掉：統一星巴克營收淨利、促銷頻率、路易莎與超商咖啡）
- `rate-hike-principal-month`（2026-12-05，Q58；同日 v1.1 補逐題答案、標題適用範圍、斷頭潮量級；v1.2 2026-12-07 拿掉製作痕跡；舊版 `research/rate-hike-principal-month/`）：該怕的不是央行升息，是開始還本金那個月（新青安「3+3」補貼退場、寬限期到期時間表、半碼月付試算、存款族與房貸族）。央行 12/17 理監事會後可能更新。
- `factory-back-not-jobs`（2026-12-05，Q60，接 `export-boom-jobs`（Q33）的下篇；v1.2 2026-12-07 拿掉製作痕跡；舊版 `research/factory-back-not-jobs/report-v1.1.html`）：別把「工廠回台」當成工作回來了（在台生產比重算的是訂單金額；搬線的是貿易戰、拉高比重的是 AI 訂單；電子資訊業僱用 +2.9% 但被其他行業蓋過；愈新的投資案愈吃資本）。 相關排隊：Q207（最先進的那一段往美國走：台積、三星、Intel、Tesla 在美國的 EUV 世代廠座數與產能，排隊 12/18）。
- `account-locked-everything`（2026-12-05，Q68；v1.1 2026-12-07 重整並加入樂高 YouTuber 被告案例；舊版 `research/account-locked-everything/report-v1.html`）：帳號被鎖，停的是全部，先留一條後路（Google 停用一級影響整個帳號；EU DSA 透明度報告的停權與申訴推翻數；誤判率沒有數字）。
- `globalization-cheap-only-shippable`（2026-12-07，Q101 v1.2；原稿在 `research/globalization-cheap-only-shippable/`）：全球化只讓裝得上船的東西變便宜，而且是 19 世紀才開始（香料價差三種時期、貨櫃化、美台 CPI 分項、iPhone 與比亞迪海鷗、304 不鏽鋼鍋的礦到貨架、中國衝擊與消費占比、各國對中國電動車關稅）。下篇 下篇 `china-subsidy-builds-through-losses`（Q132，2026-12-15，頁尾「這個系列」互連）；接 `export-boom-jobs`、`flying-geese-servers-back`。
- `china-subsidy-builds-through-losses`（2026-12-15，Q132 v1.3，Q101 下篇；原稿、v1–v1.2 與各版核對紀錄在 `research/china-subsidy-builds-through-losses/`）：誰都在補貼，中國差在補得多、虧了還繼續蓋（面板、太陽能、造船、記憶體、電動車的補貼帳；日韓也補也救過虧損公司，但比率低、救完多半退出；算得出因果的只有造船）。
- `app-cheap-second-shop-hard`（2026-12-07 首發，2026-12-11 Q69 v1.5；原稿、v1.4 與 v1.5 檢查紀錄在 `research/app-cheap-second-shop-hard/`）：Squire 買店是第二步；「先下場」的成功率沒有人直接量過，最接近的是各行各業新公司排進前千分之一的比例（同產業受雇三年以上 0.22%、沒做過 0.11%，是相關不是因果）；iCHEF 走完同一條路，成交 3,200 萬美元；AI 讓寫變便宜，賣沒有資料顯示變便宜。h1 沿用 v1.4。下集 `ai-apps-more-made-few-paid`（12/11 頁 08 改成連結）；連回分層系列與 `ai-built-it-few-users`。
- `ai-apps-more-made-few-paid`（2026-12-11，Q131 v1.1，Q69 下集；原稿、v1 與檢查紀錄在 `research/ai-apps-more-made-few-paid/`）：AI 讓一般人做得出來之後，做出來的變多了（App Store 2025 新上架約 55.7 萬，訂閱制 App 每月新上架四年約 7 倍，是個數不是人數），收得到錢的還是少數（兩年內月收 1,000 美元約六分之一、一年後月收中位數約 72 美元；2025 後上架占訂閱收入 3% 是 Appfigures 全市場估計）；「自己用划算」要三個條件；連到 `ai-built-it-few-users`。
- `korea-starbucks-tank-day-seven-signed`（2026-12-07，Q93 v1.1；原稿在 `research/korea-starbucks-tank-day-seven-signed/`）：說是問了 AI，七個人簽了，沒有人喊停（韓國星巴克 5/18「坦克日」文案撞上 1987 南營洞拷問致死案的警方說詞；AI 只有員工一方說法；四層報告七人合議；兩季虧損原因分不開；揭露本節目用 Claude）。互相連結 `starbucks-15-dollar-still-there`（兩家都是在地授權經營商，不做上下篇）。
- `death-bet-mutual-aid`（2026-12-08，Q77 v1.1；原稿在 `research/death-bet-mutual-aid/`）：賭誰先死查不到判決，互助會縮水判決裡有（台中往生互助會與死亡賭局、台電等國營事業互助基金人少給付縮水、65 歲以後喪葬給付的正規管道 20 項）。
- `learning-styles-teach-the-content`（2026-12-08，Q78 v1.2，知行筆記第四篇；原稿在 `research/learning-styles-teach-the-content/`）：「你是哪一型」的學習測驗，教法跟著要學的東西走，不是跟著你的型（CASI 手冊 Thinker／Doer／Watcher、配對假說統合分析、台師大神經迷思調查摘要）。
- `robot-ramen-how-many-shops`（2026-12-08，Q99 v1.1；原稿在 `research/robot-ramen-how-many-shops/`）：機器人煮拉麵上新聞了，先問幾家店：工廠用了幾十年，門市為什麼才開始（照 ISO 8373 分機器人與自動化設備；量產的是送餐和補貨，不是煮食；中國 vs 日本工業機器人；全家、Lawson 遠端操作補貨收訓練資料）。 相關排隊：Q269（人型機器人誰領先：Agility、Figure、Tesla 對中國的智元、宇樹、優必選，比付費客戶、工時、介入次數；餐飲門市只引用本篇，2026-12-23 收）。
- `china-models-two-ledgers`（2026-12-09，Q102 v1.2；原稿與舊版在 `research/china-models-two-ledgers/`）：說中國模型是抄的，說封鎖沒用，兩句都只對一半（訓練帳：中國算力約一成、MoE 架構、蒸餾指控只撐得起後訓練、中國國產晶片約占四成；跑的帳：電腦跑得動的 20 GB 和排行前段是兩群模型、開放權重排名、Router 價格、台灣只管 DeepSeek 雲端服務）。互相連結 `ai-short-drama-money-to-bytedance`。
- `ai-short-drama-money-to-bytedance`（2026-12-09，Q103 v1.3；2026-12-21 v1.4 補 12/1 中國廣電總局八項措施、使用時間、台灣年榜；原稿與舊版在 `research/ai-short-drama-money-to-bytedance/`）：AI 短劇贏了上架數，錢繞回字節（中國官方 94% 與中國視聽協會 64% 兩套口徑、AI 短劇製作流程與每分鐘成本、七成收入來自廣告、字節四環：即夢／巨量引擎／紅果抖音／番茄小說、抽卡師像流水線底層、真人演員衝擊由下往上、盜版與 YouTube、台灣紅果衝上免費榜）。互相連結 `china-models-two-ledgers`。
- `decimal-thief-no-verdict`（2026-12-12，Q142 v1.1，單篇、不屬系列；原稿、v1 與檢查紀錄在 `research/decimal-thief-no-verdict/`）：小數點神偷查無判決，最早原文是 1977《紐約客》的假設句；有文件的積少成多案件拿的不是利息零頭；愛國者飛彈 100 小時偏 687 公尺；台灣存款利息算到元、四捨五入寫在條款。主軸：零頭不是被偷走的，是被規則決定的。
- `jetbrains-first-loss-spends-faster`（2026-12-17，Q140 v1.2，單篇、不屬系列；原稿、v1、v1.1 與審稿在 `research/jetbrains-first-loss-spends-faster/`）：JetBrains 第一次虧錢，客人沒跑，是它自己花得比賺得快（捷克公司 2025 淨損主要是匯損 15.2 億克朗；營業利益率 30.5%→4.7%，新增服務費用七成付給自家關係企業；IDE 授權費還沒被搶走，被拿走的是新長出來的那一段；集團合併報表未取得）。互連 `harness-probe-report`、`who-is-using-micro`、`ai-apps-more-made-few-paid`。
- `life-system-most-dont-need`（2026-12-18，Q161 v1.3；原稿、v1–v1.2 與審稿、頁 07 核對紀錄在 `research/life-system-most-dont-need/`）：要把人生放進系統嗎？要當正本的那幾樣，已經有人替你管（健康存摺 1,248 萬人；歷代工具留下一到兩成多；Muse 三個月約六成四下載是廣告買的；Link 虛擬卡在 PChome 實測刷過，但官方名單沒台灣）。系列：一般人 + AI。
- `musk-code-ends-typing-shrinks`（2026-12-18，Q143 v1.1，單篇、不屬系列；原稿與 v1 在 `research/musk-code-ends-typing-shrinks/`）：馬斯克說寫程式年底消失：AI 直出機器碼到 12 月沒有發生，在變小的是人親手打字（2/10 xAI 全員大會原話、傳了兩輪的轉述鏈、GitHub 代理人合併請求 17%→40%+、職缺）。同一段話的 Grok「兩到三個月最強」沒兌現，已補進 `spacex-impossible-vs-elon-dates` v2.3。
- `ai-watch-pin-old-trick-anyone-can-try`（2026-12-18，Q200 v1.2，單篇、不屬系列；v1.2 補頁 03「我們自己試」：PIN 測試素材 Codex 與 Claude 都不做，改數拇指點幾下，見 clarencechien/astra63poc；原稿、v1、v1.1、核對紀錄與自己重現的步驟在 `research/ai-watch-pin-old-trick-anyone-can-try/`）：AI 偷看你打密碼，招數是舊的，新的是誰都能試（六則網傳示範逐一判定：看拇指猜 PIN 是唯一拿得出能跟亂猜比的數字，但條件很窄；鍵盤聲音、筆尖猜字、瞳孔反光、骰子、單張照片各有條件或查無出處；手機解鎖碼與金融卡密碼分開談）。接 Q71／`crypto-lock-change-has-a-date` 的「AI 與密碼」。
- `vpn-sponsor-prepaid`（2026-12-20，Q244 v1.3，單篇；Q244 thread 負責、不走每日自動研究；原稿、v1–v1.2 在 `research/vpn-sponsor-prepaid/`）：VPN 業配那麼多，花的是你預付的錢（S&P 評等報告：Nord EBITDA 率 2024 年 7.4%、找客人成本幾個月回本；Google、Cloudflare、Apple 免費 VPN；VPN 加密哪一段、DoH／ECH、Tor、無痕；Kape 2022 年報：行銷占營收 37%、當年實付約 61%；NordVPN 新客分 40%／月繳 100%、續約分 30%，續約價約 4 倍；四家母公司＋評測網站；FOCI 2025 免費 VPN 秘密家族 9.72 億下載；誰需要 VPN；VPN 公司賣 eSIM）。相關：Q215（1Password，同屬靠業配獲客的資安訂閱品）、2025 `headscale`（企業 VPN 技術，不重疊）、2025 `hook-vs-joeman`／`terry-vs-gooaye`（從 YouTuber 端算收入，這篇從廣告主端算）。
- 其餘自動研究依 `research/questions.md` 排隊，發佈後在這裡補一行。

## 2025 冷飯重製（新取代舊）

重製後新報告用新 slug，舊報告留在站上但視為已過時。完整清單與鉤子見 debugafterdark 的 `docs/remake-candidates.md`，尚未重製的列在這裡讓你別當成現行版本：

| 主題 | 舊 slug（2025，待重製） | 狀態 |
|---|---|---|
| 軟體知識失傳 | `jonathan-blow`、`kent-back` | 研究完成，待寫 |
| 致命三要素 | `fowler-vs-willison` | 同上 |
| AI 電力 | `ai-power`、`ai-power-revolution`、`megapack-vs-bess`、`delta` | 同上 |
| 石英危機 | `quartz-crisis`、`paradigm-shifts` | 已重製：`quartz-ai-work`（2026-11-29） |
| Apple 中國 | `apple-in-china`、`apple-at-cn` | 同上 |
| Altman 對帳 | `gentle-singularity`、`openai-next`、`ai-generation-with-openai` | 同上 |
| Robotaxi 對帳 | `elonmusk`、`tesla-vs-waymo`、`ray-on-robotaxi` | 同上；相關排隊 Q261（送 GPT，2026-12-22 收）講一般人買的輔助駕駛有沒有減少車禍，責任在駕駛人，跟無人計程車分開 |
| 以房養老／海外傳承／失能險 | `reverse-mortgage`、`inheritance`、`disability-ins` | 同上 |
| 穩定幣／黃金／一次投入 vs 定期 | `stable`、`stable-coin`、`tether`、`bloomberg-324` | 同上 |

重製完成後：新 slug 填進此表，舊列改成「已被 `<新 slug>` 取代」。

## 維護規則

- 本檔是**已發佈**報告的唯一來源；排隊中的題目在 `research/questions.md`，兩邊互相指向，不重抄。

- 每次發佈系列的新篇，順手改這份（一行就好），也回頭更新同系列前面幾篇的「這個系列」連結，同一個 PR 一起推。
- 不確定的標「推測」，確認後再拿掉。
