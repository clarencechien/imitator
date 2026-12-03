# 2026-11-30 AI 會破解密碼學嗎？SSL/TLS、RSA-896、TWCA 序號事件（Clarence 投稿 → Q71）

## Clarence 的話
「autoresearch 發展如何」，附上他的整理筆記（全文在下方，當未核底稿）。

## 11/30 查證結果
- **Aaronson 的說法：日期不對。** 筆記寫「11 月下旬」。搜尋顯示核心說法是 2026-10-07：AI 公司「低調地開始測試」新內部模型能不能破密碼學（來源匿名）。另一個論點是 OpenAI 那批 722 篇 AI 數學稿件裡「明顯沒有密碼學」。11/8 他另有一篇〈Aaronson-Ambainis Conjecture proved! (By AI, of course)〉。11 月下旬有沒有新一波報導，以及 Nature、Guardian 有沒有報，都【未核】。要回 Shtetl-Optimized 原文。二手來源：[explainx](https://explainx.ai/blog/ai-labs-probing-cryptography-break-aaronson-drake-buterin-claimed-vs-verified-2026)、[Defense One 2026-10](https://www.defenseone.com/technology/2026/10/add-post-ai-encryption-your-do-list/416722/)。
- **RSA-896：已核（二手）。** 2026-09-19，Anthropic 的 Steve Weis 用 Claude 把 CADO-NFS 移植到 GPU，最多 2,048 張 GPU 跑約 10 天。算力各家寫法不一（約 30 GPU-年 vs 約 4,900 GPU-天）。前一個紀錄是 9/3 Cognition 的 Eric Lu 用 Devin 分解 RSA-260（862 bits）；2020 年的紀錄是 RSA-250（829 bits）。Weis 的說法：RSA-2048 不受影響，RSA-1024 已在大型 GPU 機房的能力範圍內。要找 Weis 原文。來源：[postquantum.com](https://postquantum.com/security-pqc/rsa-896-factored-claude-gpus/)、[OfficeChai](https://officechai.com/ai/claude-helped-factor-rsa-896-a-270-digit-encryption-challenge-says-anthropic-engineer/)。
- **TWCA：大致已核。** 10/30 國際社群通報；序號設計 128 bits，實際只有首尾各 12 bits 隨機，共 24 bits，低於 64 bits 要求。政府端 962 個機關、9,772 張 TLS 憑證，11/6 前換證。數發部委託第三方檢測，並表示會依約罰款求償。TWCA 說不是入侵或私鑰外洩。來源：[iThome](https://www.ithome.com.tw/news/180167)、[自由時報](https://ec.ltn.com.tw/article/breakingnews/5627399)。「整體超過 5 萬張」【未核】。Bugzilla 編號 iThome 寫 2087236，要對原頁面。
- **筆記裡「有人宣稱證明黎曼猜想」【未核】**，很可能是誤傳，研究時要查，不能直接寫。

## 研究方向
1. 現在 AI 到底推進到哪：分解紀錄的時間線（RSA-250 → 260 → 896），算力和成本換算；RSA-1024 還有誰在用（台灣也要查）。
2. 謠言 vs 證據：Aaronson、其他研究者、實驗室的公開回應；「實驗室不公開密碼學結果」這件事和 Q36（內部模型）的關聯。
3. 真正會出事的地方：實作和管理漏洞（TWCA、過去的 Debian OpenSSL、ROCA 等），AI 讓找漏洞變快。
4. 後量子遷移進度：NIST FIPS 203/204/205、Chrome 和 Cloudflare 的混合金鑰交換比例、台灣政府和銀行的時程。
5. 一般人要不要擔心：「現在先存、以後再解」（harvest now, decrypt later）對誰有意義。

## 重疊
- 題庫、研究資料夾和 imitator 都沒有同題。Q36（實驗室內部模型）只引用，不重講；Q49（OTP、盜轉）是帳戶這一側，這題是密碼學與憑證這一側。

## Clarence 的筆記原文（未核底稿）
# AI 與密碼學／SSL/TLS 憑證討論整理

**整理日期**：2026-11-30  
**討論重點**：AI 是否能破解憑證與密碼學、近期新聞謠言、以及目前真實的風險（以台灣 TWCA 事件為例）

---

## 1. AI 能破解 SSL/TLS 憑證嗎？

### 結論
**目前還不能。** 沒有公開證據顯示 AI 能破解實際部署的 RSA-2048、常用橢圓曲線（ECDSA、X25519）或讓現代 TLS 失效。

### 目前實際情況
- 公開分解紀錄停留在約 **896 位元**（RSA-896），使用既有的數域篩法（GNFS）+ AI 協助工程（把工具移植到 GPU）。
- 離實際常用的 **RSA-2048** 還有極大差距。
- TLS 1.3 大多採用臨時金鑰交換（forward secrecy），即使偽造憑證簽名也無法直接解密過去的連線。

### 近期謠言（2026 年 11 月下旬）
- 電腦科學家 Scott Aaronson 表示他「幾乎確定」OpenAI、Anthropic 等實驗室手上有未公開的密碼學突破（“bombshells”）。
- 媒體（Nature、The Guardian 等）與社群廣泛報導。
- **但**：沒有實驗室證實、沒有論文、沒有可驗證演示。Aaronson 自己後來澄清細節有限，且他知道的結果「不會對目前部署系統造成立即危險」。

### AI 真正擅長的事
- 找出實作漏洞、產生合成憑證做測試
- 輔助逆向工程（例如繞過 App 的 SSL pinning）
- 加速密碼分析研究（在減弱版演算法上）
- 憑證管理、異常偵測、攻擊自動化

這些與「直接破解大數分解或離散對數」是完全不同的層級。

---

## 2. 最近關於「AI 能破密碼學」的新聞

### 新聞在講什麼
2026 年 11 月 25–29 日有一波消息，核心來自 Scott Aaronson 的部落格發言，被解讀成「AI 可能快要破解 RSA／公鑰密碼」。

### 實際狀況（截至 2026-11-29/30）
| 項目 | 現況 |
|------|------|
| 有新聞與謠言 | 有 |
| AI 已能破 RSA-2048 或常用 TLS | **沒有**公開證據 |
| 公開最大分解紀錄 | RSA-896（約 896 位元） |
| 實驗室官方證實 | 無 |
| 對一般使用者立即影響 | 目前無 |

### 真實進展
- **工程協助**：AI（Claude 等）幫助把既有分解工具移植到 GPU，加速了已知演算法的執行。
- **研究輔助**：在減弱版演算法、較短金鑰、部分後量子候選方案上有進展。
- **數學突破**：AI 協助解決困難數學問題（例如有人宣稱證明黎曼猜想），引發對未來密碼學的擔憂。

業界正加速推廣**後量子密碼（PQC）**，許多服務已開始部署混合模式。真正長期威脅仍是大規模量子電腦（Shor 演算法），而非目前的 AI。

---

## 3. 目前真實風險：實作與管理漏洞  
（以台灣 TWCA 事件為例）

### TWCA（台灣網路認證）2026 年 10–11 月事件
**性質**：規格不合規，**不是**私鑰外洩或 AI 破解密碼學。

#### 問題內容
- 外部研究人員於 2026-10-30 透過 Mozilla Bugzilla 通報。
- TWCA 憑證序號（Serial Number）表面上 128 bits，但真正由密碼學安全亂數產生的部分僅約 **24 bits**。
- 低於 CA/Browser Forum 要求的至少 64 bits CSPRNG 熵。

#### 影響範圍
- 政府機關：約 **962 個機關**、近 **9,772 張**網站 TLS 憑證。
- 金融業：數千張憑證。
- 整體受影響訂戶憑證：後來統計超過 **5 萬張**。
- 必須在 11 月 6 日前緊急換證並撤銷舊憑證，導致大量銀行 App、政府服務出現更新提示或安全警告。

#### 官方說明
- 非駭客入侵造成私鑰外洩。
- 未發現被實際利用的證據。
- 主要是序號產生方式長期未跟上國際規範。

### 與「AI 破解密碼學」的對比

| 類型 | 實際情況 | 代表案例 |
|------|----------|----------|
| **實作／管理漏洞** | 目前最常見、最會出包 | TWCA 序號亂數不足、伺服器設定錯誤、憑證生命週期管理疏失 |
| **AI 直接破解數學** | 目前尚未發生 | 無公開證據能分解 RSA-2048 或破常用橢圓曲線 |

AI 可以加快發現這類問題的速度，但真正讓憑證系統出事的，仍是人為與流程問題。

---

## 總結

1. **AI 目前還不能破解現代 SSL/TLS 與常用公鑰密碼學**。近期新聞多為謠言與推測，沒有實際破解部署中系統的證據。
2. **公開紀錄**僅到約 896 位元的 RSA 挑戰數（使用既有方法 + AI 工程協助）。
3. **目前真實風險**集中在實作細節、合規性與管理疏失，例如台灣 TWCA 的序號亂數不足事件，而非 AI 突破數學難題。
4. 長期需關注的是**後量子密碼遷移**與量子電腦威脅。

**現況**：正常的 HTTPS、銀行轉帳與加密通訊目前仍然安全。未來數學突破可能加速，但截至 2026 年 11 月底尚未發生實質破解。

## Clarence 11/30 加：連結已發佈的零知識報告與影片／podcast
- imitator 報告：https://imitator.ai-apps.work/r/zkp-report〈我不告訴你，但你會相信 — 零知識證明講義〉（線上 200）
- podcast：EP27〈我不告訴你，但你會相信〉，2026-11-15 上線（debugafterdark episodes/ep27-zero-knowledge，report_slug zkp-report）
- 影片版：EP27 B 版在影片排程緩衝裡（12/5 起一天一支），還沒上線；上線後補 YouTube 連結
- 寫法：零知識、雜湊、簽章（ed25519）、Groth16／STARK 這些 EP27 講過的不重講，引用並連結；後量子那段可以接「STARK 只靠雜湊、被認為抗量子」這條線（要回 zkp-report 原文核對它怎麼寫）。

## Clarence 11/30 補充
「猜想可能被收回了 下次要作時再細查」→ 跑的時候查黎曼猜想那則說法：誰宣稱、何時、是否撤回或被反駁；沒有一手來源就只寫成「流傳過、已收回」或不寫。

---
## 11/30 第三份投稿：網傳「OpenAI 和 Anthropic 證明 P=NP」

Clarence 貼的網文：「這幾天網路上瘋傳 OpenAI 跟 Anthropic 已經證明 P=NP 了……如果真的發生了，影響最大的是密碼學，RSA 可能被破解，最好改用後量子密碼學演算法。」他問：「所以是傳這個嗎」

11/30 查證（二手為主，要回兩家原文）：
- 沒有任何一家宣稱證明 P=NP。真正的事件是 2026-10-26 OpenAI、隨後 Anthropic 各自發表：AI 模型**推翻了「指數時間假說」（ETH，1999 年提出）**，兩篇結論和運行時間相同（[TechCrunch 2026-10-27](https://techcrunch.com/2026/10/27/frontier-ai-labs-say-their-models-refuted-the-exponential-time-hypothesis-what-does-that-mean/)）。
- 兩篇論文自己都說這不解決 P vs NP（次指數的界限不能透過 NP 問題之間的歸約傳遞）。Greg Brockman 當晚貼文「p still probably doesn't equal np」。審稿人說參與審稿「不應被當成背書」。
- 9 月就有「Anthropic 解了千禧年難題」的謠言；Aaronson 聽到的傳聞不是 P vs NP。
- 推論：網傳「P=NP」很可能是把「推翻 ETH」傳成「證明 P=NP」。

網文推論本身的問題（報告要寫）：
1. 就算 P=NP，也要看演算法的實際次數；理論上多項式不等於實務上能跑。
2. **後量子密碼（格密碼、雜湊簽章等）同樣建立在計算困難假設上**；若 P=NP 成立且有實用演算法，它們一樣不保險（雜湊函數、對稱加密也受影響）。「改用後量子」是針對量子電腦的對策，不是針對 P=NP。
3. 推翻 ETH 對密碼學的實際影響：要查 ETH 被推翻後，哪些「細粒度複雜度」的安全假設受影響（例如以 SAT 困難度為基礎的構造），RSA／橢圓曲線不直接依賴 ETH。

---
## 11/30 第四份投稿：「RSA-2048 要被攻破」謠言 + kaepora 推文

Clarence 貼的網文：這幾天謠傳 RSA-2048 要被攻破；有密碼學研究者看過相關報告、發推說確實有密碼學相關的重大成果，Anthropic 24 小時內應該會說明，並否認跟 RSA 有關。Clarence：「這個發推文的人我是信任的」。來源推文：https://x.com/kaepora/status/2127356379153211694 （kaepora，推文內容未直接讀到，X 需要登入）。

11/30 查證：
- 截至 11/30 20:15（台北）搜尋不到 Anthropic 的新說明，也沒有搜到這則推文的轉述。
- 背景（已有一手頁面）：2026-07 Anthropic〈Discovering cryptographic weaknesses〉https://www.anthropic.com/news/discovering-cryptographic-weaknesses ——Claude Mythos Preview 找到 HAWK（NIST 後量子簽章候選）等兩個演算法的弱點，Anthropic 說只限 HAWK、不影響其他 NIST 後量子簽章或格密碼整體；Matthew Green 7/29 部落格評論 https://blog.cryptographyengineering.com/2026/07/29/some-notes-about-anthropics-new-results/ ；CSA 10/20 研究筆記說成本和時間是 Anthropic 自報、未被獨立重現。
- 所以 Q71 的時間線要變成：7 月 HAWK → 9 月 RSA-260／RSA-896 → 10/7 Aaronson → 10/26 ETH → 11 月底 P=NP／RSA-2048 謠言 → （待補）Anthropic 新說明。
- Anthropic 說明出來後：補原文、看影響哪個演算法、專家（Green、kaepora 等）的評論；RSA-2048 謠言怎麼起來的。

---
## 12/1 第五份投稿：Anthropic 用 AI 找到攻擊「結構化格」的新量子演算法（中文轉述）

Clarence 貼的中文整理（無連結，全部未核）：
- Anthropic 用尚未公開的 Claude 模型，發現一種新的量子演算法，理論上比以前更快解「結構化格」問題（ML-KEM、ML-DSA 依賴的數學難題）。
- 只有在遠大於實際使用的金鑰尺寸下才比較快；用在現在部署的金鑰上，仍比已知攻擊慢很多；他們測試過能否延伸成實際威脅，結論是不行。
- 一度導致比特幣下跌。
- 長期意義：稍微降低對結構化格的信心，同時另外幾篇論文提高了對非結構化格的信任。「是提醒，不是警報。」

查證狀態（12/1 07:45 台北）：搜尋還找不到這次發表的原文或報導（只找到 7 月 HAWK 那次）。很可能就是 kaepora 說的「24 小時內會說明」的那件事。12/1 21:00 排程會再查。
研究時要做：
- 找 Anthropic 原文（論文／部落格）、NIST 或密碼學者（Green、kaepora、Bernstein 等）的評論。
- 「比特幣下跌」要對價格資料和時間點，因果不能直接寫。
- 「非結構化格論文」是哪幾篇。
- 跟 7 月 HAWK、9 月 RSA-896、10 月 ETH 串成時間線：AI 在密碼分析上的進展是「找到具體弱點」還是「理論漸進改善」。
- 一般人要不要擔心：ML-KEM 已部署在 Chrome、Cloudflare 等的混合金鑰交換，混合模式下即使格密碼出問題還有傳統演算法墊底。

---
## 12/1 第六份投稿：MIT Lattice Frontier 議程改動、CIRG、各方回應（中文整理貼文，附原始連結）

貼文重點（未核部分見下）：MIT CSAIL 11/16–17 閉門「Lattice Frontier」研討會；GitHub commit fc671dd0 顯示第二天中午議程「Understanding the Anthropic results」11/29 被改成「Discussion」；21 位密碼學者成立 CIRG（研討會 14 位主辦與講者都在列）；Steve Weis 轉發、579 萬瀏覽，後澄清 CIRG 非 Anthropic 組織；Aaronson、Vaikuntanathan、Moxie 回應。原貼文 https://x.com/AndrewCurran_/status/2127127873802911864 。

12/1 08:00 台北核對（一手）：
- **CIRG 聲明已發布**（https://cirg.org/statements/1/ ，2026-11-30，存檔 intake/2026-12-01-cirg-statement-1.html）〈Initial Assessment of Anthropic's Findings on Lattice Cryptography〉。貼文說「尚未發布」已過時。要點：
  - 11/16 Anthropic 把一批格密碼數學結果分享給其中幾位成員（負責任揭露）。
  - 最主要的結果：對某些模格問題（含部分 Ring-/Module-LWE）的**量子、準多項式時間**演算法。
  - Anthropic 說**古典攻擊沒有改進**（兩種格都沒有），**非結構化格的量子攻擊也沒有**；另有結果**強化**非結構化格的理論基礎。
  - 套到 NIST 標準（ML-KEM、ML-DSA）時，新攻擊需要的計算量遠大於既有最佳攻擊（「galactic」）；即使 2^1000 次量子運算也遠低於最小參數組（ML-KEM-512、ML-DSA-44）的成本。意義是漸近的：標準若照某種方式放大（提高環的次數 n），量子安全性成長比原以為慢；但 ML-KEM／ML-DSA 是固定 n=256、靠提高 rank k 加強。
  - 預期攻擊會被改進；關鍵是改進後會不會真的降低破解 NIST 標準的成本。
  - 建議：繼續遷移後量子（拖延反而更糟）、選最高安全等級、混合不同數學基礎、做可替換設計、NIST 優先標準化更多不同設計的公鑰系統、AI 實驗室與密碼學界合作並揭露試過什麼。
  - 註腳：這和最近用 OpenAI 推翻 ETH 得到的「古典、略次指數」結構格攻擊是兩回事（→ 跟第三份投稿 ETH 那條相連）。
- **Lattice Frontier 官網**：現行議程中午 12:00–12:30 是「Discussion Panel」（符合「改成 Discussion」），下午有 Vinod Vaikuntanathan〈Cryptography via Publicly Available Models〉。commit fc671dd0 原文 GitHub 擋抓取（403），未核。
- **Steve Weis RSA-896 筆記**（https://saweis.net/posts/rsa-896.html）已核：最多 2,048 顆 GPU、10 天、約 30 GPU 年，用閒置時段；「沒有實質改善 GNFS 執行時間」「不影響已部署的 RSA-2048」。→ 之前 intake 裡「30 GPU 年 vs 4,900 GPU 天」的出入以原文 30 GPU 年為準。
- 未核：21 位、14 位、579 萬瀏覽、Aaronson／Vaikuntanathan／Moxie 的具體措辭（X 和部落格原文跑時再對）。
- 「比特幣下跌」（第五份投稿）仍未核。

給 Q71：
- 報告主軸可以是「AI 找到的是漸近的理論突破，不是能用的攻擊；真正的行動建議是 CIRG 那幾條」。
- 加一節「該先公開還是先修」：這次的揭露流程（11/16 私下分享 → 研討會 → 議程改名 → 11/30 第三方聲明）本身就是案例。
- 時間線：7 月 HAWK → 9 月 RSA-260／896 → 10/7 Aaronson → 10/26 ETH → 11/16 私下揭露 → 11/29 議程改名 → 11/30 CIRG 聲明。

## 12/1 第七份投稿：CIRG「21 位密碼學家集結」中文貼文 + FHE 幣圈角度（Clarence 12/1 13:09）
原文重點（中文社群貼文，未核實的部分標明）：
- Steve Weis（Anthropic 資安工程師、MIT 博士、師從 Rivest、9 月用 Claude 分解 RSA-896）在 X 只貼了 CIRG 網站連結；CIRG 21 人，來自 MIT、史丹佛、IBM Research、a16z 等，網站一度只寫「Forthcoming statement」。
- 貼文推測：若突破涉及 LWE／Ring-LWE，除了後量子密碼，幣圈 FHE 賽道（$ZAMA、$FHE、$PRAI）也「值得警惕」。
- 11/30 更新（未核實，搜尋找不到原文）：Weis 澄清 CIRG 是獨立小組、與 Anthropic 無隸屬，分享只是認同理念；CIRG 成員 MIT 教授 Vinod Vaikuntanathan 說近期 AI 破密傳聞「有些被誇大，有些完全錯誤」。研究時找原推文。

已知（對照 intake/2026-12-01-cirg-statement-1.html，CIRG 11/30 聲明）：
- 這則貼文寫在聲明發布之前，「Forthcoming statement」已被 11/30 的〈Initial Assessment of Anthropic's Findings on Lattice Cryptography〉取代。
- 聲明：Anthropic 的主張是對「部分 Ring-／Module-LWE」的**量子**準多項式時間演算法；**古典攻擊沒有改進**；非結構化格的量子攻擊也沒有改進，反而有結果強化了非結構化格的理論基礎。用在 ML-KEM／ML-DSA 時計算量比既有最佳攻擊還大（galactic），意義是漸近的。建議繼續 PQC 遷移、選最高安全等級、混合方案、密碼敏捷。

FHE 角度要回答的（只解釋，不給投資建議；幣價不談）：
1. FHE 用的是哪種格？Zama 的 TFHE 以 LWE／GLWE 為基礎，公鑰加密用 Ring-LWE 產生 LWE 實例（Zama NIST 門檻密碼提交文件 https://csrc.nist.gov/csrc/media/Projects/threshold-cryptography/documents/TCall-1/Zama-PW01.pdf ）；CKKS／BFV／BGV 用 RLWE。所以 FHE 確實有用到「結構化格」。
2. 但這個攻擊要大規模量子電腦，古典電腦上沒有變快 → 今天的 FHE 密文不會因此被解開。要說清楚「理論漸近影響」和「現在能不能被破」是兩回事。
3. FHE 參數（模數／雜訊比通常比 ML-KEM 大，安全餘裕不同）在這個量子攻擊下的漸近影響有沒有人算過？Zama／Lattice Estimator 有沒有回應？找不到就寫「沒有找到」。
4. 「先存後解」（harvest now, decrypt later）：鏈上公開的 FHE 密文是永久公開的，若未來量子攻擊變實用，這一點比一般 TLS 流量更敏感，這是值得解釋的結構性差異。
5. 金錢題紅線：只解釋技術風險，不評論 $ZAMA 等代幣該不該買賣。

## 12/1 第八份投稿：「Anthropic 公布四篇格密碼論文」中文貼文（Clarence 12/1 15:40）＋ 原文已找到
貼文重點：四篇論文；內部研究用 Claude 模型找到攻擊 ML-KEM／ML-DSA 背後部分數學問題的量子捷徑；只在金鑰大到不切實際時比較快；外部密碼學家估算攻擊最低安全等級的設定，2^1000 次量子運算都遠遠不夠（**未核實，找出處**）；論文標題有 Galactic；長期訊號是「有規律的格」的結構被利用；建議換鎖照常、準備密碼敏捷。

**一手來源（12/1 下載，存在 intake/2026-12-01-anthropic-lattice-papers/）**：GitHub `anthropics/formal-math` 的 `lattice-papers` 分支 `lattices/`（https://github.com/anthropics/formal-math/tree/lattice-papers/lattices ）。README.md＋四篇 PDF：
1. Galactic quasi-polynomial quantum algorithms for integral and module lattices（主論文，報導說 283 頁）
2. Approximate search SVP reduces to SIS and SIVP and, quantumly, to LWE and GapSVP
3. A converse of the dual attack, and a quantum equivalence of SIVP and LWE at small noise rates
4. Public-key encryption from GapSVP within Õ(n), classically（古典歸約到 dimension kn、指數模數的 decision LWE）
- README：「discovered by an internal research Claude model. The formalization was written by AI models.」Lean 4 形式化：主定理 132 條、中間結果 190 條，不假設任何猜想，引用的結果也一併形式化證明。
- Module-LWE 定理的時間是 2^(c·rank^8·(log n)^2)：對固定 rank 是準多項式，但常數 c 和 rank^8 讓實際參數下天文數字，這就是「Galactic」。
- anthropic.com 的 research／news／red.anthropic.com 12/1 都**沒有**對應的部落格文章（只有 7 月 HAWK／AES 那篇 /research/discovering-cryptographic-weaknesses）。目前公開的就是 GitHub 這份＋CIRG 11/30 聲明＋二手報導（unite.ai、casrai.org，後者內容有亂碼不可靠）。
- 寫報告時要分清：論文 1 是量子攻擊（結構化格）；論文 2–4 反而**強化**非結構化格的理論基礎（和 CIRG 聲明一致）。

- 12/1 21:00 跟進檢查：已發表（四篇格密碼論文在 GitHub anthropics/formal-math，見第八份投稿段落；anthropic.com 無公告文章）。Q71 已於 12/1 晚上開跑，不需再拉前。

## 第九份：12/2–12/3 美國政府指引＋八家公司聯合聲明（Clarence 12/3 17:14 貼 Matthew Prince 推文截圖，2026-12-03-prince-pqc-tweet.png；原話「原本我們查沒那麼嚴重 在cf的CEO出來說了很多」）

初查：
- 12/2 NSA、CISA、ONCD 發聯合聲明：近期的進展「不構成立即且廣泛的威脅」（do not present an immediate and widespread threat），但要求盡快升級。NSA 另發〈Immediate Actions to Push Toward Post-Quantum〉，列六個行動，沒有新的期限，國安系統沿用 CNSA 2.0 的 2027-01-01 採購期限。報導說，NSA 提到前沿 AI 公司「私下揭露的發現」會影響部分現行密碼系統的安全，內容沒公開。來源：[CyberScoop](https://cyberscoop.com/nsa-post-quantum-cryptography-advisory/)、[VentureBeat](https://venturebeat.com/security/nsa-cites-ai-discoveries-in-encryption-warning-as-a-cryptographer-says-the-threat-may-not-require-quantum-computers)
- 八家公司聯合聲明（Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle）支持這份指引，呼籲盡快改用 NIST 後量子標準。來源：[OpenAI 原文](https://openai.com/index/joint-statement-post-quantum-cryptography/)、[Fortune 12/3](https://fortune.com/2026/12/03/amazon-apple-openai-anthropic-and-other-top-ai-and-tech-companies-urge-moving-to-stronger-encryption-as-soon-as-possible-in-rare-joint-statement/)。SpaceX 只出現在 Prince 引用的版本裡，正式版沒有；Musk 說是錯過了邀請。[Teslanorth](https://teslanorth.com/2026/12/02/spacex-quantum-encryption-joint-statement/)
- Prince：「我們被簡報了某件事，是大事，細節還不能講，遷移很急，也許該叫 post-AI」。有人問什麼有風險，他說「假設所有用 RSA 或橢圓曲線的都受影響」。他沒有說 RSA-2048 已經被破解，目前也沒有公開證據。[X](https://x.com/eastdakota/status/2128329678633287903)、[Notebookcheck](https://www.notebookcheck.net/Do-not-ignore-this-Cloudflare-CEO-urges-move-off-RSA-and-elliptic-curve-encryption-now.1466377.0.html)
- 聯邦期限：多個來源說 EO 14412 把聯邦強制期限從 2035 提前到 2030，未核原文。Cloudflare、Google、Microsoft 自己的目標是 2029。英國 NCSC 定 2031-01-01。

對 Q71 結論的影響：
- 站得住的部分：「今天沒有公開證據顯示網銀的 RSA／ECC 被破」，這跟政府的「不構成立即且廣泛的威脅」一致；ML-KEM／ML-DSA 仍是建議目標。
- 要改的部分：Q71 的語氣是「威脅還遠」，現在出現了未公開的 AI 發現，而且官方和業界都說它影響 RSA／ECC，風險排序要往前移。報告應該加一段 12/3 更新，說明「公開證據」和「被簡報的內容」之間有落差，遷移期限也提前了。
