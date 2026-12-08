# Q120 · 〈AI 公司說找到密碼的數學弱點、Chrome 要封鎖一批憑證、比特幣急跌：到底哪裡被破了，我的網銀和比特幣要擔心什麼？〉

- 題庫編號：Q120（Q71 續篇）　類別：AI／資安／金融
- 研究日期：2026-12-07（下文「查詢日」皆為此日）
- 驗證標記：**【原文】** 已開原始頁面核對；**【轉述】** 只看到二手整理，精煉成報告前要再開原文
- 結論：**建議做成報告**（A 級來源齊全，有兩個可以直接寫進報告的更正：比特幣急跌比兩家聲明**早**；Chrome 封鎖對台灣主要 CA 的根憑證沒有直接影響。新聞熱度會退，但 2027-03-15 這個日期讓題目能撐到明年）
- 利益衝突揭露：Anthropic 是 12/5 聯合聲明的發布方之一，本研究稿由 Anthropic 的模型 Claude 撰寫。凡是 Anthropic 自己的說法，下文都標成「Anthropic 一方的說法」，不當成獨立驗證。

---

## 要回答的一個問題

AI 公司說找到了密碼學的弱點，Chrome 也要封鎖一批憑證，到底哪個東西被破了？我的網銀和比特幣現在要不要擔心？

副問題（報告可以分節回答）：
1. 12/2 到 12/5 這五天，官方到底說了什麼、沒說什麼？「哪個演算法」有沒有答案？
2. Chrome 2027-03-15 封鎖 P-256 CA 是什麼意思？「四分之一憑證」和「九成九會先到期」怎麼同時成立？台灣的 CA、網銀、政府網站在不在名單上？
3. 比特幣 35 分鐘跌一成多，是被「AI 破密碼」嚇的嗎？比特幣用的曲線和 P-256 是不是同一個？
4. 兩家公司說自己 2027 上半年完成遷移，台灣金融業的時程是多久？差距落在誰身上？

## 一段話答案

一般人的直覺是：「政府、AI 公司、Google 一起出手，比特幣還崩了，一定有東西被破了。」數字的說法比較冷：到 12/7 為止，**沒有任何官方文件說哪個演算法被破**；美國三個機關與兩家公司都說「不是立即、大範圍的威脅」，兩家公司不公開方法。唯一落到實處的動作是 Chrome 要在 2027-03-15 封鎖「憑證鏈裡有 P-256 CA」的憑證，約占 Chrome 信任中未到期憑證的四分之一，但其中超過 99% 本來就會在那天之前到期；台灣 TWCA 在 Chrome 裡的兩張根憑證都是 RSA-4096，不在 P-256 之列，一般人的網銀連線預期不受這次封鎖直接影響（中繼憑證還沒查完）。比特幣那段 35 分鐘急跌（交易所 5 分鐘 K 線：約 48,100 → 41,679 美元）發生在 12/4 美東傍晚，比兩家 12/5 的聯合聲明**早**，而且同週還有 ETF 資金外流、總經和槓桿清算，不能當成「比特幣被破了」的證據。不確定的部分：P-256 或「256 位元曲線」是否真的變弱、弱到什麼程度，目前只有密碼學家「從字裡行間推」和匿名消息來源，沒有公開證據。

## 數據

> 每一條附來源、資料期間、查詢日（皆 2026-12-07）。不同版本的數字並列，寫明差在哪。

### A. 官方說了什麼（時間線）

