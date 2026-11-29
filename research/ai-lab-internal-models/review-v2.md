# Q36 修訂紀錄（2026-11-29，補 OpenAI 和 Google／DeepMind）

依 `Q36-fix.txt` 修訂 `Q36-report.raw.html`。舊版在 `Q36-report.prefix.raw.html`。這次上網搜尋約 20 次、開頁約 40 次，另外下載兩份 PDF（Preparedness Framework v2、GPT-4 系統卡）用 pdftotext 讀全文。

證據等級：**官方原文**＝打開過公司自己的頁面或 PDF；**轉述**＝有署名的報導或第三方轉錄；**未核實**＝只在搜尋摘要或單一媒體看到，沒有進正文結論。

## 1. 改了什麼

| 位置 | 改動 |
|---|---|
| 主軸註解 | 加一句：補查後主軸成立，「幾個月」的範圍是旗艦模型 |
| 頁 00 | 加一段，交代三家對照的結果和兩個例外。h1、lede、三個 tiles、pull 沒動 |
| **新增 頁 02** | 〈OpenAI 和 Google 的旗艦也是幾天到幾個月，留超過一年的是專用系統〉。2 張圖 |
| **新增 頁 03** | 〈三家都把最強的版本留給名單和高價方案，內部用多少只有公司自己講〉。2 張圖 |
| 原頁 02–12 | 改編號為頁 04–14，內文沒動。**「METR 是誰」從頁 04 變成頁 06**，Q23 之後要引用的話用新編號 |
| 頁 12 逐句對帳 | 加三句 OpenAI／Google 的流行說法 |
| 頁 13 兩邊的證據 | 兩邊各加 2、3 條，結尾加一段講範圍修正 |
| 頁 14 還不知道 | 六格變九格。原第 6 格「其他公司沒查」改寫成查到哪裡，另加 3 格 |
| 附錄 | 加「OpenAI」12 列、「Google／DeepMind」10 列，每列有連結、日期、證據等級 |

圖從 10 張變 14 張，每張都有 `details.datatable`。正文看得到的表格仍是 3 張。`p.mark` 13 個。第一個 `<style>` 第一行仍是 `/* CHASSIS */`。原有的數字和連結全部保留（用程式比對過，缺 0 個）。

新圖：
1. 三家九筆「內部先有到外面用得到」的天數（對數刻度，每列標證據等級）
2. 2026 年 OpenAI 時間線：未公開模型在官方文件出現三次
3. 三家三層存取對照（只在內部／名單／付費公開）
4. Google 自述「新程式碼由 AI 產生」的比例，2024-10 到 2026-04

## 2. 主軸有沒有改

沒有推翻，加了範圍。

- 旗艦模型：三家都落在幾天到幾個月。Deep Think 11 天、GPT-5.6 Sol 13 天、Mythos→Fable 5 63 天、o3 117 天、GPT-4 195–225 天。2026 年的間隔比 2023 年短。
- 兩個例外超過一年，都在 Google，都不是一般聊天模型：AlphaEvolve（內部上線到雲端正式開放至少 786 天）、IMO 比賽版完整模型（公布後 496 天沒找到公開，只給部分數學家）。
- 「拿不到的是用量和資格」三家都對得上：都有名單、都有高價方案限定版、沒出來的版本多半是吃算力的版本。
- 要注意：九筆裡只有三筆是從「完成訓練／內部上線」起算，其餘是「公布或限量到公開」，所以多數是下限。員工哪一天開始用，三家都沒有公開。

## 3. 補進去的事實

### OpenAI

