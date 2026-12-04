# Q87 核對紀錄（2026-12-03 核對輪）

> 利益揭露：核對者是 Claude（Anthropic 的模型），題目的指控對象是 Anthropic。這一輪的原則是：只在真的打開一手來源後才拿掉「未核實」；對 Anthropic 有利和不利的修正一樣照改。
> 只動了 `Q87-report.raw.html` 和這份紀錄。備份 `Q87-report.raw.v1.html` 沒動。沒有 commit、沒有發佈。`Q87-report.html`（精煉後的版本）沒有同步，要重跑精煉或手動帶過去。
> 捐款人姓名只在 FEC 原始檔裡，這份紀錄和報告都不寫名字，用 Bass 的代號（AP01 等）。

## 結論先講

1. **134,250 驗證成立。** Bass 資料庫的 `research/employee_gifts.csv` 列出 22 筆，每筆附 FEC 檔號和行號。我把 9 份 FEC 原始申報檔（`docquery.fec.gov/dcdev/posted/<檔號>.fec`）抓下來，用「雇主或職業欄像 ANTHROPIC」掃一遍。22 筆的日期、金額、收款委員會、雇主／職業欄全部對上，加總 134,250，11 人。完整性：FEC 11 月 29 日的個人捐款批次檔（itcont，7.3 GB）裡，三位主席 10 個委員會收到、雇主或職業欄像 ANTHROPIC（編輯距離 ≤2）的非 memo 行，全部是這 22 筆裡的，沒有多出來的。沒覆蓋到的只有三份還沒進批次檔、我也沒拿到原檔的報告：Moolenaar 2026 第三季、Mast 與 Crawford 競選委員會 10 月選前報告（12G）。
2. **報告原本有兩處日期錯了，錯的方向對 Anthropic 有利，已更正。** 上一版寫期間「2026-04-29 至 10-05」、「最晚一筆早 31 天、最早一筆早 190 天」。FEC 上最早一筆是 **2025-09-11**（Crawford 7,000），2025 年秋天共四筆 16,000；最晚一筆是 **2026-10-14**（Moolenaar 250）。第一封信 11-05 公布（委員會新聞稿；Bass 說信本身 11-04）。所以最晚一筆早 **22 天**，最早一筆早 **420 天**。評論文說的「到 10/15」終點只差一天，上一版說「找不到 10/15、是申報截止日被誤當」是錯的。
3. **主軸仍然站得住**：「13 萬查得到、買通查不到；大錢在不必公開捐款人的那一層」。13 萬現在是 FEC 逐筆查得到；人頭（52 U.S.C. §30122）仍沒有任何補錢紀錄；Public First Action 的錢仍查不到上一手。兩點要補進主軸的語氣：(a) 捐款時間不是全部集中在 2026 年春，最早在第一封信一年多以前；(b) 推動查 Nvidia 的聲音裡有 Anthropic 這一圈的人：2025-08-07 Carson（ARI 會長，也是 Public First Action 共同創辦人）寫信要 Mast、Moolenaar 查 Nvidia，信件全文已開。這兩點都寫進報告了，標題不必改。
4. 遊說數字全部改用 LD-2 申報原件：Anthropic Q1 是 156 萬（媒體寫 160 萬），三季合計 564 萬（原 568）；OpenAI Q1 102 萬，合計 375 萬（原 373）；Nvidia Q1 129 萬（原「倒推約 130 萬，未核實」），三季 469 萬。
5. 台灣：《政治獻金法》第 7 條第 1 項第 7 款（外國法人不得捐，含外國人占股東權 30% 以上的本國法人）、第 14 條（人頭）、第 17、18 條（上限）、第 20 條（申報欄位沒有雇主）；《遊說法》第 7 條（外國法人要委託本國遊說者，國防外交大陸事務涉國安者不得遊說）。全部照全國法規資料庫原文對過。

## 方法

