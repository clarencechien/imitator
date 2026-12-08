# Q78 v1.1 核實紀錄（2026-12-08）

v1 → v1.1。輸出：`Q78-report-v1.1.raw.html`（`Q78-report.raw.html`、`Q78-report.html` 沒動）。leak-check：0 處。模擬 `set_ar_tag`：`AUTORESEARCH · 自動研究 · Q78 · v1.1 · 查詢日 2026-12-08`；spec_check 10/10。

## 1. 主軸與結論

**主軸（改前，v1 註解）**
> 你喜歡怎麼學是真的，但教法要跟著要學的東西走，不是跟著你的型走；先替自己分型，換不到比較好的成績。

**判斷：主軸站得住，有三處說過頭、一處事實錯。**
- 「照偏好教沒有讓人學得比較好」（頁 00 h2）、「沒有換到比較好的成績」（導言）比證據強一點。Clinton-Lisell 2024 的 g = 0.31（95% CI 0.05–0.57）是顯著的小效果；比較準的說法是「好處在零到小之間、交叉很少」。改成「成績幾乎沒有變好」「沒有跟著明顯變好」。
- 頁 07 h2「有證據的受眾差異很小」、頁 00「那邊的證據也比想像的弱」、頁 09「有實證的受眾差異是認知需求」說過頭。Teeny 等 2021 的摘要把依受眾特質配對訊息稱為 “one of the most reliable and impactful methods” 之一。能說的只是：這些研究配的不是 Thinker／Doer／Watcher，AI 依個人資料客製的政治訊息也沒有贏。三處都改了。
- 頁 00 第一段「學校和公司的訓練課也常發一份測驗」：企業內訓報告自己在頁 08、頁 11 寫查不到，這句沒有來源。改成「師培課和網路上的免費測驗」（文化大學報告、方格子、AhaSlides 都在報告裡）。
- 導言「同一頁接著寫：我們每個人都是三種的混合」是**事實錯**。CASI 手冊的 “Try to identify their dominant learning style” 在第 20 頁的教學清單，“We are all a blend…” 在第 21 頁 LEARNING STYLES 那一節開頭。改成「手冊介紹三型的那一頁，開頭就寫」。頁 04「同一段的下一句是 tailoring」也不精確（中間隔了兩句），改成「同一段接著寫」；「備課清單」改成「前一頁的教學清單」。

**主軸（改後，註解）**
> 你喜歡怎麼學是真的，但教法要跟著要學的東西走，不是跟著你的型走；先替自己分型，換不到看得出來的好成績。

跟著改的地方：
- h1 不變（「教法跟著要學的東西走，不是跟著你的型」）
- 頁 00 h2：「偏好是真的，照偏好教，成績幾乎沒有變好」
- 頁 07 h2：「把三型搬去做說服，沒有直接證據：配對訊息的研究配的是別的特質，AI 客製的訊息也沒有贏」

**結論（新增，頁 00 末尾的 h3「結論：偏好可以參考，不必先分型；教法照要學的東西選」，answer-list）**
- **站得住的。** 偏好測得出來，照偏好學會「覺得」比較記得住，實際沒有（頁 03）。照型教的好處在零到小之間：4 份配對統合分析 d = 0.04；2024 年 g = 0.31，但 42 個測量只有 11 個交叉，21 篇只有 5 篇達品質標準（頁 02）。426 名解剖學學生，型跟成績無關（頁 03）。「花時間分型」證據不足；「學習風格完全是假的」也過頭。
- **要有這些條件。** 一，結論限於被檢驗過的感官型與 VARK，Pashler 自己寫很多版本沒測過。二，人的差別是真的，該跟著人調整的是能力、基礎、步調、回饋，不是感官形式。三，教法照內容選：示範對動作形態 0.77、對動作結果 0.17，要看也要練；手冊「每個人走過示範、講解、練習」站得住，別把 tailoring 讀成「Watcher 就多看少練」。
- **還不知道的。** 台灣相信比例；依學習風格客製的 AI 家教的成效實驗；教練在雪上怎麼用分型。