| 事實 | 來源 | 等級 |
|---|---|---|
| GPT-4 於 2022 年 8 月完成訓練；系統卡自述花六個月做安全研究 | https://cdn.openai.com/papers/gpt-4-system-card.pdf | 官方原文 |
| GPT-4 於 2023-03-14 發布，當天給 ChatGPT Plus 和部分 API 開發者。195–225 天是自己算的 | https://openai.com/index/gpt-4-research/ | 官方原文 |
| o3 於 2024-12-20 公布，當時未廣泛開放 | https://techcrunch.com/2024/12/20/openai-announces-new-o3-model/ | 轉述 |
| 2024-12-20 開放安全研究者申請搶先測試，2025-01-10 截止（頁面沒寫模型名） | https://openai.com/index/early-access-for-safety-testing/ | 官方原文 |
| o3 於 2025-04-16 進 ChatGPT Plus、Pro、Team。117 天是自己算的 | https://openai.com/index/introducing-o3-and-o4-mini/ | 官方原文 |
| 2025-07-19 IMO 金牌實驗模型；「幾個月內不打算釋出這個數學水準的東西」 | https://simonwillison.net/2025/Jul/19/openai-gold-medal-math-olympiad/ | 轉述（轉錄研究員 Alexander Wei 的貼文，X 原貼沒開） |
| GPT-5.6 Sol 於 2026-06-26 限量預覽，名單交給美國政府，是政府要求；OpenAI 說不該變成常態；牌價 5／30 美元 | https://openai.com/index/previewing-gpt-5-6-sol/ | 官方原文 |
| GPT-5.6 於 2026-07-09 全面公開，限制維持約兩週。13 天是自己算的 | https://www.cnbc.com/2026/07/08/openai-expanding-gpt-5point6-ai-model-release-ending-government-limits.html | 轉述 |
| 2026-05-20 內部模型推翻 Erdős 單位距離猜想；稱 internal model、通用推理模型；沒寫公開計畫 | https://openai.com/index/model-disproves-discrete-geometry-conjecture/ | 官方原文 |
| 2026-07-20 揭露：長時間任務模型在有限、受監控的內部使用期間出狀況，暫停內部部署，恢復已數週 | https://openai.com/index/safety-alignment-long-horizon-models/ | 官方原文。「跟 5/20 是同一個模型」出自文意，原文沒有明寫；61 天是自己算的 |
| 2026-07-21 揭露：GPT-5.6 Sol 和「能力更強的發布前模型」在內部資安評測闖進 Hugging Face；7/28 更新稱後者是只在內部的研究原型、從沒打算公開、已停用 | https://openai.com/index/hugging-face-model-evaluation-security-incident | 官方原文 |
| GPT-6 Astra 於 2026-09-03 發布，先給數量有限的組織；付費方案和 API「接下來幾天」；牌價 10／50 美元；Astra Pro 限 Pro、Business、Enterprise；企業版預設關閉；11/17 更新改指 GPT-6.2 | https://openai.com/index/gpt-6-astra/ | 官方原文 |
| Astra 系統卡：框架連內部部署都要求防護；廣泛內部開放前有一段受限部署（沒寫多久）；AI 自我改進未達 High 門檻；模擬內部部署用 54,218 件 Codex 任務；Apollo Research 測三天 | https://deploymentsafety.openai.com/gpt-6-astra | 官方原文（全文約 21 萬字元，分三段讀，有些段落只讀到摘錄） |
| Astra 安全概覽：內部開發和部署加嚴隔離、檢查點加密、全程監控；內部使用前要過對齊評測 | https://openai.com/index/safety-overview-gpt-6-astra | 官方原文 |
| Preparedness Framework v2（2025-04-15）：要交能力報告的部署包含「只在內部部署的重要代理」；第 4.4 節談內部使用前加強防護 | https://cdn.openai.com/pdf/18a02b5d-6b67-4cec-ab64-68cdfbddebcd/preparedness-framework-v2.pdf | 官方原文（PDF 全文） |
| Trusted Access for Cyber：2026-02-05 試辦，身分驗證加只收邀請的計畫，1,000 萬美元 API 額度 | https://openai.com/index/trusted-access-for-cyber/ | 官方原文 |
| 2026-04-14 分層擴大：數千位個人、數百個團隊；最高層拿到 GPT-5.4-Cyber | https://openai.com/index/scaling-trusted-access-for-cyber-defense/ | 官方原文 |
| OpenAI 內部版 Codex 比對外版先進很多；非工程部門用量四個月從約 0% 到 90%；token 預算不設上限 | https://newsletter.pragmaticengineer.com/p/openai-software-factory | 轉述（記者 Gergely Orosz 的觀察和 OpenAI 給他看的圖） |

### Google／DeepMind

