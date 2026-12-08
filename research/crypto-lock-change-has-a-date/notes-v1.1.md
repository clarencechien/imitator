# Q120 v1.1 核實紀錄（2026-12-08）

v1 → v1.1。輸出：`Q120-report-v1.1.raw.html`（`Q120-report.raw.html`、`Q120-report.html` 沒動）。leak-check：0 處。spec_check 10/10（SVG 16 張、每張都有 datatable、正文表格 2、p.mark 11）。HTML 標籤配對 0 錯；沒有 storage API、沒有外部 script。ar-tag：`AUTORESEARCH · 自動研究 · Q120 · v1.1 · 查詢日 2026-12-08`；`imitator-origin` 改 `autoresearch Q120 · v1.1`。

## 1. 立論與結論

**主軸（v1）**：這一週沒有任何公開文件說哪一把鎖被破；唯一有日期的是 Chrome 給憑證機構的換鑰期限，被封的四分之一憑證九成九會先到期，TWCA 根憑證不在名單上；比特幣急跌在兩家聲明之前。一般人不用動，要動的是發憑證和管網站的人。

**判斷：主軸站得住，有四處說過頭或已過時，一處缺口補上了。**
- 「唯一有日期的是 Chrome」**已過時**：微軟 12/4 定了 Windows 2027-02-23（P-256 根憑證）和 Edge 2027-03-15，NIST 12/3 說會出更積極的淘汰時程。改成「寫了日期、會強制執行的，是瀏覽器和作業系統給憑證機構的期限」（導言、頁 00 h2、pull、頁 08 結論段）。
- 「RSA 沒有被任何一份文件降級」**說過頭**：Mozilla 12/3 原文把 P-256、Curve25519、RSA-2048 一起稱為「weaker algorithms」，考慮過渡到 P-384 或 RSA-4096。頁 02 和系列節改成「沒有官方文件說 RSA 變弱，但 Mozilla 已把 RSA-2048 列為比較弱」。
- 頁 01 h2「五天裡說了四次話」過時，改「一週裡……說了七八次話」。
- 「急跌在聲明之前」原本只能說「至少近六小時」；OpenAI RSS 給出 UTC 12/5 09:00，改寫成約十小時，並標明 RSS 時刻不一定是上線那一分鐘。**附帶更正**：一週最低點 40,811（UTC 13:05）落在 RSS 時間之後約四小時，v1 寫「分不出先後」，改成「在聲明之後」，並補一句「最後 5% 在聲明之後，聲明有沒有推最後一把分不出來」。95% 那個結論不變。
- 缺口：「台灣網銀」只核到根憑證。實測補齊（見第 3 節），h2 從「根憑證不在名單，中繼還沒核到」改成實測結果。

**主軸（v1.1 註解）**：這一週沒有任何官方文件說哪一把鎖被破；寫了日期、會強制執行的，是瀏覽器和 Windows 給憑證機構的換鑰期限（Windows 2027-02-23、Chrome 和 Edge 2027-03-15），被點名的四分之一憑證九成九會先到期；實際連線 24 家台灣銀行，23 家的憑證鏈上沒有 P-256 憑證機構，剩下 1 家的現有憑證在封鎖日前到期；比特幣那段急跌在兩家公司聲明之前約十小時見底。一般人現在不用動；要動的是憑證機構、管網站的人，以及手上有寫死憑證、內網憑證和舊裝置的企業。

**結論（新增，頁 00 h3「結論：一般人不用動，要動的是發憑證、管網站和管裝置的人」）**
- 站得住的：沒有官方文件點名演算法；強制期限只落在憑證機構層；25%／99%；撐過封鎖日 336 萬張、98.5% 在 Amazon；24 家銀行 23 家不在範圍；急跌比聲明早約十小時。「一定被破了」「什麼都沒事」兩邊都說過頭。
- 要有這些條件：瀏覽器與 App 照常更新；難換的是寫死憑證、內網、舊裝置；「不是立即威脅」是知情方評估；比特幣曲線有沒有受影響答不出來。
- 還不知道的：哪個演算法、多弱；NSA 原文；NIST 新淘汰年；金管會 2035 要不要調。

## 2. 「未核實」與審稿列為查不到／有出入的處理