| 事實／數字 | 資料期間 | 來源 | 驗證 |
|---|---|---|---|
| ONCD、NSA、CISA 聯合聲明：美國 SI 公司「disclosed discoveries that impact the security of some cryptography currently in use」（揭露了影響部分現行密碼系統安全性的發現）；評估是「do not present an immediate and widespread threat」（不構成立即且大範圍的威脅）。沒點名公司、演算法 | 2026-12-02 | [White House PDF](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf) | 【原文】（PDF 抽文字核對） |
| 同一聲明：建立在 2026 年 6 月的行政命令 EO 14412（加速後量子密碼準備） | 2026-06／12-02 | 同上 | 【原文】 |
| NSA 同日公告〈Immediate Actions to Push Toward Post-Quantum〉：盤點時要標記「除 P-384、P-521 以外的橢圓曲線（ECDH、ECDSA）與 EdDSA」；過渡期根憑證用 RSA-3072 或 P-384。日期有 12/1、12/2 兩種報導 | 2026-12-01／02 | [CSO Online](https://www.csoonline.com/article/4256210/nsa-urges-immediate-post-quantum-shift-after-ai-labs-report-cryptography-breakthroughs.html)、[Bitsight](https://www.bitsight.com/blog/is-nist-p-256-elliptic-curve-broken) | 【轉述】（nsa.gov 原文沒找到） |
| 八家公司（Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle）聯合支持美國政府的後量子遷移指引，沒有給日期 | 2026-12-02 | [OpenAI](https://openai.com/index/joint-statement-post-quantum-cryptography/)、[Anthropic](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) | 【轉述】（未開原文，Q71 已寫） |
| Chrome 部落格：打算停止信任使用 ECDSA P-256（secp256r1）的 CA 金鑰；文中沒提 AI，理由是「increased urgency」與推動後量子 | 2026-12-03 | [Google blog](https://blog.google/security/keeping-https-connections-safe-in-chrome/) | 【原文】 |
| Anthropic 與 OpenAI 聯合聲明：兩家測未發布模型時**各自**發現部分網路密碼學的弱點；「The weaknesses are in the underlying mathematics and have always existed」（弱點在底層數學、一直存在）；不影響 NIST 後量子標準；不是對大眾的立即威脅；與 Anthropic 近期格密碼論文無關；不公開方法與發現時間 | 2026-12-05（美國時間，頁面無時刻） | [Anthropic](https://www.anthropic.com/news/joint-statement-cryptography)、[OpenAI](https://openai.com/index/joint-statement-recent-advances-cryptography/) | 【原文】（兩站都開過） |
| 同一聲明：兩家把自家系統遷移時程「from several years out to the first half of 2027」（從幾年後提前到 2027 上半年），關鍵系統更早 | 2026-12-05 | 同上 | 【原文】 |
| 另一版本：Anthropic 先前說全部產品與內部基礎設施「2027 年底」完成後量子化（比原計畫提前兩年）。和 12/5 的「2027 上半年」差半年，可能是又提前一次，也可能範圍不同 | 2026-12 初 | 搜尋摘要轉引的報導，未開原文 | 【轉述】 |
| 同一聲明引語：「AI is advancing quickly, and American labs are not the only research labs.」（AI 進展很快，美國的實驗室不是唯一的研究實驗室。） | 2026-12-05 | [OpenAI](https://openai.com/index/joint-statement-recent-advances-cryptography/) | 【原文】 |
| 背景：Anthropic 10 月研究說 P-256 等 NIST 曲線的種子來自 `lrand48` 加時間戳記，並明說「This is not a cryptographic break, new attack, or weakness in the ECDSA curves」（這不是密碼學上的破解、新攻擊，也不是曲線的弱點） | 2026-10-16 | [Anthropic](https://www.anthropic.com/research/ecdsa-curve-origins) | 【原文】（Anthropic 一方的說法） |

### B. Chrome 封鎖的範圍

| 事實／數字 | 資料期間 | 來源 | 驗證 |
|---|---|---|---|
| 生效時間：2027-03-15 00:00:00 UTC（台北 08:00），預計從 Chrome 164 起 | 公告 2026-12-04 | [CCADB 公告（Chrome Root Program）](https://groups.google.com/a/ccadb.org/g/public/c/E4M_IG6VT_o) | 【原文】 |
| 規則：憑證鏈裡**任何一張 CA 憑證**用 ECDSA P-256 金鑰就封鎖；網站自己（leaf）用 P-256 金鑰暫不受影響 | 同上 | 同上 | 【原文】 |
| 約 330 張中繼 CA、3 張根 CA 用 P-256，屬於約 8 家 CA 業者（公告沒點名） | 截至 2026-12-02 | 同上 | 【原文】 |
| 這些 CA 簽出的憑證約占 Chrome 信任的未到期 TLS 憑證 25% | 截至 2026-12-02 | 同上 | 【原文】 |
| 其中超過 99% 原本就會在 2027-03-15 前到期 | 截至 2026-12-02 | 同上 | 【原文】 |
| 剩下的風險：2026-12-15 以後從 P-256 CA 簽出的 90 天憑證會撐過 3/15，到期前就在 Chrome 失效；建議 CA 改用 P-384 或 RSA-3072 以上 | 同上 | 同上 | 【原文】 |
| 網站自己的金鑰（leaf）：約 1 億張 2026 年 4–5 月簽發的憑證中，ECDSA P-256 占 43%、RSA-2048 占 43%、P-384 占 7.5%。這一層這次**不封鎖**，但 Google 建議換 | 2026-04～05 | [Bitsight](https://www.bitsight.com/blog/is-nist-p-256-elliptic-curve-broken) | 【轉述】（Bitsight 自己的 CT log 分析，有方法說明） |

### C. 比特幣：時間先後與幅度

| 事實／數字 | 資料期間 | 來源 | 驗證 |
|---|---|---|---|
| 12/4 22:30 UTC（台北 12/5 06:30）約 48,100 美元 → 23:05–23:10 UTC（台北 07:05–07:10）最低 41,679 美元，約 35–40 分鐘跌約 13% | 2026-12-04 5 分鐘 K 線 | [Coinbase Exchange 公開 API，BTC-USD 5 分鐘](https://api.exchange.coinbase.com/products/BTC-USD/candles?granularity=300&start=2026-12-04T21:30:00Z&end=2026-12-05T05:00:00Z) | 【原文】（單一交易所報價） |
| 另一版本：Bitcoin Magazine 說 17:30 ET 約 48,100、18:00 後約 42,000，「約 35 分鐘跌約 13%」；CoinGecko 12/4 23:58 ET（台北 12/5 12:58）約 44,380、24 小時跌 14.2%。和 Coinbase 一致，差在取樣交易所與時點 | 2026-12-04～05 | [CryptoBriefing（12/5 00:08 EST）](https://cryptobriefing.com/nsa-encryption-warning-bitcoin/) | 【轉述】 |
| 24 小時槓桿部位清算超過 36 億美元 | 約 2026-12-04～05 | 同上（未註明是否 CoinGlass） | 【轉述】（CoinGlass 原始頁沒開） |
| 時間先後：急跌在 12/4 美東 18:05 左右；兩家聯合聲明是 12/5（美國時間）。CryptoBriefing 12/5 00:08 EST 的報導寫兩家「did not immediately respond」，代表當時聲明還沒出。**急跌比聲明早**，觸發點不是「兩家證實」 | 2026-12-04～05 | 上兩列＋[Anthropic 聲明頁日期](https://www.anthropic.com/news/joint-statement-cryptography) | 【原文】時間點；先後判斷是推論 |
| 一週幅度：12/2 收盤 58,857 → 12/5 最低 40,811，三天內約跌三成；12/3 單日最低 50,730 | 2026-12-02～05 日 K | [Coinbase 日 K](https://api.exchange.coinbase.com/products/BTC-USD/candles?granularity=86400&start=2026-11-25T00:00:00Z&end=2026-12-07T00:00:00Z) | 【原文】 |
| 12/3 單日跌幅版本：Decrypt「近 14%」、最低成交 52,859；聯合報「最多 11.6%」、約 52,286；優分析「約 14%、跌破 51,000」。差在交易所、時區切日與「盤中最低」或「收盤」 | 2026-12-03 | [Decrypt](https://decrypt.co/384492)、[聯合報](https://udn.com/news/story/6809/9919117)、[優分析](https://uanalyze.com.tw/articles/4479362487) | 【轉述】 |
| 長期位置：Coinbase 日 K 歷史高點約 126,300（2025-10-06），到 12/5 低點約跌 68% | 2025-10～2026-12 | [Coinbase 日 K](https://api.exchange.coinbase.com/products/BTC-USD/candles?granularity=86400&start=2025-10-01T00:00:00Z&end=2025-10-10T00:00:00Z) | 【原文】 |
| 同期其他賣壓：11 月美國現貨比特幣 ETF 淨流出創紀錄 62 億美元（Decrypt）；另一版本「截至 11/25 淨流出逾 50 億」（優分析）；美債殖利率破 5%、市場在算 Fed 升息 2 碼（Decrypt） | 2026-11～12 | [Decrypt](https://decrypt.co/384492)、[優分析](https://uanalyze.com.tw/articles/4479362487) | 【轉述】（Farside 原始數據沒開） |
| 比特幣簽章用 secp256k1，不是 P-256；兩者都是 256 位元橢圓曲線。NSA「除 P-384、P-521 以外都標記」的寫法，等於也涵蓋 secp256k1，但沒點名 | 2026-12 | [CryptoBriefing](https://cryptobriefing.com/nsa-encryption-warning-bitcoin/)、[Valsorda](https://words.filippo.io/nsa-advisory/) | 【轉述】 |

建議的圖（精煉時用）：
1. **時間線圖**：12/1 Anthropic 格論文 → 12/2 政府聲明＋NSA＋八家 → 12/3 Chrome 部落格、比特幣單日 -14% → 12/4 CCADB 公告、晚間 35 分鐘急跌 → 12/5 兩家聯合聲明。標出「急跌在聲明之前」。
2. **比特幣 5 分鐘 K 線**（12/4 21:30–12/5 05:00 UTC）疊上事件標記。
3. **Chrome 封鎖的「四分之一 vs 九成九」**：一條 100% 的長條，25% 塗色，其中 99% 再標「3/15 前自然到期」，剩下不到 0.25% 是真正要換的。

### 台灣這一格

- **台灣 CA 在 Chrome 裡的根憑證不是 P-256。** 查 CCADB 全部憑證紀錄（2026-12-07 下載），台灣業者在 Chrome 狀態為「Included」的根只有 TWCA 兩張：TWCA CYBER Root CA、TWCA Global Root CA，用 crt.sh 打開都是 **RSA 4096 位元**【原文】（[CCADB CSV](https://ccadb.my.salesforce-sites.com/ccadb/AllCertificateRecordsCSVFormatv4)、[crt.sh](https://crt.sh/)）。所以台灣 CA 不在「3 張 P-256 根」之列。
- **中華電信、政府 GRCA 本來就不在 Chrome 根憑證庫。** CCADB 顯示中華電信 ePKI Root CA、HiPKI Root CA - G1 的 Chrome 狀態是「Removed」（2025 年 Chrome 停止信任中華電信新憑證那次，Q71 已寫）；政府 GRCA 是「Not Included」【原文】。這次封鎖跟它們無關。
- **還沒確認的一層：TWCA 的 TLS 中繼憑證**（TWCA SSL Certification Authority、TWCA EVSSL Certification Authority、TWCA CYBER Root CA G3 交叉憑證）。crt.sh 查不到這幾張（回「Certificate not found」），金鑰類型未核。推論：根是 RSA-4096 的 CA 下面放 P-256 中繼不常見，但不能排除，列入「還沒查到的」。
- **國際大 CA 這邊**：讀者留言點名 Google Trust Services WE1、ZeroSSL、Cloudflare 的 ECC CA、Sectigo E36、Amazon 的 ECDSA 256 CA，說 Let's Encrypt 的 ECDSA 中繼是 P-384 不受影響（[BleepingComputer 留言](https://bleepingcomputer.com/news/security/google-chrome-to-block-ecdsa-p-256-ca-certs-amid-cryptography-warnings)，C 級，只能當線索）。台灣不少中小網站用 Cloudflare 或 Google 簽的免費憑證，這些若是自動續約，CA 換中繼後會自動換掉，不用站長動手（推論，待 CA 公告確認）。
- **金管會**：2026-06-18 發布〈金融業後量子密碼遷移參考指引〉，短期（2026–2027）做治理與盤點，中期（2027–2029）試辦，中長期（至 2035 年）高風險系統優先遷移【轉述】（[金管會新聞稿](https://www.fsc.gov.tw/ch/home.jsp?id=96&parentpath=0%2C2&mcustomize=news_view.jsp&dataserno=202606180001&dtable=News)，查詢日網站回 503，內容沿用 Q71 已核的版本與搜尋摘要）。對照兩家 AI 公司「2027 上半年」，時程差約八年。
- **數發部**：11/3 成立「先進 AI 資安風險因應小組」【轉述】（[中央社](https://cna.com.tw/news/afe/202611030152.aspx)）。
- **12/2–12/5 這波，沒找到**數發部、金管會、銀行公會針對 NSA 公告、Chrome P-256 或比特幣急跌的正式回應。找過：金管會、數發部、資安署站內搜尋（經網路搜尋限定網域）、中央社、iThome（403 打不開）、經濟日報、工商時報。

## 大家怎麼說（溫度計）

1. **「P-256 已經被破了。」** Bruce Schneier 12/3 在部落格說可靠消息來源告訴他 P-256「is broken」，但他不知道細節，也說密碼學家講的「broken」是「強度低於預期」，不是能直接破解現有系統（[runtimewire](https://runtimewire.com/article/bruce-schneier-says-a-reliable-source-told-him-ecc-p-256-was-broken)、[Bitsight](https://www.bitsight.com/blog/is-nist-p-256-elliptic-curve-broken) 轉述，Schneier 原文未開）。
   - 對照：Chrome 只封 P-256 的 **CA**，不封網站自己的 P-256 金鑰，也給了三個多月緩衝。如果真的「今天就能用」，這個處理方式太慢。比較吻合的是「變弱、但還不是隨手可破」。
2. **「256 位元曲線（P-256、Curve25519）很可能被破或比想像弱。」** 密碼學工程師 Filippo Valsorda 12/2 從 NSA 的排除法推論，並說 RSA 和 P-384 當過渡「might be fine」（[Valsorda 部落格](https://words.filippo.io/nsa-advisory/)，作者自稱倉促寫成、是讀字裡行間）。
   - 對照：這是目前最有份量的「推論」，但它的依據是 NSA 的盤點表。Bitsight 指出 NSA 要求 P-384 那張表 2016 年的 CNSA 1.0 就有了，不一定是新訊號。
3. **「比特幣最後會被駭、價格歸零。」** 投資人 Chamath Palihapitiya 10 月的說法，被聯合報 12/4 拿來解釋暴跌（[聯合報](https://udn.com/news/story/6809/9919117)）。
   - 對照：沒有任何公開結果顯示 secp256k1 被實際攻破（比特幣安全聯盟 12/3，經 CryptoBriefing 轉述）。同週的跌勢還疊了 ETF 流出、利率與槓桿清算，35 分鐘急跌也比兩家聲明早。
4. **「這是在危言聳聽。」** Hacker News 留言稱這類推測「extraordinarily alarmist」（極度危言聳聽）（[HN](https://news.ycombinator.com/item?id=50763523)）。
   - 對照：完全沒事也說不通。美國三個機關、八家公司加上 Chrome 實際動手，已經超出一則部落格的猜測。

## 反方

1. **「什麼都沒被破，這波是過度反應。」** 有份量的版本是 Steven Bellovin（哥倫比亞大學）12/3：NSA 公告的對象是國家安全系統，主要擔心「先收集、後解密」，「This is not an emergency」（這不是緊急狀況），但也說「attacks only get better」（攻擊只會越來越好），組織應該盡快規劃遷移（[SMBlog](https://www.cs.columbia.edu/~smb/blog/2026-12/2026-12-03.html)，【原文】）。Bitsight 也說沒人示範過 P-256 被破，也沒有官方機構說過（【轉述】）。英國官員則說 NSA 提到的發現和 Anthropic 的格研究無關（Reuters，經轉載，【轉述】）。
   - 對結論的影響：支持「一般人現在不用做什麼」。但它不推翻「提前遷移」：Bellovin 自己也建議盡快規劃。
2. **「比特幣急跌跟密碼學沒關係。」** Block Scholes 研究主管 Andrew Melville：「no explicit link has been released between the family of cryptographic problems」（還沒有公開資料把這組密碼學問題和比特幣直接連起來）（[Decrypt](https://decrypt.co/384492)，【轉述】）。Decrypt 同時列出殖利率破 5%、ETF 11 月流出創紀錄。
   - 對結論的影響：強化「急跌不是破解的證據」。但也不能說完全無關：12/3 單日 -14% 發生在政府聲明隔天，市場確實在定價這個不確定性。報告要寫成「恐慌放大了本來就在跌的市場」，不寫成因果。
3. **利益衝突這一面的反方。** 聲明方（Anthropic、OpenAI）自己說「不是立即威脅」，又說「不公開方法」，外界無法獨立驗證嚴重程度。墨爾本大學 Toby Murray 對 Anthropic 12/1 的格研究說「沒有威脅、沒什麼理由保密那麼久」（AFP，經 Kuwait Times，【轉述】），是對「AI 公司掌握揭露節奏」的一種質疑。
   - 對結論的影響：報告裡「不是立即威脅」要寫成「美國政府與兩家公司的評估」，不能寫成事實；Chrome 的行動是目前唯一能獨立看到的外部訊號。

## 一年後可以對帳的點

| 要對的東西 | 現在的值／說法 | 來源 | 對帳日 |
|---|---|---|---|
| Chrome 有沒有如期在 2027-03-15 封鎖 P-256 CA（有沒有延期、或範圍擴大到 leaf） | 計畫 2027-03-15 00:00 UTC、Chrome 164 起；leaf 暫不受影響 | CCADB 公告 12/4 | 2027-03-31 |
| 3/15 當天，因此在 Chrome 出現錯誤頁的網站比例 | 剩不到 1% 的受影響憑證會撐過 3/15（約占全部 0.25% 以下，推算） | CCADB 公告 | 2027-03-31 |
| Anthropic、OpenAI 有沒有完成自家遷移 | 承諾 2027 上半年，關鍵系統更早 | 兩家 12/5 聲明 | 2027-07-01 |
| 哪個演算法、弱到什麼程度，有沒有公開 | 未公開；兩家說不公開方法與時間軸 | 兩家 12/5 聲明 | 2027-12-05 |
| NSA 或 NIST 有沒有正式點名 P-256／Curve25519／secp256k1 | 只有「除 P-384、P-521 外都標記」 | NSA 公告（轉述） | 2027-12-05 |
| Firefox、Safari 有沒有跟進封鎖 P-256 CA | Mozilla 說會偏好 P-384（Bitsight 轉述）；Apple 未查 | Bitsight | 2027-06-30 |
| 比特幣有沒有啟動後量子或「換曲線」的軟分叉 | BIP-360 已併入 BIP 倉庫審查、未啟動 | Decrypt（轉述） | 2027-12-05 |
| 金管會、數發部有沒有因這波發布針對性指引或調整 2035 時程 | 12/7 前沒找到回應；金融業指引中長期至 2035 | 金管會 2026-06-18 | 2027-06-30 |
| TWCA 中繼憑證有沒有 P-256、有沒有台灣網站 3/15 在 Chrome 出錯 | 根憑證 RSA-4096；中繼未核 | CCADB、crt.sh | 2027-03-31 |

## 鉤子和標題方向

1. **流行說法對上資料：「四分之一的憑證要被封鎖」→ 真正要換的不到四百分之一。** 成立原因：25% 和 99% 都在同一份 CCADB 公告，兩個數字放在一起，恐慌就降一半。
2. **一個具體畫面：台北週六清晨 6:30 到 7:10，比特幣掉了六千多美元，但「AI 公司證實」那份聲明還要再等十幾個小時才出來。** 成立原因：交易所 K 線和聲明日期都可以核，時間順序本身就是答案。
3. **聽眾自己的處境：你明天打開網銀，會看到什麼？答案是什麼都不會變。** 成立原因：台灣 TWCA 在 Chrome 的根是 RSA-4096，封鎖日在 3 月；真正的差距在「AI 公司 2027 上半年 vs 金融業指引 2035」。
4. **一年後對帳（以 Q71 為前篇）：上一集說「換鎖的時鐘撥快了」，這一集是誰撥的、撥到幾點。** 成立原因：Q71 已上線，這篇補「誰發現、Chrome 定日期、市場反應」三個新事實。

標題候選：
- 〈AI 公司找到密碼的弱點：被封鎖的是四分之一的憑證，要換的不到 1%〉
- 〈比特幣先跌、聲明後到：這週密碼學新聞的時間順序〉

## 跟已做內容怎麼區隔

查了 `/mnt/project-files/research/questions.md`（題庫與對帳簿），查詢日 2026-12-07。

- **Q71 AI×密碼學（已上線 v2，ai-crypto-one-missing-bit）**：重疊在 NSA 公告、八家公司聲明、Anthropic 格論文、TWCA 序號事件、金管會 PQC 指引。區隔：本篇只講 12/3 之後的新事實（兩家證實、Chrome 封鎖範圍、比特幣時序），Q71 寫過的用一句帶過並連回去；Q71 對帳簿已有「金管會 CBOM 盤點」「前沿實驗室公開試了什麼」，本篇不重複列，只加 Chrome 與兩家遷移的對帳點。Q71 文末補一句連到本篇。
- **Q49 簡訊 OTP**：都講網銀安全，但 Q49 是詐騙與驗證流程，本篇是傳輸層密碼學。本篇在「網銀要不要擔心」一節可以一句話指向 Q49：真正讓台灣人被盜轉的是手機木馬與 OTP，不是曲線被破。
- **Q116 官方工具對 AI 下指令**：只在「AI 公司掌握揭露」這個角度有點相近，內容不重疊。
- **Q37 FOMO 系列（AI 股、比特幣波動）**：比特幣波動會碰到。本篇只用比特幣回答「是不是被破」，不談價格走勢、不給投資方向。

## 還沒查到的

1. **NSA 公告原文。** 缺：〈Immediate Actions to Push Toward Post-Quantum〉的原始 PDF 或 nsa.gov 頁面，目前「除 P-384、P-521 外都標記」只有二手引用，日期也有 12/1、12/2 兩種。重要性：Valsorda 的推論整個建立在這句的措辭上。去哪找：nsa.gov Cybersecurity Advisories 列表、media.defense.gov。推論：多家報導引用的措辭一致，可信度高，但精煉前要開原文。
2. **8 家 P-256 CA 業者名單與 330 張中繼憑證清單。** 缺：CCADB 公告沒點名，只有讀者留言（C 級）。重要性：決定台灣常用網站會不會中。去哪找：crt.sh／Censys 用「issuer 公鑰 = P-256 且受 Chrome 信任」篩、CCADB 的 PEM 報表，或等 CA 自己發公告。
3. **TWCA TLS 中繼憑證的金鑰類型。** 缺：TWCA SSL CA、TWCA EVSSL CA、TWCA CYBER Root CA G3 交叉憑證；crt.sh 查不到這幾個指紋，連續查詢後 crt.sh 也開始拒絕，沒有繞過。重要性：台灣網銀與政府網站多用 TWCA。去哪找：TWCA 儲存庫網站下載中繼憑證、或直接用瀏覽器看幾家大銀行網站的憑證鏈。
4. **台灣主要網銀與政府網站的實際憑證鏈。** 缺：沒有逐站查（沙盒的網路經過代理，看不到真實憑證）。重要性：「你的網銀」這句要有實例。去哪找：用自己的電腦或 SSL Labs 查 5–10 家大銀行與 gov.tw 網站。
5. **數發部、金管會、銀行公會對這波的回應。** 缺：12/2–12/7 沒找到。重要性：「台灣這一格」最直接的一塊。去哪找：週一開始的立法院質詢、金管會例行記者會、iThome（這次 403）。
6. **清算金額的原始數據。** 缺：36 億美元只有二手。去哪找：CoinGlass 清算頁（若擋自動抓取就人工看）。
7. **比特幣急跌當下的直接觸發點。** 缺：12/4 18:05 ET 那一刻有沒有特定新聞或大額賣單。目前只有 Cryptonews 說是槓桿抄底部位被清算（403 打不開，搜尋摘要轉述）、The Block 提到就業數據偏弱。推論：槓桿連環清算可能性高，但未證實。
8. **Anthropic「2027 上半年」與「2027 年底」兩個時程的差別。** 缺：是範圍不同還是又提前。去哪找：Anthropic 遷移相關原始貼文、BI 前兩篇報導（BI 擋自動抓取，沒繞過）。
9. **Schneier 原文。** 缺：只看到轉述。去哪找：schneier.com 12/3 前後的文章。

## 自我檢查

- [x] 一個 A 級可核對數字：CCADB 公告「約 25%」「超過 99%」「330 張中繼、3 張根」；Coinbase K 線 48,109 → 41,679；ONCD/NSA/CISA 聲明原文
- [x] 一個有份量的反方：Bellovin（不是緊急狀況，但要規劃遷移）；Block Scholes Melville（沒有公開資料連到比特幣）
- [x] 台灣／聽眾連結：TWCA 在 Chrome 的根憑證是 RSA-4096；中華電信、GRCA 本來不在 Chrome；金管會指引 2035 vs 兩家 2027 上半年；回應目前沒找到
- [x] 一年後對帳點：9 列，最早 2027-03-31
- [x] 三個數字重新核對過：(1) CCADB 的 25%／99%（同頁開兩次）；(2) 比特幣低點 41,679（5 分鐘 K 線與日 K 兩次查詢一致）；(3)「2027 上半年」（OpenAI、Anthropic 兩個頁面各開一次，OpenAI 開兩次）
- [x] 禁用詞檢查過（無「值得注意的是」「總的來說」「顛覆」「革命性」「炸裂」「不只是…更是」、驚嘆號、表情符號）
- [x] C 級來源只出現在「大家怎麼說」：例外一處，BleepingComputer 讀者留言出現在「台灣這一格」，已明標 C 級、只當查詢線索，精煉時要換成 CA 公告或刪掉
