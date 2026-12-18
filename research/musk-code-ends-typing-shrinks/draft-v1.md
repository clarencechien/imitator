# Q143 · 〈馬斯克說寫程式今年底就消失：他原話怎麼說？到 12 月，消失了沒？〉

- 題庫編號：Q143　類別：AI／工作（開發者、媒體轉述）
- 研究日期：2026-12-17（下文「查詢日」皆為此日）
- 驗證標記：**【原文】** 已開原始頁面核對；**【轉述】** 只看到二手整理，精煉成報告前要再開原文；**【查不到】** 找過，沒找到原始出處；**【擋住】** 頁面要登入或有防爬牆，沒有繞過
- 結論：**建議做成報告**。原話有逐字稿、有日期，而且他自己給了「今年底」這個期限，12 月正好對帳；GitHub、FRED（Indeed）、104、Stack Overflow 都有 2026 年的 A 級數字；媒體標題和原話的落差可以逐句對，反方也有份量（Anthropic、Spotify、GitHub 的「人不再手寫」數字）。
- 利益揭露：本節目日常使用 Anthropic 的 AI 工具。下文引用 Anthropic 自家報告的數字，一律標明是公司自己說的，跟其他公司的自述同樣打折看。

---

## 要回答的一個問題

馬斯克說寫程式今年底就會消失、AI 會直接吐出機器碼，現在已經 12 月了，他說對了嗎？

副問題（報告可以分節回答）：
1. 他原話是哪一天、哪個場合、逐字怎麼說？台灣標題加了哪些他沒說的東西？
2. 「AI 直接輸出二進位（機器碼）」技術上做得到嗎？到 12 月有沒有人真的在用？
3. 到 2026 年底，寫程式這件事有沒有消失的跡象：程式碼的量、程式語言的使用、工程師職缺？
4. 業界的反駁（Grady Booch、Uncle Bob、Daniel Lemire）說了什麼，哪些是原話、哪些是轉述？
5. 下次再看到「某某說寫程式要消失」，可以用哪幾個問題對？

## 一段話答案

一般人的直覺有兩派：一派覺得「又是 Elon 在吹，工程師都還在」，另一派覺得「AI 都寫掉八成程式了，他說的已經成真」。兩派各對一半，因為「寫程式」被混成三件事。他原話（2026 年 2 月 10 日 xAI 全員大會）說的是「maybe even by the end of this year」「probably…by the end of this year」，人類寫原始碼這一步會被跳過，AI 直接產出二進位；他沒說「這個職業消失」，也沒說「程式語言消失」，這兩句是台灣標題加的，而「年底」這個期限是他自己給的，不是媒體給的。到 12 月 17 日：AI 直出二進位，研究上只在幾 KB 的小程式做到，沒有任何量產工具這樣做，連 xAI 自己的寫程式工具 Grok Build 都是用 Rust 原始碼編譯出來的；程式碼和程式語言的用量創新高（GitHub 一年 343 億次提交，TypeScript、Python 貢獻者各多三百多萬）；美國軟體職缺比 2025 年谷底回升約三成五，台灣軟體類職缺年減 5%，有變少、沒有消失。真正在消失的是「人一個字一個字打程式」：Anthropic 說自家合併的程式碼八成以上是 AI 寫的，GitHub 上四成以上的合併請求由代理人發起，但產出的仍然是人看得懂的原始碼。

## 數據

> 每一條附來源、資料期間、查詢日（皆 2026-12-17）。不同版本的數字並列，寫明差在哪。

### 一、原話與轉述鏈