| # | 說法（v1） | 結果 | 來源／說明 |
|---|---|---|---|
| 1 | NSA 公告 PDF 原文 | **仍沒對到** | media.defense.gov 直連 403；Wayback 有 2026-12-04 快照，但 web.archive.org 從這裡連不上（連線被重設）。措辭改由 Valsorda、Bitsight、ISOC LIVE 多處一致支撐。新增：Technology.org 整理「七頁、六項行動、無新期限」（標媒體報導）；ISOC LIVE 指公告把 P-521 當可留、CNSA 1.0 表只列 P-384，列入還不知道 |
| 2 | BIP-360「已併入審查」 | **已開原文** | raw.githubusercontent.com 的 bip-0360.mediawiki：Title「Pay-to-Merkle-Root (P2MR)」、Status: Draft、Version 0.12.1、Assigned 2024-12-18、Layer: Consensus (soft fork)；摘要寫只防 long exposure，後量子簽章另提。頁 05 加一段、附錄加一列、還不知道那列改寫。gh API 對 bitcoin/bips 沒權限，合併日期（多處說 2026-02）沒核，不寫 |
| 3 | Cloudflare 2027 年底（原文沒開到） | **已開原文** | blog.cloudflare.com/project-quantum-leap/（RSS pubDate 2026-12-03 12:13 GMT）：「Project Quantum Leap: Cloudflare will be fully post-quantum in 2027」「Earlier this year we announced we planned to be fully post-quantum by 2029. We are accelerating that plan to complete the work next year, 2027.」里程碑表 2026／Q1 2027 MTC／Q2 2027 JWT、TLS、SSH／2027 全部。頁 06 圖表與附錄改「已對過原文」 |
| 4 | 「Anthropic 2027 年底、提前兩年」 | **解決：是 Cloudflare 的話** | 同上原文就是「2027 年底、全部產品和內部基礎設施、比 2029 早兩年」。頁 06 改寫成出處說明，還不知道那列刪除 |
| 5 | 台灣網銀中繼是不是 P-256 | **已實測** | 見第 3 節。TWCA SSL CA、EVSSL CA、CYBER Root CA G3 都是 RSA 4096 |
| 6 | 聲明的確切時刻 | **部分解決** | OpenAI RSS：「Sat, 05 Dec 2026 09:00:00 GMT」。Anthropic 頁 meta published_time 2026-12-05T00:00:00Z（只到日期）、dateModified 19:47 UTC |
| 7 | 金管會指引（網站連不上，沿用前篇） | **已開原文** | fsc.gov.tw 新聞稿可開：三階段文字逐字相符；另有「適時滾動檢討推動期程」，加進頁 06 |
| 8 | 36 億美元清算 | 維持未核實 | CoinGlass 沒對到 |
| 9 | Murray（法新社）| 維持未核實 | — |
| 10 | 8 家 P-256 業者官方名單 | 維持（非官方） | ctlogs.dev 12/5 更新有完整 330 把清單，不是 CCADB 官方 |
| 11 | Safari | 仍查不到 | Apple 沒有 12 月公告；只找到 9 月 MTC 政策 |

v1 正文標「未核實」的 4 處（Murray、清算、Anthropic 2027 年底、BIP-360）：2 處解決、2 處維持；新增 1 處（12/7 媒體轉述 NYT／路透社，只看到 Tilt 摘要）。

## 3. 台灣網銀實測（12/8）

方法：`openssl s_client -proxy … -connect <host>:443 -servername <host> -showcerts`（OpenSSL 3.0.13）。代理是 CONNECT 通道，拿到的是網站真實的憑證鏈（EV 欄位、TWCA 鏈完整，不是代理的 CA）。腳本在 /tmp/q120scripts/chain*.sh，不在 repo。

- **銀行 25 家連線，24 家取得**（華南 www.hncb.com.tw 連線被重設）：TWCA 15（國泰世華、中信、北富銀網銀、臺銀網銀、土銀、郵局、台新／Richart、合庫、彰銀、永豐、將來、遠銀、新光、企銀、王道）；DigiCert RSA 3（玉山、兆豐、上海商銀）；DigiCert ECC 2（第一、元大：中繼 G3 ECC CA1 是 P-384、葉 P-256）；Sectigo 2（LINE Bank、台中銀，中繼 RSA 3072）；GoDaddy 1（凱基）；**Google Trust Services WE1（P-256 中繼）1：聯邦銀行**（www.ubot.com.tw、mybank.ubot.com.tw，server: cloudflare，葉 2026-11-29～2027-02-27）。
- TWCA 鏈：葉 RSA 2048 → TWCA SSL／EVSSL CA（RSA 4096）→ TWCA CYBER Root CA G3（RSA 4096）→ TWCA CYBER Root CA → TWCA Global Root CA（都 RSA 4096），部分站另送 TWCA Root Certification Authority（RSA 2048）。
- 政府與公共 15 站：11 站 TWCA；戶政司 GlobalSign Atlas R46（RSA）；財金資訊 Let's Encrypt YR1（RSA，Root YR ← ISRG Root X1）；**我的E政府 www.gov.tw（WE1，到期 2027-01-24）、健保署 www.nhi.gov.tw（WE1，到期 2027-01-08）**，都在 Cloudflare 後面。監理服務網連不上。
- 支付與購物 9 站（街口、台灣Pay、LINE Pay、全支付、momo、蝦皮、PChome、104、中華電信）都不在範圍；中華電信官網改用 GlobalSign Root R46 底下的「Chunghwa Telecom GCC R46 OV TLS CA 2025」。
- 金鑰交換（附帶觀察）：10 家銀行伺服器選 P-256（ECDH），13 家 X25519，合庫沒取得。測試端先提 X25519、不支援 ML-KEM 混合，所以只代表伺服器的傳統曲線偏好；報告寫明不代表 Chrome 的結果。
- 判斷：Chrome 3/15 規則下，24 家只有聯邦銀行的鏈在範圍內，而它現有憑證 2/27 到期；GTS 12/3 起停發 ECDSA、90 天內撤銷 P-256 中繼，所以下一張不會再出自 WE1。殘餘風險：Cloudflare 若改用 SSL.com 的 Cloudflare TLS Issuing ECC CA 3／4（也是 P-256）簽，仍會被擋（推論，報告已寫）。
- 憑證效期實測：國泰世華 198 天、合庫 2026-10-31～2027-03-03 等，對得上 200 天上限。

