# Q143 v1.1 核實紀錄（2026-12-18）

v1 → v1.1。輸出：`Q143-report-v1.1.raw.html`（`Q143-report.raw.html`、`Q143-report.html` 沒動）。leak-check：**0 處**。spec_check 10/10（SVG 12、figure 都有 datatable 12/12、正文表格 2、p.mark 8）。HTML 標籤配對檢查無誤。查詢日改成 2026-12-18（離年底 13 天）；GitHub 星數沒有重抓，改寫成「12 月 17 日有 2.83 萬顆星」。

## (a) 立論判定與修改

**主軸（沒改）**
> 「年底」是馬斯克自己給的期限，他說的那件事（AI 跳過原始碼、直接產出機器碼）到 12 月沒有發生；程式、程式語言和職缺都還在，真正變小的是人親手打程式的那一段。下次看到「寫程式要消失」，先分清楚講的是打字、原始碼，還是工作。

**判定：立論對，有立場，讀者用得上（「先分清楚是打字、原始碼，還是工作」可以直接拿去讀下一則標題）。主幹證據這次全部重開原文，撐得住；有四個支撐點是錯的或說過頭，已修：**

1. **「這句話晚了四個月才傳開」是錯的**（頁 02 h2、第一段、時間軸圖標題）。2 月 15 日鳳凰網轉 IT之家、2 月 16 日 AIBase 繁中版就報了「2026 年底 AI 直接生成二進位」；全員大會當天 OfficeChai 也報了他 X 上的貼文。改成「傳了兩輪，第二輪晚了四個月」，時間軸圖加 2/15–16 一點、資料表加三列。「沒有一則寫出 2 月 10 日」仍成立（第一輪兩篇把出處寫成「最近發布的影片」和「2/12 訪談節目」）。「職業」一詞在第一輪就被加上去了，寫進頁 02。
2. **「他講了兩次」少算一次**。2 月 10 日早上他在 X 上已經寫過「Code itself will go away in favor of just making the binary directly」（鏡像站，140 萬次瀏覽），沒給日期。頁 01 h3 改成「同一天早上和 8 月，他在 X 上又講了兩次，都沒給日期」，「他沒說」的範圍改成三次發言。主軸不受影響：給日期的仍只有全員大會那兩句。
3. **Booch 那句被當成「回懟馬斯克」是張冠李戴**。英文原文找到了：2026-02-11 InfoQ 播客，Booch 引漫畫，回的是 Anthropic 執行長在達沃斯的說法，不是 8 月回馬斯克。頁 09「定義」一條改寫並標已對過原文；頁 08 鉅亨號那列判定改成「Booch 那句接錯了對象」。論點本身仍可放在「原始碼會留下來」那邊。
4. **Anthropic「8 倍」的說明是錯的**。v1 說「現在頁面只有『每季、比 2021–2025』，BigGo 的『每天、比 2024』跟頁面不同，頁面 9/18 更新過」。重開頁面：兩種寫法都在現在的頁面上（摘要是每季對 2021–2025，內文是 2026 Q2 每天對 2024）；「Update 9/18/2026」是另一張 session 成功率圖的說明，跟 8 倍無關。頁 06、附錄改正，拿掉「9/18 更新過」。

另外加強了一個證據：他同一段話裡的第二個期限（Grok 寫程式模型兩到三個月內最強）**已確定沒兌現**——3/13 改口年中，4/23 經濟日報轉彭博「馬斯克本人也承認…落後」，5/15 美聯社稿「admits his firm has fallen behind」。這讓頁 01、頁 10「日期是誰給的」那一問更有用，從「還不知道」移到「站得住」。

說過頭但只是小修的：GitHub「合併請求一年多三倍以上」→ 原文是兩年（頁 00、頁 05、附錄）；104「從量的擴張轉向質的調整」→ 原文是「質的盤整」，而且 104 自己把它連到 AI 工具（頁 07 改成直接引原句，並註明 104 沒有拆出多少來自 AI）。

## (b) 結論判定

v1 的 h3「結論：他說的那一步沒發生站得住，『寫程式在消失』要看指的是哪一件，更大的程式能不能直接寫成機器碼還不知道」是把三組的標題串起來，不是一個答案。改成：

> **結論：AI 直出機器碼到年底沒有發生；在變小的是人親手打字，程式和工作都還在**

