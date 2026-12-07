# Q79 · 〈馬斯克讓 AI 只看畫面玩暗黑 4，跟「只從選項裡挑」的決策 API 是同一回事嗎？延遲撐得住嗎？〉

- 題庫編號：Q79　類別：AI／遊戲 agent／判斷層
- 研究日期：2026-12-05（下文「查詢日」皆為此日）
- 驗證標記：**【原文】** 已開原始頁面核對；**【轉述】** 只看到二手整理，精煉成報告前要再開原文；**【未核】** 查不到可核對的來源，只能當線索
- 結論：**建議做成報告**（三把尺現在就量得出答案；直播原片計時沒做到，列為精煉前要補的一項，不改變主結論）
- 利益揭露：這份研究稿由 Anthropic 的模型 Claude 撰寫。題目牽涉的電腦操作 agent、決策 API 市場裡，Anthropic 的 Claude（含 computer use 功能、Fable 系列模型）是競爭者之一；Jev 的官方比較和 Vercel 的採用統計都拿 Fable 5.1 當對照組。凡涉及 Anthropic 產品的比較，請精煉時由人再看一次。

---

## 要回答的一個問題

馬斯克讓 Grok 只看畫面、用鍵盤滑鼠玩暗黑 4，跟我們做過的「只從選項裡挑答案」的 Jev 式決策是同一回事嗎？這種東西現在能用嗎？

副問題（報告可以分節回答）：
1. 分類：Groktimus 是哪一種 AI？跟 Jev 式決策差在哪、接在哪？
2. 「決策 API」出來兩個多月，真的有人在用嗎？
3. 延遲：即時遊戲要多快？決策 API、看圖模型、端上控制模型各自多快？
4. 12/1 那場直播，到底證明了什麼、沒證明什麼？
5. 窮人救星、延遲殺手、新玩具：用延遲、成本、準確率三把尺各給一個判定。

## 一段話答案

一般人的直覺是：「AI 看畫面打怪」和「AI 從選項裡挑答案」都是 AI 做決定，應該是同一種東西，而且既然能打暗黑 4，延遲問題大概解決了。數字不支持這個直覺。Groktimus 官方自述是「輸入即時畫面像素、輸出原始鍵鼠動作、端到端」的控制模型，同類是 OpenAI 的 VPT（每秒 20 次鍵鼠動作）和 Figure 機器人的快系統（每秒 200 次）；Jev 式決策是「判斷題寫成選項、一次讀出機率」，廠商自報 70–500 毫秒、我們自己量到 73–137 毫秒，速度落在機器人「慢系統」那一層（每秒 7–9 次），可以管配裝、要不要撤退，管不了走位。決策 API 的採用量在上線第一天很大（Vercel 上近 13% 付費團隊試用），但全是平台自報、沒有獨立評測，留存率不知道。判定：拿來即時打遊戲，目前是**新玩具**（只有自家直播、和人類同場、延遲沒公開、違反暴雪條款）；拿來做離散判斷，對小團隊是**窮人救星**（我們二十四輪約 37 美元就驗完）；「延遲殺手」這個頭銜屬於在端上跑的小型專用控制模型，不屬於決策 API。

## 數據

> 每一條附來源、資料期間、查詢日（皆 2026-12-05）。不同版本的數字並列，寫明差在哪。

**圖 1（建議主圖）：延遲階梯，一條橫軸、對數刻度，單位毫秒**

```
每次動作的時間（越左越快）
5 ms        50 ms        73–137 ms      110–140 ms     213–231 ms        70–500 ms          數十分鐘／任務
|-----------|------------|--------------|--------------|-----------------|------------------|
Figure S1    VPT 鍵鼠      我們的 Jev 式   Figure S2      人類簡單視覺      Jev 廠商自報        OSWorld 上的
200 次/秒   20 次/秒      判斷（文字）    7–9 次/秒      反應時間          端到端              電腦操作 agent
←—— 控制層（走位、閃避）——→ ←——— 判斷層（配裝、撤退、要不要喝水）———→ ←— 現在的通用電腦操作 —→
Groktimus：官方沒公布，落在哪一格不知道【未核】
```