| 來源 | 怎麼拿到 | 備註 |
|---|---|---|
| Bass 資料庫 README、`research/employee_gifts.csv` | raw.githubusercontent.com | GitHub API 不放行，raw 可以 |
| FEC 原始申報 9 份 | `https://docquery.fec.gov/dcdev/posted/{1932456,2043226,1989553,1920520,1993939,2039153,1919777,2025883,2038375}.fec` | 公開原檔，直接掃 SA11 行 |
| FEC API | `api.open.fec.gov` + DEMO_KEY | 429 OVER_RATE_LIMIT（共用 IP 已用完）。fec.gov 網頁內嵌的 key 沒有用（權限系統擋下，也不該用） |
| FEC 批次檔 | `webk26.zip`（PAC 摘要）、`cm26.zip`（委員會主檔）、`indiv26.zip`（個人捐款，2.7 GB） | 用來核委員會總額、找出三位主席的全部委員會、檢查 134,250 有沒有漏筆、算員工捐款分母 |
| 遊說申報 | `lda.gov/api/v1/filings/?client_name=…&filing_year=2026`（`lda.senate.gov` 維護中） | 三家九份自報季報 |
| 法條 | law.moj.gov.tw D0020049、D0020062；Cornell LII §30118、§30122；FEC 上限表與申報說明 | |
| 國會文件 | 中國委員會新聞稿列表與 11-05 新聞稿；2025-04-16 給 Nvidia 的信；docs.house.gov Clark 書面證詞；ARI 2025-08-07 信（Punchbowl 存檔 PDF） | |
| 媒體原文 | Fox 11-20、Transformer 5-28、Boston Globe 8-28、Washington Examiner 7-17、Public Citizen 10-14、TNW 11-05 | Axios 6-30 被 403 擋 |

### 三位主席的委員會（cm26 主檔）
Mast：C00632257（競選）、C00583161（Mast Victory Committee，聯合募款）、C00583153（Valor PAC，領袖 PAC）。
Moolenaar：C00561530（競選）、C00583526（TULIP PAC，領袖 PAC）、C00938795（Moolenaar Victory Fund）、C00782631（Western Michigan Victory Fund）。
Crawford：C00462374（競選）、C00570770（Rural America Counts PAC，領袖 PAC）、C00927939（Crawford Victory Committee）。

### 22 筆對帳（金額單位美元；捐款人用 Bass 代號）

| # | 主席 | 日期 | 金額 | 委員會 | FEC 檔號 | 雇主／職業欄 | 對上？ |
|---|---|---|---|---|---|---|---|
| 1 | Mast | 2025-10-06 | 5,000 | C00632257 | 1932456 | ANTHROPIC／SOFTWARE ENGINEER（AP02） | 是（另有 1,500 改指定大選的 memo 行） |
| 2–3 | Mast | 2026-04-29 | 3,500×2 | C00632257 | 2043226 | 雇主欄 MACHINE LEARNING RESEARCHER／職業欄 ANTHROPIC（AP01） | 是（初選＋大選） |
| 4 | Mast | 2026-05-01 | 7,000 | C00632257 | 2043226 | ANTHROPIC／RESEARCHER（AP03） | 是 |
| 5 | Mast | 2026-05-01 | 7,000 | C00632257 | 2043226 | ANTHROPIC／MEMBER OF TECHNICAL STAFF（AP04） | 是 |
| 6 | Mast | 2026-05-04 | 15,000 | C00583161 | 1989553 | ANTHROPIC／SOFTWARE ENGINEER（AP06） | 是 |
| 7 | Mast | 2026-05-04 | 2,000 | C00583161 | 1989553 | ANTHROPIC／SOFTWARE ENGINEER（AP02） | 是 |
| 8 | Mast | 2026-05-04 | 7,000 | C00632257 | 2043226 | ANTHROPIC／MEMBER OF TECHNICAL STAFF（AP05） | 是 |
| 9–10 | Mast | 2026-05-11 | 3,500×2 | C00632257 | 2043226 | 雇主欄 MEMBER OF TECHNICAL STAFF／職業欄 ANTHROPIC（AP07） | 是 |
| 11 | Moolenaar | 2025-09-29 | 4,000 | C00561530 | 1920520 | Anthropic PBC／ML Researcher（AP01） | 是（WinRed 轉入） |
| 12 | Moolenaar | 2026-04-29 | 3,000 | C00561530 | 1993939 | Anthropic PBC（AP01） | 是 |
| 13–15 | Moolenaar | 2026-05-16、19、20 | 7,000×3 | C00561530 | 1993939 | Anthropic PBC（AP08、AP03、AP02） | 是 |
| 16 | Moolenaar | 2026-10-06 | 3,500 | C00561530 | 2039153 | Anthropic（AP10） | 是 |
| 17 | Moolenaar | 2026-10-14 | 250 | C00561530 | 2039153 | Anthropic（AP11） | 是 |
| 18–19 | Crawford | 2025-09-11 | 3,500×2 | C00462374 | 1919777 | ANTHROPIC／RESEARCHER（AP01） | 是 |
| 20 | Crawford | 2026-07-22 | 3,500 | C00462374 | 2025883 | 雇主欄拼成 ANTRHOPIC（AP09） | 是 |
| 21–22 | Crawford | 2026-10-05 | 15,000＋20,000 | C00927939 | 2038375 | Anthropic（AP02） | 是 |