三組重寫，每條一句粗體＋證據＋頁號，彼此不重複：
- 站得住（6）：今年底是他說的、帶保留詞（頁 01）／另一個期限也沒兌現（頁 01）／沒有量產工具直出二進位（頁 04）／人看得懂的程式碼越寫越多（頁 05）／人手打的那段在縮，GitHub 四成以上且是下限（頁 06）／「職業」「死」「程式語言」是轉述加的（頁 02）。
- 要有條件（5）：「AI 寫掉八成」只在 Anthropic 自家（頁 06）／直接寫機器碼只限幾千位元組（頁 03）／語言熱度要扣代理人（頁 05）／美國職缺「回來了」看基期（頁 07）／台灣職缺減少是 AI 造成，104 有解讀沒拆分（頁 07）。
- 還不知道（4）：幾 MB 以上的品質（頁 03、11）／年底前會不會給新日期（頁 11）／Uncle Bob 8/3 全文（頁 09、11）／台灣工程師人數薪資（頁 07、11）。

一條線檢查：導言（加一句「同一段話裡給自家產品的另一個期限也沒兌現」）→ 頁 00 pull＋結論 → 頁 01（三次發言、兩個期限）→ 頁 02（兩輪轉述）→ 頁 03–04（做不做得到、有沒有人做）→ 頁 05–07（程式、手打、職缺）→ 頁 08–09 → 頁 10 四個問題（第二、三問的答案同步改）→ 頁 11。頁 00 h2、pull、主軸註解、h1 都不必動。

## (c) 逐條核對表