| 事實／數字 | 資料期間 | 來源 | 驗證 |
|---|---|---|---|
| xAI 全員大會在 2026-02-10（週二晚上）舉行，xAI 隔天把約 45 分鐘的完整影片放上 X；同場宣布公司重組成四個團隊，其中一個是寫程式模型 | 2026-02-10／11 | TechCrunch, Russell Brandom, 2026-02-11 https://techcrunch.com/2026/02/11/xai-lays-out-interplanetary-ambitions-in-public-all-hands/ | 【原文】（報導原文；X 上的影片沒開，X 要登入） |
| 馬斯克原話："Yeah, I think, actually, things will move, maybe even by the end of this year, to where you don't even bother doing coding. The AI just creates the binary directly. And the AI can create a much more efficient binary than can be done by any compiler. So, just say, 'create optimized binary for this particular outcome,' and you actually bypass even traditional coding. There's no, that's an intermediate step that actually will not be needed, probably by, I'd say, the end of this year. And we do expect Grok code to be state-of-the-art in two to three months, so it's happening very quickly."（翻譯：我覺得事情會走到，也許甚至今年底，你根本不用寫程式。AI 直接產生二進位檔，而且比任何編譯器產生的都更有效率。你只要說「為這個結果產生最佳化的二進位檔」，就連傳統寫程式這一步都跳過了。那是一個中間步驟，大概，我會說，今年底就不需要了。我們也預期 Grok 的寫程式模型兩到三個月內會是最強的。） | 2026-02-10 | The Singju Post 逐字稿，2026-02-13 https://singjupost.com/elon-musk-on-xais-massive-growth-spacex-merger-lunar-base-transcript/ ；前兩句和最後一句「intermediate step…end of this year」也見 24/7 Wall St.（2026-06-08）、Daily Hodl（2026-07-18）引述，用字一致 | 【轉述】（第三方逐字稿，已開頁面；原始影片在 X，要登入沒看。精煉前要對影片時間碼） |
| 同場前一位發言的 xAI 主管對工程師說：「if you are writing kernel, if you're writing compiler, just think about it, whether it's still worth it. Maybe you should join us for coding effort.」（如果你在寫核心、寫編譯器，想想看還值不值得。也許該加入我們的寫程式團隊。）馬斯克那段話是接著這句說的 | 2026-02-10 | 同上逐字稿 | 【轉述】 |
| 隔天 2026-02-12（UTC），馬斯克轉推 @XFreeze 的貼文「Elon Musk predicts that AI will bypass coding entirely by the end of 2026 - just creates the binary directly…」 | 2026-02-12 | x.com/elonmusk/status/2021745508277268824（X 要登入，只看到搜尋引擎收錄的標題；日期由貼文編號推算） | 【轉述】【擋住】 |
| 四個月後重新被傳開：@Bitcoin_Teddy 在 2026-06-07（UTC）貼出這段影片；24/7 Wall St. 6/8 的報導寫「at a recent conference」（在最近一場會議上），沒寫是 2 月的 xAI 內部大會 | 2026-06-07／08 | 24/7 Wall St., David Moadel, 2026-06-08 https://247wallst.com/investing/2026/06/08/elon-musk-coding-was-a-top-job-for-decades-it-will-be-dead-by-the-end-of-the-year/ ；貼文 x.com/Bitcoin_Teddy/status/2063607406802665839（沒開，日期由貼文編號推算） | 【原文】（報導）；貼文【擋住】 |
| 24/7 Wall St. 標題：「Coding Was a Top Job for Decades. It Will Be Dead By the End of the Year.」（寫程式幾十年來都是好工作，年底就會死）——「top job」「dead」是標題加的 | 2026-06-08 | 同上 | 【原文】 |
| BigGo 財經 6/9〈馬斯克：傳統程式碼編寫今年內將消失，AI直接生成機器語言〉，內文寫「最近一場會議」，沒給日期與連結；引用 Anthropic 報告〈When AI Builds Itself〉 | 2026-06-09 | 英文版 https://finance.biggo.com/news/K3OjrZ4BtCxy99G5IEbb ；中文版標題見 intake 搜尋截圖 | 【原文】（英文版；中文版沒開） |
| Daily Hodl 7/18〈Elon Musk Says Traditional Coding May Be Obsolete by Year's End〉，有寫出自 xAI 全員大會，沒寫日期 | 2026-07-18 | https://dailyhodl.com/2026/07/18/elon-musk-says-traditional-coding-may-be-obsolete-by-years-end/ | 【原文】 |
| Yellow.com 7/19〈馬斯克預言「程式設計將在2026 年走入歷史」〉 | 2026-07-19 | 只見 intake 搜尋截圖；Yellow 站內找不到這篇（搜尋頁 404） | 【查不到】（推測是 Daily Hodl 隔天的中譯，沒證實） |
| 第二次發言：2026-08-03，前特斯拉 Autopilot 工程師 James Douma 貼文 "I might never look the source again. It was nearly a half century ago that I stopped looking at assembly because I trusted the compiler to get it right. This feels like that."（我可能再也不看原始碼了。快半世紀前我不再看組合語言，因為我信任編譯器。現在感覺一樣。）馬斯克回："This is exactly right. Source code is on the verge of becoming like assembly. The next step is getting rid of "source code" entirely and just making an efficient binary directly with AI."（完全正確。原始碼快要變得像組合語言。下一步是完全拿掉「原始碼」，直接用 AI 做出有效率的二進位檔。）這一則沒有給期限 | 2026-08-03 15:43（UTC） | 馬斯克貼文鏡像 https://elonmuskarchive.org/posts/2084304083851034949 （顯示 77.5 萬次瀏覽）；X 原貼文 x.com/elonmusk/status/2084304083851034949 的搜尋收錄標題用字相同 | 【轉述】（第三方鏡像站，已開；X 原文要登入） |
| 鉅亨號 8/5〈馬斯克宣判程式碼死刑（原標題此處有驚嘆號）AI直出二進制，行業教父集體回懟〉，作者 RexAA，文末標「新智元」，是中國媒體文章的轉載；內文說「就在剛剛」，其實講的是 8/3 那則貼文，不是 2 月的大會 | 2026-08-05 | https://hao.cnyes.com/post/262281 | 【原文】 |
| 黑暗執行緒（Facebook）〈【打破砂鍋】程式語言在2026 年底會徹底消失－馬斯克沒這麼…〉，搜尋摘要：「除非AI 取代世界上所有程式開發工作，只要人類還需要寫程式，程式語言就不會消失」 | 約 2026-03（截圖顯示「9 個月前」） | intake 搜尋截圖；Facebook 貼文沒開 | 【轉述】（只看到摘要） |