小計：Mast 57,000、Moolenaar 31,750、Crawford 45,500，合計 134,250，11 人。
集中度（FEC 驗證）：Mast 04-29 至 05-11 共 52,000；Moolenaar 05-16 至 05-20 共 21,000；Crawford 10-05 共 35,000；合計 108,000（80%）。捐給三位的兩人：AP02 49,000、AP01 21,000；AP03 捐兩位 14,000。
2025 年四筆：Crawford 09-11 7,000、Moolenaar 09-29 4,000、Mast 10-06 5,000（共 16,000）。
同一份 Crawford 申報（2025883）另有 AnthroPAC → Crawford 1,000，入帳日 2026-08-05（Bass 寫 7-07，可能是 AnthroPAC 的付款日）。

### 批次檔查漏筆與分母

- 批次檔裡三位主席委員會的申報（檔號）：Mast 競選 2025 YE、2026 Q1、Q2（2043226）、Q3（2025503）、12P；Mast Victory Q1–Q3；Valor PAC 到 M10；Moolenaar 競選到 2026 Q2 與 12P（**缺 2026 Q3、12G**；12G 的 2039153 我直接開原檔）；Crawford 競選到 2026 Q2 與 12P（**缺 2026 Q3、12G**；Q3 的 2025883 我直接開原檔）；Crawford Victory 12G（2038375）；RAC PAC 到 M9；TULIP、Moolenaar Victory Fund 到 Q3；Western Michigan Victory Fund 本週期沒有個人捐款行。
- 批次檔中這 10 個委員會的 Anthropic 行（非 memo）＝ Bass 22 筆中的 19 筆（其餘 3 筆在 2025883、2039153，批次檔還沒收）。沒有 Bass 漏掉的行。
- 分母（自己算的）：全批次檔雇主或職業欄像 Anthropic、非 memo、排除 ActBlue（C00401224）／WinRed（C00694323）轉手行與 24T：2,225 筆、約 363 人（姓名＋郵遞區號去重）、15,050,842 美元；其中 type 10（給 super PAC）5,335,950，扣掉後 9,714,892。134,250 占 0.9% 或 1.4%。Fox 的 1,080 萬落在兩者之間，口徑不同。最大的收款方：Public First 3,154,900、Project 218 925,000、Dream NYC 790,000、One Team Senate Majority 487,389、AnthroPAC 390,652。
- 委員會摘要（webk26）：Public First、Jobs and Democracy、Defending Our Values、Leading the Future、AnthroPAC 的收入／支出／現金都和報告原數一致；NVPAC 更新到 11-23。

## 逐項核對表

