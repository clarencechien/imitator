# Q71 · 〈AI 會把 HTTPS 和網銀的加密破掉嗎？Anthropic 的格密碼論文、RSA-896，跟台灣 TWCA 全面換證，哪一個才是真的風險？〉

- 題庫編號：Q71　類別：AI／資安／密碼學
- 研究日期：2026-12-01（下文「查詢日」皆為此日）
- 驗證標記：**【原文】** 已開原始頁面核對；**【轉述】** 只看到二手整理，精煉成報告前要再開原文
- 結論：**建議做成報告**（一手來源齊全：Anthropic 四篇論文 PDF 與 README、CIRG 11/30 聲明、Cloudflare 12/1 部落格、Weis 的 RSA-896 筆記、Aaronson 部落格原文、Mozilla Bugzilla 的 TWCA 事件報告、NIST IR 8547 定稿、金管會新聞稿；主軸清楚，而且一年內有好幾個可以對帳的點）

> 主軸（全文每節都扣回這一句）：**AI 在密碼學上推進的，一種是「理論上的漸近突破」，一種是「把已知方法跑得更快」，兩種都還沒變成能用的破解；真正讓台灣全面換證、讓你更新銀行 App 的，是 TWCA 這類實作和管理的疏失。後量子遷移照常進行，而且要做成「出事可以快速換掉」的樣子。**

---

## 要回答的一個問題

AI 已經能破解保護 HTTPS 和網路銀行的加密了嗎？如果還沒，那最近讓台灣全面換憑證的又是什麼事？

副問題（報告可以分節回答）：
1. 這一年 AI 在密碼學上到底做到什麼：RSA 分解紀錄（RSA-260 → RSA-896 → RSA-270）、7 月的 HAWK、11/30 的格密碼論文，各是哪一種進展？
2. 「AI 證明 P=NP」「RSA-2048 被破」「AI 證明黎曼猜想」這些說法，哪些是真的、哪些是傳到變形？
3. TWCA 序號亂數不足和「AI 破解數學」是兩種不同的風險，差在哪？為什麼前者反而讓大家忙翻？
4. 後量子密碼遷移到哪了：NIST、Chrome／Cloudflare、台灣金管會和數發部的時程？
5. 這次揭露流程（11/16 私下分享 → 謠言 → 11/30 公開）算不算好的示範：應該先公開，還是先私下處理？

## 一段話答案

一般人的直覺是「AI 越來越強，密碼遲早被它算穿，最近的新聞就是開始了」。數字不支持這個說法：公開的 RSA 分解紀錄到 2026-11 底是 896 位元，AI 的貢獻是把既有演算法搬上 GPU 跑快，演算法本身沒有變快，離網銀實際在用的 RSA-2048 還很遠。11/30 Anthropic 公布的格密碼論文是真正的理論突破，但它需要大型量子電腦，而且套到現行標準 ML-KEM-512 時，獨立的密碼學家小組估計成本遠超過 2^1000 次量子運算，論文自己的標題就寫「Galactic（銀河級）」。這一年真正讓台灣政府和銀行連夜換證的，是 TWCA 的憑證序號亂數少於國際規範，影響約 5.3 萬張憑證，數學沒被破解，是流程出包。不確定的地方在長期：「有規律的格」這次被找到可以利用的結構，攻擊之後可能被改進，所以專家的建議是遷移照常、選高安全等級、混合不同數學基礎、系統要能快速換演算法。

## 數據

> 每一條附來源、資料期間、查詢日（皆為 2026-12-01）。不同版本的數字並列，寫明差在哪。完整數字見文末「附錄：完整數據」。

**圖 1（建議畫成時間線）：AI 與密碼學，2026 年 7 月到 12 月**

```
07-28  Anthropic：Mythos 找到 HAWK（後量子簽章候選）弱點、7 輪 AES 攻擊加快（都不影響現行系統）
09-03  Cognition：RSA-260（862 位元）分解
09-19  Anthropic 的 Weis：RSA-896（896 位元）分解，Claude 把 CADO-NFS 移植到 GPU
10-07  Aaronson〈The Mathocalypse〉：AI 公司開始「低調」測試內部模型能不能破密碼（匿名來源）
10-26  OpenAI、Anthropic 各自宣稱推翻「指數時間假說」（ETH）→ 網路上被傳成「證明 P=NP」
10-29/30  Bugzilla 通報 TWCA 序號亂數不足 → 11-05 撤銷完成
11-12  Cognition：RSA-270（895 位元）分解【轉述】
11-16  Anthropic 把格密碼結果私下分享給幾位密碼學家
11-20  AI 協助的黎曼猜想證明公開；11-21 Lean 社群認證形式證明
11-25～29  Aaronson 說「幾乎確定」實驗室手上有密碼分析成果；RSA-2048 謠言；比特幣低點
11-30  CIRG 聲明＋Anthropic 公開四篇論文（541 頁）
12-01  Cloudflare：〈Post-quantum cryptography is still safe〉
```

**正文數據表（1／3）**