### 二、技術面：AI 直出二進位做得到嗎

| 事實／數字 | 資料期間 | 來源 | 驗證 |
|---|---|---|---|
| xAI 自己的寫程式代理人 Grok Build：GitHub 公開原始碼，Apache 2.0；README 要先裝 Rust，用 `cargo build … --release` 編譯出執行檔 | 查詢日 | https://github.com/xai-org/grok-build | 【原文】 |
| 同上，社群整理說公開的是約 84 萬行 Rust | 2026 | 部落格整理（dailyaiworld、aireiter 等） | 【轉述】（行數沒自己算） |
| 小規模實驗：兩位作者讓一個模型只看十六進位內容、不經編譯器或組譯器，直接寫出三個 Linux 執行檔（391、4,144、3,584 位元組），全部能跑、對得上參考版本；也能直接改位元組幫三個既有程式加功能，全過隱藏測試 | 2026-11 | George Xenos、Sotiris Giannopoulos〈Programming in the Machine Code Space〉https://sgiannopoulos.github.io/blog/machine-code-programming/ | 【原文】（個人部落格，非同儕審查；作者自己寫「early results on small programs」，每題只試一次） |
| 同一篇的限制：十六進位每個位元組約吃 2.4 個 token，67 KB 的程式就要約 16.3 萬 token；「Context size is the hard limit」（上下文長度是硬上限），更大的程式品質會怎樣「don't know」 | 2026-11 | 同上 | 【原文】 |
| 學術界做的是「AI 當編譯器的一段」，不是跳過編譯器：QiMeng-NeuComBack 讓模型把中間碼翻成組合語言，函式層級的正確率 x86-64 從 44% 提到 64%、aarch64 從 36% 到 58%；測的是小函式 | 2025-11 | arXiv 2511.01183（預印本） | 【轉述】（數字來自整理文，PDF 沒開） |
| Meta LLM Compiler：模型預測最佳化步驟，再交給傳統編譯器執行；反組譯來回測試只有 14% 完全一致 | 2024-07 | arXiv 2407.02524（預印本） | 【轉述】 |
| 整理文的結論：找不到任何可驗證的流程是由大型語言模型直接產出最終的二進位檔 | 查詢日 | Kevin Cornwell〈Straight to Binary〉https://kevincornwell.com/blog/straight-to-binary-llms-machine-code/ | 【轉述】（B 級整理） |
| Daniel Lemire（加拿大電腦科學家）2026-08-04 貼文："Assembly is a programming language. It is taught is schools. It is used to produce industrial-strength software. Why can't AI use assembly? It can. Now once you accept assembly, why not binary? Comments, label/function names, source-level structure, assembler directives…."（組合語言是程式語言，學校有教，也用來做工業級軟體。AI 為什麼不能用組合語言？它可以。那接受了組合語言，為什麼不直接二進位？——註解、標籤和函式名稱、原始碼層次的結構、組譯器指令……）馬斯克 8/5 回了一個靶心符號 | 2026-08-04／05 | 鏡像 https://elonmuskarchive.org/posts/2085011195841687836 | 【轉述】（鏡像站；最後一句是在列「跳到二進位會丟掉什麼」，還是在列「這些都可以省掉」，原文沒說清楚，兩種讀法都有可能） |
| Uncle Bob（Robert C. Martin）8/3 回馬斯克："Or perhaps an efficient intermediate representation that can be translated to any machine architecture."（也許是一種有效率的中間表示，可以翻成任何機器架構。） | 2026-08-03 | 搜尋引擎對 X 回覆的摘錄 | 【轉述】（X 要登入，沒開） |
| Uncle Bob 4 月的立場："AIs are just another step up the semantic expression ladder. We initially expressed our semantics in binary, then assembler, then Fortran, then C, then Java, then Python, etc."（AI 只是語意表達階梯的下一階：我們先用二進位，然後組合語言、Fortran、C、Java、Python……）另一則說他不審程式碼，理由跟不審編譯器產出的二進位一樣，改審測試 | 2026-04 | x.com/unclebobmartin/status/2044408827747967293、/2044454056546971759（搜尋收錄標題） | 【轉述】 |
| Grady Booch（UML 共同作者）據中文報導回：一種夠有表達力、精確、可重複、能產出可執行檔的語言，我們管它叫程式語言 | 2026-08 | 鉅亨號（新智元）轉述；英文原文找不到 | 【查不到】（只有中文轉述，沒有原貼文連結和日期） |