| # | 項目 | 修改前 | 修改後 | 來源 | 判定 |
|---|---|---|---|---|---|
| 1 | 134,250 總額 | Bass 統計，未獨立核對 | 22 筆逐筆對到 FEC 原始申報，成立 | 9 份 .fec 原檔 | **對（已驗證）** |
| 2 | 134,250 期間 | 2026-04-29 至 10-05 | 2025-09-11 至 2026-10-14 | 同上 | **錯，已更正** |
| 3 | 距第一封信 | 最晚早 31 天、最早早 190 天（Bass 時間線，未核實） | 最晚（10-14）早 22 天；10-05 早 31 天；2026-04-29 早 190 天；最早（2025-09-11）早 420 天；信 11-05 公布 | 中國委員會 11-05 新聞稿、FEC | **錯，已更正**；信的公布日已驗證 |
| 4 | 「4/29 到 10/15」那一列 | 起點對、終點對不上、10/15 是申報截止日被誤當 | 起點早了七個多月；終點只差一天 | FEC | **錯，已更正** |
| 5 | 57,000／31,750／45,500 | Bass | 不變，FEC 驗證 | FEC | 對 |
| 6 | 13／5／1 天集中（52,000、21,000、35,000） | Bass | 不變，FEC 驗證 | FEC | 對 |
| 7 | 兩人 49,000＋21,000 | Bass | 不變，FEC 驗證；補一人捐兩位 14,000 | FEC | 對 |
| 8 | 143,750 的拆法 | 剩 3,500「應該來自委員會（推算）」 | AnthroPAC 給 Mast 2,500、Crawford 1,000；Crawford 那筆 FEC 看得到 | Bass README、FEC 2025883 | 對，推算改成有出處 |
| 9 | 個人上限 3,500 | 記得是，未核實 | 每次選舉 3,500（2025–26） | FEC 上限表 | 對 |
| 10 | §30122、§30118、200 美元門檻 | 未核實 | 條文與 FEC 說明頁 | Cornell LII、FEC | 對 |
| 11 | 員工捐款 1,080 萬（「約 1.2%」的分母） | Fox 轉載頁，沒重開 | Fox 11-20 原文：710 萬給民主黨一側、370 萬給共和黨一側，2026 週期；合計仍是自己加的 | Fox News 原文 | 對到原文；Fox 自己的統計，口徑未公開。另加 FEC 批次檔自算版本 1,505 萬（含 super PAC）／971 萬（不含），134,250 占 0.9%／1.4%，「約 1.2%」仍在範圍內 |
| 12 | 麻州 12.3 萬 | 沒重開 | "almost $123,000"，8-07 至 8-26；發言人 "personal and not company-directed" | Boston Globe 8-28 | 對 |
| 13 | 302 筆 88 萬 | 沒重開 | 5-28 Transformer 原文一致；發言人 "as private citizens" | Transformer | 對 |
| 14 | 1,500 萬廣告活動 | TokenPost，未核實 | 7-17 宣布、1,500 萬、700 萬以上廣告；點名 Donalds、Hawley、Cotton、Moody | Washington Examiner 7-17 | 金額對；**名單含 Mast、Moolenaar 仍未核實**（4／11／12／16 人說法不一） |
| 15 | 點名 Mast、Moolenaar 的廣告 | Bass 圖卡 5 | 補 Bass 依 Google 報告與電視台檔案的細節（Google 各 2–3 萬；電視 Mast 5 檔 5,725、Moolenaar 1 檔 1,250） | Bass README | C 級，未開原件 |
| 16 | Anthropic Q1 遊說 | 160 萬 | 156 萬（1,560,000） | LD-2 申報 | **有出入（媒體四捨五入），已改** |
| 17 | Anthropic Q3 211 萬、OpenAI Q3 153 萬 | 只見彙整站 | 申報一致 | LD-2 | 對（升級為一手） |
| 18 | OpenAI Q1 | 100 萬 | 102 萬 | LD-2 | 有出入，已改 |
| 19 | Nvidia Q1 | 約 130 萬（倒推，未核實） | 129 萬 | LD-2 | 對（升級） |
| 20 | Nvidia 前三季 470 萬 | 彙整站，未核實 | 469 萬 | LD-2 | 對 |
| 21 | 前三季合計 | A 568、O 373、N(Q2–3) 340 | A 564、O 375、N 469 | 自己加 | 已改 |
| 22 | Anthropic 上半年／2025 全年 | 超過 350 萬；310 萬 | 353 萬；申報四季相加 313 萬 | LD-2 | 對 |
| 23 | NVPAC | 263,403（9-30） | 288,221／支 6,311／現金 281,910（11-23）；舊數保留 | FEC webk26 | 更新 |
| 24 | AnthroPAC | 403,937、給候選人 198,250 | 收入對；補給其他委員會 320,750、給 81 位議員 195,750 | FEC webk26、Bass | 對，補數 |
| 25 | Public First PAC 4,910,605 等 | FEC 委員會頁 | webk26 一致（支出 4,432,043.07、現金 478,561.93、給委員會 4,340,000） | FEC | 對 |
| 26 | Jobs and Democracy、Defending Our Values | Transformer | 收入、支出、現金與 webk26 一致；DOV 的「其他收入」7,885,068 比追蹤頁倡議團體兩筆 794 萬少約 5.5 萬 | FEC webk26 | 大致對，一處小差 |
| 27 | Leading the Future 7,598 萬、5,216 萬、2,382 萬 | Transformer | webk26 一致；補轉出 4,700 萬、Think Big 與 American Mission 獨立支出合計 3,451 萬 | FEC webk26 | 對 |
| 28 | Public Citizen 7,580 萬、5,000 萬 | 沒重開 | 原文一致（10-14） | Public Citizen | 對 |
| 29 | TNW「它支持的共和黨人多數落選」 | 沒重開 | 原文是「AI 產業兩邊支持的共和黨人多數落選」；剩略多於 2,000 萬 | TNW 11-05 | **措辭有誤，已改** |
| 30 | Clark 2025-06-25 作證 | Bass，未核實 | 書面證詞原文，含出口管制一句 | docs.house.gov | 對 |
| 31 | ARI 2025-08-07 信 | Bass，未核實 | 信件全文：Carson 署名，收件人 Tim Scott、Mast、Moolenaar，要求查 Nvidia | Punchbowl 存檔 PDF | 對（新增一條對 Anthropic 不利的脈絡） |
| 32 | Mast 法案 42 比 2（2026-01-21） | Bass，未核實 | Axios 原文 | Axios | 對（媒體一手） |
| 33 | 2025-03 Mast 與 Amodei 閉門座談 | Bass，未核實 | 沒找到原始紀錄（Bass 引多數黨領袖週報） | — | **仍未核實** |
| 34 | 新增：2025-04-16 Moolenaar 委員會給 Nvidia 的信 | 無 | 加進時間線 | 委員會網站 | 新增，對 |
| 35 | 新增：212／533 位議員收過 Anthropic 員工的錢 | 無 | 加進頁 04、10、附錄，標 Bass 統計 | Bass README | C 級，沒重算 |
| 36 | 新增：Public First Action 自稱 8,000 萬以上、Anthropic 占一半 | 無 | 加進頁 05、附錄，標轉述 | Axios（403）、Bass 引 Mission Local | 轉述 |
| 37 | 台灣：外國公司不能捐 | 第 7、17 條，未核實 | 第 7 條第 1 項第 7 款（含第 3 項主要成員 30% 股東權）；第 6 款；第 25 條罰則 | 全國法規資料庫 D0020049 | 對（補細節） |
| 38 | 台灣：營利事業上限 | 第 17 條 | 政黨 300 萬（第 17 條）；擬參選人 100 萬／合計 200 萬（第 18 條）。上一版只引第 17 條，漏了第 18 條 | 同上 | 條號補正 |
| 39 | 台灣：申報欄位沒有雇主 | 理解，未核實 | 第 20 條：超過 3 萬元收支對象列姓名、身分證統一編號、住址、金額、用途 | 同上 | 對（法條層次）；平台顯示仍未操作 |
| 40 | 台灣：人頭 | 沒查 | 第 14 條 | 同上 | 新增 |
| 41 | 台灣：外國遊說 | 沒寫 | 《遊說法》第 7、8、13、17 條 | D0020062 | 新增 |

