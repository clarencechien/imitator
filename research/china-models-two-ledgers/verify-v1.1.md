# Q102 v1.1 查證紀錄（2026-12-09）

對象：`Q102-report.raw.html`（審稿後版本，未發佈）。本紀錄只查證、不改 HTML。查詢日 2026-12-09；Artificial Analysis（AA）的數字是當天頁面，跟 12-08 的版本可能有出入。
判定用語：**對**／**升級**（從轉述、未核實升為已開原文或摘要）／**有出入**／**改判**（報告的說法要改）／**維持**（仍查不到）。

## 1. 主軸與結論

**主軸（現稿）**
> 「怎麼訓出來」和「在哪裡跑」是兩張帳；「蒸餾來的」和「封鎖沒用」兩句話各只對上其中一小格。

**判斷：主軸站得住，但有兩頁的結論句要改，還有一條反方漏掉了。**

1. **頁 04「預訓練：沒有人寫」說過頭（改判）。** 2026-04-24 DeepSeek V4 發表當天，路透報導華為說「its chips were used for part of V4-Flash's training」（華為的說法，沒說是哪一段）；路透同時寫 DeepSeek 沒說 V4 是否也用輝達訓練。劉知遠的質疑（經 MIT Technology Review）其實就是在回應這件事：「appears to have adapted only part of V4's training process」，認為原始訓練大部分可能還是用輝達。所以能說的是：**沒有任何一家公開證明前沿模型的預訓練全程在國產卡上；華為宣稱 V4-Flash 有「部分」訓練用了昇騰，沒有說明是哪一段、多少比例。**「沒有任何一家寫」要改。
2. **頁 07「前六名有兩個美國的」不成立（改判）。** AA 開放權重頁只放 11 個（頁面寫「11 of 407 models」），是挑過的子集。逐頁打開模型頁：GLM-5.3（Max）是開放權重、32 分、在「150B 以上開放權重」37 個裡排 #6；Inkling 2 Small 是 #8/37。所以 150B 以上這一級是：Kimi K3.1 Pro #1、Ergo #2、Hy4 #3、Ling 3.2 Flash #4、DeepSeek V4.1 Flash #5、GLM-5.3 #6、#7 沒查到、Inkling 2 Small #8。**能說的是「前八名有兩個美國的」或「第二名是美國的」。** h2、頁 00、頁 07 結論句、頁 12 的「前十名有 5 個不是中國的」都要改。
3. **頁 01／頁 10 拿「累計一成」反駁「管制失敗」時，漏了反方。** 黃仁勳的「失敗」講的是結果（逼出國產替代、輝達丟掉中國市場），報告拿投入（算力占比）去反駁，兩邊講的不是同一件事。Epoch 自己的頁面也寫，中國的一成裡國產（華為、寒武紀）約占四成，而且沒申報的走私「leave no trace」，所以一成是偏低的估計。比較穩的寫法：管制確實壓住了算力（一成、5%），也確實推了國產替代（國產約四成、DeepSeek 已在昇騰上服務），**兩件事同時成立**；黃仁勳的話對上的是後一件。另外 Epoch 有一個開得到、方向更清楚的數字可以補：美國拿到的**每年新增**算力占比，2022–2024 約 60–63%，2025 年 72%，2026 上半年 78%。
4. **頁 04 每卡收入要補 DeepSeek 自己公布的數字。** DeepSeek 2026-10-20 首次開源 DeepInfer 時公布「整體收入是每卡每小時 38 美金（按谷價）」，沒寫卡型（媒體轉述）。報導作者推的輝達 SM100 47.5 美元比 DeepSeek 自己的整體數字高，昇騰對輝達的 37% 這個比值，分母可能偏高；要寫成「第三方估算、跟 DeepSeek 自己公布的整體數字對不起來」。
5. **頁 08「答案是不會」太滿。** Kimi K3.1 Pro 的最低輸入價 0.24 美元，是官方 2 美元的八分之一；經 router 選到便宜的供應商，帳單是可能變少的（前提是那家沒有偷偷降精度）。改成「router 本身不打折，省錢靠你選了誰、選了哪個模型」。

**結論候選（新增，見第 6 節）。** 頁 00 可以加一個 h3 結論和三段 answer-list。

## 2. 每個「未核實」「只看到轉述」「查不到」的處理結果