### 三、年底對帳：程式、語言、職缺

| 事實／數字 | 資料期間 | 來源 | 驗證 |
|---|---|---|---|
| GitHub 一年 343 億次提交（commit）、179 億次推送、13 億個合併請求（每天約 350 萬）；開發者超過 2.25 億 | 2025-10-01～2026-09-30 | GitHub Octoverse 2026，2026-10-28 https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/ | 【原文】 |
| 同上：代理人發起的合併請求，3 月占 17%，9 月超過 40%（9 月單月約 1.1 億個） | 2026-03／09 | 同上 | 【原文】 |
| 同上：每月貢獻者成長最多的語言是 TypeScript（多 362 萬）、Python（多 323 萬）、JavaScript（多 182 萬）；報告裡沒有任何語言在減少 | 2025-09～2026-09 | 同上 | 【原文】（「貢獻者」包含代理人代為提交的情況，報告沒拆） |
| Stack Overflow 2026 調查，過去一年用過的語言：JavaScript 62.0%、SQL 58.4%、HTML/CSS 58.2%、Python 58.0%、Bash 51.3%、TypeScript 43.8% | 2026 年中，此題約 1.4 萬人 | https://survey.stackoverflow.co/2026/technology | 【原文】（樣本數是由百分比回推） |
| 同調查：73% 每天用寫程式助理或代理人；48% 只在「容易驗證」時才信任 AI 的答案 | 2026 年中，約 1.1 萬人 | https://survey.stackoverflow.co/2026/ai | 【原文】 |
| 美國 Indeed 軟體開發職缺指數（2020-02-01 = 100）：2022-02-28 高點 233.9；2025-05-17 低點 61.1；2026-01-02 為 67.2；2026-12-11 為 82.4 | 2020-02～2026-12-11 | FRED 序列 IHLIDXUSTPSOFTDEVE https://fred.stlouisfed.org/series/IHLIDXUSTPSOFTDEVE （下載 CSV 自己算） | 【原文】（從谷底回升約 35%，仍比疫情前少約 18%，自己算的） |
| Anthropic：「As of May 2026, more than 80% of the code we merge into Anthropic's codebase was authored by Claude」；Claude Code 2025 年 2 月推出前是個位數；2026 年第二季每位工程師每天合併的程式碼是 2024 年的 8 倍，公司自己說 8 倍「almost certainly an overstatement of the true productivity gain」（幾乎肯定高估了真正的生產力增幅） | 2026-05／Q2 | Anthropic Institute〈When AI builds itself〉https://www.anthropic.com/institute/recursive-self-improvement | 【原文】（公司自述；發佈日頁面沒寫，整理文說是 2026-06-04，【轉述】） |
| 同報告：「Once human- and AI-authored code quality reach parity, humans will stop writing code entirely, and shift to only reviewing it. But if they can't review code as quickly as Claude can generate it, human review will become the bottleneck」（AI 寫的程式品質追上人以後，人會完全不寫、只審；審不夠快，人工審查就會變成瓶頸）——這份報告講的是 AI 寫「原始碼」、人審，全文沒有提二進位 | 同上 | 同上 | 【原文】（BigGo 說這份報告「為此觀點提供」支持，只對一半：支持「人少寫」，不支持「跳過原始碼」） |
| Spotify 共同執行長 Gustav Söderström：最資深的工程師「haven't written a single line of code since December」，只產生程式碼並監督 | 2026-02-10 法說會 | TechCrunch 2026-02-12 https://techcrunch.com/2026/02/12/spotify-says-its-best-developers-havent-written-a-line-of-code-since-december-thanks-to-ai/ | 【轉述】（法說逐字稿沒開） |