| 事實／數字 | 資料期間 | 來源 | 驗證 |
|---|---|---|---|
| RSA-896（896 位元）於 2026-09-19 分解；最多 2,048 顆 GPU、約 10 天、約 30 GPU 年，用閒置時段跑。原文：「It does not impact the security of deployed RSA-2048 keys.」（不影響已部署的 RSA-2048 金鑰）；另說 RSA-1024 已在擁有資料中心級 GPU 的單位能力範圍內；GNFS 演算法本身沒有實質加速 | 2026-09 | [Weis, saweis.net/posts/rsa-896.html](https://saweis.net/posts/rsa-896.html) | 【原文】 |
| RSA-260（862 位元）2026-09-03 由 Cognition 分解，約 4,900 GPU 天（約 13.5 GPU 年）、市價約 40 萬美元；RSA-2048 估計是 RSA-260 工作量的約 910 億倍 | 2026-09 | [Wikipedia RSA numbers](https://en.wikipedia.org/wiki/RSA_numbers)、[ctol.digital](https://www.ctol.digital/news/cognition-ai-devin-rsa-260-cost-of-expertise/) | 【轉述】 |
| 上一個「人力」紀錄 RSA-250（829 位元），2020-02，約 2,700 CPU 核心年 | 2020-02 | [Wikipedia RSA numbers](https://en.wikipedia.org/wiki/RSA_numbers) | 【轉述】 |
| Anthropic 主論文：對 2 的冪次分圓環上「固定秩」的模格，量子演算法在準多項式時間解 search Module-LWE 等問題。摘要原文：「The algorithms are galactic: the bounds on their running times are asymptotic, and the algorithms are not practical for the parameter sets of ML-KEM and ML-DSA.」（演算法是銀河級的：執行時間界限是漸近的，對 ML-KEM 與 ML-DSA 的參數組不實用） | 2026-11 | 論文 1〈Galactic quasi-polynomial quantum algorithms for integral and module lattices〉，283 頁，[GitHub anthropics/formal-math](https://github.com/anthropics/formal-math/tree/lattice-papers/lattices)（本地存檔 intake/2026-12-01-anthropic-lattice-papers/） | 【原文】 |
| 套到 ML-KEM-512 時，演算法中途要處理的格，秩（維度）大於 2^10400 | 2026-11 | 論文 1 第 9.6 節〈Limitations〉、第 12.5 節 | 【原文】 |
| CIRG（21 位密碼學家）：即使 2^1000 次量子運算，也「far below」（遠低於）攻擊 ML-KEM-512、ML-DSA-44 所需成本，即使假設對攻擊者有利；古典攻擊沒有改進，非結構化格的量子攻擊也沒有 | 2026-11-30 | [cirg.org/statements/1](https://cirg.org/statements/1/)（本地存檔 intake/2026-12-01-cirg-statement-1.html） | 【原文】 |
| Cloudflare：約 73% 的「人類流量」已用後量子加密（截至貼文日）；新攻擊直接實作需要「至少數十億個邏輯量子位元」；對 ML-DSA 估計複雜度是 2^x、x 大於一千，對照目標 2^128 | 2026-12-01 | [Cloudflare〈Post-quantum cryptography is still safe〉](https://blog.cloudflare.com/pq-is-still-safe/) | 【原文】 |
| TWCA 事件總影響 52,992 張（CA 憑證 16、訂戶憑證 52,954、OCSP 22）；CA 憑證序號只有約 24 位元隨機，訂戶憑證是 63 位元（規範要 64）；撤銷於 2026-11-05 完成 | 2026-10-29～11-12 | [Mozilla Bugzilla 2087236](https://bugzilla.mozilla.org/show_bug.cgi?id=2087236)（TWCA 11/12 完整事件報告） | 【原文】 |
| NIST：量子脆弱的公鑰演算法（RSA、ECDSA、EdDSA、DH 等）2030 年後「deprecated」、2035 年後「disallowed」；美國聯邦最敏感系統 2030-12-31 前金鑰交換、2031-12-31 前簽章要改用後量子 | 2026-10 定稿 | [NIST IR 8547 final](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf) | 【原文】 |

**圖 2（建議畫成對數刻度長條圖）：「要多少運算」放在同一把尺上**

- ML-KEM-512 的設計目標：約 2^128 等級（NIST 安全等級 1）
- Anthropic 新攻擊用在 ML-KEM-512：遠大於 2^1000 次「量子」運算（CIRG）
- 論文自己寫的中間步驟：要處理秩超過 2^10400 的格
- 對照：可觀測宇宙的原子數約 10^80 ≈ 2^266（常識數字，畫圖用）

這張圖要傳達的只有一件事：新攻擊在「n 越來越大」時長得慢，但在今天的參數上，它比舊方法還貴得多。

**三種進展的分類（建議畫成三欄圖解，不用表格）**

1. **工程加速**：RSA-260／896／270。演算法還是 1990 年代的 GNFS，AI 寫程式、調度 GPU，成本降下來。影響：RSA-1024 變得「有錢就做得到」，RSA-2048 不受影響。
2. **找到具體弱點**：7 月 HAWK。對一個還沒標準化的候選方案，把安全強度砍半（HAWK-256 的預期成本從約 2^64 降到約 2^38）【原文，[Anthropic 2026-07-28](https://www.anthropic.com/research/discovering-cryptographic-weaknesses)】。Matthew Green 的評語：真的攻擊，但用的是已知工具、是在削弱過的挑戰實例上【原文，[Green 2026-07-29](https://blog.cryptographyengineering.com/2026/07/29/some-notes-about-anthropics-new-results/)】。
3. **理論漸近突破**：11/30 格密碼論文。改變的是「參數放大時安全性怎麼成長」，不是今天的鑰匙能不能被打開。

### 這次 11/30 論文到底說了什麼（白話）

- **格（lattice）**：想成空間裡規則排列的點陣。格密碼的難題是「在很高維的點陣裡找最近或最短的點」，目前沒有已知的快速方法，量子電腦也沒有。ML-KEM（金鑰交換，FIPS 203）和 ML-DSA（數位簽章，FIPS 204）都建立在這上面。
- **結構化格 vs 非結構化格**：ML-KEM／ML-DSA 用「有規律的格」（模格，module lattice），換來小金鑰和高速度。非結構化格沒有這種規律，比較慢、金鑰比較大，但可以被利用的地方比較少。
- **四篇論文的方向不一樣**：論文 1 是攻擊（量子、只對結構化格、漸近）；論文 2–4 是證明「非結構化格的問題跟最難的格問題一樣難」這類歸約，反而**加強**了非結構化格的理論基礎【原文，四篇摘要；CIRG 聲明同樣這樣描述】。
- **為什麼說是漸近的**：CIRG 註腳原文寫，執行時間是 n^(poly(k)·log n)，k 是秩、n 是環的次數；ML-KEM／ML-DSA 是「固定 n=256、靠加大 k 提高安全等級」，而攻擊的加速是在 n 變大時才出現【原文，CIRG 註 1、註 3】。README 裡的 Lean 定理把時間寫成 2^(c·rank^8·(log n)^2)【原文】，rank 的八次方加上沒寫明的常數 c，就是「銀河級」的來源。
- **形式化證明**：README 原文說結果是「discovered by an internal research Claude model」（由內部研究用 Claude 模型發現），Lean 4 形式化由 AI 寫成，主定理 132 條、中間結果 190 條，不假設任何猜想【原文】。這表示「數學是對的」有機器檢查背書；「實際上要花多少」是另一回事，這部分論文自己說不實用。
- **Anthropic 自己的評語**（發在 X，由 The Block 轉引）：「the results do not have practical, real-world consequences for today's security systems」（對今天的安全系統沒有實際影響），以及這是「a limited signal that weaknesses in structured lattices could be found in the future」（結構化格未來可能被找到弱點的一個有限訊號）【轉述，[The Block 2026-12-01](https://www.theblock.co/news/ecosystems/2026-12-01-a-complete-nothingburger-anthropic-releases-lattice-cryptography-research-says-findings-pose-no-practical-threat-today-448218)；X 原文需登入，未開】。anthropic.com 上沒有對應的部落格文章（intake 12/1 已查）。

### 謠言怎麼變形：P=NP、RSA-2048、黎曼猜想

**「OpenAI 和 Anthropic 證明了 P=NP」→ 不是。**
- 真正的事件：2026-10-26 OpenAI 發表預印本〈The Exponential Time Hypothesis is False〉，Anthropic 數小時後發表〈A 2^o(n) Time Algorithm for 3-SAT〉，兩篇都宣稱推翻 1999 年提出的「指數時間假說」（ETH：3-SAT 這類問題不可能在次指數時間解）【轉述，[Let's Data Science](https://letsdatascience.com/blog/openai-anthropic-broke-1999-conjecture-both-found-it-oct-16)、[TechCrunch 2026-10-27](https://techcrunch.com/2026/10/27/frontier-ai-labs-say-their-models-refuted-the-exponential-time-hypothesis-what-does-that-mean/)】。獨立審查（Impagliazzo、Paturi、Williams 協助組織）還沒有結論【轉述】。
- 推翻 ETH 不等於 P=NP：次指數仍然可以是超多項式。Aaronson 11/27 原文：他對 P≠NP 的信心「remain at 96%」，並寫「P ≠ NP is necessary for secure cryptography based on hard problems, but it's not sufficient.」（P≠NP 是建立在困難問題上的密碼學安全的必要條件，但不是充分條件）【原文，[Shtetl-Optimized ?p=10387](https://scottaaronson.blog/?p=10387)】。
- 網文推論的三個錯：(1) 就算 P=NP，多項式也可能是天文數字；(2) 後量子密碼一樣靠計算困難假設，P=NP 若成立且有實用演算法，格密碼、雜湊、對稱加密一樣不保險，「改用後量子」是防量子電腦，不是防 P=NP；(3) RSA 本來就不靠 ETH 保護，現行最佳分解法 GNFS 本來就是次指數時間，所以推翻 ETH 對 RSA 沒有新的直接影響（第 3 點是依 GNFS 複雜度的推論）。
- ETH 推翻對密碼學的實際影響：CIRG 註 1 提到，已有人用 OpenAI 的 ETH 推翻得到對結構化格的「classical, slightly subexponential-time attacks」（古典、略為次指數的攻擊），並強調跟 Anthropic 的量子結果是兩回事【原文】。Anthropic 論文 1 第 12 節列了 2026 年幾篇 ePrint，對 LWE／Module-LWE 給出 2^O(dn/log log n) 的古典演算法【原文】；這種「只比指數少一個 log log n」的改進，在 n=256～1024 時 log log n 只有 3 左右，目前沒有看到任何標準因此改參數（推論）。TechCrunch 報導，OpenAI 的 Dan Roberts 說他們檢查過，有合理信心不構成任何密碼破解【轉述】。

**「RSA-2048 要被攻破」→ 沒有證據。**
- 公開紀錄是 896 位元。Aaronson 11/27 原文說他有「specific information」實驗室將發表「a major breakthrough in theoretical cryptanalysis」，且「will not lead to imminent danger」【原文】；11/30 揭曉就是格密碼論文，跟 RSA 無關。RSA-2048 的說法在他留言區被提到是 Musk 轉推放大，Aaronson 沒有背書【原文，留言區】。
- 投稿裡 kaepora（應是應用密碼學者 Nadim Kobeissi 的帳號）推文說「跟 RSA 無關、24 小時內會說明」：推文本身未能打開（X 需登入），但事後結果與這個說法一致。

**「AI 證明了黎曼猜想」→ 有這件事，而且目前沒被收回。**（Clarence 原本懷疑「可能被收回」，查證結果相反）
- 2026-11-20，Levent Alpöge（多家報導稱其為 Anthropic 研究員）公開以 Claude 協助完成的黎曼猜想證明，形式化為約 1,700 萬行 Lean 程式【轉述，[Aaronson 11/20](https://scottaaronson.blog/?p=10344)】。
- 2026-11-21，Lean FRO 與 Mathlib Initiative 聯合聲明原文：「We hereby certify that both the statement and the proof of the Riemann Hypothesis are correct.」（我們在此認證黎曼猜想的陳述與證明皆正確）【原文，[Lean 社群部落格](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/)】。認證範圍是「形式陳述與機器檢查」，數學界的人工理解與同儕審查還在後面。
- 可能的混淆來源：同一天另有一份人類寫的、約 940 頁的廣義黎曼猜想草稿，Aaronson 留言區有人指出它未完成、有錯誤【轉述，留言區】。「被收回」的印象，有可能是把這兩件事混在一起（推論）。
- 跟密碼學的關係：黎曼猜想被證明，不會讓 RSA 變弱。一些演算法的分析本來就「假設 GRH 成立」，證明後只是把假設變成定理（推論，報告裡一句帶過即可）。

### 兩種風險差在哪：TWCA 序號 vs AI 破解數學

- **TWCA 發生了什麼**：國際規範（CA/Browser Forum 基準要求）自 2016-09-30 起要求憑證序號至少含 64 位元的密碼學安全亂數。TWCA 的 CA 憑證序號沿用 2011 年的舊格式，只有約 24 位元隨機；訂戶憑證的程式把 64 位元亂數當成有號整數再取絕對值，最高位元被固定成 0，實際只有 63 位元，這個問題從 2014 年就存在【原文，Bugzilla 2087236 TWCA 事件報告】。
- **媒體常寫成「全部只有 24 位元」不精確**：Bugzilla 的表格顯示，24 位元是 16 張 CA 憑證的問題；政府 9,772 張、金融業 4,190 筆這些網站憑證屬於訂戶憑證，問題是「63 位元，少 1 位元」（依 Bugzilla 分類的推論；媒體未區分）。
- **為什麼要亂數序號**：2008 年研究者利用可預測的序號，加上 MD5 雜湊碰撞，偽造出一張被瀏覽器信任的 CA 憑證；序號亂數是讓攻擊者無法事先預測要簽的內容【轉述，背景知識，未開原論文】。現在憑證用 SHA-256 簽，這類攻擊在實務上不可行，TWCA 也說「並非因網站遭受入侵或憑證私鑰外洩所引發」【原文，[自由時報 2026-11-03](https://ec.ltn.com.tw/article/breakingnews/5627399)】。
- **為什麼還是要全面換**：規則就是規則。不合規的憑證必須在期限內撤銷（基準要求的撤銷期限【轉述】），所以 TWCA 在 11/5 撤銷 51,245 張訂戶憑證【原文，Bugzilla】，政府機關、銀行連夜換證，部分手機銀行 App 要更新才能登入【轉述，見台灣這一格】。
- **對照**：TWCA 是「數學沒事、流程出包、代價是營運中斷」；AI 格密碼論文是「流程沒事、數學有新結果、今天沒有營運影響」。一個會讓你明天更新 App，一個會讓標準制定者未來幾年調整方向。另外，TWCA 曾在 2021-11-02 對外表示序號符合規範、2019 年內部審查也沒發現【原文，Bugzilla】，這比 AI 找數學弱點更接近一般人會遇到的風險形狀。

### FHE 與幣圈角度（只解釋技術，不評論任何代幣）

- FHE（全同態加密：資料加密後還能直接運算）多數方案建立在 LWE、RLWE 或 GLWE 上。Zama 的 TFHE 文件說安全性以 LWE 為基礎，GLWE 參數被當成維度 k·N 的 LWE 來評估，預設參數用 Lattice Estimator 估至少 128 位元【原文，[Zama TFHE-rs 文件](https://docs.zama.org/tfhe-rs/get-started/security-and-cryptography)】；Zama 給 NIST 的文件說公鑰加密用 Ring-LWE 產生 LWE 實例【轉述，intake 已開，本輪未重開】。所以 FHE 確實用到「有結構」的格。
- 但這次的攻擊要大規模量子電腦，古典電腦上沒有變快，今天的 FHE 密文不會因此被解開。
- 論文 1 的 Module-LWE 定理是針對「質數模數 q」並有雜訊比例條件；TFHE 預設 q=2^64 不是質數。論文和 Zama 都沒有討論這次結果套到 FHE 參數的情形（沒找到）。
- 結構上值得講的一點：鏈上公開的 FHE 密文是永久公開的。「先存後解」（現在先收集密文，等以後有能力再解）對它比對一般 TLS 流量更直接，因為不用竊聽，任何人都能下載（推論）。
- 比特幣本身：簽章用 secp256k1 曲線上的 ECDSA／Schnorr，不是格密碼，這篇論文跟它沒有直接關係。Cloudflare 12/1 原文也說，量子電腦更可能先破橢圓曲線和 RSA，而不是格【原文】。

### 比特幣「因為這件事下跌」嗎？（對價格資料）

- CoinGecko 每小時價格：11/3 約 76,700 美元 → 11/24 約 61,200 美元（約 −20%，在 Aaronson 11/25 貼文之前）→ 11/30 20:00 UTC 附近低點約 58,000 美元 → 12/1 12:00 UTC 約 61,200 美元【原文，CoinGecko API，查詢日 12/1】。
- 謠言高峰期間的額外跌幅約 3%～4%，大部分跌幅發生在謠言出現之前。多家財經媒體把 58,000 美元低點連到「AI 破解加密」恐慌【轉述，[Investing.com](https://www.investing.com/news/cryptocurrency-news/bitcoin-rises-above-60k-after-falling-on-anthropic-cryptography-fears-5057485)、[Forbes 11/30](https://www.forbes.com/sites/digital-assets/2026/11/30/anthropics-ai-bombshell-has-already-hit-bitcoin-as-traders-brace-for-2-trillion-crypto-price-crash/)】，這是記者和交易者的解讀，不是因果證據。時間點有重疊，因果無法確認。

### 台灣這一格

- **TWCA 換證**：數發部 10/30 接獲通報後要求 TWCA 2 日內產製新憑證；政府端 962 個機關、9,772 張網站 TLS 憑證，11/6 零時前完成更新【轉述，[iThome](https://www.ithome.com.tw/news/180167)（原頁 403 擋抓取）、自由時報】。金管會說銀行、證券、保險業向 TWCA 申請的相關憑證共 4,190 筆，11/5 下午約 95% 已換完，部分業者刻意排在晚間避開交易時段；手機銀行 App 要同步更新，否則可能無法登入【轉述，[經濟日報](https://money.udn.com/money/story/5648/9853554)、[旺得富](https://wantrich.chinatimes.com/news/20261103900326-420501)】。全部受影響數 52,992 張【原文，Bugzilla】，筆記裡「超過 5 萬張」核對成立。
- **TWCA 後續**：數發部說會委託第三方檢視流程、依約罰款求償【轉述】；到查詢日沒找到結果。Bugzilla 上 TWCA 有幾項改善事項延到 2027-01-31，兩張自簽根憑證的處理還在進行【原文】。
- **金管會**：2026-06-18 發布「金融業後量子密碼遷移參考指引」，短期（2026–2027）建治理、盤點、建立密碼技術清單（CBOM）；中期（2027–2029）試辦驗證；中長期（至 2035）高風險高關鍵系統優先遷移；性質是「參考」，不是強制【原文，[金管會新聞稿](https://www.fsc.gov.tw/ch/home.jsp?id=2&parentpath=0&mcustomize=news_view.jsp&dataserno=202606180001&dtable=News)】。新聞稿也提到 PQC「或混和模式」的導入測試【原文】。
- **數發部**：數產署 2025-04-16 發布台灣首版「後量子密碼遷移指引」（資策會制定），四大程序：量子準備計畫、盤點加密資產、與供應商討論、確認供應鏈準備度【轉述，[科技新報](https://technews.tw/?p=1371820)、[中央社 2025-12-30](https://www.cna.com.tw/news/afe/202512300350.aspx)】。是否有 2026 年改版，沒找到。
- **還在用 RSA-1024 的台灣系統**：沒找到公開盤點。查過金管會、數發部新聞稿與中文媒體報導。
- **你明天會遇到的場景**：用 Chrome 或手機 App 連上走 Cloudflare 的網站時，金鑰交換很可能已經是「傳統橢圓曲線＋ML-KEM」的混合模式（Cloudflare 說 73% 人類流量已是後量子加密）。混合的意思是兩把鎖都要開才進得去，就算格密碼未來出問題，傳統那把還在；反過來，量子電腦破了傳統那把，格密碼那把還在【混合機制屬背景知識，Cloudflare 12/1 文中未談，【轉述】】。

## 大家怎麼說（溫度計）

1. **「AI 已經破解 RSA-2048，銀行和比特幣都不安全了」**（X 上 11/27 前後流傳，Aaronson 留言區有人指出 Musk 轉推放大，[?p=10387](https://scottaaronson.blog/?p=10387)，2026-11-27）
   - 對：AI 確實讓分解變便宜，RSA-1024 已經不該再用（Weis 原文）。
   - 不對：公開紀錄 896 位元；11/30 公開的成果是格密碼、量子、漸近，跟 RSA 無關。

2. **「OpenAI 和 Anthropic 證明了 P=NP，最好改用後量子密碼」**（Clarence 11/30 轉貼的中文網文，出處未記）
   - 對：兩家實驗室 10/26 確實各自宣稱一個複雜度理論的重大結果（推翻 ETH）。
   - 不對：推翻 ETH 不等於 P=NP；就算 P=NP，後量子密碼也一樣不保險，「改後量子」是防量子電腦的。

3. **「A complete NOTHINGBURGER that scared a bunch of people for no reason」**（完全是一場空，白白嚇壞一堆人）——Helius 執行長 Mert Mumtaz，X，11/30（轉引自 The Block）
   - 對：對今天部署的系統、對比特幣都沒有實際影響，CIRG 和 Cloudflare 都這樣說。
   - 不對：「什麼都沒有」說過頭了。Aaronson 11/30 原文：「RingLWE and ModuleLWE can no longer be considered quantumly hard in an asymptotic sense」（Ring-LWE 與 Module-LWE 在漸近意義下不能再被視為量子困難），他也說自己「deeply uncomfortable with any cryptosystem whose security rests only on constant factors」（對任何只靠常數因子撐住安全性的系統深感不安）【原文，[?p=10405](https://scottaaronson.blog/?p=10405)】。

4. **「Anthropic 用尚未公開的模型破了格密碼，一度導致比特幣下跌」**（12/1 中文社群轉述，Clarence 投稿）
   - 對：論文確實由內部研究用 Claude 模型發現（README 原文）。
   - 不對：「破了」不成立，論文自己說對 ML-KEM／ML-DSA 不實用；比特幣下跌大部分發生在謠言之前（見上）。

## 反方

- **反方一：這次是「警報」，不是「提醒」。** Aaronson 11/30 認為 Ring-LWE、Module-LWE 在漸近意義下已不能被當成量子困難，安全性只剩常數因子在撐，而「astronomical constants can be and often are astronomically improved」（天文數字的常數可以、也常常被天文級地改進）【原文】。Ethereum 研究者 Justin Drake 說常數「impractical, even galactic」，但「history points to large constants melting」（歷史顯示大常數會融化）【轉述，The Block】。CIRG 自己也寫「It is reasonable to expect that the attack will be improved in the near future」（合理預期攻擊會在近期被改進）【原文】。
  - 對結論的影響：不改變「今天沒有實際威脅」，但改變「長期該怎麼準備」。這就是 CIRG 要大家選最高安全等級、混合不同數學基礎、做可替換設計，並要求 NIST 多標準化不同設計的原因。NIST 已選 HQC（非格的編碼密碼）作為 ML-KEM 的備援，FIPS 還在撰寫中【原文，NIST IR 8547】。Vitalik Buterin 也說需要「alternative programmable-cryptography-friendly primitives」作為備援【轉述，The Block】。
- **反方二：那乾脆暫停遷移，等格密碼塵埃落定？** CIRG 明確反對：「delaying the transition would prolong reliance on existing systems that can be broken with far fewer quantum resources than this new attack requires」（拖延遷移只會延長對現有系統的依賴，而那些系統被破所需的量子資源比這個新攻擊少得多）【原文】。Cloudflare 同樣說量子電腦更可能先破橢圓曲線和 RSA【原文】。
  - 對結論的影響：支持主軸，遷移照常。
- **反方三：AI 對密碼學的威脅被低估，因為實驗室不公開。** Aaronson 10/7 寫 AI 公司「have now started, gingerly and discreetly, investigating whether their latest internal models can break」（已開始小心、低調地測試最新內部模型能不能破密碼），並指出 OpenAI 的 376 篇數學成果清單裡「conspicuous by its absence」（明顯缺少）密碼學【原文，[?p=10169](https://scottaaronson.blog/?p=10169)；intake 寫的「722 篇」與原文不符，原文是 376】。11/30 他也說聽到「實驗室握有 Factoring in P」的大量傳聞，但「chain of custody I can't trace」（來源鏈追不到）【原文】。
  - 對結論的影響：無法證偽，但目前所有被公開的成果都附「對現行系統不實用」的評估，而且有 Lean 證明可以檢查。這條要在報告裡標成「不知道的事」，不是結論。

## 專節：先公開，還是先修？（用這次揭露流程當案例）

**時間線（建議畫成甘特圖）**
- 11/16：Anthropic 把結果私下分享給後來組成 CIRG 的幾位密碼學家【原文，CIRG】。同日起 MIT 有閉門的格密碼研討會，議程中原本的「Understanding the Anthropic results」後來改成「Discussion」【轉述，intake 12/1 核對官網，本輪搜尋找不到該頁】。
- 11/20～29：消息在研究圈與社群擴散；加密貨幣公司執行長 Charles Hoskinson 在 X 貼出論文標題的雜湊值當「承諾」，之後被人用 AI 反推出標題【轉述，Aaronson 11/30】；Aaronson 11/25、11/27 連續發文；RSA-2048 謠言；比特幣在 11/30 晚間（UTC）到低點。
- 11/30：CIRG 發表初步評估；Anthropic 公開 541 頁論文與 Lean 證明。
- 12/1：Cloudflare 發文。

**兩派說法**
- Aaronson：要嘛「publicly disclose all details of a breakthrough right away」（立刻公開所有細節），要嘛在嚴格保密下只找「at most three」（最多三位）外部專家；最糟的是讓它在整個研究圈變成「an open secret ... for weeks」（好幾週的公開祕密）【原文，?p=10405】。
- Kobeissi：「Why was it up to random folks like me to post assurance that cryptocurrencies, for example, weren't affected?」（為什麼要靠我這種路人出來保證加密貨幣沒受影響？）【轉述，The Block】
- CIRG：歡迎前沿實驗室做這類研究並負責任揭露，並要求實驗室公開「what they tried, which systems resisted attack, and how much effort they devoted to each」（試了什麼、哪些系統撐住了、各花了多少力氣）【原文】。
- 對照 7 月 HAWK：作者 6 月先收到攻擊，公開時同步發到 NIST 郵件論壇，事先也給美國政府和業界夥伴看過【原文，Anthropic 7/28】。那次沒有引發市場恐慌。

**分析（推論，標明）**
- 軟體漏洞的「先私下通報」有意義，是因為有東西可以修補：廠商出更新，然後公開。數學結果沒有「修補」可言，對策是換參數或換演算法，要花好幾年，而且結果本身不能被「撤回」。所以私下期間能做的主要是請專家評估、準備對外說法，代價是資訊不對稱，讓謠言填補空白。
- 這次私下期間約兩週（11/16 → 11/30）。期間真正造成損害的是「沒人能確認的傳聞」，不是數學內容本身。報告可以拿這點跟 TWCA 對比：TWCA 的事從通報到撤銷不到一週，因為有明確規則規定期限；AI 實驗室的數學發現目前沒有這種規則。

## 一年後可以對帳的點

| 要對的東西 | 現在的值／說法 | 來源 | 對帳日 |
|---|---|---|---|
| 公開最大 RSA 分解紀錄 | RSA-896（896 位元，2026-09-19）；RSA-1024 未破 | Weis 原文；Wikipedia | 2027-11-30 |
| Anthropic 格攻擊有沒有被改進到威脅 ML-KEM-512 實際參數 | 成本遠超過 2^1000 次量子運算；CIRG 預期會被改進 | CIRG 11/30 | 2027-11-30 |
| NIST 有沒有因此調整 ML-KEM／ML-DSA 建議或加速 HQC | HQC 的 FIPS 撰寫中；2030 deprecate、2035 disallow | NIST IR 8547 | 2027-11-30 |
| Cloudflare 後量子加密的人類流量比例 | 73% | Cloudflare 12/1 | 2027-12-01 |
| 推翻 ETH 的兩篇論文獨立審查結論 | 審查中，未有定論 | Let's Data Science、TechCrunch（轉述） | 2027-10-26 |
| AI 黎曼猜想證明：人工同儕審查、期刊接受或被指出錯誤 | 11/21 Lean 社群認證形式證明；人工審查未完 | Lean FRO／Mathlib 聲明 | 2027-11-30 |
| TWCA 第三方檢測結果、罰款求償 | 數發部說會做；查詢日無結果；Bugzilla 改善事項延到 2027-01-31 | 轉述；Bugzilla 2087236 | 2027-11-30 |
| 金管會 PQC 指引短期階段（2026–2027）：金融業是否完成 CBOM 盤點、有無彙總公布 | 指引是參考性質 | 金管會 2026-06-18 新聞稿 | 2027-12-31 |
| 前沿實驗室有沒有照 CIRG 要求公開「試了什麼、哪些撐住了」 | 目前只有 Anthropic 7 月與 11 月兩次 | CIRG；Anthropic | 2027-11-30 |
| Aaronson 聽到的「Factoring in P」傳聞有沒有公開成果或被否認 | 只有傳聞，來源鏈追不到 | Aaronson 11/30 | 2027-11-30 |

（這一節的每一列，跑完會寫回 `questions.md` 的對帳簿。）

## 鉤子和標題方向

1. **一個具體畫面**：11/5 晚上，台灣好幾家銀行刻意把換憑證排在收盤之後，因為一個亂數少了 1 位元（63 vs 64）。同一個月，網路上在傳 AI 破解了 RSA-2048。真正讓你更新 App 的是前者。成立原因：Bugzilla 和金管會數字都是一手或可追到一手。
2. **流行說法對上資料**：「AI 已經破解加密」逐項核對：RSA 只到 896 位元；格密碼的攻擊是量子、漸近、成本超過 2^1000；P=NP 其實是 ETH；黎曼猜想反而是真的。成立原因：四個說法都有原文可對，結論各不相同，不是一律「假新聞」。
3. **聽眾自己的處境**：你的網銀連線今天上的是兩把鎖（混合金鑰交換），所以一把出問題你不用慌；你該在意的是你的銀行有沒有在 2035 年前換鎖，而金管會的指引目前只是參考。成立原因：Cloudflare 73%、金管會指引原文。
4. **一年後對帳（下一集用）**：2026 年 9 月大家說 RSA-1024 快了；一年後看紀錄到幾位元、CIRG 預期的「攻擊改進」有沒有發生。

標題方向：〈AI 破解密碼了嗎？真正讓你換證的是少掉的 1 個位元〉／〈銀河級的攻擊：AI 找到格密碼的裂縫，為什麼專家說換鎖照常〉

## 跟已做內容怎麼區隔

查了哪裡：`research/questions.md`（Q36、Q49 列）、`runs/2026-W49/api/` 檔案清單、imitator zkp-report 全文（prompt 內附），查詢日 2026-12-01。

- **imitator:zkp-report〈我不告訴你，但你會相信〉＋ podcast EP27（2026-11-15 上線；影片 EP27 B 版 12/5 起排程）**：已講零知識、雜湊、Schnorr／ed25519 簽章、Groth16、STARK。本篇不重講，只引用兩點並附連結 https://imitator.ai-apps.work/r/zkp-report ：(1) EP27 表格把 STARK 標為「後量子：是（僅依賴雜湊）」，可以接「後量子不只格一條路」這條線，對應 CIRG 要求多元標準化；(2) EP27 說 ed25519、比特幣 Taproot 都是 Schnorr 這一支，本篇補一句：這些都是橢圓曲線，是量子電腦最先威脅的對象，跟這次的格密碼論文無關。
- **Q36（實驗室內部模型比公開的強多少）**：本篇只引用「論文由內部研究用 Claude 模型發現」「Aaronson 說實驗室低調測試」這兩點，不重講內部模型落差和 METR 評估。
- **Q49（OTP、盜轉、銀行賠不賠）**：那是帳戶驗證和詐騙那一側；本篇是密碼學和憑證這一側。TWCA 換證造成手機銀行 App 要更新，可以一句話連到 Q49。
- imitator 與題庫沒有其他同題（intake 11/30 已查）。

## 還沒查到的

1. **Anthropic 在 X 的原始貼文全文**：只看到 The Block 引用。重要性：「limited signal」那句是 Anthropic 自己對長期風險的定調。去哪找：x.com/AnthropicAI/status/2127538548119339339（需登入）或存檔服務。
2. **MIT 研討會議程改名的 commit（fc671dd0）與官網現況**：intake 說 12/1 早上官網已核，本輪搜尋找不到該頁，GitHub commit 擋抓取。重要性：「先公開還是先修」那節的時間線。去哪找：研討會官網、GitHub 用登入的 `gh api`。
3. **kaepora 推文原文**：X 需登入。重要性：謠言時間線上「否認跟 RSA 有關」的那一點。
4. **Vaikuntanathan「有些被誇大、有些完全錯誤」、Weis 澄清 CIRG 與 Anthropic 無隸屬**：沒找到原文。CIRG 官網只寫成員以個人身分參與，成員名單裡沒有 Anthropic 所屬者【原文，cirg.org】，可以先用這句代替。
5. **RSA-270（Cognition，2026-11-12）的一手來源和算力**：只有 Wikipedia 轉述（出處是 Mersenne 論壇貼文）。重要性：題庫寫「一年內連破三次」，第三次就是這筆。去哪找：mersenneforum.org。
6. **Cognition〈Factoring RSA-260〉原文**：數字來自 Wikipedia 和二手報導，「RSA-2048 是 910 億倍」也是轉述。去哪找：cognition.com 部落格。
7. **ETH 兩篇論文原文、Brockman 貼文、審稿人「不應視為背書」原話**：TechCrunch 這次打開的內文沒有這些句子。去哪找：OpenAI、Anthropic 官網與 arXiv；獨立審查的公告。
8. **ETH 推翻後的古典格攻擊 ePrint（2026/2420、2426、2261 等）具體參數影響**：只從論文 1 的參考文獻看到。重要性：判斷「推翻 ETH 對密碼學的實際影響」。去哪找：IACR ePrint 原文、Lattice Estimator 有沒有更新。
9. **台灣還在用 RSA-1024 的系統**：沒有公開盤點。去哪找：金管會 CBOM 盤點結果（指引短期階段）、資安院年報、SSL Labs／Censys 類掃描。
10. **台灣政府端（非金融）的後量子時程**：只找到數發部 2025 年指引，沒有行政院層級的期限。去哪找：資安署、行政院資安處、國科會。
11. **TWCA 序號問題之外，「被利用」的可能性有沒有第三方評估**：目前只有 TWCA 自己說未發現利用。去哪找：數發部第三方檢測結果。
12. **FHE 參數在這次量子攻擊下的漸近影響**：Zama、Lattice Estimator 都沒有回應（沒找到）。
13. **Chrome 預設採用 ML-KEM 混合金鑰交換的版本與比例**：Google 2024-09-13 的部落格頁面內文沒抓到。去哪找：security.googleblog.com、chromestatus.com。
14. **CA/B Forum 撤銷期限條文原文**：本稿只轉述。去哪找：cabforum.org Baseline Requirements 第 4.9.1 節、第 7.1 節。

## 自我檢查

- [x] 一個 A 級可核對數字：TWCA 52,992 張（Bugzilla）；ML-KEM-512 對應格的秩 > 2^10400（論文 1）；NIST 2030／2035（IR 8547）；Weis 30 GPU 年
- [x] 一個有份量的反方：Aaronson（漸近意義下已不困難、只靠常數撐）、CIRG 自己預期攻擊會被改進、Drake「大常數會融化」
- [x] 台灣／聽眾連結：TWCA 換證、金融業 4,190 筆、手機銀行 App 要更新、金管會 PQC 指引、混合金鑰交換
- [x] 一年後對帳點：10 列，對帳日 2027-10-26 到 2027-12-31
- [x] 三個數字重新核對過：(1) ML-KEM-512 的 2^10400，重新 grep 論文 1 第 49 頁與第 12.5 節，兩處一致；(2) NIST「deprecated after 2030／disallowed after 2035」，重新在 IR 8547 PDF 文字檔核對第 13 頁與表格；(3) Weis RSA-896「約 30 GPU 年、最多 2,048 GPU、約 10 天」，saweis.net 原文與 Wikipedia 引文一致
- [x] 禁用詞檢查過：全文無「不只是…更是…」「讓我們一起」「在這個快速變化的時代」「值得注意的是」「總的來說」「顛覆」「革命性」「炸裂」、驚嘆號、表情符號
- [x] C 級來源只出現在「大家怎麼說」：X 貼文（Mumtaz、Musk 轉推、Hoskinson 雜湊、kaepora）只用在溫度計與揭露時間線的事件描述；Hoskinson 雜湊一事取自 Aaronson 原文的敘述，不當事實依據；比特幣價格用 CoinGecko 數據，媒體解讀標轉述

---

## 附錄：完整數據

| 項目 | 數字 | 期間 | 來源 | 驗證 |
|---|---|---|---|---|
| Anthropic 四篇論文頁數 | 283＋114＋95＋49＝541 頁 | 2026-11 | 本地 PDF（pdfinfo） | 【原文】 |
| Lean 形式化 | 主定理 132 條、中間結果 190 條、機器定義相關 63 條；建置約 1 小時（12 核、12 GB） | 2026-11 | README | 【原文】 |
| 論文 1 Lean 定理的時間界 | 2^(c·rank^8·(log₂ n)^2) | 2026-11 | README | 【原文】 |
| CIRG 註 1 的時間界 | n^(poly(k)·log n)，固定 k 時 n^O(log n) | 2026-11-30 | CIRG | 【原文】 |
| CIRG 成員 | 21 位（含 Boneh、Green、Heninger、Peikert、Vaikuntanathan、Williams 等），個人身分參與 | 2026-12-01 | cirg.org | 【原文】 |
| 論文 1 列出的 2026 年古典次指數 LWE 演算法 | 2^O(dn/log log n) | 2026 | 論文 1 第 12 節 | 【原文】 |
| HAWK-256 預期攻擊成本 | 約 2^64 → 約 2^38；約 60 小時、API 成本約 10 萬美元 | 2026-07 | Anthropic 7/28 | 【原文】 |
| 7 輪 AES-128 攻擊 | 比既有最佳快 200～800 倍；仍需約 2^89 運算、約 2^105 選擇明文（Green） | 2026-07 | Anthropic 7/28；Green 7/29 | 【原文】 |
| RSA-250 | 829 位元，2020-02，約 2,700 CPU 核心年 | 2020 | Wikipedia | 【轉述】 |
| RSA-260 | 862 位元，2026-09-03，約 4,900 GPU 天、約 40 萬美元 | 2026-09 | Wikipedia、ctol.digital | 【轉述】 |
| RSA-896 | 896 位元，2026-09-19，≤2,048 GPU（256 個 8×H100 節點）、10.07 天、約 30 GPU 年、篩選期 177,929 GPU 小時 | 2026-09 | Weis | 【原文】 |
| RSA-270 | 895 位元，2026-11-12，Cognition | 2026-11 | Wikipedia | 【轉述】 |
| RSA-1024 估計成本 | 約 3,000 萬～3,230 萬美元 GPU 時間 | 2026-09 | ctol.digital | 【轉述】 |
| TWCA CA 憑證 | 16 張（如期撤銷 12、先前撤銷 2、自簽根 2 無法撤銷）；約 24 位元隨機；不合規期間 2018-10-12 起 | 2026-11-12 | Bugzilla 2087236 | 【原文】 |
| TWCA 訂戶憑證 | OV 48,524、EV 320、S/MIME 4,110，合計 52,954；如期撤銷 51,245；63 位元；不合規期間 2016-09-30 起 | 2026-11-12 | Bugzilla 2087236 | 【原文】 |
| TWCA OCSP 憑證 | 22 張 | 2026-11-12 | Bugzilla 2087236 | 【原文】 |
| 政府端 | 962 機關、9,772 張 TLS 憑證，11/6 零時前 | 2026-11 | iThome、自由時報 | 【轉述】 |
| 金融業 | 4,190 筆，11/5 14:30 約 95% 完成 | 2026-11-05 | 經濟日報、旺得富 | 【轉述】 |
| Cloudflare 後量子人類流量 | 73% | 2026-12-01 | Cloudflare | 【原文】 |
| Cloudflare 早期數字 | 2025-10 約一半；2026-02 超過 60%；2026-04 超過三分之二（定義不同：人類流量／瀏覽器流量） | 2025–2026 | encryptionconsulting.com 等 | 【轉述】 |
| NIST 期限 | 2030 後 deprecated、2035 後 disallowed；聯邦高敏感系統金鑰交換 2030-12-31、簽章 2031-12-31；TLS 1.3 支援 2030-01-02 前 | 2026-10 | NIST IR 8547 | 【原文】 |
| 金管會指引 | 2026-06-18；短期 2026–2027、中期 2027–2029、中長期至 2035 | 2026-06 | 金管會新聞稿 | 【原文】 |
| 比特幣價格（CoinGecko） | 11/3 約 76,700；11/24 約 61,200；11/30 20:00 UTC 約 58,000；12/1 12:00 UTC 約 61,200（美元） | 2026-11～12 | CoinGecko API | 【原文】 |
| Aaronson P≠NP 信心 | 96% | 2026-11-27 | Shtetl-Optimized | 【原文】 |

## 延伸閱讀

- 本頻道：〈我不告訴你，但你會相信 — 零知識證明講義〉https://imitator.ai-apps.work/r/zkp-report ；podcast EP27（2026-11-15）
- Anthropic 四篇論文與 Lean 證明：https://github.com/anthropics/formal-math/tree/lattice-papers/lattices
- CIRG 初步評估：https://cirg.org/statements/1/
- Cloudflare〈Post-quantum cryptography is still safe〉：https://blog.cloudflare.com/pq-is-still-safe/
- Aaronson〈Now It Can Be Told〉：https://scottaaronson.blog/?p=10405
- Weis〈RSA-896〉：https://saweis.net/posts/rsa-896.html
- Mozilla Bugzilla 2087236（TWCA）：https://bugzilla.mozilla.org/show_bug.cgi?id=2087236
- NIST IR 8547：https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf

---

## 12/1 補查

查詢日 2026-12-01。【原文】＝打開一手頁面核對；【轉述】＝只看到搜尋摘要或二手。

**核到的**

- **政府端 TWCA 換證**【原文】數發部 2026-11-02 新聞稿：10/30 接獲通報、要求兩日內產製新憑證；962 個政府機關、9,772 張網站憑證；TWCA 11/1 重新產製完成；11/2 晚間 926 張已更新；11/6 前沒換會跳安全警示；「目前並未造成具體資安危害」；已委託獨立第三方檢測，並「依約罰款及求償」。新聞稿寫「實際隨機亂數僅 24 bits」，依 Bugzilla 這是 CA 憑證的格式，訂戶憑證是 63 位元。https://moda.gov.tw/press/press-releases/21226 （CIO Taiwan 11/3 同內容 https://www.cio.com.tw/121917/ ；iThome 仍 403）
- **CA/B Forum 撤銷期限**【原文】TLS BR v2.3.1：序號至少 64 位元 CSPRNG 輸出（7.1.2）；訂戶憑證「不是依本要求簽發」→ 5 天內撤銷（4.9.1.1 第 12 款）；中繼 CA 憑證 7 天內（4.9.1.2 第 5 款）。https://github.com/cabforum/servercert/blob/main/docs/BR.md
- **TWCA 精確時間**【原文】Bugzilla 第 6、11 則：通報 10-29 19:31 UTC；CA 憑證撤銷 11-05 17:00 UTC，期限 11-05 19:31 UTC；訂戶憑證撤銷 11-05 17:36 UTC；訂戶 63 位元問題 11-02 00:16 UTC 確認；期限時有些手動管理憑證的訂戶沒換完、隔天網站跳警告。https://bugzilla.mozilla.org/show_bug.cgi?id=2087236
- **Chrome ML-KEM**【原文】chromestatus：Chrome 124 桌面預設開啟 X25519Kyber768；企業關閉政策到 145 版，147 版移除。Google 安全部落格 2024-09-13：Chrome 131 改 ML-KEM，代碼 0x6399→0x11EC。Chrome 124 穩定版 2024-04-16、131 為 2024-11-12（版本說明）。https://chromestatus.com/feature/5257822742249472 、https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html
- **Cloudflare 歷史數字**【原文】2024-03-05 約 1.8%（TLS 1.3 連線，Chrome 只開 10% 用戶）；2024-12-09 13.0%（TLS 1.3）；2025 年初 29%、2025-12 初 52%（2025 回顧）；2025-10 最後一週過半；2026-04-07 超過 65%；2026-12-01 73%。iOS 26 推出 4 天內 iOS 從不到 2% 升到 11%。分母不完全一樣。blog.cloudflare.com/pq-2024 、/radar-2024-year-in-review 、/pq-2025 、/radar-2025-year-in-review 、/post-quantum-roadmap
- **台灣政府後量子時程**【原文】資安署資通安全網路月報 115 年 7 月：規劃年底前發布《政府機關後量子密碼遷移政策》與實務參考手冊；12/1 搜尋沒找到已發布版本。https://moda.gov.tw/ACS/press/report/20430
- **Cognition〈Factoring RSA-260〉**【原文】2026-09-09，Eric Lu：4,900 GPU 天（多項式選擇 643＋篩選 3,813＋線性代數 467）＝13.5 GPU 年、約 40 萬美元；RSA-1024 是 78 倍、約 3,000 萬美元；RSA-2048「約比 RSA-1024 難十億倍」。原文沒有「910 億倍」。https://cognition.com/blog/factoring-rsa-260

**還沒查到的**

- RSA-270 一手來源：Cognition 部落格沒有對應文章（factoring-rsa-270 回 404），論壇原帖沒找到。
- 台灣還在用 RSA-1024 的系統：沒有公開盤點或掃描統計。
- FHE 參數影響：只有 Peikert 在 X 說攻擊適用 ML-KEM、ML-DSA「（以及 FHE）」【轉述，搜尋摘要】，沒有量化估計。
- TWCA 第三方檢測、罰款結果：沒有公開資料。
- 金融業 4,190 筆：仍只有經濟日報、旺得富，金管會新聞稿沒找到。
- Chrome 自己的後量子連線比例：Google 沒公布。
- 清單上其他項（Anthropic X 貼文、MIT 議程、kaepora、Vaikuntanathan／Weis 原話、ETH 原文、古典格攻擊 ePrint）這輪沒有查。