## 4. 新增兩節

**頁 09 換憑證的成本**（3 張圖：效期縮短階梯圖、停止信任天數比較、內部 vs 公開憑證）
- SC-081：200 天（2026-03-15）→ 100 天（2027-03-15）→ 47 天（2029-03-15），DCV 重用 10 天；2025-04-11 投票結束（cabforum.org 頁面開過；三個日期與天數由多處一致整理確認，表格本體在 redline 沒抽到）。
- Let's Encrypt：90 → 64（2027-02-10）→ 45（2028-02-16）（Gigazine／Wikimedia 轉錄公告，LE 文件頁一致）。ISRG Root X1 生成 2015-06-04、DST Root CA X3 2021-09-30 到期；Root YR 2025-09-03 生成、預設鏈仍掛 ISRG Root X1（letsencrypt.org/certificates 已開）。
- 停止信任天數（自己算）：Symantec 2017-09-11→約 2018-10-16 ≈ 400；Entrust 2024-06-27→10-31 = 126；中華電信 2025-05-30→07-31 = 62；Windows P-256 根 2026-12-04→2027-02-23 = 81；Chrome P-256 2026-12-03→2027-03-15 = 102。差異：前三次不擋已簽的（或分批），這次整條鏈一起看。
- ACME：Let's Encrypt 11 月 2.826 億／6.293 億 ≈ 45%（自己算）。
- 內部憑證：Keyfactor／Ponemon 2022 平均 267,620 內部 vs 1,942 公開，81% 兩年至少兩次停擺；2023 版 256,000、62% 不知道確切數量；2025 Keyfactor 86%（新聞稿，廠商委託調查，已註明）。
- Ericsson／O2 2018-12-06，約 3,200 萬用戶（O2 2,500 萬＋MVNO 700 萬，Computing）。
- 答案：網站憑證層幾乎零額外成本；成本在 CA 重簽與信任庫、寫死的憑證、內網、裝置。總額沒人公布。

**頁 10 IoT**（2 張圖：金鑰與簽章大小、Cortex-M4 速度）
- FIPS 203／204 表格（PDF 已開）：ML-KEM-512/768/1024 公鑰 800/1,184/1,568、密文 768/1,088/1,568；ML-DSA-44/65/87 公鑰 1,312/1,952/2,592、簽章 2,420/3,309/4,627；ML-DSA-44 簽章 ≈ P-256 的 38 倍（自己算）。
- wolfSSL（STM32F439 168 MHz）：ECDSA P-256 簽 9.434、驗 16.867、ECDH 11.814 ms；ML-KEM-768 封裝 6.571、解 8.333；ML-DSA-44 簽 60.333、驗 21.913。RP2040 論文：ML-DSA-44 簽章堆疊約 51.8 KB、ML-KEM-512 約 9.6 KB；ML-KEM-512 比 mbedTLS ECDH P-256 快 17 倍。
- ATECC608B（經銷商規格頁列 NIST P256；Microchip 官網 403，「只支援 P-256」沒直接核，報告寫成「規格列的是 P-256」）；TPM PC Client 要求 RSA 與 P-256（依整理）。
- Insteon 2022-04；Android 14 Conscrypt 根憑證可單獨更新；FIPS 140-3 排隊 12–18 個月（顧問公司）、2024 年 300 多個模組在等（Canonical）；美國車齡 12.8 年（S&P）；台電 AMI 2025 年底約 410 萬具（科技新報，單一媒體）；IR 8547 2030／2035（整理，最終版狀態說法不一）。
- 答案：速度不是主因（ML-KEM 反而更快），卡在金鑰變大、記憶體、晶片曲線固定、更新管道、重新認證；新演算法只落到能更新的裝置上。