### 台灣這一格

| 事實／數字 | 資料期間 | 來源 | 驗證 |
|---|---|---|---|
| 104〈2026 年科技業人才報告書〉：軟體／工程類每月徵才約 2.5 萬人，是科技業最多的職類，但年減 5%；軟體網路業每月人才缺口約 6.3 萬人，2024 下半年高點約 8 萬 | 2026 年報告，4/28 發佈 | https://blog.104.com.tw/104data-tech-industry-recruit-2026/ | 【原文】（從高點約少兩成，自己算的；104 自己的說法是「需求從量的擴張轉向質的調整」） |
| 同報告：軟體網路業職缺約三成是 AI 相關職務，2025 年起都在三成以上 | 2025–2026 | 同上 | 【原文】 |
| 104〈AI 人才趨勢報告〉：企業每月平均招募 AI 人才約 10 萬人，近 5 年成長 97.6%；其中軟體／工程類每月約 1.7 萬人 | 2026-06-24 發佈 | 經濟日報 https://money.udn.com/money/story/122328/9585786 等轉述 | 【轉述】（104 原報告沒開） |
| 台灣媒體轉述鏈：6/8 Threads → 6/9 BigGo → 7/19 Yellow → 8/5 鉅亨號（轉中國媒體），四則都沒寫 2 月 10 日這個日期 | 2026-06～08 | 見上表 | 部分【原文】 |

