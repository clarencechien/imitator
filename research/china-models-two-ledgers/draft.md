# Q102 · 〈中國說算力被卡，模型怎麼還做得出來？我在自己電腦上跑的又是什麼？〉

- 題庫編號：Q102（已併入 Q46）　類別：AI／產業
- 研究日期：2026-12-08（下文「查詢日」皆為此日）
- 驗證標記：**【原文】** 已開原始頁面核對；**【轉述】** 只看到二手整理，精煉成報告前要再開原文
- 結論：**建議做成報告**（A 級數字夠：Epoch 算力占比、DeepSeek／MiniMax 技術報告、Anthropic 揭露、AA 排行、OpenRouter 價格頁都開過；最弱的是「國產晶片到底訓練了多少」，目前只有廠商說法和一位教授的懷疑）。建議拆成上下篇，見文末「系列建議」。

---

## 要回答的一個問題

中國模型「做得出來」和「我電腦跑得動」，各自靠的是什麼？哪些有證據，哪些只是指控？

副問題（報告可以分節回答）：
1. 「都是蒸餾的」：蒸餾在這裡至少有三種意思，哪一種有證據？
2. 訓練端靠什麼：架構效率、合成資料、國產晶片，各自能證明到哪裡？（囤卡、境外租算力 EP38 已講，只帶過）
3. 推論端：量化後在 RTX、Mac、GB10 跑得動哪些，跑的是不是同一個模型？
4. 不用中國模型的話，開放權重還有誰？前段班為什麼幾乎都是中國的，現在還是嗎？
5. 透過 router 用，比較便宜嗎？

## 一段話答案

一般人的直覺是二選一：要嘛「都是偷蒸餾美國模型」，要嘛「封鎖根本沒用」。數字兩邊都不支持。中國公司拿到的算力確實少：2022 到 2026 年中，全球到貨的 AI 算力中國只占約一成，卡的顆數卻占約一成八，代表拿到的多是降規卡（Epoch AI）。做得出來，公開證據最多的是架構效率：DeepSeek-V3 用 2,048 顆 H800、278.8 萬 GPU 小時訓完，每個 token 只叫醒 6,710 億參數裡的 370 億。蒸餾的指控有實際數字（Anthropic 說 MiniMax 一家就超過 1,300 萬次交流），但目前只有被蒸餾的一方的說法，它能解釋行為像誰，解釋不了底子。影音模型常說的「蒸餾」大多是另一回事：把生成步數壓少的工程手法。國產晶片目前證據在推論端（DeepSeek 自己公布昇騰每卡收入約輝達的三成七），訓練端只有後訓練的數字，預訓練用什麼卡沒有人公開。至於「量化後在自己電腦跑」，那是推論端的壓縮，跟訓練時算力夠不夠是兩件事；而且到 12 月，開放權重前六名已經有兩個是美國的（Amazon Ergo、Thinking Machines Inkling 2 Small），只是能塞進一台個人電腦的，多半是 20–35B 這一級。

## 數據

> 每一條附來源、資料期間、查詢日（皆 2026-12-08）。正文只留三張表，其餘原始數字放文末「完整數據」。

### 表一：訓練端，五條路各有多少證據