| # | 說法（v1） | 結果 | 來源與怎麼開的 |
|---|---|---|---|
| 1 | 原話四句（maybe even by the end of this year…／probably by, I'd say, the end of this year／binary directly／Grok code two to three months） | **證實**，逐字相同；期限確實是「今年底」，同段兩次 | [Singju Post](https://singjupost.com/elon-musk-on-xais-massive-growth-spacex-merger-lunar-base-transcript/)，curl 下載全文比對；前一位發言者 Gordon 那句也在。編者註仍寫 February 12, 2026；發布 2026-02-13 |
| 2 | 全員大會 2/10 週二晚、隔天放 45 分鐘影片、四個團隊 | **證實** | [TechCrunch 2026-02-11](https://techcrunch.com/2026/02/11/xai-lays-out-interplanetary-ambitions-in-public-all-hands/)，WebFetch（curl 只拿到殼）。報導沒提二進位那段 |
| 3 | 「他講了兩次」（2/10、8/3） | **更正**：漏了 2/10 早上的 X 貼文 | [鏡像站 2021128401831199215](https://elonmuskarchive.org/posts/2021128401831199215)（2026-02-10 07:45，1.4M views，回 @robustus）；[OfficeChai 2026-02-10T18:26Z](https://officechai.com/ai/code-will-become-obsolete-binaries-will-be-created-directly-elon-musk-on-ai-impact/)，curl 抓 datePublished 與內文 |
| 4 | 8/3 回 Douma 那則、77.5 萬次瀏覽 | **證實**（鏡像站） | [鏡像站 2084304083851034949](https://elonmuskarchive.org/posts/2084304083851034949)：2026-08-03 03:43 PM、775.3K |
| 5 | 12 月有沒有新發言或更新 | **查不到**：英文、中文各搜兩次，找不到 12 月他談這件事的發言；X 要登入，不能翻他的時間軸 | WebSearch ×4。附帶找到 [Manifold](https://manifold.markets/event/ai-bypass-coding-entirely-by-eoy-20-h9ytqdgCqP)「AI bypass coding entirely by EOY 2026?」1.7%、19 人持有、129 筆，寫進頁 11、附錄 |
| 6 | 「Grok 寫程式模型兩到三個月內最強」有沒有兌現（v1 列查不到） | **已查到：沒兌現**（媒體報導） | [SaveDelete](https://savedelete.com/article/xai-hires-cursor-leaders-musk-admits-built-wrong/)（3/13「middle of this year」「not built right first time around」，沒附原貼文）；[經濟日報 2026-04-23](https://udn.com/news/story/6811/9459347)（轉彭博，「馬斯克本人也承認…『落後』」）；[The Star 2026-05-15](https://www.thestar.com.my/tech/tech-news/2026/05/15/musks-xai-unveils-first-coding-agent-in-bid-to-rival-anthropic)（美聯社／彭博，「admits his firm has fallen behind」）。彭博原文付費，沒繞 |
| 7 | 「2 月說的話當時沒有傳開」 | **更正** | [鳳凰網 2026-02-15](https://tech.ifeng.com/c/8qlVdqxR0f1)（轉 IT之家，出處寫 2/12 The Ashish Sinha Show，引「編碼作為一種職業很可能將會不復存在」）；[AIBase 繁中 2026-02-16](https://news.aibase.com/tw/news/25555)（「最近發布的影片」）。都用 WebFetch |
| 8 | 鳳凰網說的 2/12 訪談節目、「職業很可能不復存在」 | **查不到**，未核實 | 搜「Ashish Sinha」＋Musk binary 無結果；這句不在全員大會逐字稿 |
| 9 | 2/12 轉推 @XFreeze | **仍未核實** | 鏡像站該編號 404；Recapio 摘要頁已停站 |
| 10 | Yellow 中文報導「站內找不到」 | **部分證實**：英文原文找到 | [yellow.com 2026-07-19](https://yellow.com/news/musk-coding-dies-2026-binary)，作者 Alexey Bondarev，寫 2 月 45 分鐘全員大會、沒逐字引原話。中文標題仍只見截圖。頁 02 圖「寫出 2 月 10 日」那格由「內文沒看到」改「只寫 2 月」 |
| 11 | Grady Booch 英文原話（v1 未核實，掛在 8 月回懟馬斯克） | **已對過原文，更正對象與時間** | [InfoQ 播客 2026-02-11](https://www.infoq.com/podcasts/craft-software-architecture/)，curl 全文：「There's a great cartoon, xkcd… "What do you call a language that's sufficiently expressive and precise enough that you can produce executable artifacts?" We call it a programming language.」上文是在批 Anthropic 執行長的達沃斯發言 |
| 12 | Uncle Bob 8/3 回覆 “Or perhaps an efficient intermediate representation…” | **仍未核實** | 搜尋只回到 X 討論串頁（要登入）；鏡像站 8/3 那頁沒顯示回覆 |
| 13 | Uncle Bob 4 月「semantic expression ladder」 | **仍未核實** | 精確片語搜尋無結果 |
| 14 | Grok Build 建置方式、Apache 2.0 | **證實** | raw.githubusercontent README：`cargo build -p xai-grok-pager-bin --release`、Rust toolchain pinned、Apache License。GitHub API 在這個環境不開放，星數沒重抓 |
| 15 | Grok Build 84 萬行 | **仍未核實** | README 沒寫；API 不能用，沒辦法算 |
| 16 | 機器碼實驗後半（v1 只讀前四成） | **全文讀完**，新增數字 | [Xenos、Giannopoulos](https://sgiannopoulos.github.io/blog/machine-code-programming/)，curl 全文：輸出 token 6,035／22,812／25,069、耗時 124／474／504 秒；改程式比從零寫少用 1.8–3.7 倍輸出 token；最大測試 67 KB（ministat，-O3）；三個 GCC 參考版本沒寫選項；“These are early results on small programs”“Context size is the hard limit” 逐字相同 |
| 17 | NeuComBack 14/16 比 clang -O3 快（v1 標「整理文補充，未對論文」） | **升為已對過摘要** | [arXiv 2511.01183](https://arxiv.org/abs/2511.01183) 摘要：「among the 16 correctly generated x86_64 programs using our method, 14 (87.5%) surpassed clang-O3 performance」；44→64%、36→58% 相同 |
| 18 | GitHub 343 億提交、179 億推送、13 億合併請求「一年多三倍以上」、2.25 億、17%→40%+、1.1 億、語言增量 | **數字證實；「一年」更正為「兩年」** | [Octoverse 2026](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)，curl：「Merged pull requests more than tripled to 1.3 billion over the same period」（same period = two years ago）；commits 也是「more than three times where they stood two years ago」；pushes「more than 2024 and 2025 combined」；1.1 億「about 6x March's volume」；agent signal「is a floor」 |
| 19 | Anthropic 80%、低個位數、8 倍、overstatement、humans will stop writing code | **80% 等證實；8 倍說明更正** | [Anthropic 頁面](https://www.anthropic.com/institute/recursive-self-improvement)，curl 全文：摘要「8x as much code per quarter as they did from 2021-2025」；內文「In the second quarter of 2026, the typical engineer was merging 8× as much code per day as they were in 2024」；「Update 9/18/2026」屬於 session 成功率圖。全文 0 次 binary、machine code |
| 20 | Anthropic 報告發表日 6/4（v1 未核實） | **證實**（媒體報導） | [Axios 2026-06-04](https://axios.com/2026/06/04/anthropic-warns-ai-build-successors)（URL 日期）；Fortune 6/5 也有 |
| 21 | Indeed 指數 233.9／61.1／67.2／69.9／82.4 | **證實**，12/18 重下 CSV 最新仍是 12/11 的 82.43 | [FRED CSV](https://fred.stlouisfed.org/graph/fredgraph.csv?id=IHLIDXUSTPSOFTDEVE) |
| 22 | 104：2.5 萬、年減 5%、8 萬→6.3 萬、三成 AI 職務 | **證實；引句更正** | [104 部落格 2026-04-28](https://blog.104.com.tw/104data-tech-industry-recruit-2026/)，curl：原句是「隨著AI工具的普及與效率提升，企業對工程師的需求正從『量』的擴張轉向『質』的盤整，軟體/工程類工作機會年減5%」；另有 19.3 萬缺口、操作/技術 +30%、製程規劃 +29%、品保 +21%、半導體 2.7→4.1 萬（+23%）、工程/研發與操作/技術各 2.4 萬 |
| 23 | 104 AI 人才 10 萬、97.6%、1.7 萬（v1 只有經濟日報轉述） | **升為已對過原文** | [104 部落格 2026-06-24](https://blog.104.com.tw/104data-ai-trend-report-2026/)：數字相同，另有「高於整體招募市場同期的22.9%」 |
| 24 | Stack Overflow 語言 10 項與人數、JS 連續第 12 年 | **證實** | [technology 頁](https://survey.stackoverflow.co/2026/technology)，WebFetch |
| 25 | Stack Overflow 73% 每天用、48% 容易驗證才信 | **證實** | [ai 頁](https://survey.stackoverflow.co/2026/ai)：「use coding assistants and agents daily (73%)」「trust AI when they can easily validate the answers」48%。10,926 是 AI 使用頻率那題的人數 |
| 26 | Spotify「have not written a single line of code since December」、Honk、Claude Code、50 多項 | **證實**（媒體報導） | 搜尋結果含 TechCrunch 2026-02-12 原句、AOL/Mashable 寫 Honk 用 Claude Code；法說會逐字稿沒打開 |

**統計**：26 條。證實 13 條（#1、2、4、10、14、16、17、20、21、23、24、25、26；其中 17、20、23 由轉述升為原文，10 找到英文原文）；更正 7 條（#3 漏一次發言、#6 由「查不到」改為「沒兌現」、#7 2 月就有報導、#11 Booch 對象與時間、#18 一年→兩年、#19 8 倍說明、#22 104 引句）；仍查不到 6 條（#5、8、9、12、13、15）。

## (d) 改動清單（逐頁）

- **導言**：查詢日 12/18、離年底 13 天；加「同一段話裡給自家產品的另一個期限也沒兌現」。
- **頁 00**：結論 h3 改成答句；三組全部重寫並標頁號（見 b）；標記說明「已對過原文」改成「打開原始頁面逐字對過」；查詢日 12/18。tiles、pull、h2 不動。
- **頁 01**：圖說「影片這次沒看到」→「影片沒有看到」；「三件事」清單後加一段「兩到三個月」期限沒兌現（三個媒體來源）；h3 改「同一天早上和 8 月，他在 X 上又講了兩次，都沒給日期」，新增 2/10 X 貼文 blockquote＋翻譯；查證段去掉「這次重新對過」，「兩次有紀錄的發言」→「三次」；最後一段加兩個期限的對帳。
- **頁 02**：h2 改「這句話傳了兩輪，第二輪晚了四個月…」；第一段拆成「兩輪」並新增第一輪（鳳凰網、AIBase、未核實的訪談節目、「職業」第一輪就加上去）；時間軸圖：標題、aria-label、title、2/10 標籤、新增 2/15–16 點與標籤、8/3 標籤、查詢日點移到 12/18、圖說來源、資料表加 3 列並改 Yellow、8/3、查詢日三列；「6 月的報導」→「第二輪的報導」；八則說法圖 Yellow 那格「內文沒看到」→「只寫 2 月」（SVG 與資料表同步），圖說改寫。
- **頁 03**：GCC 選項改成「全文沒有寫（只有 ministat 寫 -O3）」，補輸出 token 與耗時；補「改程式比從零寫少用 1.8–3.7 倍輸出 token」；補「最大測過 67 KB（讀，不是寫）」。圖說同步。
- **頁 04**：NeuComBack 14/16 改成摘要原文、87.5%；去掉「這次也沒有」；星數改「12 月 17 日」；mark 的日期 12/18。
- **頁 05**：提交、合併請求都改「兩年前的三倍以上」；推送補「多於兩年合計」。
- **頁 06**：GitHub 段加「只算偵測得到的，是下限」；Anthropic 8 倍整段重寫（兩種寫法都在頁面上；刪「9/18 更新」；補 6/4 發表、Axios 連結）。
- **頁 07**：104 改引原句並註明沒拆分；補實體產能職類與半導體數字；AI 人才改連 104 原報告並補 22.9%；「官方資料這次查不到」去「這次」。
- **頁 08**：鉅亨號那列：Booch 改成「2 月播客、講 Anthropic 執行長」，判定加「Booch 那句接錯了對象」。
- **頁 09**：「定義」一條改成 InfoQ 原文＋翻譯，標已對過原文。
- **頁 10**：第二問答案改「2 月中報過一輪，6 月又…」；第三問答案加「那個期限也沒兌現」；「這次對完帳」→「這一篇」。
- **頁 11**：h2「九格」→「八格」；刪 Booch（已解決）、Grok 兩三個月（已解決）、Yellow（降為段末小事）；新增「12 月有沒有再談」（含 Manifold）、「2/12 訪談節目和轉推」；段末「兩件小事」改成 Yellow 中文標題一件（Anthropic 發表日、機器碼後半都已解決）。
- **附錄**：新增 2/10 X 貼文、期限改口、承認落後、Grok Build 推出、第一輪中文報導、從零寫的成本、台灣科技業其他職類、預測市場共 8 列；改 Yellow、轉述計數（四則→五則，含 AIBase）、GCC 選項註記、NeuComBack 速度、Booch、GitHub、代理人起草、Anthropic 8 倍、104 兩列、AI 人才；查詢日 12/18。
- HTML 結構與 class 全部保留；沒有新增 script、storage API 或外部資源。

## (e) 數字去向（證明沒丟）

用腳本把 v1 與 v1.1 正文（含 SVG 文字）所有數字抽出來比對：v1 有、v1.1 沒有的只有兩個——
- 「14 天」：查詢日改到 12/18，改成「13 天」（自己算的，跟著日期走）。
- 「17」：來自「12 月 17 日／12-17」等日期字串改成 18；「17%」「117 天」「2026-12-17（星數日期）」都還在。

v1 有來源的數字全部留在原處；以下是「位置或說法改了」的：
| 數字 | v1 | v1.1 |
|---|---|---|
| 13 億合併請求「三倍以上」 | 一年 | 兩年（頁 00、05、附錄） |
| Anthropic 8 倍 | 「每季、對 2021–2025」，說 BigGo 版本不在頁面上 | 兩種寫法並列（頁 06、附錄） |
| 「頁面 2026-09-18 更新過」 | 附錄期間欄、頁 06 | 刪：查證後不是 8 倍的更新，屬於另一張圖（不是數字，是錯的註記） |
| Booch 那句的日期 | 2026-08 | 2026-02-11（頁 09、附錄） |
| 四則轉述寫出 2/10 的 0 則 | 四則 | 五則（加 AIBase），仍 0 則 |
| 14/16 比 clang -O3 快 | 整理文、未對論文 | 摘要原文，補 87.5% |

v1.1 新增、都有來源的數字：140 萬瀏覽；1.7%／19 人／129 筆；6,035／22,812／25,069 token、124／474／504 秒、1.8–3.7 倍；87.5%；約 6 倍（GitHub 9 月 vs 3 月）；19.3 萬、2.4 萬、+30%／+29%／+21%、2.7→4.1 萬、+23%；22.9%；12/18、13 天（自己算的）。

## (f) 仍查不到的

1. 原話在影片第幾分鐘（X 要登入）。
2. 他 12 月有沒有再談、給新日期（X 要登入；搜尋無結果）。
3. 鳳凰網說的 2/12 訪談節目與「職業很可能不復存在」那句。
4. 2/12 轉推 @XFreeze（鏡像站 404）。
5. Uncle Bob 8/3 回覆全文、4 月「semantic expression ladder」貼文。
6. Grok Build 84 萬行（GitHub API 在這個環境不開放，沒辦法自己算）。
7. 黑暗執行緒貼文全文和日期（Facebook）。
8. 台灣工程師人數與薪資的官方職類資料。
9. Yellow 中文標題的原頁。
10. 彭博 4/22、5/14 原文（付費牆，沒繞，用轉載的經濟日報與 The Star）；SaveDelete 引的 3/13 原貼文。

## 給主題檔／系列

- METR：報告只有一句「至少 16 小時」，口徑照主題檔（時間跨度不是連續工作時數），連到 Q23。這次沒有用到新的 METR 資料，主題檔不需要更新。
- 頁 01 新增的「兩到三個月期限沒兌現」可以回補到 Q100〈spacex-impossible-vs-elon-dates〉的日期紀錄，屬「視情況改」，要先給 Clarence 看。