沒找到：1111 人力銀行、勞動部「職類別薪資調查」2026 年軟體工程師人數或職缺；主計總處沒有「軟體工程師」單一職類的月資料。

## 大家怎麼說（溫度計）

1. **Threads @shang_lin_kuo，2026-06-08**：「最新消息：馬斯克放話：今年底，寫程式這個職業就會消失」（原文句末有驚嘆號）、「他說的不是『進化』，是『死亡』」。對照原話：他說的是「寫程式這一步」會被跳過，沒說「職業」；他用的是「maybe」「probably」，不是放話。年底這個時間點是他自己給的。
2. **鉅亨號（新智元）2026-08-05**：「Python、Java、C++全是中間商，砍掉」「行業教父集體回懟」。對照：「中間商」這個比喻是文章自己的；Uncle Bob 的回覆是提一個替代方案（跨架構的中間表示），不是「回懟」；Booch 那句找不到英文原文。文章自己後半段也寫「目前全世界還沒有任何一個產品在做」，跟本稿查到的一致。
3. **黑暗執行緒（Facebook），約 2026-03**：「只要人類還需要寫程式，程式語言就不會消失」「我不覺得馬斯克會傻到說出『2026 年底前…』」。對照：前半對，程式語言用量到 12 月還在長；後半不完全對，他確實說了「by the end of this year」，只是說的是「跳過寫程式」，不是「程式語言消失」。
4. **Medium、Substack 一類英文文章（2026 下半年）**：「Elon Said Coding Dies This Year. Spotify Just Proved Him Right」。對照：Spotify 說的是資深工程師不再手打程式，AI 寫、人監督，產出仍是原始碼，跟「AI 直出二進位」不是同一件事。

## 反方

**反方一：「寫程式」其實真的在消失，只是消失的是手打。** 這一方的證據是 A 級或接近 A 級的：Anthropic 自家合併的程式碼八成以上是 AI 寫的（公司自述）、GitHub 四成以上合併請求由代理人發起、Spotify 執行長說資深工程師兩個月沒寫一行。Anthropic 報告甚至寫「humans will stop writing code entirely」。如果把「寫程式」定義成「人坐在鍵盤前打程式碼」，馬斯克的方向是對的，而且比很多人預期快。影響：本稿結論要改寫成「程式碼沒消失，人手打的那一段正在變小」，不能寫成「他又錯了」。

**反方二：二進位直出不是天方夜譚。** 2026 年 11 月的小實驗顯示，模型可以不經編譯器寫出能跑的幾 KB 執行檔，也能直接改位元組修程式（非同儕審查、樣本很小）。Daniel Lemire 的貼文也承認 AI 可以寫組合語言。影響：題目裡「做得到嗎」要分兩層，「能不能」在小規模已經有實例，「年底能不能取代原始碼」沒有。這正好對上 Q100 的分法：「能不能」他常說對，「什麼時候」他給的日期常落空。

**反方的反方（支持原始碼留下來的專業意見）**：編譯器是確定性的翻譯，同一份原始碼每次編出同樣結果；模型是機率性的，每次可能不同（鉅亨號轉述的評論區論點，原始出處未核）。Uncle Bob 提的跨架構中間表示，點出二進位綁死單一晶片架構的問題（x86、ARM 要各產一份）。Lemire 列的「註解、函式名稱、原始碼結構」正是除錯、審查、改版要用的東西。Stack Overflow 調查裡只有 48% 在「容易驗證」時才信任 AI 的答案，二進位比原始碼更難驗證。

## 一年後可以對帳的點