## 「未核實」標記數

計法：HTML 原始碼中「未核實」「未獨立核對」「沒重開」出現次數（含附錄說明文字各一次）。

| 標記 | 修改前 | 修改後 |
|---|---|---|
| 未核實 | 36 | 11 |
| 未獨立核對 | 6 | 0 |
| 沒重開 | 13 | 1（只剩附錄的定義說明） |
| 合計 | 55 | 12 |
| 其中 `<span class="unv">` 標籤 | 17 | 2（Mast–Amodei 閉門座談；7-17 名單含不含兩位主席） |
| 圖上「未核」字樣 | 1 | 0 |

扣掉附錄定義說明，真正掛在數字上的標記從 53 降到 10。剩下的：Mast–Amodei 閉門座談（3 處）、7-17 名單（3 處）、Nvidia 申報口徑與他家不同（1）、12-01 訪談在非機密場合（1）、監察院平台欄位（1）、「只剩閉門座談未核實」（1）。

結構：`<figure>` 9→9、`<details class="datatable">` 9→9、`<svg>` 9→9、`<table>` 12→12、`<section>` 13→13；`<tr>` 156→173（全是新增的資料列）；HTML 標籤配對檢查無錯。

## 還沒做到的

- FEC API（DEMO_KEY）被共用額度擋住；fec.gov 網頁內嵌 key 沒用。完整性改用批次檔檢查。
- 2025-03 Mast 與 Amodei 閉門座談的原始紀錄。
- Public First Action 7-17 公告原文（名單）；Google 政治廣告報告原件。
- Axios 6-30（8,000 萬）原文被 403 擋；Mission Local 10 月原文沒找到。
- 監察院平台實際欄位。
- Crawford Victory Committee 10-15 至 11-23 的申報（12-04 公開）會顯示那 35,000 分給誰。
- `Q87-report.html`（精煉版）沒有同步這一輪的修改。