全部數字都是報告裡已有、有來源的，沒有新增數字。

## 2. 每個「未核實」的處理結果

| # | 說法（v1） | 結果 | 來源／說明 |
|---|---|---|---|
| 1 | Pashler 等 2008「很多版本的學習風格還沒被測過」（頁 10 標未核實；頁 11 列查不到） | **已核實（已開原文）**，而且就在摘要裡 | 作者實驗室公開的 [PDF](https://bjorklab.psych.ucla.edu/wp-content/uploads/sites/13/2016/07/Pashler_McDaniel_Rohrer_Bjork_2009_PSPI.pdf)，摘要最後一句：「However, given the lack of methodologically sound studies of learning styles, it would be an error to conclude that all possible versions of learning styles have been tested and found wanting; many have simply not been tested at all.」v1 說「摘要頁沒有這句」是錯的。頁 10 改成直接引原文，頁 11 刪掉這一條；附錄前兩列 Pashler 也一起改成這份 PDF、已開原文。sagepub、APS PDF 仍回 403；USF 典藏頁沒有全文；UCLA 主機 curl 會斷線，WebFetch 拿得到 |
| 2 | Teeny, Siev, Briñol, Petty 2021「依受眾特質配對訊息有一定效果」（只看到書目） | **升為已開摘要，措辭已更正** | Crossref 的摘要（[doi:10.1002/jcpy.1198](https://doi.org/10.1002/jcpy.1198)，JCP 31(2):382–414）：「One of the most reliable and impactful methods for enhancing a persuasive appeal is to match…」「although most research on personalized matching has concluded that matching is good for persuasion, we also describe and explain instances where it has produced negative (i.e., “backfire”) effects」。比 v1 的「有一定效果」強得多，所以頁 07 h2、頁 00、頁 09 的「說服的受眾差異證據很小」都降了調。v1 附錄寫的「例如覺得隱私被侵犯」摘要沒有（只在 [Kellogg Insight 2020-12-02](https://insight.kellogg.northwestern.edu/article/personalized-marketing-can-be-ineffective-and-creepy) 的報導裡有類似說法），刪掉。Wiley 全文 403、非開放取用 |
| 3 | Husmann & O'Loughlin 2019 的 67% | **維持轉述** | OpenAlex：closed，沒有典藏全文；Wiley 全文 403。67% 只在 [BPS Research Digest 2018-04-03](https://bps.org.uk/research-digest/another-nail-coffin-learning-styles)（也被 phys.org 轉載），PubMed 摘要只寫 most。頁 09「約三分之二」補上「據轉述」 |
| 4 | CASI 手冊 Thinker／Doer／Watcher 原文 | **已開原文（重下載逐字對過）** | [CASI Reference Guide](https://members.casi-acms.com/documents/Ref_Guide.pdf)，© 2021。第 20 頁教學清單：「Try to identify their dominant learning style (thinker, watcher, or doer).」第 21 頁：「Cognitive Learners (“Thinkers”)／Experiential or Kinaesthetic Learners (“Doers”)／Visual or Observational Learners (“Watchers”)」「We are all a blend of each style, but in each of us one type tends to be dominant. Each style has advantages and disadvantages. Be aware of the differences – teach effectively by tailoring the lesson to the needs of each rider.」同頁結尾：「Consider the learning style of each student, as well as the lesson content, in selecting a teaching approach.」示範那頁：「remember, the “watchers” (visual learners) in your group will need multiple demonstrations.」新增「as well as the lesson content」到頁 04 與附錄：手冊自己就說教法也要看內容，正好扣主軸 |
| 5 | CASI 中文（中英對照）課程指南 | **仍查不到** | `casi-acms.com/documents/Level 1 Course Guide _English_Chinese.pdf` 現在回 404（members 子網域回 HTML）。搜尋摘要只看得到目錄（2023-24 年度，有「教學理論介紹」），沒看到學習風格的內容。頁 08 圖的資料表與頁 11 改成「連結已失效」 |
| 6 | PSIA-AASI 對應說法 | **已開原文（逐字對過）** | [Guide for New Instructors](https://lms.thesnowpros.org/wp-content/uploads/PSIAAASI_GuideForNewInstructors_-1.pdf) 第 10 頁附近：「Four Learning Styles (Feeler, Watcher, Thinker, Doer) – Students have a preferred (though not necessarily exclusive) learning…」「Much like VAK, students may be predisposed to receiving information in one or more different ways, but for learning to be effective and lasting, students should pass through a series of experiences.」「…when a teacher helps students experience learning in all of the areas/categories listed above, they will certainly get more bang for their buck!」PDF 建立日期 2019-05-15，附錄「文件約 2019（年份未重核）」改成「PDF 檔建立於 2019 年」 |
| — | 頁 09 那段「AI 回答」的原始出處未核實 | 維持 | 讀者轉貼、沒有具名，本來就無從核起，不是這次的範圍 |

**統計**：v1 全文有 7 處「未核實」字樣（頁 07 Teeny、頁 10 Pashler 的標記，頁 11 的說明，附錄兩列，頁 09 匿名 AI 回答，CSS 註解一處），v1.1 只剩頁 09 那一處（原本就該留）和 CSS 註解。升級 2 項（Pashler 已開原文、Teeny 已開摘要），重核 2 項（CASI、PSIA-AASI 逐字相同），維持 2 項（Husmann 67% 轉述、CASI 中文指南查不到）。

## 3. 核心數字抽查

| 數字 | 原文 | 結果 |
|---|---|---|
| 89.1%（58–97.6%）、95.4%、78.4%→37.1% | [Newton & Salvi 2020](https://www.frontiersin.org/articles/10.3389/feduc.2020.602451/full) 摘要：「with a weighted percentage of 89.1%, ranging from 58 to 97.6%」「95.4% of trainee (pre-service) teachers agreed…」；結果節「belief went from 78.4 to 37.1%」 | 對 |
| 11／42、26%、21 篇 101 個效果量 1,712 人、5 篇達 WWC、“too small and too infrequent” | [Clinton-Lisell & Litzinger 2024](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2024.1428732/full) | 對 |
| g = 0.31（95% CI 0.05–0.57） | 同上：摘要寫 g = 0.31, SE 0.12, CI [0.05, 0.57], p = 0.02；**結果一節寫 g = 0.32, CI [0.07, 0.57], p = 0.01** | 摘要的數字對；論文自己兩處不一致，附錄補註「本文用摘要的數字」 |
| d = 0.04、17 份、r = .24 | [Hattie & O'Leary 2025](https://doi.org/10.1007/s10648-025-10002-w) 摘要（OpenAlex）：「Drawing on 17 meta-analyses, we distinguish between studies testing the matching hypothesis (effect size d = .04) and correlational studies (average correlation r = .24)」；2025-04-01 刊出 | 對（143 項、401 個效果量、SE 0.21 在全文，Springer 全文這次自動讀取被導去登入頁，沿用 v1 已開原文的判定） |
| 手冊引文 | 見第 2 節 #4、#6 | 逐字相同 |

## 4. 2025–2026 新研究

- **Papadatou-Pastou, Touloumakos & Theotokatou（2026-11）**，Journal of Educational Psychology 118(8):1521–1531，[doi:10.1037/edu0001056](https://doi.org/10.1037/edu0001056)。標題（Crossref）：「Debunking the learning styles neuromyth: No effects of learning styles on recognition accuracy in primary education students」。細節只有二手整理（[The Behavioral Scientist](https://www.thebehavioralscientist.com/learn/evidence/learning-styles)）：194 名 10–12 歲學生，視覺／聽覺／視聽三種教法，沒有配對效果、沒有交叉，視聽並用對各型都較好；自陳的型跟量表分的型對不起來。摘要（Crossref、OpenAlex、PsycNet 都拿不到）和全文都沒看到，closed。
  - **不改結論**，方向跟 Rogowsky 兩個實驗一致。報告頁 01 加一段（標轉述），附錄加一列。
- 沒找到 2025–2026 新的配對假說統合分析。Hattie & O'Leary 2025 仍是最新的整理（v1 已收）。

## 5. 開頭

**改前**
> 加拿大單板滑雪教練協會的手冊，要教練開課時先看出學員是「想的、做的、還是看的」那一型。同一頁接著寫：我們每個人都是三種的混合。把人照型分組、再隨機分配教法的實驗做了十幾年，最新的統合分析數了 42 個測量，只有 11 個看得到「各型用各自的方式學得比較好」。你喜歡怎麼學是真的，照著它教，沒有換到比較好的成績。

**問題**：「想的、做的、還是看的那一型」是把 Thinker／Doer／Watcher 硬翻；「同一頁」不對（見第 1 節）；「做了十幾年」「最新的」沒有來源（最新的整理是 2025 的 Hattie & O'Leary，不是數 42 個測量的那份）；「沒有換到比較好的成績」比 g = 0.31 強。

**改後**
> 加拿大單板滑雪教練協會（CASI）的教練手冊，把學員分成三型：Thinker（想的）、Doer（做的）、Watcher（看的），要教練上課時試著看出學員偏哪一型。可是手冊介紹三型的那一頁，開頭就寫：我們每個人都是三種的混合。真的把人先分型、再隨機分配教法來比，2024 年的統合分析收了 21 篇這種實驗、數了 42 個測量，只有 11 個看得到「每一型用自己的方式學，學得比較好」。你喜歡怎麼學是真的；照著它教，成績沒有跟著明顯變好。

**其他硬翻處改成原文加中文**
- 頁 00 第一段：「你是 Watcher（看的）、Doer（做的），還是 Thinker（想的）？」
- 頁 04：CASI 三型「Thinker（想的）、Doer（做的）、Watcher（看的）」；「給 Doer（做的）……給 Watcher（看的）……」；圖解 aria-label／title 改成「Thinker、Doer、Watcher 三型」；資料表「想的 Thinker」改「Thinker（想的）」等三格。SVG 內的小標文字沒動（寬度固定）。
- 頁 07：「把 Thinker（想的）、Doer（做的）、Watcher（看的）直接搬到……：Thinker 要給脈絡，Doer 要給口號，Watcher 要給看得到的成果」；「跟看型、做型無關」改「跟 Watcher、Doer 這種分型無關」。
- 頁 01 的「看型的人／聽型的人」沒改：那是 Pashler 交叉圖的感官型（視覺／聽覺），不是滑雪手冊的三型。
- 沒動：`imitator-register` meta 與 CSS 的 REGISTER 註解（不顯示）。

## 6. 其他改動

- 版本：`imitator-origin` 由「autoresearch Q78 · reviewed」改成「autoresearch Q78 · v1.1」；raw 裡加上 ar-tag「Q78 · v1.1 · 查詢日 2026-12-08」（report-finish 會依檔名的 v1.1 重寫同一行，日期從這行讀到 12-08）。
- 製作痕跡：附錄說明「查詢日都是 2026-12-05。『已開原文』是這次開到……」改成「查詢日 2026-12-05 到 2026-12-08。『已開原文』是開到……」；「逐篇對照這次沒有重做」「這次只看到表格裡的……」「這次只重開摘要頁」三處的「這次」拿掉。頁 08 圖說查詢日改成「2026-12-05 到 2026-12-08」。
- 頁 04 補 CASI「as well as the lesson content」一句（正文與附錄）。
- 頁 10、頁 01 的 Pashler 連結改成全文 PDF。
- 結構：section 14、figure 12、details 12、table 15，跟 v1 一樣；頁 00 多一個 h3 結論和一份 answer-list，頁 01 多一段。

## 7. 還查不到的

- CASI 中英對照課程指南：連結 404，內容沒核到。
- Husmann 67%：只有 BPS 轉述，全文非開放取用。
- Papadatou-Pastou 2026 的摘要與全文：只有書目與二手整理。
- 原本就列在頁 11 的：台灣相信比例（Cho & Yeh 全文付費）、企業內訓／補教、教練在雪上怎麼用、台灣學員人數、AI 家教依風格客製的成效實驗、外在焦點適用情境——都沒有新資料。