兩節都扣回「一般人不用動、誰要動」，頁 11 新增「如果你管企業內網或裝置」四條。

## 5. 12/7 之後的新消息（截至 12/8 03:00 UTC）

- **NIST 12/3 聲明**（v1 漏掉，已開原文）：「remains confident in the security of our post-quantum cryptography standards」「aggressively accelerate」「will soon release a revised and more aggressive deprecation timeline」。新時程到 12/8 還沒出。
- **微軟 12/4**（v1 漏掉，已開原文）：Windows 2027-02-23、Edge 2027-03-15 移除 P-256 根憑證信任；其他產品待定。
- **ctlogs.dev 12/5、12/7 更新**：撐過 3/15 的 P-256-CA 憑證 3,358,680 張，98.5% Amazon Trust Services（22 張中繼，多為 AWS 自家網域）；11 月新簽葉金鑰 P-256 占 50.8%；Let's Encrypt 12/3 建議 ACME 預設 P-384。
- **12/7 媒體**：轉述 NYT「兩家 10 月發現的是橢圓曲線弱點」、路透社「NSA 要求暫停／收斂 AI 密碼研究」。只看到 Tilt 摘要，NYT、路透社原文沒對到 → 標未核實。
- 兩家公司、白宮：12/5 之後沒有新文件（Anthropic news 列表、OpenAI RSS 最新一則就是 12/5 聯合聲明）。Cloudflare RSS 最新是 12/3。GTS 公告沒有 12/3 之後的更新。CCADB 討論串頁面只看到首篇。Apple：沒有公告。
- 比特幣：12/6 收 46,390.51、12/7 收 47,399.07（Coinbase 日 K），報告只用來說明低點不是後來的價格。
- 台灣：12/2–12/8 仍沒找到金管會、數發部、銀行公會的回應；只補上金管會 11/27 向立法院報告資安藍圖（工商時報）。

## 6. 還查不到的

- NSA 公告 PDF 原文（403；Wayback 連不上）。
- 到底哪個演算法、弱多少；NYT／路透社原文。
- NIST 新淘汰時程；IR 8547 最終版狀態。
- 華南銀行、監理服務網的憑證鏈；台灣銀行伺服器是否支援 X25519MLKEM768（測試端不支援）。
- 聯邦銀行、我的E政府、健保署下一張憑證會走哪個 CA。
- ATECC608B「只支援 P-256」的原廠資料（Microchip 官網 403）。
- BIP-360 的合併日期（GitHub API 沒權限）。
- CoinGlass 清算原始數據；Murray 引語原文；Apple／Safari 立場。

## 7. 資料保留與製作痕跡

- 沒有刪掉任何有來源的數字。刪的兩列「還不知道」（TWCA 中繼、Anthropic 2027 年底）都已解決，內容移進正文與附錄；附錄「另一版本：Anthropic 2027 年底」改寫成出處說明。導言的「將近六小時」改成「將近十小時」，原本的「至少 5 小時 50 分」仍在頁 05 和附錄。
- 附錄新增三組：台灣實測 6 列、換憑證成本 10 列、裝置與後量子 11 列，另補 NIST、微軟、OpenAI RSS、媒體轉述、ctlogs 三列、Let's Encrypt、GTS 釘選、BIP-360、BTC 12/7、金管會立法院報告等。
- 清掉的製作字樣：「這次沒有開到」×2、「這次連過去被拒絕」、「這次沒有核到」×2、「這次也沒有逐一打開」、「這次沒有逐站查」、「網站這次連不上，沿用前篇」、「原文沒開到」、「CoinGlass 的頁面沒開到」。保留的「這次」都指這一波事件（例如「這次不封」）。利益衝突揭露原樣保留。
- 系列：頁 00 續篇段落保留，另加「附 · 這個系列」一節連 Q71，並寫明對前篇的兩處修正（RSA 口徑、Cloudflare 2029→2027）。前篇要補連到本篇、Cloudflare 期限圖要改，仍照審稿紀錄的「系列檢查」處理，這次沒動前篇。

## 8. 版型

- 新圖用與既有圖相同的 class（label／axis／grid、--c1／--c2），桌機 900px 截圖檢查過頁 01、04、09、10，沒有溢出（停止信任圖的右側文字原本超出，已把長條縮短）。
- 手機寬度沒有截圖。