| 路線 | 最硬的一個數字 | 證據等級 | 來源 |
|---|---|---|---|
| 算力本來就少 | 2022–2026/6 全球到貨約 2,700 萬 H100 等效，中國約 10%（260 萬），但卡的顆數占 18%；中國公司持有的領先晶片累計算力 2025 年底「just over 5%」（不含走私與境外租用） | A，第三方估計 | [Epoch 晶片進口資料](https://epoch.ai/data/ai-chip-imports-documentation)【原文】、[Epoch 晶片持有者](https://epoch.ai/blog/introducing-the-ai-chip-owners-explorer)（2026-04-06）【原文】 |
| 架構效率 | DeepSeek-V3：671B 總參數、每 token 37B；2,048 顆 H800；278.8 萬 GPU 小時；FP8 混合精度；以每小時 2 美元租價算 557.6 萬美元，不含先前研究與消融實驗 | A，廠商自報、方法公開 | [arXiv 2412.19437](https://arxiv.org/abs/2412.19437)【原文】 |
| 合成資料 | Kimi K2：「large-scale agentic data synthesis pipeline」，預訓練 15.5 兆 token | A，廠商自報 | [arXiv 2507.20534](https://arxiv.org/abs/2507.20534)【原文】 |
| 國產晶片（訓練） | 華為主導報告：在昇騰上做 DeepSeek-V4 全家（含 1.6T 的 V4-Pro）全參數**後訓練**，MFU 34.22%；預訓練用什麼卡沒公開；清華劉知遠說 DeepSeek 似乎只把「部分」訓練流程移到國產卡 | A（報告）＋B（質疑） | [arXiv 2607.20145](https://arxiv.org/pdf/2607.20145)【轉述】、[AI Insiders 2026-07-25](https://aiinsiders.net/article/deepseeks-huawei-training-numbers-arrive-so-do-the-doubts)【轉述】 |
| 蒸餾（跨公司） | Anthropic：約 24,000 個詐欺帳號、超過 1,600 萬次交流；MiniMax 超過 1,300 萬、Moonshot 超過 340 萬、DeepSeek 超過 15 萬 | A，但是指控方自述 | [Anthropic 2026-02-23](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks)【原文】 |

（囤卡與境外租算力：EP38 已講，見「跟已做內容怎麼區隔」。）

### 表二：「蒸餾」的三種意思

| 意思 | 白話 | 例子 | 有沒有爭議 |
|---|---|---|---|
| 跨公司萃取 | 大量問別家模型，拿回答當自己的訓練資料 | Anthropic 對三家的指控；OpenAI 2026-02-12 給眾議院中國特別委員會的備忘錄，說 DeepSeek 員工經「obfuscated third-party routers」（經過混淆的第三方轉接服務）取得輸出 | 違反服務條款，法律上「用別人輸出訓練」怎麼算還沒定 |
| 步數蒸餾 | 影音生成本來要去噪幾十步，訓練一個學生模型幾步就做完 | Seedance 1.0：「~10x inference speedup through multi-stage distillation」，5 秒 1080p 在一張 L20 上 41.4 秒 | 沒有爭議，是標準工程手法 |
| 自家老師教學生 | 自己的大模型或專家模型教自己的小模型 | MiniMax M4 用「multi-teacher on-policy distillation」整合各領域專家；MiniMax H3 開放的是「CFG-distilled」權重；Alice v1 從開源的 Wan2.2 蒸餾 | 沒有爭議 |

來源：[Anthropic](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks)【原文】、[Bloomberg 2026-02-12](https://www.bloomberg.com/news/articles/2026-02-12/openai-accuses-deepseek-of-distilling-us-models-to-gain-an-edge)／[Yahoo 轉 Reuters](https://finance.yahoo.com/news/openai-accuses-deepseek-distilling-us-221629899.html)【轉述，備忘錄原文沒看到】、[Seedance arXiv 2506.09113](https://arxiv.org/abs/2506.09113)【原文】、[MiniMax-M4 arXiv 2612.11484](https://arxiv.org/abs/2612.11484)【原文，摘要】、[MiniMax-H3 模型卡](https://huggingface.co/MiniMaxAI/MiniMax-H3)【原文】、[Alice v1 arXiv 2605.08115](https://arxiv.org/pdf/2605.08115)【轉述】。

**影音模型被說「蒸餾 Sora／Veo」：** 查了英文新聞與 arXiv，沒找到任何具名指控或浮水印證據（查詢日 2026-12-08）。Anthropic 的揭露列的目標是程式、代理、工具使用和電腦視覺，不是影片生成。

**蒸餾的量級（推論）：** DeepSeek 被指的 15 萬次，對比 V3 預訓練的 14.8 兆 token，當成預訓練資料可以忽略；MiniMax 的 1,300 萬次若都是長的代理軌跡，當後訓練資料就有份量。這跟 `layers-of-llm` 對 Moonshot 的判讀一致：蒸餾給的是「行為的形狀」，不是底子。這一段連過去，不重寫。

### 國產晶片：推論端的數字比訓練端多

DeepSeek 12/1 開源 DeepInfer 的昇騰版，只支援 V4.1 Flash 離線推論，快取與負載平衡元件沒開源。同一個模型，昇騰 950DT 對輝達 SM100（B200／GB200 級）：

- 首字延遲中位數 277 ms 對 205 ms
- 每條串流輸出 138 對 239 token/秒，約低四成
- DeepSeek 換算的每卡每小時收入：昇騰約 17.6 美元（約人民幣 118 元）、輝達約 47.5 美元，約三成七

來源：[wpnews 2026-12-07](https://wpnews.pro/news/deepseek-s-37-test-for-huawei-s-ai-chip)【轉述】、[Sulat 2026-12-02](https://news.sulat.com/2026/12/02/deepseek-ascend-deepinfer/)【轉述】。DeepSeek GitHub 原頁沒開到，精煉前要開 `deepseek-ai/DeepInfer`。

MiniMax M4（12/3 發表，2.74T 總參數、66B 啟用）：78 頁報告只在**推論**段落點名昇騰 950DT 與平頭哥真武 M890；預訓練段落沒寫晶片，訓練基礎設施頁提到抓「degraded GPUs」。權重發表時還沒釋出。來源：[arXiv 2612.11484](https://arxiv.org/abs/2612.11484)【原文，摘要】、[China AI Dispatch 2026-12-04](https://chinaaidispatch.substack.com/p/minimaxs-78-page-m4-report-names)【轉述】。

判讀：國產晶片「能服務」已經有同模型對照數字；「能從頭預訓練前沿模型」目前沒有任何一家公開證明。

### 影音模型：做得出來，也賺得到錢，但旗艦越來越不開放

- AA 文字生影片排行（含音訊，v2.1）：前 15 名中國廠商佔 8 個（Wan 3.0 並列第一、MiniMax H3 第三、Seedance 2.5 第五、Kling 4.0 第十一）。開放權重前二是 MiniMax H3（第 3）、Hyperflow H3（第 4）。[AA 排行](https://artificialanalysis.ai/video/leaderboard/text-to-video)【原文】
- Wan 3.0（8/6）只給 API，沒放權重；最後一個開放的 Wan 旗艦是 Wan 2.2。Kling、Seedance 從頭到尾都沒開。[The Next Web](https://thenextweb.com/news/alibaba-wan3-video-model-after-share-sale)、[WaveSpeed](https://wavespeed.ai/blog/video-model-access/is-wan-3-0-open-source/)【轉述】
- 可靈 2026 Q1 營收超過人民幣 6.5 億元、年增超過 300%，3 月年化營收約 5 億美元。財報沒提算力或 GPU。[快手 Q1 財報 2026-05-27](https://kuaishou.gcs-web.com/news-releases/news-release-details/kuaishou-technology-announces-first-quarter-2026-unaudited)【原文】
- 推論可以在降規卡上跑：Seedance 1.0 的 41.4 秒是在 L20（輝達給中國市場的版本）上量的。

### 量化後本機跑得動什麼

量化：把每個參數從 16 位元壓成 8 位元或 4 位元，檔案變小、記憶體需求降低，代價是少量精度。它發生在訓練完之後，跟訓練時有多少卡無關。

| 模型（產地） | 權重檔大小 | 跑得動的機器 | 來源 |
|---|---|---|---|
| Inkling 2 Mini（美） | 約 20 GB（NVFP4＋MXFP8）；26.4B 總、3.4B 啟用，中間 12 層跑三圈後等效 5.4B | 官方建議 32 GB 以上：32 GB Mac、一台 DGX Spark、32 GB 顯卡 | [HF 模型卡](https://huggingface.co/thinkingmachines/Inkling-2-Mini)【原文】 |
| Qwen 35B-A3B 級（中） | Q4 約 21 GB | 24 GB 顯卡；RTX 5090 估約 56 token/秒（估算，非實測） | [allthings.how](https://allthings.how/qwen3-6-35b-a3b-gguf-quants-sizes-and-how-to-run-it/)【轉述，版本是 3.6 不是 4】 |
| Wan2.1 1.3B（中，影片） | 8.19 GB VRAM | 4090 上 5 秒 480P 約 4 分鐘（未量化） | [arXiv 2503.20314](https://arxiv.org/abs/2503.20314)【原文】 |
| MiniMax H3（中，影片） | 33B dense，官方範例用 4 張 GPU；社群剪枝 INT8 約 21 GB，靠記憶體串流可到 12 GB 顯卡 | 官方沒公布最低需求 | [HF 模型卡](https://huggingface.co/MiniMaxAI/MiniMax-H3)【原文】、[社群整理](https://willitrunai.com/blog/minimax-h3-vram-requirements)【轉述】 |
| Inkling 2 Small（美） | Q4 約 369 GB（貼文說法） | 3 台 128 GB DGX Spark 串接 | intake 貼文【未核】 |
| Amazon Ergo（美） | MXFP4 626 GB、BF16 2.22 TB；1.1T 總、55B 啟用 | 個人機器放不下；5 台 Spark 也只剛好 | [HF 模型卡](https://huggingface.co/Amazon-FMR/Ergo)【原文】 |

估算法則（自算）：Ergo 1.1T 參數、4 位元檔 626 GB，約每參數 0.57 位元組；拿這個比例估，32 GB 機器能放的上限大約 40–50B 參數（還要留 KV 快取）。這就是為什麼「跑得動」和「排行前段」目前是兩群模型。

DGX Spark 價格：128 GB 版美國約 6,950 美元（2026-10 起），64 GB 版 4,999 美元【轉述：[techno-edge](https://www.techno-edge.net/article/2026/10/08/5565.html)】；台灣原價屋 4TB 版 2026-11 約 NT$199,500【轉述：單一部落格記錄】。

### 不用中國模型的話：12 月的開放權重排行

AA 開放權重頁（Intelligence Index，查詢日）【原文：[排行](https://artificialanalysis.ai/leaderboards/models)、[開放權重頁](https://artificialanalysis.ai/models/open-source)】：

1. Kimi K3.1 Pro（中）47
2. Amazon Ergo（美，12/1 釋出）38
3. Tencent Hy4（中）35
4. Ling 3.2 Flash（中，螞蟻 InclusionAI）33
5. DeepSeek V4.1 Flash（中）32
6. Inkling 2 Small（美，Thinking Machines）31
7. Mistral Large 4（法）26
8. Qwen4 35B A3B（中）25
9. K2 Horizon（Institute of Foundation Models，推測為阿聯 MBZUAI 系統，未核）18
10. Reflection Beam 1.0（美）18
11. NVIDIA Nemotron 3.5 Super VL（美）14

對照：整體第一 Claude Fable 5.2（Max）65。開放第一和整體第一差 18 分。

注意：開放權重頁只列了 11 個，11/26 時 AA 寫 124 個模型裡有 54 個開放權重，這頁很可能是篩過的子集；GLM-5.3、MiniMax 等沒出現。「前十名有幾個非中國」要用完整表重數。

Amazon Ergo 授權不是 Apache：自訂「Amazon Ergo Open-Weights License」，免費、可商用，要遵守使用政策【原文：HF 模型卡】；有二手來源說年營收超過 2,000 萬美元的轉售者要另簽約【轉述】。

### 為什麼前段班多是中國的（以及這件事在鬆動）

- 用量：OpenRouter 2025-12 研究，2024-11 到 2025-11 中國開源模型平均占每週 token 約 13%，某些週接近 30%。[OpenRouter State of AI](https://openrouter.ai/state-of-ai)【原文】
- 政策：國務院《關於深入實施「人工智能+」行動的意見》（國發〔2025〕11 號，2025-08-26）把「促進開源生態繁榮」列為八項基礎支撐之一。[新華網](https://www.news.cn/politics/20250826/21f5785636b14373af2e5d85ef383344/c.html)【轉述，條文全文沒開】
- 美國這邊：Meta 最後一批開放的是 2025 年 4 月的 Llama 4，2026 年的 Muse Spark 以 API 預覽推出【轉述】。
- 鬆動的跡象：12 月前六名有兩個美國模型；中國這邊，影音旗艦 Wan 3.0 收回 API、MiniMax M4 權重延後。開放與否是逐款決定，不是國別立場。
- 商業理由（推論）：在海外賣 API 有信任和合規門檻（台灣公部門就禁用 DeepSeek 服務），放權重讓別人自己架，等於繞過「資料要傳去中國」這個疑慮；國內雲廠（阿里）用開放模型拉雲端用量。這是多位評論者的說法，沒有公司正式這樣講。

### Router 比較便宜嗎

| 項目 | 數字 | 來源 |
|---|---|---|
| OpenRouter 加價 | 推論價格不加價，「We pass through the pricing of the underlying model providers without any markup」；買點數刷卡加收 5.5%（最低 0.8 美元） | [FAQ](https://openrouter.ai/docs/faq)【原文】 |
| Kimi K3.1 Pro 同一模型 | 32 筆供應商報價，輸入每百萬 token 0.24–4.60 美元；主流 2／10 美元，和 Moonshot 官方同價；Amazon Bedrock 4／20 美元 | [OpenRouter 模型頁](https://openrouter.ai/moonshotai/kimi-k3.1-pro)【原文】 |
| 便宜的來自模型本身 | DeepSeek V4.1 Flash 0.02／0.20 美元；Claude Opus 5.5 4／20 美元，輸出差 100 倍 | [OpenRouter 模型列表](https://openrouter.ai/models?order=top-weekly)【原文】 |

判讀：router 本身不讓東西變便宜，它讓你比價、換供應商。價差最大的那幾家為什麼特別便宜（量化精度、快取、限時），頁面沒寫，不能直接當成「一樣的模型更便宜」。

### 台灣這一格

- **公部門能不能用：** 行政院 2025-02-03 要求公務機關「全面禁用 DeepSeek AI 服務」，依據 2019 年「各機關對危害國家資通安全產品限制使用原則」；公立大學和研究機構報准後可用；關鍵基礎設施和政府捐助財團法人比照辦理。[行政院](https://www.ey.gov.tw/Page/9277F759E41CCD91/3ce9fe8f-2f5f-4d1d-8176-6fa4cf622b82)【原文】
- **地端跑開放權重算不算：** 沒找到正式條文。當時數發部長黃彥男的說法是地端由使用者控制資料流，相對可以放心【轉述：[公視](https://news.pts.org.tw/article/737148)】；行政院頁面上有部會首長建議學術使用者下載到不連網、沒有個資的單機。目前是「服務禁用、權重沒明講」的灰色地帶。
- **國安局抽測：** 五款中國 AI 應用程式，通義千問 15 項指標 11 項違規、DeepSeek 8 項【轉述】。測的是 App 的權限和個資，不是權重。
- **授權的地理條款：** MiniMax H3 授權對美國、歐盟、英國、南韓另設申請表，台灣沒被點名【原文：HF 模型卡】。
- **硬體帳：** 一台 128 GB DGX Spark 在台約 NT$20 萬；跑 20 GB 級模型 32 GB Mac 即可；想在自家跑 Ergo 這種一線開放模型，光權重就要 626 GB，是幾十萬到上百萬的帳，不是個人電腦。
- **GMI Cloud（台灣主權 AI 算力，同時上架中國開源模型）：** 材料未核，這次沒查，留到「還沒查到的」。

## 大家怎麼說（溫度計）

1. **「睇到個效果你真係唔敢話 Minimax M4 蒸餾」**（FB 粉專「Ai年代的神農氏」，2026-12 初，Clarence 12/4 轉貼截圖）。對照：一個 threejs 示範只能說明輸出好看，不能證明有沒有蒸餾。反過來，Anthropic 揭露裡量最大的正是 MiniMax（1,300 萬次）。兩件事可以同時成立：底子是自己訓的，行為有一部分學過別人。
2. **「出口管制是失敗的」**（黃仁勳，2025-05-21 台北 Computex，[Tom's Hardware](https://www.tomshardware.com/tech-industry/semiconductors/jensen-huang-talks-ai-export-controls)）。對的地方：管制逼出了國產晶片，DeepSeek 已經在昇騰上服務。不對的地方：Epoch 的數字顯示中國能拿到的算力份額從約 16% 掉到約 10%，「沒用」說不通。說話者是被管制直接影響營收的一方。
3. **「8 GB 顯卡就能跑 Inkling 2 Mini」**（Clarence 11/26 轉貼宣傳）。對照：模型卡建議 32 GB 以上，權重檔本身就約 20 GB。8 GB 最多是部分卸載到 CPU，很慢。
4. **「每出一個中國模型就說是蒸餾的」**（這題的投稿問題本身）。對照：在影音模型，大部分「蒸餾」字樣出自廠商自己的技術報告，指的是步數蒸餾，是加速手法，不是抄襲的自白。

## 反方

1. **Anthropic：蒸餾讓人誤判管制無效。** 原文說中國實驗室的快速進展被「incorrectly taken as evidence」當成管制沒用的證據，進展部分建立在萃取來的能力上，而且大規模萃取本身也需要先進晶片：「restricted chip access limits both direct model training and the scale of illicit distillation」。影響：如果這說法成立，本稿「蒸餾只給行為的形狀」低估了蒸餾的份量。但 Anthropic 是當事人，也公開支持管制，數字沒有第三方驗證。
2. **對「國產晶片已經可以」的質疑：** 劉知遠（清華）認為 DeepSeek 只移了部分訓練流程；Tom's Hardware 批評華為 6 月公告沒有基準、時長和輝達對照。影響：本稿只說「推論有數字、預訓練沒證明」，跟這個反方一致；要小心報告不要被 DeepSeek 12/1 的推論數字帶成「訓練也行」。
3. **「架構效率」的反方：** DeepSeek-V3 的 557.6 萬美元只算最後一次訓練，論文自己寫不含先前研究和消融實驗。拿它比美國實驗室的總支出是蘋果比橘子。影響：可以說「同樣一次訓練用的卡少」，不能說「中國用一百分之一的錢做出同級模型」。
4. **「開放權重前段都是中國」的反方（新的）：** Amazon Ergo 12/1 進到第二。影響：Q46 原本的前提在 12 月已經部分過期，報告要用「到 12 月為止」的寫法。

## 一年後可以對帳的點

| 要對的東西 | 現在的值／說法 | 來源 | 對帳日 |
|---|---|---|---|
| AA 開放權重前十名非中國模型數 | 前六名有 2 個（Ergo 38、Inkling 2 Small 31） | AA 開放權重頁 | 2027-12-08 |
| 開放第一 vs 整體第一的分差 | 47 vs 65，差 18 | AA 排行 | 2027-12-08 |
| 有沒有前沿模型公開說「預訓練全程在國產晶片」 | 沒有；只有後訓練（MFU 34.22%）與推論 | arXiv 2607.20145、DeepInfer | 2027-12-08 |
| 中國占全球 AI 算力到貨比 | 約 10%（2022–2026/6 累計） | Epoch | 2027-10-31（Epoch 年度更新後） |
| 昇騰每卡每小時收入 / 輝達 | 約 37%（DeepSeek 自算） | DeepInfer 公告 | 2027-12-01 |
| MiniMax M4 權重是否釋出 | 發表時未釋出（「open weights to come」） | VentureBeat、arXiv | 2027-06-03 |
| 台灣公部門對「地端跑中國開放權重」有沒有明文 | 沒有，只有對 DeepSeek 服務的禁用 | 行政院 2025-02-03 | 2027-12-08 |
| Kimi K3.1 Pro 在 OpenRouter 的最低／主流報價 | 0.24／2 美元輸入 | OpenRouter 模型頁 | 2027-12-08（看後繼模型） |

## 鉤子和標題方向

1. **流行說法對上資料：「都是蒸餾的」拆成三種意思。** Seedance、MiniMax H3 自己的報告就寫了「distillation」，這是最容易讓人誤會的一個字；一個字拆開就有畫面。
2. **聽眾自己的處境：「你電腦上跑的那個 20 GB，跟排行榜上那個 626 GB，不是同一個東西。」** 直接接 RTX、Mac、GB10 的購買決定。
3. **一個具體畫面：同一個 DeepSeek 模型，昇騰每秒吐 138 個字、輝達 239 個。** 一組數字同時回答「國產晶片能不能用」和「差多少」。
4. **一年後對帳：11 月還說開放前段全是中國，12 月 1 日 Amazon 放了 Ergo。** 承接 Q46 原題，示範「到某天為止」的寫法。

## 跟已做內容怎麼區隔

查了：`research/questions.md`（Q102、Q46、Q74、Q103 列）、`imitator/docs/series-map.md`、`imitator/archive/report/who-is-using.html`、`layers-of-llm.html`（本機檔，查詢日 2026-12-08）、`episodes/ep47/ep47-review.md`（EP38、EP39 片名出處）。

- **EP38〈美國放行了，六十萬顆晶片為什麼還卡在香港？〉＝ imitator `who-is-using`（分層讀法番外一）**：約 60 萬顆 H200 卡在香港、騰訊（東南亞，Oracle）與字節（挪威，Nscale）的境外租算力、BIS 11/16 臨時規則（資料中心查客戶總部與最終母公司、1,200 萬 TPP 門檻、§744.24）、「六成以上在境外」流傳稿的查證（對不到出處）。**本題列為已講過，一句帶過並連結 <https://imitator.ai-apps.work/r/who-is-using>，不重講。** podcast 單集連結本機沒找到，精煉時補。
- **EP39〈中國 AI 追上美國了嗎？差十五年，也只差四個月〉**：推測對應 `layers-of-llm`（分層讀法上篇），未核對應關係。講美中各層差距、梁文鋒「激活」那段、Moonshot 蒸餾的判讀（「行為的形狀」）。本題蒸餾段落引用它，不重寫。
- **`ai-lab-internal-models`（Q36）**：蒸餾的定義。引用。
- **`ai-money-in-dc-anthropic-nvidia`**：參議院聽證引 Anthropic 揭露。引用。
- **`jev-on-gb10-feasibility`、`qwen-index-case`（EP48）**：GB10 能跑什麼、Qwen 沙盒事件；Q46 原列要查重，只引用。這次沒打開核對內容。
- **Q74（壓縮與智慧）**：Looped Transformer「多繞幾圈」放那邊或這邊一段，二擇一。
- **Q103（AI 短劇）**：影音模型的商業面（可靈營收）可以互連，短劇數字不放這篇。

本題的新東西：蒸餾三分法、國產晶片推論 vs 訓練的證據落差、本機能跑的和排行前段是兩群模型、12 月開放權重版圖、router 價格。

## 還沒查到的

1. **DeepSeek DeepInfer 原頁**：每卡收入 17.6／47.5 美元與 138／239 token/秒目前只看到二手。重要，因為是國產晶片段的主數字。去 GitHub `deepseek-ai/DeepInfer` 和 DeepSeek 官方公告。
2. **華為／DeepSeek V4 後訓練報告（arXiv 2607.20145）原文**：MFU 34.22% 只看到轉述。去 arXiv 開 PDF。
3. **OpenAI 給眾議院的備忘錄原文**：只看到 Bloomberg、Reuters 引述。去眾議院中國特別委員會網站。
4. **AA 開放權重完整表**：開放權重頁只列 11 個；GLM、MiniMax 是否在前十、前十名中非中國有幾個，要用完整表重數。去 AA 排行頁篩「Open weights」。
5. **國發〔2025〕11 號「開源」條文全文**：只看到新華網摘要。去中國政府網政策文件庫。
6. **Kling、Seedance、Wan 訓練用的算力或晶片**：財報和技術報告都沒寫（快手 Q1 財報無 GPU 字樣）。推論：大廠有合規卡庫存加境外資源（EP38 已列字節挪威 B200），但沒有公開數字，報告要寫「沒公開」。
7. **Inkling 2 Small Q4 369 GB、3 台 Spark 實測**：只有一則個人貼文。去 HF 量化版頁面核大小。
8. **Looped Transformer「20B 跑 5 次媲美 100B」**：沒找到出處。最接近的是字節 Seed 的 Ouro 論文（arXiv 2510.25741），摘要說 1.4B 與 2.6B「match the results of up to 12B」【轉述，摘要句沒親開】。GLM-5.4 是 loop 架構：沒找到任何官方資料。結論：標題說法沒有出處。
9. **快手 Q3 2026 可靈營收**：Q3 財報應於 11/19 發布，這次沒搜到原文。
10. **GMI Cloud 上架中國模型、台灣主權 AI 定位**：材料未核，本次沒查。去 GMI 官網 MaaS 模型列表。
11. **台灣企業／政府實際地端部署案例、TAIDE 的位置**：沒查。去數發部、國科會 TAIDE 頁、iThome。
12. **OpenRouter 最便宜的那幾家供應商的量化精度**：模型頁沒寫，可能要看供應商個別頁面。

## 自我檢查

- [x] 一個 A 級可核對數字：Epoch 中國約 10% 算力／18% 顆數；DeepSeek-V3 278.8 萬 H800 GPU 小時；Anthropic 1,600 萬次
- [x] 一個有份量的反方：Anthropic 對「管制無效」的反駁；劉知遠對昇騰訓練的質疑
- [x] 台灣／聽眾連結：行政院禁用令、地端灰色地帶、RTX／Mac／DGX Spark 記憶體帳
- [x] 一年後對帳點：見上表，對帳日 2027-12-08 等
- [x] 三個數字重新核對過：(1) Epoch 10%／18%（資料頁與搜尋各看一次）；(2) Inkling 2 Mini 20 GB／32 GB（HF 模型卡）；(3) DeepSeek-V3 2,048 顆 H800、557.6 萬美元（arXiv HTML 第 1、3.1 節）
- [x] 禁用詞檢查過（全文搜尋：不只是、讓我們、快速變化、值得注意、總的來說、顛覆、革命性、炸裂、驚嘆號：無）
- [x] C 級來源只出現在「大家怎麼說」（FB 粉專貼文、轉貼宣傳；Computex 發言是 B 級報導但當流行說法使用）

---

## 系列建議

題目合併 Q46 後子問題七個，硬塞一篇會每段都淺。建議：

- **上篇：做得出來靠什麼**（蒸餾三分法、架構效率、合成資料、國產晶片推論 vs 訓練；囤卡與境外租算力連 EP38）
- **下篇：你電腦上跑的是什麼**（量化、本機記憶體帳、12 月開放權重版圖含非中國、為什麼前段多是中國、router 價格、台灣公部門規定）

## 圖解建議

1. **「做得出來」五條路的證據強度**：橫條圖，每條路一列，標 A 級數字有／只有廠商說法／只有指控。
2. **蒸餾三種意思**：三格圖解，各配一個例子（Anthropic、Seedance、MiniMax M4）。
3. **同一個 DeepSeek 模型，昇騰 vs 輝達**：三組並排長條（首字延遲、每秒 token、每卡每小時收入）。
4. **記憶體階梯**：8 GB／24–32 GB／128 GB／384 GB／626 GB 五級，標每級放得下的模型，對照 AA 分數。
5. **開放權重排行，按國別上色**：11 個模型的分數條，加一條整體第一（65）的虛線。

## 完整數據

| 數字 | 期間 | 來源 | 驗證 |
|---|---|---|---|
| 全球 AI 算力到貨約 2,700 萬 H100e，中國約 260 萬（約 10%），晶片顆數 18% | 2022–2026/6 | Epoch 資料頁 | 【原文】 |
| 中國公司持有領先晶片累計算力略多於 5%；美國五大雲廠合計超過 70%，Google 約 25% | 2025 年底 | Epoch 2026-04-06 | 【原文】 |
| 中國到貨份額 16.1% → 9.6% | 2023Q3–2026Q2 | 二手整理 Epoch 資料 | 【轉述】 |
| DeepSeek-V3 671B／37B、14.8 兆 token、278.8 萬 H800 小時、2,048 顆 H800、557.6 萬美元 | 2024-12 | arXiv 2412.19437 | 【原文】 |
| Kimi K2 1T／32B、15.5 兆 token、代理資料合成流程 | 2025-07 | arXiv 2507.20534 | 【原文】 |
| Kimi K3 2.8T、啟用 104B（模型卡）／約 50B（發表時外界估） | 2026-07 | layers-of-llm 引用、二手 | 【轉述】 |
| MiniMax M4 2.74T／66B、1M context、MOPD、中期訓練與 RL 分別為預訓練算力的 20%、21% | 2026-12-03／arXiv 12-07 | arXiv 2612.11484 | 摘要【原文】、比例【轉述】 |
| MiniMax M4 昇騰 950DT 每卡 1,589 token/秒（每用戶 100 token/秒） | 2026-12 | Unite.AI | 【轉述】 |
| Anthropic：24,000 帳號、1,600 萬次；MiniMax 1,300 萬、Moonshot 340 萬、DeepSeek 15 萬 | 揭露日 2026-02-23 | Anthropic | 【原文】 |
| OpenAI 備忘錄指 DeepSeek 經混淆 router 取得輸出 | 2026-02-12 | Bloomberg／Reuters | 【轉述】 |
| Seedance 1.0 多階段蒸餾約 10 倍加速；5 秒 1080p 在 L20 41.4 秒 | 2025-06 | arXiv 2506.09113 | 【原文】 |
| Wan2.1 1.3B 需 8.19 GB VRAM；14B 用「數十億」影像與影片訓練 | 2025-03 | arXiv 2503.20314 | 【原文】 |
| MiniMax H3 33B dense，其中約 13B 推論不需載入；CFG-distilled 權重 | 2026-08 | HF 模型卡 | 【原文】 |
| 昇騰 vs 輝達（同 V4.1 Flash）：TTFT 277／205 ms；138／239 token/秒；每卡時 17.6／47.5 美元 | 2026-12-01 公布 | wpnews、Sulat | 【轉述】 |
| V4 後訓練在昇騰 MFU 34.22%，比開源基線快 2.93 倍 | 2026-07-22 | arXiv 2607.20145（經 AI Insiders） | 【轉述】 |
| 910C 推論約 H100 的 60%（DeepSeek 早期測試） | 2025 | AI Insiders 引述 | 【轉述】 |
| 可靈 Q1 營收逾人民幣 6.5 億、年增逾 300%；3 月 ARR 約 5 億美元 | 2026Q1 | 快手財報 | 【原文】 |
| 可靈 Q2 營收逾人民幣 8.5 億、年增逾 200% | 2026Q2 | 二手（Webull 轉載財報） | 【轉述】 |
| AA 文字生影片前 15 名，中國廠商 8 個 | 查詢日 | AA 影片排行 | 【原文】 |
| AA 開放權重：Kimi K3.1 Pro 47、Ergo 38、Hy4 35、Ling 3.2 Flash 33、DeepSeek V4.1 Flash 32、Inkling 2 Small 31、Mistral Large 4 26、Qwen4 35B A3B 25、K2 Horizon 18、Beam 18、Nemotron 3.5 Super VL 14；整體第一 Claude Fable 5.2 65 | 查詢日 | AA | 【原文】 |
| Amazon Ergo 1.1T／55B、256 專家選 8＋1 共享、MXFP4 626 GB、MXFP8 1.17 TB、BF16 2.22 TB、2026-12-01 | 2026-12 | HF、aboutamazon | 【原文】 |
| Ergo 每個軟體工程任務約 1.41 美元 vs Kimi K3.1 Pro 1.58 美元（廠商自報） | 2026-12 | aboutamazon | 【原文】 |
| Inkling 2 Mini 26.4B／3.4B（三圈等效 5.4B）、約 20 GB、建議 32 GB、Apache 2.0、2026-11-20 | 2026-11 | HF | 【原文】 |
| Gemma 4：E2B、E4B、26B MoE（啟用 3.8B）、31B dense，Apache 2.0，2026-04-02 | 2026-04 | The Register 等 | 【轉述】 |
| OpenRouter：不加價，刷卡買點數 5.5%（最低 0.8 美元） | 查詢日 | FAQ | 【原文】 |
| Kimi K3.1 Pro 32 筆報價，輸入 0.24–4.60、輸出 6.70–23 美元／百萬 token | 查詢日 | OpenRouter | 【原文】 |
| DeepSeek V4.1 Flash 1017：0.02／0.20；Claude Opus 5.5：4／20；Ergo：0.765／2.385 | 查詢日 | OpenRouter 列表 | 【原文】 |
| 中國開源模型占 OpenRouter 每週 token 平均約 13%、高峰近 30% | 2024-11～2025-11 | OpenRouter State of AI | 【原文】 |
| DGX Spark 128 GB 約 6,950 美元、64 GB 4,999 美元 | 2026-10 | techno-edge 等 | 【轉述】 |
| 行政院公務機關全面禁用 DeepSeek AI 服務 | 2025-02-03 | 行政院 | 【原文】 |
| 國安局抽測：通義千問 11／15 項違規、DeepSeek 8 項 | 2025 | 世界日報等 | 【轉述】 |
| 黃仁勳：「Export control was a failure」 | 2025-05-21 | Tom's Hardware | 【轉述】 |