| 要對的東西 | 現在的值／說法 | 來源 | 對帳日 |
|---|---|---|---|
| 有沒有量產的開發工具，預設讓 AI 直接輸出可執行的二進位、不經原始碼 | 沒有；xAI 自家 Grok Build 仍是 Rust 原始碼編譯 | GitHub xai-org/grok-build；Cornwell 整理 | 2027-12-08 |
| 馬斯克有沒有再給「寫程式消失」的新日期，或回頭談 2026 年底這個期限 | 2/10 說「maybe／probably by the end of this year」；8/3 說「next step」沒給日期 | 逐字稿；鏡像站 | 2027-12-08 |
| GitHub 代理人發起的合併請求比例；一年提交數 | 9 月 >40%（3 月 17%）；343 億 | Octoverse 2026 | 2027-11-30 |
| TypeScript、Python 每月貢獻者有沒有開始減少 | 一年各多 362 萬、323 萬 | Octoverse 2026 | 2027-11-30 |
| 美國 Indeed 軟體開發職缺指數 | 82.4（2026-12-11；2020-02 = 100） | FRED IHLIDXUSTPSOFTDEVE | 2027-12-08 |
| 104 軟體／工程類每月徵才人數與年增率 | 約 2.5 萬、年減 5%（2026 報告） | 104 科技業人才報告書 | 2027-05-31 |
| Anthropic 自家合併程式碼由 AI 撰寫的比例 | >80%（2026-05） | Anthropic〈When AI builds itself〉 | 2027-12-08 |
| Stack Overflow 調查 JavaScript／Python 使用率 | 62.0%／58.0% | Stack Overflow 2026 | 2027-10-31 |

## 鉤子和標題方向

1. **一年後對帳**：「他給的期限是今年底。今天 12 月 17 日，我們去對了。」成立的原因：日期是他本人在逐字稿裡說的，而且只剩兩週，對帳點清楚。
2. **流行說法對上資料**：「『寫程式這個職業會消失』，這句話他沒說過。」成立的原因：可以把四個台灣標題和 2 月 10 日的原話逐句並排，「職業」「程式語言」「死刑」都不在原話裡。
3. **一個具體畫面**：「他說完 AI 會直接吐出機器碼的那一年，他自己公司的寫程式工具，是 84 萬行 Rust 原始碼。」成立的原因：Grok Build 的 GitHub 頁面寫明要用 cargo 編譯（行數要再核）。
4. **聽眾自己的處境**：「消失的不是程式，是你打字的那一段。」成立的原因：Anthropic 八成、GitHub 四成、Spotify 的數字都指向「人審、AI 寫」，台灣軟體職缺年減 5% 但 AI 職務占三成，跟正在找工作的人直接有關。

## 跟已做內容怎麼區隔

查詢日 2026-12-17，查了 imitator 站上已發佈報告、`questions.md`。

- **Q100〈Elon 說做得到的多半成真，他最有名的九個日期準時零件〉**（https://imitator.ai-apps.work/r/spacex-impossible-vs-elon-dates ）：重疊在「能不能」和「什麼時候」的分法，以及 11/6 他說「時間樂觀，但總會交付」。這篇只引一句它的結論，加一個新案例：「寫程式年底消失」是他本人給的日期，不是媒體給的；不重講九個日期。
- **Q140〈JetBrains 第一次虧錢〉**（https://imitator.ai-apps.work/r/jetbrains-first-loss-spends-faster ）：重疊在開發者調查、代理人工具、Stack Overflow 新問題數（2026-11 只剩 733 則）、Cursor 併入 SpaceX 後改名 Grok Build。這篇只引用，不重講工具的營收和定價。
- **Q23〈「AI 讓工程師慢 19%」和「AI 能做 40 小時的工作」是同一家說的〉**（https://imitator.ai-apps.work/r/ai-19-percent-40-hours ）：Anthropic 報告引 METR 的「時間跨度」，寫成模型「could work for at least 16 hours」。時間跨度量的是人類專家要花多久的題，不是 AI 連續工作幾小時，這一點 Q23 講清楚了，這篇只放連結，不重講。（已依規則查 METR 部落格更新頁，12/3 之後沒有新文章；最新一篇是 11/24 的預訓練損失解讀，跟本題無關。）
- **Q50〈自己架 AI 助理，你就多了一份兼差〉**（https://imitator.ai-apps.work/r/self-hosted-agent-side-job ）：重疊只在「多開代理人不等於強」；本題不談，最多一句連結。
- **EP74 pattern-story（12/13 播，從定理、pattern 到數位同事的九十年）**：只引用「抽象層一直往上疊」的歷史，Uncle Bob 的「語意表達階梯」和 Douma 的「我不再看組合語言」可以接到那一集；機器碼→組合語言→高階語言的年表不重講。沒找到這一集的網址。
- **Q44（一個人管一隊代理人）**：還在排隊，沒上線。本題只談「原始碼會不會被跳過」，不談代理人分工階梯。

