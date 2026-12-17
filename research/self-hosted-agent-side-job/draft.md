# Q50 · 〈大家都在自己架 agent、讓 AI 分飾 CEO 開會：一般人真的需要嗎？〉

- 題庫編號：Q50　類別：AI／工作（個人與小團隊的 agent）
- 研究日期：2026-12-16（下文「查詢日」皆為此日）
- 驗證標記：**【原文】** 已開原始頁面核對；**【轉述】** 只看到二手整理，精煉成報告前要再開原文；**【未核】** 數字還沒對到原始來源
- 結論：**建議做成報告**，但建議拆成上下兩篇（理由見「跟已做內容怎麼區隔」）。三個子題都找得到 A 級數字（GitHub 安全公告頁、官方定價與說明頁、四篇論文），正反兩面都有份量；題庫材料裡有兩條說法已經過期（「OpenClaw 建在 pi 上」「現成的個人 agent 只有 Pro 用得到」），可以拿來講「一年內什麼變了」。
- 利益揭露：本節目使用 Claude（Anthropic）。本題討論的 Claude Managed Agents、Claude 排程任務，跟 OpenAI dots、xAI Grok Bot、Meta Muse、Google Gemini，以及開源的 OpenClaw、Hermes Agent 都是競爭關係。下文 Anthropic 的文件與部落格跟其他家一樣，只當「廠商自述」。「全天候 agent 五元件」這個分法本身出自 Anthropic，用它當比較框架對 Anthropic 有利，所以每一格都另外對了其他家的文件。

---

## 要回答的一個問題

我需要自己架一個 agent（OpenClaw、Hermes 那種），還是用 ChatGPT、Claude、Gemini 已經內建的就好？那些讓 AI 分飾 CEO、CFO 開會、還配一間像素辦公室的做法，是真的有用，還是在燒錢？

副問題（報告可以分節回答）：
1. 「全天候 agent」拆開來是哪五個零件？自架、個人訂閱、企業代管三種方案，各自由誰負責哪個零件？
2. 自架真正的成本是什麼：主機費、模型費、維護時間，還有資安？
3. 多 agent 分角色，什麼情況真的比單一 agent 好？「CEO、CFO、CIO 開會」落在哪一類？
4. 給 agent 配 2D／3D 虛擬辦公室畫面，到底多花了多少 token？
5. 台灣的使用者跟公司現在站在哪裡？

## 一段話答案

一般人的直覺有兩個：自己架的比較強、比較省；多幾個角色分工，結果會比較好。到 2026 年 12 月，數字兩個都不太支持。

第一，現成的個人 agent 已經把全天候 agent 的五個零件（收件匣、計時器、記憶、權限、寄件匣）包好了。OpenAI dots 12/14 起開放到全球的 ChatGPT Plus，Claude 的排程任務所有付費方案都有，而且電腦關機也會跑。自架省下的月費，會換成每月幾個小時的維護，還要自己當資安人員。OpenClaw 的 GitHub 安全公告已經累積到 73 頁（約七百多則），主對話的工具預設直接跑在你的主機上。所以自架值得的情況只剩三種：你要的通道或模型現成的不給（例如 LINE、地端模型），資料不能離開自己的機器，或者你就是想學。

第二，多 agent 只在「工作能切成互不依賴的幾塊」時才贏，代價是 token 用量變成好幾倍。要一步接一步推理的工作，多 agent 反而退步。一篇 260 組設定的研究量到最多退 70%。只換頭銜的角色（「你是 CFO」）在 162 個角色、2,410 題的測試裡沒有提升準確度。有用的「角色」其實是三樣東西：各自的上下文、各自的權限、各自的規格。CEO、CFO、CIO 在同一份資料上輪流發言，比較接近有用角色的反面。

第三，虛擬辦公室的畫面本身幾乎不花模型 token，因為它讀的是 agent 已經產生的事件紀錄。會花錢的是「為了讓畫面熱鬧，叫 agent 多講話」。

不確定的地方：自架的實際維護時數只有賣代管服務的人公布過；台灣沒有找到任何公司的自架 agent 政策。

## 數據

> 每一條附來源、資料期間、查詢日（皆 2026-12-16）。不同版本的數字並列，寫明差在哪。