| # | 原寫法（頁） | 查到什麼 | 來源 | 判定 | 報告要怎麼改 |
|---|---|---|---|---|---|
| 1 | 昇騰 950DT 對輝達 SM100：277／205 ms、138／239 token/秒，「DeepSeek 公布，經媒體報導」（頁 04） | GitHub 原頁只有圖，文字裡沒有這些數字；只有卡數「SM100 … 4 GPUs for prefill and 64 for decode. Ascend 950 … 8 NPUs for prefill and 64 for decode」，支援模型只有 DeepSeek-V4.1-Flash；KV 快取、VE/Prefill/Decode 分離、資料平行負載平衡「not included in this release」。GitHub News 最新一條是 2026.11.28。AIBase（12-02）引 DeepSeek 12 月的公布：昇騰 950DT-PC16 UBL128、平均輸入 98.44K token、P50 首字 277 ms、單流 137.9 token/秒、輸入快取命中 97.20%、滿載每卡 prefill 929.6K tps。TechNode：這是 12-01 公布的「兩小時線上快照」。**205 ms 和 239 token/秒只在 wpnews／dev.to 看到**，AIBase、TechNode 都沒有輝達那一側的數字；wpnews 寫 SemiAnalysis 12-04 確認過輝達基準 | [GitHub](https://github.com/deepseek-ai/DeepInfer)、[AIBase](https://news.aibase.com/news/569450926095076639)、[TechNode](https://technode.com/2026/12/02/deepseek-opens-production-inference-code-for-huawei-ascend-chips/)、[wpnews](https://wpnews.pro/news/deepseek-s-37-test-for-huawei-s-ai-chip)、[dev.to](https://dev.to/paullovelace/deepseek-just-open-sourced-its-production-inference-code-for-huawei-ascend-chips-138-tokenssec-4ice) | 昇騰那一側：**對**（兩家媒體一致，DeepSeek 原文仍沒開到）。輝達那一側：**有出入**（只有一個來源） | 圖說改成：「昇騰的 277 ms、138 token/秒有兩家媒體引 DeepSeek 12 月的線上快照；輝達的 205 ms、239 token/秒只在 wpnews 看到。」138 改成 137.9（或寫「約 138」）。補「平均輸入約 9.8 萬 token、快取命中 97%」，因為這是長輸入的情境，不是一般聊天 |
| 2 | 每卡每小時收入 17.6／47.5 美元，媒體估算（頁 04） | wpnews 原文：「at DeepSeek's off-peak API prices and an assumed 80% prompt-processing load」；轉自 Hello China Tech 12-07，沒寫個人作者。另外 wpnews 寫正式環境的 prefill／decode 晶片比：昇騰 1.24：1、輝達 1：1，**跟 GitHub 基準測試的 8＋64／4＋64 是兩回事**。**新查到**：DeepSeek 自己在 2026-10-20 公布「整體收入是每卡每小時 38 美金（按谷價）」，沒寫卡型，鳳凰網、新浪都有轉述 | [wpnews](https://wpnews.pro/news/deepseek-s-37-test-for-huawei-s-ai-chip)、[鳳凰網 2026-10-20](https://tech.ifeng.com/c/8xNeZjWMKyl) | **維持「媒體估算」，再降一級** | 加一句：「DeepSeek 10 月自己公布的是整體每卡每小時 38 美元（離峰價、沒寫卡型），比這份估算裡的輝達 47.5 美元低。37% 這個比值靠的是第三方的假設。」表格「測試用的卡數」那一列要註明是「GitHub 上的基準測試設定」，不能讀成正式環境 |
| 3 | 約人民幣 118 元，來源頁沒有（頁 12、附錄） | 中文搜尋找不到 118 元；中文媒體換算的是 38 美元≈人民幣 254–258 元 | 同上 | **維持查不到** | 不變；也可以直接刪掉，不提 118 元 |
| 4 | 預訓練用什麼卡：「沒有。DeepSeek、MiniMax 的報告都沒寫」「沒有任何一家公開」（頁 00、04、12） | 華為 4 月說 V4-Flash 有部分訓練用了昇騰（路透經轉載：「its chips were used for part of V4-Flash's training」「The company did not say whether the same applied to V4」）。Tom's Hardware 有一個未證實的猜測：V4-Pro 用輝達、V4-Flash 用華為。MiniMax M4：China AI Dispatch 寫「The pre-training section names no chip at all」 | [路透 Factbox 轉載](https://mix929.com/2026/04/24/factbox-deepseek-v4-the-chinese-ai-model-adapted-for-huawei-chips/)、[AI Insiders](https://aiinsiders.net/article/deepseeks-huawei-training-numbers-arrive-so-do-the-doubts)、[China AI Dispatch](https://chinaaidispatch.substack.com/p/minimaxs-78-page-m4-report-names) | **改判** | 頁 04「預訓練」那一列改成：「DeepSeek、MiniMax 的技術報告都沒寫預訓練用的晶片。華為在 V4 發表時說，V4-Flash 有部分訓練用了昇騰，沒說是哪一段（路透報導）。」頁 00、頁 04 結論句改成「沒有任何一家公開證明預訓練全程在國產卡上」。頁 04 的推論段（「沒有理由不寫」）保留，但前面要先交代華為的說法 |
| 5 | 後訓練 MFU 34.22%、2.93 倍；1.6T V4-Pro 是媒體報導（頁 04） | arXiv 摘要：Ascend SuperPOD、MFU 約 34.22%、約 2.93 倍於開源基線；另外還在 V4-Flash 上做了作業研究領域的 CPT（續訓）和 SFT（1 萬筆），Pass@1 71.81%。摘要說「trillion-parameter」，沒點名 V4-Pro 或 1.6T。v1 是 2026-07-22，v3 是 08-19。6 月深圳那次（約 1,000 顆 910C）是另一件事，也是後訓練 | [arXiv 2607.20145](https://arxiv.org/abs/2607.20145)、[Tom's Hardware](https://tomshardware.com/tech-industry/artificial-intelligence/huawei-led-team-claims-it-post-trained-deepseeks-1-6-trillion-parameter-models-on-ascend-910c-chips) | **對** | 可補「摘要寫的是兆參數等級」。註明論文裡的「續訓」是在已經訓好的模型上做的小規模領域續訓，不是從頭預訓練，免得被讀成反證 |
| 6 | 劉知遠的質疑，媒體報導（頁 04、11） | AI Insiders 引 MIT Technology Review：「appears to have adapted only part of V4's training process for Chinese chips」，並說 DeepSeek 可能大部分原始訓練靠輝達。華為 6 月 6 日的公告沒有基準、時長和對照；Tom's Hardware 的批評是 Implicator.ai 轉引 | [AI Insiders](https://aiinsiders.net/article/deepseeks-huawei-training-numbers-arrive-so-do-the-doubts) | **對**（仍是二手） | 出處補「經 MIT Technology Review」 |
| 7 | 昇騰 910C 推論約 H100 的 60%（頁 04、附錄） | AI Insiders 只寫「earlier DeepSeek testing」，沒附出處 | 同上 | **維持未核實** | 不變 |
| 8 | MiniMax M4 每卡 1,589 token/秒、平頭哥真武 M890（頁 04） | China AI Dispatch：1,589 token/秒在報告第 1 頁；昇騰 950DT 和平頭哥真武 M890 在 §3.3.1 的部署章節；智東西說 M4 完成了華為、阿里晶片的「推理适配和优化」。arXiv 摘要只點名昇騰 950DT 和 GB300 | [China AI Dispatch](https://chinaaidispatch.substack.com/p/minimaxs-78-page-m4-report-names)、[arXiv 2612.11484](https://arxiv.org/abs/2612.11484) | **部分升級**：章節位置有了，PDF 原文仍沒開 | 「未核實」改成「媒體報導，指明在報告 §3.3.1」 |
| 9 | M4 中期訓練、RL 各占預訓練算力 20%／21%（頁 12、附錄） | China AI Dispatch 原頁沒有這組數字；英文搜尋也找不到 | 同上 | **維持查不到**，而且連原本標的出處都對不上 | 頁 12、附錄的出處欄改成「出處不明」；建議直接刪掉 |
| 10 | M4 權重 open weights to come（附錄） | China AI Dispatch：GitHub 寫「We will release the weights soon」；TechNode 寫安全評估後幾週內 | 同上 | **升級**（兩個來源一致） | 「未核實」改成「媒體報導」 |
| 11 | 中國份額 16.1%→9.6%（頁 01、12、附錄） | Epoch 說明頁、Explorer 介紹頁都只有累計數字，沒有逐季的中國數字。**9.6% 有一個二手出處**：OfficeChai 引 Epoch Chip Imports Explorer，2026Q2 的累計份額是美國 72.2%、中國 9.6%、歐盟 5.1%（原頁回 403，內容只看到搜尋摘要）。**16.1% 仍找不到**；Epoch 舊的超級電腦資料集是中國約 15%，那是另一個口徑。另外查到：只算進口，中國是晶片 12%、算力 6%；國產（華為、寒武紀）約占中國總量四成（頁面沒說分母是顆數還是算力）；沒申報的走私「leave no trace」 | [Epoch Explorer 介紹（2026-10-27 更新）](https://epoch.ai/latest/introducing-the-ai-chip-imports-explorer)、[Epoch 說明頁](https://epoch.ai/data/ai-chip-imports-documentation)、[OfficeChai](https://officechai.com/ai/the-uss-share-of-new-compute-has-risen-from-60-in-2024-to-78-in-first-half-of-2026/)（403） | **9.6%：二手**；**16.1%：維持查不到** | 留在未核實，但補兩句開得到的：「美國拿到的每年新增算力，2022–2024 約六成，2025 年 72%，2026 上半年 78%」（Epoch 原文）；「中國這一成裡，國產晶片約四成」。這兩句可以接頁 10 對黃仁勳的回應 |
| 12 | AA 開放權重只列 11 個；「前十名有幾個不是中國的」沒重數（頁 07、12） | 開放權重頁寫「11 of 407 models」。逐頁打開，150B 以上開放權重 37 個的排名：Kimi K3.1 Pro 47（#1）、Ergo 38（#2）、Hy4 35（#3，774B）、Ling 3.2 Flash 33（#4，560B）、DeepSeek V4.1 Flash 32（#5，552B）、**GLM-5.3（Max）32（#6，開放權重，GLM-5.3 License，2026-08-18）**、#7 沒查到、Inkling 2 Small 31（#8，594B）。GLM-5.4（12-02，42 分）是**閉源**；DeepSeek V4 Pro 23；MiniMax-M3 19；Kimi K3（Low）17。排行頁 FAQ 今天寫 128 個模型、52 個開放權重（12-08 是 130／53）。指數版本是 v5.0.2 | [開放權重頁](https://artificialanalysis.ai/models/open-source)、[GLM-5.3](https://artificialanalysis.ai/models/glm-5-3)、[Inkling 2 Small](https://artificialanalysis.ai/models/inkling-2-small)、[Ergo](https://artificialanalysis.ai/models/amazon-ergo)、[GLM-5.4](https://artificialanalysis.ai/models/glm-5-4)、[排行](https://artificialanalysis.ai/leaderboards/models) | **改判** | 頁 07 h2 改「開放權重第二名是美國的，前八名有兩個」。圖表補 GLM-5.3（中，32）。「前六名四中二美」改成「150B 以上的開放模型，前八名裡中國至少 5 個、美國 2 個（第 7 名沒查到）」。頁 12 那一列改寫，刪「前十名有 5 個不是中國的」。說明加「GLM-5.4（42 分）沒有放權重」：中國最強的幾款也開始不開放，接頁 05 的 Wan 3.0 |
| 13 | 對照組「整體第二、三 GPT-6.2 Astra（Max）、Gemini 4 Neon（Xhigh）62」（頁 07 表） | 排行 FAQ 前五是 Fable 5.2 的三個檔位和 GPT-6.2 Astra 的兩個檔位，都是 62–65；Gemini 4 Neon 不在前五 | [排行](https://artificialanalysis.ai/leaderboards/models) | **有出入**（小） | 改成「另有 GPT-6.2 Astra（Max）62」，或寫「整體 62 分以上都是閉源」 |
| 14 | Inkling 2 Small Q4 約 369 GB、3 台 Spark（頁 06、09、12） | 模型卡：594B 總參數、17B 啟用（384 個專家選 8）；NVFP4 建議「at least 500GB aggregate VRAM」（例如 2×B300 或 4×H200），MXFP8 至少 800 GB；Apache-2.0。檔案大小模型卡沒寫 | [HF 模型卡](https://huggingface.co/thinkingmachines/Inkling-2-Small) | **有出入**：369 GB 仍是個人貼文，而且官方建議的量比 3 台 Spark（384 GB）大 | 頁 06 表補「594B／17B，官方建議 500 GB 以上」。頁 12 的回推「約 6,500 億參數」改成「模型卡是 5,940 億，照 0.57 GB 的比例約 340 GB，369 GB 量級合理」。頁 09「3 台放得下」改成「社群量化版或許塞得進 3 台，官方建議的是 500 GB 以上」 |
| 15 | Ergo 年營收 2,000 萬美元門檻，模型卡沒有，未核實（頁 07、附錄） | **在 LICENSE.md 第 3 節**：做 Model as a Service（透過 API 或代管端點給第三方推論或微調）的業者，自己加上關係企業連續 12 個月總營收超過 2,000 萬美元，要先跟 Amazon 另簽書面協議；內部使用、研究、包進自家產品都不適用。授權名稱是「Amazon Ergo Open Weight License」 | [LICENSE.md](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md) | **升級，措辭要改** | 「轉售者」改成「拿 Ergo 對外提供 API 服務的業者，年營收超過 2,000 萬美元要另簽約；自用、研究、包進自家產品不受影響」，標已對過原文 |
| 16 | 行政院：「關鍵基礎設施，數發部警示應限制使用」（頁 09） | 原文兩句都有：「數位發展部已特別警示公務機關與關鍵基礎設施等應限制使用 DeepSeek AI產品」；以及「中央目的事業主管機關應督導資通安全管理法所定關鍵基礎設施提供者及政府捐助之財團法人參考辦理」 | [行政院 2025-02-03](https://www.ey.gov.tw/Page/9277F759E41CCD91/3ce9fe8f-2f5f-4d1d-8176-6fa4cf622b82) | **對**，但漏了半句 | 補「主管機關要督導關鍵基礎設施提供者和政府捐助的財團法人『參考辦理』」 |
| 17 | 國發〔2025〕11 號，只看到新華網摘要（頁 07、12、附錄） | 中國政府網公報全文：第三部分「強化基礎支撐能力」第（十一）項「促進開源生態繁榮」；原文：「支持人工智能开源社区建设，促进模型、工具、数据集等汇聚开放，培育优质开源项目」；另有開源貢獻的評價激勵、高校學分認定、面向全球的開源社群。第三部分共八項（七到十四），「八項之一」對 | [國務院公報](https://www.gov.cn/gongbao/2025/issue_12266/202509/content_7039598.html) | **升級** | 改引公報原文，標已對過原文；頁 12 那一列刪掉 |
| 18 | OpenAI 備忘錄原文（頁 03、12） | 仍只有 Bloomberg、路透；路透另引「accounts associated with DeepSeek employees … developed code to access U.S. AI models」；有報導說部分活動跟俄羅斯有關 | [Yahoo 轉路透](https://finance.yahoo.com/news/openai-accuses-deepseek-distilling-us-221629899.html) | **維持** | 不變 |
| 19 | Anthropic 揭露（頁 03） | 數字和兩句引文逐字對。補：原文說萃取的用途是蒐集高品質回答，以及跑強化學習需要的任務；DeepSeek 的評分任務讓 Claude「function as a reward model for reinforcement learning」，另外還有大量思維鏈資料。沒有 token 數 | [Anthropic](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks) | **對**，而且支持報告的讀法 | 頁 03「當後訓練資料就有份量」可以引這句原文佐證：指控方自己描述的用途也是後訓練、強化學習，不是預訓練 |
| 20 | Looped Transformer「20B 跑 5 次媲美 100B」（頁 12） | 最可能的源頭是 **Loopie-20B-A2B**（arXiv 2607.16051〈Loop the Loopies!〉，IQuest Research，2026-07-17）。摘要：20B 總、2B 啟用的 MoE，同算力下贏過一般的 30B-A3B。二手解說：迴圈次數是 **2**；預訓練 3.5T token，同級 Nemotron 是 25T。「5 次」「100B」都沒有出處；「100B」在幾篇論文裡是訓練 token 數，不是參數 | [arXiv 2607.16051](https://arxiv.org/abs/2607.16051)、[解說](https://aininza.substack.com/p/loopie-how-looped-transformers-match) | **改判：查到最可能的源頭，原說法對不上** | 頁 12 改成：「最接近的是 Loopie-20B-A2B，論文說它跑兩圈、同算力贏過 30B-A3B。『5 次』『100B』沒有出處，可能是把訓練 token 數誤讀成參數。」|
| 21 | Ouro（arXiv 2510.25741）1.4B／2.6B 比上最大 12B，未核實（頁 12、附錄） | 摘要原句：「match the results of up to 12B SOTA LLMs」，訓練 7.7T token。標題〈Scaling Latent Reasoning via Looped Language Models〉。arXiv 頁面沒列單位，是不是字節 Seed 沒在頁面上看到 | [arXiv 2510.25741](https://arxiv.org/abs/2510.25741) | **升級**（摘要已對過原文） | 改標「摘要已對過原文」；「字節跳動 Seed」改成「論文作者群」，或寫「據報導是字節跳動 Seed」 |
| 22 | 快手 Q2 可靈營收超過 8.5 億、年增超過 200%，Webull 轉載，未核實；Q3 查不到（頁 05、12） | 東方財富（2026-08-19）：「2026年第二季度，可灵AI营业收入超过8.5亿元，同比增长超过200%」，指明是快手 8/19 發布的業績；另有多家財經媒體一致。Q3 仍搜不到 | [東方財富](https://finance.eastmoney.com/a/202608193846476717.html) | Q2：**升級**為多家媒體轉載業績；Q3：**維持** | Q2 改成「媒體報導」、出處換東方財富；IR 原文仍沒開 |
| 23 | GMI Cloud（頁 09、12「這次沒有查」） | GMI Cloud 是美商；2025-11 宣布在台灣投資 5 億美元蓋 AI 資料中心，約 7,000 顆 GPU、GB300，預計 2026-03 上線（中央社）；和台灣大哥大在桃園合作 25 MW。它的 Inference Engine 頁列出的供應商有 DeepSeek、Qwen、Kimi／Moonshot、智譜／Z.ai、MiniMax、Kling、混元、字節、Vidu 等；**頁面沒說在哪個機房跑**。另有報導說它台灣的容量多半服務美國客戶 | [中央社 2025-11-17](https://www.cna.com.tw/news/afe/202511170347.aspx)、[GMI Inference Engine](https://www.gmicloud.ai/inference-engine)、[iThome](https://www.ithome.com.tw/news/175465) | **部分查到** | 頁 12 改成：「GMI Cloud（美商，在台灣蓋了 GB300 資料中心）的推論平台有上架 DeepSeek、Qwen、Kimi、GLM、MiniMax 等中國模型，有沒有在台灣機房跑、台灣機關有沒有用，頁面沒寫。」頁 09 可以加一句：第三方代跑的這一格，市場上已經有，規定沒寫 |
| 24 | TAIDE 的位置（頁 12） | 二手整理：TAIDE 的基底從 Llama 2、Llama 3.1 換成 Gemma 3（Gemma-3-TAIDE-12b-Chat，2026-02）；日經亞洲（經聯合報）說國科會的策略是用海外基礎模型加台灣資料。沒有找到「不使用中國模型」的明文 | [TAIDE 官網](https://taide.stpi.niar.org.tw/public/latest-updates)、[聯合報轉日經](https://money.udn.com/money/story/5603/9631714) | **部分查到**（二手） | 頁 12 改成：「TAIDE 目前以 Gemma 3 為基底（媒體整理），沒看到排除中國模型的明文。」|
| 25 | DeepInfer「12 月 1 日開源昇騰版」（頁 04） | GitHub News 最新一條是 2026.11.28；媒體說 12-01 公布線上數字；DeepInfer 本身是 10-20 首次開源（當時公布 38 美元那組） | [GitHub](https://github.com/deepseek-ai/DeepInfer)、[鳳凰網](https://tech.ifeng.com/c/8xNeZjWMKyl) | **有出入**（小） | 改成「DeepInfer 10 月開源，11 月底加入昇騰支援，12 月 1 日公布昇騰上的線上數字」 |

沒有重查、沿用審稿判定的：Epoch 持有者 5%、DeepSeek-V3、Kimi K2、Seedance、MiniMax H3、Inkling 2 Mini、OpenRouter 頁、AA 影片排行。

## 3. 主軸與每頁結論逐頁檢查

| 頁 | 結論句（現稿） | 判斷 | 要怎麼改 |
|---|---|---|---|
| 00 | 兩句話各只對上一格 | 撐得住；但「從頭訓練一個前沿模型用的是什麼卡，沒有任何一家公開」、「前六名已經有兩個美國模型」兩句要改 | 見第 2 節 #4、#12 |
| 01 | 算力少是真的：一成的算力、一半強度的卡 | 撐得住。0.51 倍是拿全部算力除以全部顆數，混了國產卡和輝達降規卡，只能說「平均」 | 補「國產約四成」「走私不在帳上，一成是偏低的估計」「美國新增占比 60%→78%」 |
| 02 | 方法查得到，美國模型也在用 | 撐得住 | 不變 |
| 03 | 蒸餾能解釋行為像誰，解釋不了底子 | 撐得住；Anthropic 原文自己說的用途是強化學習和高品質回答，正好佐證。但 1 萬 token／次是自己設的，結論強度要跟著這個假設 | 引 Anthropic 用途原文（#19） |
| 04 | 能服務有對照數字；能從頭訓沒有人公開證明 | 後半句要加華為的說法；「慢約四成」的輝達那一側只有一個來源 | 見 #1、#2、#4 |
| 05 | 做得出來、收得到錢、最好的不放權重 | 撐得住 | 可加 GLM-5.4 也閉源（文字模型同一個趨勢） |
| 06 | 你電腦上的 20 GB 跟 626 GB 不是同一級 | 撐得住 | Inkling 2 Small 補官方 500 GB |
| 07 | 前六名有兩個美國的 | **不成立** | 見 #12 |
| 08 | Router 不讓東西變便宜 | 方向對，「答案是不會」太滿 | 見第 1 節第 5 點 |
| 09 | 服務有明文禁令，權重沒有 | 撐得住 | 補「參考辦理」；第三方代跑那一格補 GMI Cloud |
| 10 | 講訓練的兩句各對上一小格 | 對黃仁勳那一段拿投入反駁結果 | 見第 1 節第 3 點 |
| 11 | 底子靠公開的工程，行為可能學過別人，算力壓在一成 | 撐得住，但反方少了一條 | 反方加：「國產替代是真的：國產約占中國算力四成，華為說 V4-Flash 部分訓練用了昇騰，管制的效果有一部分是把需求推給華為」 |

**漏掉的反方（建議加進頁 11）**
1. 國產替代的規模：Epoch 估計國產約占中國總量四成；華為宣稱 V4-Flash 部分訓練用了昇騰。這支持黃仁勳說法裡「逼出國產」那一半。
2. 一成是下限：Epoch 自己寫，沒申報的走私「leave no trace」。境外租用也不在到貨帳上（這篇已經連到〈貨到哪〉）。
3. 中國最強的開始收：GLM-5.4（42 分）閉源、Wan 3.0 只給 API、M4 權重延後。「放權重」可能只是追趕期的策略，這會影響頁 07 對「為什麼前段多是中國的」的解釋。

## 4. 仍查不到的

- 輝達 SM100 那一側的 205 ms、239 token/秒：只有 wpnews（引 Hello China Tech）；DeepSeek 的原始公布找不到網址。
- 昇騰每卡收入 17.6 美元、37%：第三方估算，原作者頁沒開到；人民幣 118 元找不到。
- 中國份額 16.1%：沒有任何來源（9.6% 有 OfficeChai 二手，原頁 403）。
- AA 150B 以上開放權重的第 7 名；完整的 52 個開放權重排名（頁面沒有授權欄，只能逐頁開）。
- MiniMax M4 的 20%／21%：連原本標的出處都沒有。M4 PDF §3.3.1 沒有親自開。
- 910C 約 H100 的 60%。
- OpenAI 備忘錄原文。
- 快手 Q3 可靈營收；Q1、Q2 的 IR 原文。
- GMI Cloud 上的中國模型在哪裡跑、台灣機關有沒有用；台灣地端部署中國權重的實際案例。
- 「20B 跑 5 次媲美 100B」的原始出處（只找到最接近的 Loopie-20B-A2B，兩圈）。

## 5. 改判重點（摘要）

1. 頁 07「前六名有兩個美國的」→ GLM-5.3（32 分，開放權重）被開放權重頁漏掉，Inkling 2 Small 實際是 150B 以上的 #8；改成「第二名是美國的，前八名有兩個」。
2. 頁 04「預訓練沒有人寫」→ 華為 4 月說 V4-Flash 部分訓練用了昇騰（路透）；改成「沒有人公開證明全程在國產卡上」。
3. 每卡收入 37%：DeepSeek 10 月自己公布整體 38 美元／卡時，比估算的輝達 47.5 美元低，比值再降一級。
4. 輝達側的 205 ms、239 token/秒只有單一來源；昇騰側有兩家媒體一致。
5. 升為原文：Ergo 2,000 萬美元門檻（在 LICENSE.md，對象是 MaaS 業者，不是「轉售者」）、國發 11 號第（十一）項、Ouro 摘要、Anthropic 的用途描述。
6. 「20B 跑 5 次」最可能來自 Loopie-20B-A2B（兩圈、對 30B-A3B），原說法對不上。
7. Inkling 2 Small 是 594B，官方建議 500 GB 以上，3 台 Spark 的說法要打折。
8. 對黃仁勳的反駁要補國產約四成、一成是下限，以及 Epoch 的美國新增占比 60%→78%。

## 6. 結論候選

**站得住的**
1. 中國拿到的 AI 算力確實少：2022 到 2026 年 6 月累計約一成（區間 190 萬到 420 萬 H100e），顆數一成八；中國公司持有的領先晶片約 5%；美國拿到的每年新增算力從約六成升到 78%（Epoch，已開原文）。
2. 做得出來，查得到方法的是架構：DeepSeek-V3 每個 token 啟用 5.5%、2,048 顆 H800、278.8 萬 GPU 小時；美國的 Ergo 是 5.0%，這招不是中國獨有（技術報告、模型卡，加上自己算的）。
3. 蒸餾指控有數字但只有指控方：1,600 萬次，MiniMax 約八成；Anthropic 自己描述的用途是強化學習、評分和高品質回答，也就是後訓練。用來解釋「行為像誰」可以，用來解釋「底子」不行（Anthropic 原文，加上推論）。
4. 本機跑得動的和排行前段是兩群：Inkling 2 Mini 約 20 GB；Ergo 626 GB；Inkling 2 Small 官方建議 500 GB 以上（模型卡）。
5. 台灣：DeepSeek 的雲端服務公務機關原則全面禁用，關鍵基礎設施「參考辦理」；下載權重自己跑沒有條文（行政院原文）。

**要有這些條件才成立**
1. 「國產晶片能服務、慢約四成」：條件是接受只有一家媒體來源的輝達基準，而且情境是平均輸入約 9.8 萬 token、快取命中 97% 的長輸入負載。
2. 「蒸餾的量撐不起底子」：條件是每次交流平均約 1 萬 token（自己設的）；如果 MiniMax 的交流多半是很長的代理軌跡，份量會往上修。
3. 「不用中國模型也有得選」：條件是看 150B 以上、能接受 Ergo 的授權（MaaS 業者營收超過 2,000 萬美元要另簽約），而且有 600 GB 以上的機器或雲端；能塞進個人電腦的那一級，分數不到整體第一的四成。
4. 「封鎖沒用對不上帳」：條件是把「有用」定義成壓低算力份額。如果定義成阻止中國做出前段模型、或保住輝達的中國市場，黃仁勳的說法有對的部分。
5. 「Router 不讓模型變便宜」：條件是比同一家供應商；跨供應商比價，最低輸入價是官方的八分之一，前提是精度沒被偷降，而頁面沒寫精度。

**還不知道的**
1. 任何前沿模型的預訓練用了多少國產卡；華為說的 V4-Flash「部分訓練」是哪一段、多少比例。
2. 昇騰每卡的實際收入與輝達比（只有第三方估算），以及 DeepSeek 自己的同口徑數字。
3. 完整的開放權重排名（第 7 名、52 個全表），以及中國廠商收權重（GLM-5.4、Wan 3.0、M4）會不會變成趨勢。
4. 中國到貨份額的逐季走勢（16.1% 沒有出處）。
5. 台灣有沒有機關或企業在地端或經第三方（例如 GMI Cloud）用中國開放權重，以及主管機關會不會補條文。

## 對帳簿更新（不進報告）

| 要對的東西 | 現在的值 | 來源 | 對帳日 |
|---|---|---|---|
| AA 150B 以上開放權重前八名的美國模型數 | 2 個（Ergo #2、Inkling 2 Small #8）；GLM-5.3 #6 | AA 模型頁 v5.0.2 | 2027-12-09 |
| 中國頂尖模型是否開放權重 | GLM-5.4 閉源、Wan 3.0 只給 API、M4 待釋出 | AA、媒體 | 2027-06-09 |
| 華為「V4-Flash 部分訓練用昇騰」有無細節 | 沒有 | 路透 2026-04-24 | 2027-12-09 |
| DeepSeek 每卡每小時收入（自報） | 38 美元（離峰、整體） | DeepSeek 2026-10-20（媒體轉述） | 2027-10-20 |