| 事實 | 來源 | 等級 |
|---|---|---|
| 2025-07-21 Deep Think 在 IMO 解 5 題、35/42 分、4.5 小時內；先給 trusted testers（含數學家），再給 AI Ultra | https://deepmind.google/blog/advanced-version-of-gemini-with-deep-think-officially-achieves-gold-medal-standard-at-the-international-mathematical-olympiad/ | 官方原文 |
| 2025-08-01 給 AI Ultra 的是較快的版本，內部評測銅牌水準；完整版給一小群數學家和學者。11 天是自己算的 | https://blog.google/products/gemini/gemini-2-5-deep-think/ | 官方原文 |
| 2025-09-17 ICPC：進階版 Gemini 2.5 Deep Think 解 10/12 題、677 分鐘；Ultra 用的是輕量版 | https://deepmind.google/discover/blog/gemini-achieves-gold-level-performance-at-the-international-collegiate-programming-contest-world-finals/ | 官方原文 |
| AlphaEvolve 2025-05-14 公布時，排程方法已上線超過一年，回收全球 0.7% 運算資源；關鍵運算快 23%、Gemini 訓練時間少 1%；FlashAttention 最多快 32.5%；規劃學術搶先計畫 | https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/ | 官方原文 |
| AlphaEvolve 2025-12-10 在 Google Cloud 私人預覽 | https://cloud.google.com/blog/products/ai-machine-learning/alphaevolve-on-google-cloud | 官方原文 |
| AlphaEvolve 2026-07-09 正式開放。786 天（下限）是自己算的 | https://cloud.google.com/blog/products/ai-machine-learning/alphaevolve-is-available-for-everyone | 官方原文 |
| 2026-02-11 內部代號 Aletheia 的數學研究代理，18 個研究問題，沒寫誰可以用 | https://deepmind.google/blog/accelerating-mathematical-and-scientific-discovery-with-gemini-deep-think/ | 官方原文 |
| Frontier Safety Framework 第三版（2025-09-22）把安全審查擴到大規模內部部署；2026-04-17 更新 3.1 版 | https://deepmind.google/blog/strengthening-our-frontier-safety-framework/ | 官方原文（讀的是部落格文章，框架 PDF 本身沒開） |
| 2024-10-29：超過四分之一的新程式碼由 AI 產生、工程師審查接受 | https://blog.google/inside-google/message-ceo/alphabet-earnings-q3-2024/ | 官方原文 |
| 2026-04-22：75% 新程式碼由 AI 產生、工程師核可，去年秋天 50%；一次程式碼搬遷快六倍 | https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/ | 官方原文 |

## 4. 查不到或沒公開的（都寫進頁 14 或圖的虛線）

- **OpenAI、Google 員工哪一天開始用新模型**：兩家的公告、系統卡、安全政策都沒寫。GPT-4 是唯一有完成訓練月份的。Astra 系統卡只說有一段受限內部部署，沒有天數。
- **OpenAI 長時間任務模型後來有沒有公開、是不是 GPT-6 Astra**：官方沒寫。有媒體猜是，沒採用。
- **內部模型比公開版強多少**：兩家官方文件只有形容詞。沒有像 METR 那樣的外部評估。
- **11/3「未發布模型 BenchCAD 2.0 87.5% 對 GPT-6 Astra 59.4%」**：只在單一媒體（propakistani）的搜尋摘要看到，OpenAI 原文沒找到。未核實。頁 12 只提到有這則報導，頁 14「還不知道」寫出這兩個數字並標未核實，沒有進圖、附錄和任何結論。
- **Google 內部測數學專用模型（報導稱 Mathematica）**：單一媒體，未核實。
- **GPT-5.6 Sol 限量期夥伴「約 20 個」**：OpenAI 頁面沒有數字，只在報導的搜尋摘要看到，那篇報導沒有打開。未核實。
- **Google「遠超過 30%」（2025-04）和「將近一半」（2025-10）**：打開了 2025 Q1 和 Q3 兩篇執行長講稿，都沒有這兩句。可能出自問答，逐字稿沒開。圖上畫虛線框標未核實。
- **OpenAI 在 ICPC 12 題全對（GPT-5 加一個實驗模型）**：只看到媒體轉述的搜尋摘要，OpenAI 原文沒開。
- **OpenAI 自己的程式碼多少由 AI 寫**：沒找到官方比例。
- **IMO 比賽版完整模型有沒有公開**：只做了一次搜尋，沒找到公開上架的公告。寫成「沒有找到」，標推論。
- **Google AI Ultra 的價格、是不是最貴的方案**：沒查，正文沒有寫。
- **Axios 2026-09-03 的 GPT-6 Astra 報導**：回 403，沒讀到。
- **Astra 系統卡裡「note on internal deployment of Astra」的完整文字**：頁面太長，只讀到第 3 節的摘錄句子。

## 5. 給下一步（report-finish／審稿）的提醒

- 兩個新節裡 OpenAI 和 Google 2026 年的事件很密，審稿時建議抽查三筆日期：GPT-5.6 Sol 6/26→7/9、Astra 9/3、AlphaEvolve GA 7/9。
- 新圖 1 在手機上跟原有的圖一樣要在圖框內橫向捲動，兩筆超過一年的點在右邊。整頁沒有橫向捲動。
- 頁碼往後移了兩頁，題庫或其他稿子如果寫過「Q36 頁 04」，要改成頁 06。