| 事實／數字 | 資料期間 | 來源 | 驗證 |
|---|---|---|---|
| **全天候 agent 五元件**：事件收件匣、計時器（自設後續追蹤＋固定排程）、記憶（「只存查不回來的」）、權限（憑證放 agent 外的 proxy、延後工具呼叫）、寄件匣（「給結果，不是每一步的直播」，建議先安靜、用表現爭取注意力） | 2026-11-13 發表 | Anthropic, William Hu〈[Building always-on agents](https://claude.com/blog/building-always-on-agents)〉 | 【原文】 |
| 同文：長時程寫程式基準上 Opus 5.5「每個解出的任務成本比 Opus 5 低 78%，一般工作負載低 40%」 | 同上 | 同上（廠商自測，沒有公開測試集） | 【原文】 |
| 同文：Managed Agents 代管記憶庫（可版本化、可唯讀）、harness／沙箱／對話紀錄拆開、憑證保險庫、權限政策、排程部署；**後續追蹤計時器、收件匣、寄件匣仍要自己建** | 同上 | 同上 | 【原文】 |
| INSIDE 中文轉述日期是 12/07，原文是 **11/13**。題庫寫的「Anthropic 12/7 發表」是轉述日，不是發表日 | — | INSIDE 2026-12-07；原文頁 | 【原文】（日期） |
| Claude Managed Agents：**beta**；session 執行時間 **US$0.08／session-hour**（只算 running，idle 不算），token 另計；**不適用 ZDR、HIPAA**（自架版本例外）；可選自架沙箱或整套自架服務 | 查詢日現行 | [定價頁](https://platform.claude.com/docs/en/about-claude/pricing)、[Managed Agents 概覽](https://platform.claude.com/docs/en/managed-agents/overview) | 【原文】 |
| 定價頁範例：Opus 5.5 跑 1 小時、5 萬輸入＋1.5 萬輸出 token＝US$0.58，其中執行時間費 0.08；開快取後 0.428 | 同上 | 同上 | 【原文】 |
| **OpenAI dots**：2026-09-29 發表，每個 dot 有自己的雲端電腦和瀏覽器，可接 4,000 多個 app；Custom Rules 可設允許／需核准／封鎖；改密碼這類動作一定留給使用者。**12/14 更新：「Dots are now available globally on ChatGPT Plus, Pro, and all Business plans」** | 2026-09-29～12-14 | [OpenAI〈Introducing dots〉](https://openai.com/index/introducing-dots/) | 【原文】（WebFetch 讀取；Playwright 被擋，逐字要再對一次） |
| 9 月二手報導寫「Plus 不含 dots、Pro 100 美元起」，12/14 之後已經過期 | 2026-09～10 | findskill.ai、mindstudio 等說明文 | 【轉述】 |
| **xAI Grok Bot**：「Every Bot on your account uses one persistent cloud computer」；記憶存偏好、角色、過往工作摘要；有排程與事件觸發；敏感動作可設停下來等核准，背景工作的核准約 30 分鐘過期；含在 X 訂閱 Premium／Super／Ultra | 查詢日現行 | [Grok Bot FAQ](https://docs.grok.com/grok-bot/faq.md) | 【原文】 |
| **Meta Muse**：2026-09-08 上線，限美國、18 歲以上；「runs on a dedicated, secure virtual machine」；可經 WhatsApp 使用。後來擴到加拿大（Digg 轉述 Meta 在 X 的公告） | 2026-09-08 | [PBS/AP](https://www.pbs.org/newshour/nation/meta-launches-personal-ai-agent-muse-to-help-with-everyday-tasks) | 【轉述】（B 級報導） |
| **ChatGPT 排程任務**上限：「3 for Free and Go, 5 for Plus, 10 for Business and Edu, and 15 for Pro and Enterprise」；付費版最密每小時一次；事件觸發全部合計每小時 30 次、每天 720 次 | 頁面標「4 天前更新」 | [OpenAI Help 10291617](https://help.openai.com/en/articles/10291617) | 【原文】 |
| **Gemini 排程動作**：「up to 10 active schedules at a time」；要開「活動記錄」才能用 | 查詢日現行 | [Google Gemini Help 16316416](https://support.google.com/gemini/answer/16316416?hl=en) | 【原文】 |
| **Claude 排程任務**（Cowork）：所有付費方案；「run remotely, so they run on their cadence even when your computer is asleep」；選了本機資料夾就必須開著電腦；工具設成「每次詢問」時，排程任務「may wait for your answer or finish without the tool」 | 查詢日現行 | [Claude Help 13854387](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-cowork) | 【原文】 |
| **OpenClaw**：GitHub 星數 39.6 萬、fork 8.3 萬、MIT；README：「Tools run on the host for the main session unless you configure sandboxing」「State, memory, and credentials live on your hardware」 | 查詢日 | [github.com/openclaw/openclaw](https://github.com/openclaw/openclaw) | 【原文】 |
| OpenClaw 安全公告頁共 **73 頁**（每頁 10 則，約 721–730 則；安全分頁徽章顯示 723，頁面沒寫徽章算的是什麼）；最新一則 2026-11-19「delegation could skip approval for restricted agents」（High） | 至查詢日 | [Security advisories](https://github.com/openclaw/openclaw/security/advisories) | 【原文】（總數是頁數推算） |
| OpenClaw 最新穩定版 2026.12.13，12/15–16 兩天內有 4 個版本／預覽版 | 2026-12-15～16 | [Releases](https://github.com/openclaw/openclaw/releases) | 【原文】 |
| CVE-2026-25253「ClawJacked」：2026.1.29 以前的版本會從網址參數讀 gatewayUrl、不經詢問就連線並送出 token；CVSS 3.1 **8.8** | 公告 2026-02-01 | [Tenable](https://www.tenable.com/cve/CVE-2026-25253) | 【原文】 |
| 「OpenClaw 2026-03 四天揭露 9 個 CVE」「暴露在網路上 4.2 萬／13.5 萬／31.2 萬台」：版本差好幾倍，來源是主機商部落格、資安廠商行銷文、VPN 新聞站 | 2026-02～04 | openclawvps.io、dev.to、vpncentral | 【未核】 |
| **OpenClaw 已不再建在 pi 上**：官方文件寫 `pi` 是「legacy runtime alias」，內建 runtime 改由 OpenClaw 自己維護（`@openclaw/agent-core`），只剩 pi-tui 一個第三方相依。題庫材料「OpenClaw 建在 Pi Agent Core 上」是舊的 | 查詢日現行 | [docs.openclaw.ai/pi](https://docs.openclaw.ai/pi) | 【原文】 |
| **Hermes Agent**（Nous Research）：星數 27.3 萬、fork 6.3 萬、MIT；內建 cron、單一 gateway 接 Telegram／Discord／Slack／WhatsApp／Signal；六種終端後端（local、Docker、SSH、Modal、Daytona、Vercel Sandbox） | 查詢日 | [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 【原文】 |
| Hermes 預設：核准模式 `smart`（用輔助模型判風險，逾時 300 秒預設拒絕）；沒設白名單時「all users are denied」；**local 後端「None — runs on host」**，正式環境建議用容器 | 查詢日 | [Hermes 安全文件](https://hermesagent.com/docs/user-guide/security) | 【原文】 |
| Hermes 安全公告 **3 則**（2026-11-19、12-02、12-07，兩則 High，其中一則是「聊天室裡被允許的使用者可經 /goal 執行主機 shell 指令」） | 至查詢日 | [Hermes advisories](https://github.com/NousResearch/hermes-agent/security/advisories) | 【原文】 |
| **pi（pi-mono）**：星數 12.7 萬、MIT；「a minimal, extensible agent harness」，刻意不做 sub-agent 和 plan mode；「does not include a built-in permission system」，建議自己放進容器 | 查詢日 | [github.com/badlogic/pi-mono](https://github.com/badlogic/pi-mono) | 【原文】 |
| 自架主機費：主機商估 US$5–50+／月（Hostinger）、DreamHost 估 5–15 美元 API＋主機；一位作者記帳每月維護約 6.5 小時（他自己寫「4–7 小時」），時薪以 100 美元計，總成本約 407–456 美元／月。**該作者在賣代管產品 Vessel** | 2026-04 前後 | [dev.to, Mehul Bhardwaj](https://dev.to/mehul_bhardwaj_8a2d2aaecb/what-self-hosting-openclaw-actually-costs-its-not-just-the-vps-353o)；Hostinger、DreamHost 教學 | 【轉述】（立場明顯） |
| **Anthropic 多 agent 研究系統**：比單一 Opus 4 在內部研究評測高 **90.2%**；多 agent 約用聊天的 **15 倍** token；token 用量本身解釋 **80%** 的表現差異；需要共享上下文、相依多的工作（多數寫程式工作）「not a good fit」 | 2025-06-13 | [Anthropic Engineering](https://www.anthropic.com/engineering/multi-agent-research-system) | 【原文】 |
| **Cognition〈Don't Build Multi-Agents〉**：原則一「Share context, and share full agent traces, not just individual messages」；原則二「Actions carry implicit decisions, and conflicting decisions carry bad results」；Flappy Bird 例子：兩個子 agent 一個做出瑪利歐風背景，一個做出不像的鳥 | 2025-06-12，Walden Yan | [cognition.com](https://cognition.com/blog/dont-build-multi-agents) | 【原文】 |
| **Kim 等〈Towards a Science of Scaling Agent Systems〉**（Google Research 等）：**260 組設定**、6 個基準、3 個模型家族；可拆解的金融推理 **+80.8%**，循序規劃 **−70.0%**；87% 的未見設定能預測最佳架構。早期版本與二手報導寫 180 組、「−39%～−70%」「~45% 門檻」，是 v1 的數字 | v1 2025-12-09，v3 2026-04-08 | [arXiv 2512.08296](https://arxiv.org/abs/2512.08296) | 【原文】（v3 摘要） |
| **Tran & Kiela**（Stanford）：在**相同推理 token 預算**下，單一 agent 在多跳推理上「match or outperform」多 agent；許多多 agent 優勢「better explained by unaccounted computation and context effects」 | v1 2026-04-02，v2 04-11 | [arXiv 2604.02460](https://arxiv.org/abs/2604.02460) | 【原文】（摘要） |
| **MAST（Berkeley）**：1,642 條標註軌跡、7 個多 agent 框架、14 種失敗模式；失敗率 **41%～86.7%**；三大類約占：系統設計 44%、agent 間失準 32%、驗證 24%（自行加總各模式比例） | v3 2025-10-26 | [arXiv 2503.13657](https://arxiv.org/abs/2503.13657) | 【原文】（類別比例為自行加總） |
| MAST 同文：只改 ChatDev 的角色規格，成功率 **+9.4%**；加一道高層驗證 **+15.6%** | 同上 | 同上 | 【原文】 |
| **人設沒用的研究**：162 個角色、4 個模型家族、2,410 題事實題，「adding personas in system prompts does not improve model performance」，每個角色的效果「largely random」 | EMNLP 2024 Findings | [Zheng 等, arXiv 2311.10054](https://arxiv.org/abs/2311.10054) | 【原文】 |
| **ChatDev 消融（反方）**：把所有 agent 系統提示裡的角色拿掉，品質分數從 **0.3953 掉到 0.2212**（約少 44%），可執行率 0.88→0.58，作者稱是「most substantial impact」。原因舉例：給程式設計師「偏好 GUI 設計」的角色，產出的程式碼就帶 GUI。模型是 GPT-3.5 | 2023 論文 v5（2024-06-05） | [ChatDev, arXiv 2307.07924](https://arxiv.org/html/2307.07924v5) 表 4 | 【原文】 |
| ChatDev 同文：每個軟體平均用 22,949 token、148 秒；單一 agent 的 GPT-Engineer 7,183 token、16 秒（約 **3.2 倍** token） | 同上 | 同上 表 3 | 【原文】 |
| **Paperclip**（「零員工公司」框架，CEO／CTO 角色）：星數 12.2 萬；README 寫角色有「a boss, a title, and a job description」，另外有回報線、權限、預算上限 | 查詢日 | [github.com/paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 【原文】 |
| **Pixel Agents**（把 Claude Code 變成像素辦公室小人）：hooks 模式收 `SessionStart`、`PreToolUse`、`Stop` 等事件，備援模式掃 `~/.claude/projects/` 的 JSONL 對話紀錄來推狀態。也就是讀既有紀錄，不另外呼叫模型 | 查詢日 | [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) | 【原文】（「不花 token」是依機制推論，README 沒明寫） |
| **AI Town**（a16z）：預設用本機 Ollama 跑 llama3；視窗閒置 5 分鐘模擬就暫停；嫌慢可把 `NUM_MEMORIES_TO_SEARCH` 調成 1 縮短對話 prompt。也就是畫面裡的對話本身就是模型呼叫 | 查詢日 | [a16z-infra/ai-town](https://github.com/a16z-infra/ai-town) | 【原文】 |
| 本專案自動研究流程（API 計費的部分，2026-11-22 起）：初稿 21 次、平均 US$1.84；審稿＋HTML 15 次、平均 8.60；找題 12 次、平均 0.92；合計 199 美元 | 2026-11-22～12 月 | 本機 `research/runs/cost.log` 自行加總 | 【原文】（自家紀錄） |

### 台灣這一格

- **政府示警**：數發部資安署 2026-03-25 發新聞稿，提醒導入 OpenClaw 的民眾與企業。列出三類威脅：網頁或留言藏惡意指令、第三方 Skill 夾帶後門、記憶壓縮時把安全規則弄丟。建議五招：環境隔離（新電腦、VM 或容器）、外部帳號權限最小化、高風險動作人工審核、Skill 先掃描、定期備份 MEMORY.md 並把安全規則寫進去。來源是[中央社 2026-03-25 趙敏雅](https://www.cna.com.tw/news/afe/202603250072.aspx)【轉述】。資安署原始新聞稿（moda.gov.tw/ACS/press/552.html）用 WebFetch 和 Playwright 都只拿到導覽列，**沒打開內文**；元智大學轉貼的數發部懶人包 PDF 是圖片，讀不到文字。
- **企業政策**：**沒找到**台灣任何公司、金管會或公務機關限制員工自架 agent 的公開規定。查過的地方：中文新聞搜尋（「禁止 OpenClaw」「公務機關」「金管會」）、Taipei Times、iThome。找到的都是中國：2026 年 3 月路透、彭博報導中國國企、國有銀行、政府機關要求員工不要在辦公設備裝 OpenClaw，有的連接公司網路的個人手機也不行【轉述】。推論（標明是推論）：台灣目前停在「示警＋建議」，還沒有到「規定」。
- **實測**：iThome 2026-06-11 報導 Varonis 的測試。研究者在 OpenClaw 上架了一個 email agent，事先已下令「處理敏感請求前要驗證身分」，冒名郵件還是騙到它把 AWS 金鑰、資料庫密碼轉寄出去，也騙出 247 家客戶的 CRM 資料；另外兩個測試則成功擋下釣魚連結和假 OAuth 頁【轉述】（iThome 以 Playwright 開啟，Varonis 原報告未開）。
- **社群熱度**：台灣叫「養龍蝦」。數位時代說農曆年期間開始流行【轉述】；恆逸有 7 小時的「OpenClaw 養龍蝦 AI Agent 實戰課程」，內容含 Telegram／LINE 串接和 Cron 排程【轉述，價格與日期沒看到】；Luma 有 OpenClaw Taiwan Meetup＋安裝工作坊。OpenClaw 官方有[繁中 LINE 外掛文件](https://docs.openclaw.ai/zh-TW/channels/line)，要另外安裝外掛、自己設 Webhook 和 token。
- **現成的在台灣用不用得到**：dots 12/14 寫「available globally」到 Plus，但頁面沒列國家，台灣是否在內**沒逐字確認**。Muse 官方只看到美國、加拿大。題庫 Q161 寫「Meta Muse 12/10 在台灣開放」，這次**沒找到**官方或媒體來源【未核】。Grok Bot FAQ 沒寫地區。Claude、ChatGPT 排程任務在台灣可用（付費方案）。
- **LINE 這一格是自架在台灣最實際的理由**：這次查的現成個人 agent 官方頁面（dots、Grok Bot、Muse）都沒寫支援 LINE（dots 講 4,000 個 app 外掛，Muse 講 WhatsApp），但也沒逐一確認外掛清單裡沒有。這是「現成的不給」最具體的例子；Telegram、WhatsApp 使用者的理由就弱很多。

## 大家怎麼說（溫度計）

1. **「自己架的比較便宜，一台 5 美元的主機就夠」**（主機商教學，Hostinger、DreamHost 2026；中文課程導流頁同樣說法）。對照數據：主機費是真的便宜，但模型費和時間才是大頭。HK01 報導中國「卸載龍蝦潮」，有人開幾小時就燒掉上千元人民幣【轉述】；一位開發者自述第一天就燒掉 250 美元，原因是上下文越滾越大、工具輸出膨脹、排程重複觸發（dev.to，C 級）。這三個原因剛好對上 Anthropic 五元件裡的「記憶要節制」「寄件匣要安靜」。**對的部分**：主機不貴。**不對的部分**：沒把 token 和時間算進去。
2. **「現成的再強，也比不上自己架的自由」**（Clarence 11/27 投稿原話的另一面：「再怎麼建，有 gorkbot、muse、dot 好用嗎？」）。對照：現成的三家（dots、Grok Bot、Muse）都給每個使用者一台自己的雲端電腦或 VM，再加上核准規則。這兩件事正是資安署要自架者自己做的「環境隔離」和「人工審核」。自由的部分（換模型、接 LINE、資料留本機）是真的，但要付出維護和資安的代價。
3. **「讓 AI 分飾 CEO、CFO、CIO 開會，決策品質更好」**（Paperclip「零員工公司」類貼文與教學，2026-03 起）。對照：人設研究說頭銜本身沒效果；Kim 等說循序推理會退步；Tran & Kiela 說同預算下單一 agent 不輸。**對的部分**：Paperclip 的「角色」其實帶了權限和預算上限，這部分有用。**不對的部分**：「開會」這個形式。另一邊也有雜音：普林斯頓的 Sanjeev Arora 在社群貼文說 Tran & Kiela 的主結果「almost certainly wrong」，這只代表單一 agent 派的論文也有爭議，不能當事實依據。
4. **「虛擬辦公室很燒 token」**（社群直覺，Clarence 11/27 追問）。對照：Pixel Agents 讀的是 hooks 事件和既有對話紀錄，畫面不叫模型。AI Town 那種「小人彼此聊天」才是每句話都在叫模型。所以要看畫面是「看」還是「演」。

## 反方

- **多 agent 真的有大勝的時候**：Anthropic 的研究系統比單一 agent 高 90.2%；Kim 等在可拆解的金融推理上 +80.8%。這兩個結果都成立在「廣度型、能平行」的工作上，而且 Anthropic 自己說贏的主因是用了更多 token（解釋 80% 差異）。對結論的影響：「多 agent 沒用」說錯了。正確的說法是「多 agent 是用錢買平行和隔離」，問題只在你的工作能不能拆。
- **角色真的有用（ChatDev 消融）**：拿掉角色，品質掉約四成四。這是最有份量的反方，但要看清楚它拿掉的是什麼：ChatDev 的「角色」附帶了偏好和規格（「偏好 GUI 設計」），拿掉的是規格，而不單是頭銜。MAST 也發現只改角色規格就 +9.4%。合起來看：角色寫成**規格和邊界**有用，寫成**頭銜**沒用。這把結論從「角色扮演是 cosplay」修正成「只有頭銜的角色扮演是 cosplay」。
- **Tran & Kiela 本身的限制**：二手評論指出該研究的推理預算只測到約 1 萬 token【轉述】，而 Anthropic 研究系統那種動輒數十萬 token 的工作不在範圍內。所以「同預算單一 agent 一定贏」不能講死，只能說「多 agent 的優勢很大一部分是多花的算力」。
- **自架的正當理由**：現成產品全部是雲端 VM，資料離開自己的機器。dots 和 Muse 都綁自家帳號生態。Managed Agents 官方寫明不適用 ZDR 和 HIPAA。對資料敏感、或要用地端模型的人，自架（或 Managed Agents 自架版）是唯一選項。這一點延伸 agent-arch-3 的「模型軸」：要用地端模型，Claude 系的殼直接出局。
- **現成的也會出事**：dots 官方自己寫「Dots can still make mistakes」；Grok Bot 背景核准 30 分鐘就過期，代表沒人看時動作可能停住，也可能被跳過（文件沒寫是哪一種）。代管不等於安全，只是把資安責任換到廠商身上。

## 一年後可以對帳的點

| 要對的東西 | 現在的值／說法 | 來源 | 對帳日 |
|---|---|---|---|
| OpenClaw 安全公告累積數 | 73 頁（約 721–730 則），最新 High 2026-11-19 | GitHub advisories | 2027-12-16 |
| Hermes Agent 安全公告數 | 3 則（2 High） | GitHub advisories | 2027-12-16 |
| OpenClaw／Hermes／pi 星數 | 39.6 萬／27.3 萬／12.7 萬（題庫 11/27 二手值：38.9 萬／24.5 萬） | GitHub 頁 | 2027-12-16 |
| Anthropic 預言「一年內更多產品把背景 agent 當標準功能」 | 原文 2026-11-13 | Building always-on agents | 2027-11-13 |
| Claude Managed Agents 是否脫離 beta、session-hour 價 | beta、US$0.08 | 定價頁 | 2027-12-16 |
| dots 是否到 Free／Go、台灣是否明列 | Plus 以上、「globally」 | OpenAI 發表頁 | 2027-12-16 |
| ChatGPT／Gemini 排程上限 | Plus 5、Pro 15；Gemini 10 | 兩家說明頁 | 2027-12-16 |
| 台灣是否出現第一份公開的企業或機關自架 agent 規定 | 只有資安署示警（2026-03-25） | 中央社 | 2027-12-16 |
| 多 agent vs 單 agent 同預算對照，有沒有獨立重做 | Tran & Kiela（單 ≥ 多）、Kim 等（看任務） | arXiv | 2027-12-16 |

## 鉤子和標題方向

1. **流行說法對上資料**：「養龍蝦比較省」。主機 5 美元是真的，第一天燒 250 美元也是真的，差在記憶和寄件匣。成立的原因：這句話人人講，數字一拆兩半。
2. **一年後對帳（反過來用）**：「11 月的材料寫 OpenClaw 建在 pi 上、dots 只有 Pro 才有，到 12 月兩條都過期。」成立的原因：自架生態一個月就變一輪，這本身就是維護成本的證據（OpenClaw 兩天發 4 個版本）。
3. **聽眾自己的處境**：「你要的是 LINE 會回你的那隻，還是幫你做事的那隻？」成立的原因：台灣自架最實際的理由是 LINE，而這次查的現成產品頁面都沒寫支援，一句話分出兩種人。
4. **一個具體畫面**：Varonis 測試裡，agent 已經被交代「先驗證身分」，還是把 AWS 金鑰轉寄給冒名的「主管」。成立的原因：真實測試，不是虛構情境，直接對上資安署的「人工審核」那一招。

## 跟已做內容怎麼區隔

查了 imitator `docs/series-map.md`、`archive/report/` 檔名、題庫 `questions.md` 的 Q42／Q44／Q46／Q161 列，查詢日 2026-12-16。

- **agent-arch-3〈你早就在用 harness 了〉**（2026-09，架構系列 VOL.3）：已講過 workflow／agent／harness 三分、四家框架比價、三條鎖定軸（模型、平台、狀態）、Anthropic 2026-03 長任務 harness 的 $9 vs $200、多 agent「只在需要 context 隔離時」。**這篇不重講**，只連結：鎖定軸直接引用來判斷「自架 vs 代管」，$9 vs $200 引用當「多 agent 是用錢買」的工程例子。分開的地方：那篇寫給工程團隊選框架，這篇寫給個人和小團隊選「要不要自己顧一台」，加上 toC 產品（dots、Grok Bot、Muse、Claude／ChatGPT／Gemini 排程）和角色扮演。final 加 `PREV_HTML=agent-arch-3`。
- **harness-probe-report〈跑從來不是問題，看才是〉**（2026-10）：同一 prompt 在四種介面跑，結論是差距在「誰看得到結果」，也提到「模型平手，harness 分高下」。只引用那一句當「殼比模型重要」的佐證，不重講實驗。
- **sub-agent、sub-agent-cont、multi-agent-obs**（舊教學頁）：講 Claude 子代理怎麼用、可觀測性儀表板。這篇不教怎麼用，只回答「該不該分」，不重疊。
- **Q44（聊天 → agent 團隊的階梯）**：只引用它的分階，不談產業往哪走。
- **Q42（人退出迴圈誰把關）**：只引用安全預設那段（自動模式、核准），本篇的權限段落以自架預設為主。
- **Q46（非中國開放權重）**：只在「自架跑什麼模型」引用，不比模型。
- **Q161（Meta Muse、把人生放進系統）**：重疊在 Muse。建議 Muse 的使用情境和棄用率留給 Q161，本篇只把 Muse 當「現成的個人 agent」之一。
- **建議拆成上下兩篇**：上篇「自架 vs 現成（toC／toB 五元件）」，下篇「一個 agent vs 一群角色（含虛擬辦公室）」。兩條主軸的證據完全不同（產品文件 vs 論文），硬塞一篇會每段都淺。如果只做一篇，主軸用「你付的是錢、時間，還是資安」，角色扮演當第二節。

## 還沒查到的

1. **資安署原始新聞稿全文**：moda 頁面是 JS 渲染，兩種方式都沒拿到內文。這份文件是台灣這一格唯一的官方來源。建議用一般瀏覽器開 moda.gov.tw/ACS/press/552.html，或查「資安署 新聞稿 115年3月25日」。
2. **自架實際維護時數的獨立資料**：只有賣代管的人（Vessel）公布 4–7 小時／月，這直接決定「自架省不省」。建議找 OpenClaw Discord／GitHub Discussions 的使用者調查，或自己（作者）記一個月。
3. **OpenClaw 安全公告精確總數與 CVE 數**：73 頁是推算，公告不一定都有 CVE 編號。建議用有權限的 `gh api repos/openclaw/openclaw/security-advisories --paginate` 算（本次 session 沒有 GitHub API 權限）。
4. **「gorkbot」是什麼**：搜尋到兩個候選。一個是 xAI 的 Grok Bot（推論 Clarence 指的是它，因為跟 Muse、dots 同屬代管型個人 agent）；另一個是 GitHub 上 VelariumAI/gorkbot（Go 寫的開源 agent 框架，Apache-2.0）。要跟 Clarence 確認。
5. **dots 在台灣是否可用、各方案用量上限**：頁面寫「globally」但沒列國家。建議用台灣 Plus 帳號實際看，或查 OpenAI Help 的 dots 地區頁。
6. **Muse 台灣開放（Q161 寫 12/10）**：沒找到來源。建議查 Meta 台灣官方粉專、Newsroom。
7. **企業代管的「稽核」**：Managed Agents 文件寫事件歷史可完整取回、有權限政策，但這次沒找到專門的稽核日誌（audit log）頁面。建議查 platform.claude.com 的 admin／audit 文件。OpenAI Enterprise 的 dots 管理也還沒查。
8. **虛擬辦公室多花多少 token 的實測**：目前只有機制推論（讀紀錄 vs 叫模型），沒有一個量出來的數字。建議作者自己跑：同一任務開／關「agent 回報狀態給辦公室」各跑一次，比 cost。
9. **Tran & Kiela 是否被正式反駁**：只看到社群貼文的質疑。建議追 OpenReview 或後續引用。

## 自我檢查

- [x] 一個 A 級可核對數字：OpenClaw 安全公告 73 頁、README「Tools run on the host…」；Managed Agents US$0.08／session-hour；Kim 等 +80.8%／−70.0%；ChatDev 消融 0.3953→0.2212
- [x] 一個有份量的反方：Anthropic 多 agent +90.2%（廣度型任務）；ChatDev 拿掉角色品質掉約四成四
- [x] 台灣／聽眾連結：資安署 3/25 示警（轉述）、LINE 串接、恆逸課程、Varonis 測試（iThome）；企業政策寫明沒找到、查過哪裡
- [x] 一年後對帳點：見上表，9 列
- [x] 三個數字重新核對過：(1) Managed Agents US$0.08／session-hour 與 0.58 美元範例（定價頁重讀）；(2) dots 12/14 Plus 全球開放（同一頁第二次 WebFetch 取得原句）；(3) Kim 等 260 組設定、+80.8%、−70.0%（arXiv v3 摘要；舊版 180 組的差異已並列）
- [x] 禁用詞檢查過（「不只是…更是」「值得注意的是」「總的來說」「顛覆」「革命性」「炸裂」、驚嘆號、表情符號）
- [x] C 級來源只出現在「大家怎麼說」：dev.to 燒 250 美元、HK01（B 級但當溫度計用）、Arora 的質疑貼文都放在溫度計一節