## 還沒查到的

1. **xAI 全員大會影片的時間碼**：逐字稿是第三方的。要在 xAI 的 X 影片（或 YouTube 轉貼）找到這段，記下分秒，才能把原話升成【原文】。
2. **Grady Booch 的英文原話**：只有中文轉述。可以查他 X、Bluesky、Mastodon 帳號 2026-08-03 到 08-06 的貼文；找不到就在報告裡只寫「據中文媒體轉述」。
3. **Uncle Bob 8/3 回覆的完整原文和上下文**：只看到搜尋摘錄，要登入 X 才看得到。
4. **黑暗執行緒原文與日期**：Facebook 貼文沒開，只有摘要；他的部落格（darkthread.net）沒搜到同題文章，可以再找一次。精煉前要確認他寫的時間是不是在 6 月轉傳潮之前。
5. **Yellow.com 那篇**：站內找不到，可能改網址或下架。推測是 Daily Hodl 7/18 的中譯，沒證實。
6. **「Grok code 兩到三個月內最強」這個同場日期有沒有兌現**：沒查。可以看 2026 年 4～5 月各家寫程式排行榜（SWE-bench 等已飽和，要找替代榜），屬於附帶的對帳點。
7. **台灣工程師的人數或薪資變化**：沒找到 2026 年官方的職類資料；可以找勞動部職類別薪資調查、1111 人力銀行報告、資策會軟體產業調查。
8. **NeuComBack、LLM Compiler 論文本文**：數字是從整理文抄的，PDF 沒開。精煉前開 arXiv 核對。
9. **Anthropic 報告的發佈日期**：頁面沒寫，整理文說 6/4。BigGo 6/9 稱「最新報告」，時間上吻合，但要確認。

## 自我檢查

- [x] 一個 A 級可核對數字：GitHub Octoverse 2026 的提交數與代理人比例、FRED 職缺指數、104 報告、Anthropic 報告原文
- [x] 一個有份量的反方：Anthropic／GitHub／Spotify 的「人不再手寫」數字；二進位直出的小規模實驗
- [x] 台灣／聽眾連結：104 軟體類職缺年減 5%、AI 職務占三成；台灣媒體轉述鏈
- [x] 一年後對帳點：8 列，對帳日 2027-05-31 到 2027-12-08
- [x] 三個數字重新核對過：FRED 2026-12-11 的 82.43（重新下載 CSV）、Octoverse 代理人 PR 3 月 17%→9 月 >40%（重開頁面）、Anthropic 2026-05「more than 80%」（重開頁面全文比對）
- [x] 禁用詞檢查過（引文裡的誇張用語沒有引用；Threads 與鉅亨號原標題的驚嘆號改成括號說明）
- [x] C 級來源只出現在「大家怎麼說」：Threads、Facebook、Medium／Substack 只在溫度計；X 貼文在數據表裡只當「誰在哪天說了什麼」的紀錄，不當事實依據