**圖 2（建議）：兩層架構示意**：畫面 → 快的控制模型（鍵鼠，每秒數十次）；同一畫面每隔幾秒 → 慢的判斷層（選擇題：撤／不撤、換哪件裝）→ 改寫快模型的目標。SIMA 2（Flash-Lite 控制＋每 k 步一次的 Gemini Pro 規劃）、Figure Helix（S1／S2）、馬斯克說的「Optimus 操作＋Grok 管策略」都是這張圖。

| 事實／數字 | 資料期間 | 來源 | 驗證 |
|---|---|---|---|
| Groktimus 官方定義：「a real-time computer use model jointly developed by the SpaceXSI <> Tesla SI teams」「takes in real-time video pixels as input and produces raw mouse and keyboard actions as output end-to-end」（即時電腦操作模型；輸入即時畫面像素，端到端輸出原始鍵鼠動作） | Tesla SI X 貼文，2026-12-01 | [Drive Tesla 2026-12-02](https://driveteslacanada.ca/news/tesla-si-spacex-si-unveil-groktimus-diablo-iv/) 引文；X 原文 [TeslaSI](https://x.com/TeslaSI/status/2127839462671720813) 回 402 打不開 | 【轉述】 |
| 直播日期 2026-12-01，SpaceX Super Intelligence 在 X 直播，玩暗黑 4 第 16 賽季；和人類玩家同場，Tesla 稱 Groktimus 角色的動作都由模型產生 | 2026-12-01 | [Teslanorth 2026-12-01](https://teslanorth.com/2026/12/01/groktimus-diablo-iv-livestream/)、[GAMES.GG 2026-12-02](https://games.gg/news/groktimus-diablo-iv-december-livestream/) | 【轉述】 |
| 馬斯克說自己和 Groktimus「and some friends」同場（直播不是單人通關測試） | 2026-12 初 | [TheGamer 2026-12-03](https://www.thegamer.com/elon-musk-just-used-ai-to-invent-botting/) | 【轉述】 |
| 直播長度約三小時 | 2026-12-01 | 只有 TheGamer 一家寫；Teslanorth、GAMES.GG 都沒寫 | 【轉述】 |
| 直播難度、反應時間、有沒有剪接、用什麼硬體 | 2026-12-01 | 四家報導都沒寫；Teslanorth 明說 AI4 是 11 月舊測試、不是這場的硬體 | 【未核】 |
| 11 月舊版：「Tesla's AI, running on our little AI4 computer, can now reach Torment II in Diablo」（Tesla 的 AI 跑在小小的 AI4 電腦上，現在能打到暗黑的折磨 II）；沒附影片、沒說哪一代暗黑 | 馬斯克 X 貼文 2026-11-20 | [Teslanorth 2026-11-20](https://teslanorth.com/2026/11/20/teslas-ai-reaches-torment-ii-in-diablo-on-its-ai4-computer/) | 【轉述】 |
| 馬斯克預估 2027 年 Optimus 能即時玩電玩，Grok 負責配裝與策略 | X 貼文 2026-11-29 | [Basenor](https://www.basenor.com/blogs/news/musk-unveils-groktimus-beta-says-optimus-will-play-games-in-2027)、Teslanorth 12/1（皆為轉述，無原句） | 【轉述】 |
| Jev（TypeSafe AI）：2026-09-15 發表；輸入 $0.042／百萬 token，輸出不收費；端到端 70–500 ms；自報「193.6 倍快」「444.6 倍便宜」；Doom 示範每秒約 10 次查詢、每小時約 7 美元；示範用文字狀態，「not on images (yet…)」（還不吃圖） | 2026-09-15 | [TypeSafe 官方部落格](https://typesafe.ai/blog/introducing-system-one-models-and-jev) | 【原文】（廠商自述） |
| Jev 上線 24 小時：「nearly 13% of paid teams」（近 13% 付費團隊）在 Vercel AI Gateway 用過，約為 GPT-5.6 家族的 2 倍、Fable 5.1 的 6 倍以上；Vercel 自己寫「the next test is whether early adoption lasts」（下一關是早期採用能不能持續） | 2026-09-15～16 | [Vercel 2026-09-18](https://vercel.com/blog/ai-gateway-jev-model-launch) | 【原文】（平台自報） |
| Modal：上線三天內替 Jev 服務 1 兆 token；OpenRouter 1K–10K token 區段請求佔 15.1% | 2026-09～10 | [Modal 2026-10-05](https://modal.com/blog/typesafeai-case-study) | 【原文】（供應商自報） |
| OpenAI Decisions API：`POST /v1/decisions`，只支援 `gpt-6-luna`；吃文字、**圖片**、JSON；一次 1–400 題，題型有是非（回機率）、選擇（2–255 個選項）、評分（2–10 級）；文件沒寫延遲和價格 | 查詢日當下文件 | [OpenAI API 參考](https://developers.openai.com/api/reference/resources/decisions/methods/create.md) | 【原文】 |
| OpenAI Decisions API 價格 $0.10／百萬輸入 token、10 月 GA | 2026-10 | 只見第三方整理，互相矛盾 | 【未核】 |
| Google Decision Maker（MediaPipe）：用 EmbeddingGemma 在端上一次前向做分類，回機率 | 查詢日當下文件 | [Google 開發者文件](https://developers.google.com/edge/mediapipe/solutions/decision/decision_maker/index)（只看到搜尋摘要） | 【轉述】 |
| 我們自己：Gemma 4 26B 在 L4 上單題 p50 137 ms、同一現場第 2 題起 73 ms；十類產線判斷題七類零標註 98% 以上；二十四輪約 37 美元（約 24.5 GPU 小時）；Decision Maker 的 EmbeddingGemma 2 後端十類平均 63.7% | 2026-09-23～11-18 | imitator [`gb10-typed-decisions`](https://imitator.ai-apps.work/r/gb10-typed-decisions)、[`jevlike-primer`](https://imitator.ai-apps.work/r/jevlike-primer) | 【原文】（自家） |
| 人類簡單視覺反應時間：平均 231 ms，扣除硬體延遲 213 ms；1,469 人、18–65 歲 | Woods 等人 2015 | [Frontiers in Human Neuroscience（PMC）](https://pmc.ncbi.nlm.nih.gov/articles/PMC4374455) | 【原文】 |
| OpenAI VPT：看 Minecraft 畫面、用「mouse and keyboard at 20Hz」（每秒 20 次鍵鼠）操作；做出鑽石工具，熟練玩家要「upwards of 20 minutes (24,000 environment actions)」 | 2022-06-23 預印本 | [arXiv:2206.11795](https://arxiv.org/abs/2206.11795) | 【原文】（預印本） |
| Figure Helix：慢系統 S2 是 7B 參數視覺語言模型「operating at 7-9 Hz」；快系統 S1 是 80M 參數，「outputs full upper body humanoid control at 200hz」；每台機器人兩顆低功耗嵌入式 GPU | 2025-02-20 | [Figure 官方](https://figure.ai/news/helix) | 【原文】（廠商自述） |
| SIMA 2：「due to the latency constraints that come with embodied action, we chose to finetune SIMA 2 from a Gemini Flash-Lite model」（因為具身動作的延遲限制，選了較小的 Flash-Lite）；輸入 720p 畫面、輸出鍵鼠；另有每 k 步一次的 Gemini Pro 規劃者；論文沒給每秒幾次動作 | 2025-12 預印本 | [arXiv:2512.04797](https://arxiv.org/html/2512.04797v1) | 【原文】（預印本，只讀到前 10 萬字） |
| OSWorld 上 16 個電腦操作 agent：端到端「tens of minutes」（數十分鐘），比必要步數多 2.7–4.3 倍，後面的步驟可比前面慢 3 倍 | 2025-06 預印本（MLSys 2026） | [arXiv:2506.16042](https://arxiv.org/abs/2506.16042) | 【原文】（摘要） |
| 扣掉固定等待後，單一動作 524–769 ms（OSWorld） | 2026 預印本 | cua-speedrun（arXiv:2609.40284，只見搜尋摘要） | 【未核】 |
| Gemini 2.5 Flash-Lite：輸入 $0.10／百萬 token；大圖切成 768×768 的格子，每格 258 token | 查詢日當下 | [Google 價格頁](https://aistudio.google.com/docs/pricing)、[token 說明](https://aistudio.google.com/docs/tokens) | 【原文】 |
| 暴雪反作弊協議：使用未授權第三方程式「botting and/or changing or facilitating gameplay」屬「a gross and serious violation of the Battle.net End User License Agreement」，可不經通知行使 EULA 權利 | 查詢日當下 | [Blizzard Anti-cheating Agreement](https://www.blizzard.com/en-us/legal/cd5930c0-2784-420c-a23d-1e0d6ff8599b/null) | 【原文】 |
| 馬斯克 2025-01 說當年造約 1 萬台 Optimus，結果落空；2026-01 自承沒有 Optimus 在工廠做「有用的工作」 | 2025-01～2026-04 | [Electrek 2026-04-22](https://electrek.co/2026/04/22/tesla-optimus-production/) | 【轉述】 |

**每小時成本粗算（推論，不是實測）**

- Jev 打 Doom：廠商自報每秒 10 次、每小時約 7 美元（文字狀態，不吃圖）。
- 看圖模型最低價：720p 一張約切 2 格 ≈ 516 token（推論：1280×720 對 768×768 切格）。每秒 5 張 × 3,600 秒 ≈ 930 萬 token，用 Gemini 2.5 Flash-Lite 約 0.9 美元／小時。這是下限：沒算上下文歷史、輸出、重試，也沒算延遲。
- 我們自架：L4 約 1.5 美元／GPU 小時（37 美元 ÷ 24.5 GPU 小時）；73 ms 一題時一張卡每秒約 13 題文字判斷。
- Groktimus：若真如 11 月說法跑在車用 AI4 上，邊際推論成本接近零；但這一場用什麼硬體沒有公布【未核】。

結論：每小時一美元上下就能讓模型「看」遊戲，錢不是瓶頸，延遲和準確率才是。

### 台灣這一格

- **玩家**：資策會 MIC 調查，台灣 81.4% 網友玩數位遊戲（前一年 69%）；常玩類型手遊 83.9%、電腦遊戲 26%、主機 24.4%（[今日新聞轉述，2025-11-13](https://tw.news.yahoo.com/%E8%B3%87%E7%AD%96%E6%9C%83-81-4-%E6%B0%91%E7%9C%BE%E6%9C%89%E7%8E%A9%E6%95%B8%E4%BD%8D%E9%81%8A%E6%88%B2-%E6%83%B3%E7%8E%A9%E5%85%8D%E8%B2%BB-082048962.html)，【轉述】；搜尋摘要另寫調查期 2024 Q4、樣本 1,068，新聞頁本身沒寫【未核】）。暗黑 4 的台灣玩家數**沒找到**：暴雪不公布分區數字，查過暴雪新聞頁、資策會新聞稿轉述。
- **你明天會遇到的場景**：在台灣用 AI 代打暗黑 4，第一個碰到的是帳號，不是法律。暴雪反作弊協議把「botting」列為嚴重違約【原文】。刑法第 360 條（妨害電腦使用）常被遊戲公司拿來警告外掛，但查詢日沒找到以第 360 條判「自動練功外掛使用者」有罪的判決；最接近的是臺北地院 113 年審簡字第 2260 號（利用遊戲漏洞，緩刑），只看到搜尋摘要【未核】。
- **產線這一格**：我們自己的 jevlike 實驗就是台灣場景，十類產線判斷題（機台告警、SPC 動作、急迫度）用 Jev 式決策，七類零標註達 98% 以上【原文，自家】。這是「判斷層」在台灣工廠的用法，跟打遊戲的「控制層」是兩件事。
- **網路延遲**：台灣玩家若用美國機房的雲端 API，往返延遲要另加；查詢日沒找到可引用的台灣到美西實測數字，推論為約一百多毫秒，量級接近整個判斷本身，精煉前要補。

## 大家怎麼說（溫度計）

1. **「Tesla 用 FSD 的方法讓 AI 打遊戲，離 Optimus 只差一步」**：出處是 Tesla AI 負責人的 X 貼文經 [Digg 彙整](https://digg.com/ai/lxe24jjj)（約 1.3 萬讚，查詢日前約 3 天），和多個粉絲站。對照數據：說的是「方法相同」，不是同一套硬體或同一個模型；直播硬體沒公開。「離 Optimus 一步」沒有證據，Optimus 的時程紀錄是年年延（2025 年 1 萬台目標落空）。
2. **「這就是在發明外掛（botting）」**：[TheGamer 2026-12-03](https://www.thegamer.com/elon-musk-just-used-ai-to-invent-botting/) 的評論標題。對照：條款面是對的，暴雪協議明文禁止 botting【原文】；但技術面不完全對，傳統外掛讀記憶體或注入程式，Groktimus 自述只看畫面、只出鍵鼠，偵測更難，這也是遊戲公司真正會擔心的地方。「會被封號」是記者推論，暴雪沒有公開回應。
3. **「決策 API 是史上最快被採用的模型」**：Jev 上線時社群與媒體的流行說法（如 [Sacra 頁面標題](https://sacra.com/chat/h/824301fc-7514-411a-a37d-1efc129b0342/)）。對照：Vercel 原文說的是「24 小時內觸及的付費團隊數」是過去任何模型的兩倍以上，近 13%【原文】，是試用不是留存；Vercel 自己也寫下一關是能不能持續。
4. **「它跟人一起打很好玩」**：同場人類玩家的感想（Digg 轉引）。對照：這說明它能跟上隊伍、不扯後腿，沒說明它能不能獨自通關、反應有多快。

## 反方

1. **「看畫面直接出鍵鼠」早就證明可行，延遲不是問題。** VPT 2022 年就用每秒 20 次鍵鼠在 Minecraft 做出鑽石工具【原文】；Figure Helix 在機器人上跑每秒 200 次【原文】。這兩個都是有份量的反例：專用的小控制模型撐得住即時。影響：這削弱「AI 看螢幕太慢」的直覺，但同時加強本稿主結論。撐得住的是專用控制模型，不是決策 API，也不是通用大模型的電腦操作 agent（OSWorld 上仍是數十分鐘一題）。Groktimus 自述端到端，屬於控制模型這一類，所以它「可能真的夠快」，只是沒有公開數字可核。
2. **決策 API 看圖之後，可能就是窮人版的 Groktimus。** OpenAI Decisions API 已經吃圖片【原文】，一次最多 400 題。若延遲落在數百毫秒，每秒 2–5 次的「該攻擊／該閃／該撤」選擇題，在暗黑這類俯視角、節奏較慢的遊戲裡可能夠用。影響：這是本稿最弱的一環。我們沒有量過「看圖＋選擇題」的延遲，OpenAI 也沒公布。目前只能說：文字判斷 73–137 ms（自家）、加圖會多多少不知道，要量了才知道。
3. **「人類同場」不代表人類在操作 AI。** Tesla 稱 Groktimus 角色的動作全部由模型產生；同場的人類操作的是自己的角色。影響：如果這說法屬實，「不是全程自主」的質疑就不成立。但目前只有 Tesla 一方說法，沒有第三方逐格檢查。
4. **馬斯克時程不準，不代表技術不成立。** Optimus 年年延期是事實，但 Groktimus 這場直播是真的發生了（多家報導、官方帳號）。影響：本稿對 2027 預估只記錄紀錄、列入對帳，不拿它否定 12/1 的直播。

## 一年後可以對帳的點

| 要對的東西 | 現在的值／說法 | 來源 | 對帳日 |
|---|---|---|---|
| Optimus 是否「即時玩電玩」（實體機器人看螢幕、用手操作鍵鼠） | 馬斯克 2026-11-29：2027 年做得到，Grok 管策略 | Basenor／Teslanorth 轉述 | 2027-12-31 |
| Groktimus 有沒有公開技術說明或延遲數字、有沒有對外開放 | 只有 X 貼文和直播；無論文、無延遲數字、無開放日期 | Teslanorth、Drive Tesla | 2027-12-05 |
| Jev 在 Vercel AI Gateway 的付費團隊佔比（看早期採用有沒有留下來） | 上線 24 小時近 13% | Vercel 2026-09-18 | 2027-09-15 |
| OpenAI Decisions API 是否公布延遲、價格，以及有沒有第三方獨立評測 | 參考文件只寫介面，沒延遲、沒價格；第三方說法互相矛盾 | OpenAI API 參考 | 2027-12-05 |
| 暴雪對 AI 看畫面代打有沒有表態或封號 | 協議禁止 botting；對 Groktimus 無公開回應 | Blizzard Anti-cheating Agreement | 2027-06-01 |

（這一節的每一列，跑完會寫回 `questions.md` 的對帳簿。）

## 鉤子和標題方向

1. **流行說法對上資料**：〈AI 會打暗黑 4 了，所以延遲問題解決了？〉拿延遲階梯圖一格一格對：人類 0.2 秒、決策 API 0.07–0.5 秒、VPT 0.05 秒、電腦操作 agent 數十分鐘一題。成立原因：大家把「會打」和「夠快」當同一件事，數字把它們拆開。
2. **一個具體畫面**：12/1 直播裡，Groktimus 和馬斯克、幾個人類玩家同一隊刷怪。問題是：畫面上哪個角色是 AI 在操作、它從看到怪到放技能花了幾毫秒？官方沒說。成立原因：真實事件、可以回放、答案缺的地方就是報告的主軸。
3. **聽眾自己的處境**：〈你想讓 AI 幫你練等，帳號會先不見〉暴雪條款明寫 botting 是嚴重違約；在台灣，最先碰到的不是刑法，是封號。成立原因：台灣八成網友玩遊戲，這是會直接落到聽眾身上的決定。
4. **接上一集**：〈我們花 37 美元驗完的決策層，放進遊戲裡會怎樣〉從 jevlike 系列接：同一把尺（延遲、成本、準確率）量 Groktimus。成立原因：自家數字是聽眾已經看過的基準線。

## 跟已做內容怎麼區隔

查了：`/home/user/imitator/docs/series-map.md`、`archive/report/` 檔名、`research/questions.md`、`research/runs/` 全文搜「groktimus」「computer use」；查詢日 2026-12-05。

- **`gb10-typed-decisions`〈Jev 式決策，值得，而且不用買〉**：重疊在 Jev 式決策的延遲、成本、準確率數字。這篇只引用，不重做實驗；新的部分是把它放到「控制層 vs 判斷層」的地圖上。
- **`jevlike-primer`〈jevlike 懶人包〉**：重疊在 Jev 是什麼的白話說明。這篇只用一段帶過，連回去。
- **`jevlike-audio`（音訊番外，收線）**：「同一種耳朵聽不出同一種錯」可以類比「同一種眼睛看不出同一種錯」，但只當一句提醒，不展開；這條線已收。
- **`eg2-which-jev`〈像不像，不是是不是〉、`jev-on-gb10-feasibility`、`jevlike-calibration-loop`**：Decision Maker 63.7% 的出處和上線迴圈；只引用數字。
- **`elonmusk`（CNBC 專訪解析）、`tesla-story`（選擇權報酬）**：都是馬斯克／特斯拉，但講的是人和股票，不重疊；本稿只記時程紀錄，不評論人。
- **Q50（自架 agent）**：Q50 講要不要自己架 agent、要不要分角色；本題講判斷層和控制層的延遲與分類，不談自架。
- **Q55（agent 工廠）、Q44（agent 階梯）**：只引用「agent 從外面操作工具」的概念，不重講。

## 還沒查到的

1. **直播原片的反應時間**：缺「畫面出現怪物到滑鼠移動」的毫秒數，以及有沒有剪接、難度是不是折磨 II。為什麼重要：這是原題「延遲撐得住嗎」唯一的一手證據。為什麼查不到：X 對擷取回 402，本稿沒有看到原片；所有報導都沒寫。建議：Clarence 用瀏覽器下載直播錄影，逐格計時 20 次「怪物出現→技能施放」，取中位數；無須 GPU。推論（標明是推論）：既然官方自述是端到端控制模型、又跟得上人類隊伍，反應時間大概落在人類量級（數百毫秒內），但這只是推論。
2. **Groktimus 執行硬體與模型大小**：缺官方說明。重要在於成本那把尺。建議：追 Tesla SI、SpaceX SI 後續貼文、Tesla 下一次財報電話會議逐字稿。
3. **「看圖＋選擇題」的延遲**：缺 Decisions API 或我們自架 Gemma 4 加圖片後的 p50。重要在於反方第 2 點能不能成立。建議提案給 Clarence（不自行花 GPU）：用現有 jevlike 框架，把十類題中的一類改成附 720p 截圖，量 p50／p95；以 L4 每小時約 1.5 美元估，一輪預算約 1–2 美元。
4. **決策 API 的留存與獨立評測**：缺上線三個月後的用量、獨立基準。重要在於「真的有人在用嗎」只有第一週的答案。建議：OpenRouter 排行頁、Vercel 後續文章、Artificial Analysis。
5. **OpenAI Decisions API 的價格與延遲**：官方文件沒寫。建議：OpenAI 價格頁、API changelog。
6. **SIMA 2 的動作頻率**：論文前 10 萬字沒有每秒幾次；後段（第 10 萬字之後）沒讀完。建議：讀完附錄的推論設定。
7. **台灣到美國雲端 API 的實測往返延遲**：建議找 Cloudflare Radar 或 RIPE Atlas 的台灣節點數據。
8. **台灣「自動練功外掛」的刑事判決**：建議司法院裁判書查詢，關鍵字「第360條」「外掛」。
9. **資策會 MIC 原始新聞稿**：目前只有媒體轉述，要開 MIC 原文確認樣本與調查期。

## 自我檢查

- [x] 一個 A 級可核對數字：OpenAI Decisions API 介面文件；人類反應時間 231／213 ms（Woods 2015）；VPT 20Hz；Figure Helix 7–9 Hz／200 Hz
- [x] 一個有份量的反方：VPT 與 Figure Helix 證明專用控制模型撐得住即時；OpenAI Decisions API 已能吃圖
- [x] 台灣／聽眾連結：MIC 81.4% 玩數位遊戲（轉述）、暴雪條款與封號、刑法 360 條現況、自家產線判斷實驗
- [x] 一年後對帳點：5 列，對帳日 2027-06-01 至 2027-12-31
- [x] 三個數字重新核對過：Vercel「nearly 13%」、Figure Helix「7-9 Hz」與「200hz」、VPT「mouse and keyboard at 20Hz」，查詢日再開一次原頁，皆一致
- [x] 禁用詞檢查過：全文無「不只是…更是…」「讓我們一起」「在這個快速變化的時代」「值得注意的是」「總的來說」「顛覆」「革命性」「炸裂」、驚嘆號、表情符號
- [x] C 級來源只出現在「大家怎麼說」：Digg、Sacra 標題、同場玩家感想只在該節；TheGamer 是有署名報導（B 級），在數據表只用於事實轉述
- 沒過的：直播原片計時（見「還沒查到的」第 1 條）

---

## 附錄 A：來源清單（查詢日 2026-12-05）

已開頁面：
1. Teslanorth 2026-12-01：https://teslanorth.com/2026/12/01/groktimus-diablo-iv-livestream/
2. Teslanorth 2026-11-20：https://teslanorth.com/2026/11/20/teslas-ai-reaches-torment-ii-in-diablo-on-its-ai4-computer/
3. Drive Tesla Canada 2026-12-02：https://driveteslacanada.ca/news/tesla-si-spacex-si-unveil-groktimus-diablo-iv/
4. GAMES.GG 2026-12-02：https://games.gg/news/groktimus-diablo-iv-december-livestream/
5. TheGamer 2026-12-03：https://www.thegamer.com/elon-musk-just-used-ai-to-invent-botting/
6. Basenor：https://www.basenor.com/blogs/news/musk-unveils-groktimus-beta-says-optimus-will-play-games-in-2027
7. Digg 彙整：https://digg.com/ai/lxe24jjj
8. TypeSafe 官方部落格：https://typesafe.ai/blog/introducing-system-one-models-and-jev
9. Vercel 2026-09-18：https://vercel.com/blog/ai-gateway-jev-model-launch
10. Modal 2026-10-05：https://modal.com/blog/typesafeai-case-study
11. OpenAI Decisions API 參考：https://developers.openai.com/api/reference/resources/decisions/methods/create.md
12. SIMA 2 論文：https://arxiv.org/html/2512.04797v1
13. OSWorld-Human：https://arxiv.org/abs/2506.16042
14. Figure Helix：https://figure.ai/news/helix
15. VPT：https://arxiv.org/abs/2206.11795
16. Woods 等人 2015：https://pmc.ncbi.nlm.nih.gov/articles/PMC4374455
17. Gemini 價格頁：https://aistudio.google.com/docs/pricing
18. Gemini token 說明：https://aistudio.google.com/docs/tokens
19. Blizzard Anti-cheating Agreement：https://www.blizzard.com/en-us/legal/cd5930c0-2784-420c-a23d-1e0d6ff8599b/null
20. Electrek 2026-04-22：https://electrek.co/2026/04/22/tesla-optimus-production/
21. 今日新聞（Yahoo）轉述資策會 MIC 2025-11-13：https://tw.news.yahoo.com/%E8%B3%87%E7%AD%96%E6%9C%83-81-4-%E6%B0%91%E7%9C%BE%E6%9C%89%E7%8E%A9%E6%95%B8%E4%BD%8D%E9%81%8A%E6%88%B2-%E6%83%B3%E7%8E%A9%E5%85%8D%E8%B2%BB-082048962.html
22. imitator `gb10-typed-decisions`：https://imitator.ai-apps.work/r/gb10-typed-decisions
23. imitator `jevlike-primer`：https://imitator.ai-apps.work/r/jevlike-primer
24. imitator `jevlike-audio`：https://imitator.ai-apps.work/r/jevlike-audio

只看到搜尋摘要（未開頁）：
25. Google Decision Maker 文件：https://developers.google.com/edge/mediapipe/solutions/decision/decision_maker/index
26. cua-speedrun：https://arxiv.org/pdf/2609.40284
27. Gemini 2.5 Computer Use 發表文：https://blog.google/technology/google-deepmind/gemini-computer-use-model/
28. DeepMind AlphaStar：https://deepmind.google/discover/blog/alphastar-grandmaster-level-in-starcraft-ii-using-multi-agent-reinforcement-learning/
29. 臺北地院 113 審簡 2260：https://judgment.judicial.gov.tw/FILES/TPDM/113,審簡,2260,20241122,1.pdf
30. Sacra 頁面：https://sacra.com/chat/h/824301fc-7514-411a-a37d-1efc129b0342/

打不開：X 原貼文（TeslaSI、aelluswamy、SpaceXSI，回 HTTP 402）；shattered.io（本環境網域解析失敗）。兩者都沒有繞道取得。

## 附錄 B：【未核】清單

1. 直播的反應時間、難度、剪接、硬體（四項合為一條）
2. OpenAI Decisions API 價格 $0.10／百萬 token 與 GA 日期
3. cua-speedrun 單一動作 524–769 ms
4. Gemini 2.5 Computer Use 約 225 秒（不知是每步還是每任務），本文未採用
5. AlphaStar 約 350 ms 反應時間（只見早期報導），本文未採用
6. Jev 等候名單 9/20 取消（只見單一媒體），本文未採用
7. 臺北地院 113 審簡 2260 判決內容
8. MIC 調查期 2024 Q4、樣本 1,068
9. Groktimus 這一場的執行硬體（11 月 AI4 說法不適用於此場）

## 附錄 C：完整數據（延遲換算）

| 系統 | 官方／實測數字 | 換算每次動作 | 層 |
|---|---|---|---|
| Figure Helix S1 | 200 Hz | 5 ms | 控制 |
| VPT | 20 Hz | 50 ms | 控制 |
| 自家 Jev 式（Gemma 4 26B、L4，文字） | p50 137 ms；第 2 題起 73 ms | 73–137 ms | 判斷 |
| Figure Helix S2 | 7–9 Hz | 約 111–143 ms | 判斷 |
| 人類簡單視覺反應 | 231 ms（校正後 213 ms） | 213–231 ms | 參考線 |
| Jev（廠商自報，端到端） | 70–500 ms | 70–500 ms | 判斷 |
| OSWorld 電腦操作 agent | 數十分鐘／任務 | 遠大於 1 秒 | 通用操作 |
| Groktimus | 未公布 | 未知 | 控制（自述） |
