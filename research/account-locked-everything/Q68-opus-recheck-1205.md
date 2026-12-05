# Q68 Opus 補查紀錄（2026-12-05）

對象：`Q68-report.raw.html`（就地修改；改前備份 `Q68-report.raw.v1pre-opus.html`）。
新文字一律標 `<small>12/5 Opus 補查</small>`。X 貼文透過 fxtwitter 的公開 API 讀原文。紐約時報和南德日報的網站這次的工具打不開（南德日報改用 curl 抓也被權限擋下，沒有另找繞過的方法）。

## 逐項核對

| # | 原說法 | 結果 | 來源 URL |
|---|---|---|---|
| 1 | 2026 年 2 月 OpenClaw 事件：有付費用戶說失去的遠超過 Antigravity，是「違反條款牽連整個帳號」唯一的線索（未核實） | **更正**。Mohan 原貼文（2026-02-23）只說後端被惡意使用、會給回來的路。Google DeepMind 對 VentureBeat 說只停 Antigravity、沒停其他應用；PCWorld 寫「大多數」人 Gmail 和雲端硬碟還能用。整個帳號受影響只有使用者自述，官方說法相反 | https://x.com/_mohansolo/status/2025766889205739899 ；https://venturebeat.com/orchestration/google-clamps-down-on-antigravity-malicious-usage-cutting-off-openclaw-users ；https://www.pcworld.com/article/3068842/whats-behind-the-openclaw-ban-wave.html |
| 2 | Anthropic、OpenAI 對訂閱憑證用在其他工具各有規定（未核實） | **已核**（憑證那一半）。Claude Code 文件：訂閱方案的 OAuth 只供 Claude Code 和自家應用，第三方不得經訂閱憑證轉發。OpenAI 使用條款：不准分享憑證或讓他人使用帳號（搜尋摘錄）。違規時停多大範圍**仍未核** | https://code.claude.com/docs/en/legal-and-compliance ；https://openai.com/policies/terms-of-use/ |
| 3 | 2017 年南德日報：SS7 攔截 O2 用戶銀行簡訊驗證碼盜轉（未核實） | **已核（二手）**。The Register 2017-05-03 轉引南德日報：惡意程式取得網銀帳密，再經 SS7 轉走 mTAN；O2-Telefónica 證實。南德原文打不開 | https://www.theregister.com/2017/05/03/hackers_fire_up_ss7_flaw/ |
| 4 | NIST SP 800-63B：2017 年版列「受限」，第 4 版是否沿用沒核（未核實） | **已核**。第 4 版（2025 年 8 月）仍寫 PSTN 頻外驗證「restricted」，並註明 NIST 可能調整 | https://pages.nist.gov/800-63-4/sp800-63b.html |
| 5 | MAS 2024 年：已啟用數位令牌者登入銀行時逐步停用「簡訊」OTP（未核實） | **已核並小幅更正**。2024-07-09 公告，三個月內、只講「登入」，寫的是 OTP，沒限定簡訊。正文「簡訊一次性密碼」改為「一次性密碼」 | https://www.mas.gov.sg/news/media-releases/2024/banks-in-singapore-to-strengthen-resilience-against-phishing-scams |
| 6 | FBI IC3 公告：320 件／1,200 萬美元；1,611 件／6,800 萬美元以上（二手轉引，原頁沒開到） | **已核**（原文 PSA220208，2022-02-08，I-020822-PSA），數字一致。來源改指原文 | https://www.ic3.gov/PSA/2022/PSA220208 |
| 7 | 台灣立法院財委會 11/30 討論銀行簡訊 OTP 退場（未核實） | **已核**（媒體轉述官方答詢）。金管會 11/30 在財委會專題報告時答詢：5 月已請銀行公會檢討，公會明年 2 月提報告，再決定全面取消或循序退場，**未定案** | https://cna.com.tw/news/afe/202611300069.aspx |
| 8 | 台灣假短劇 App 攔截簡訊的案子（連案件都沒找到） | **已核（媒體轉引刑事局）**。中央社：刑事局受理 100 多件。刑事局原始公布沒開到 | 同上 |
| 9 | 《數位中介服務法》草案 2022 年提出、參考 DSA、同年暫緩（未核實） | **已核（媒體）**。2022-06 公布草案；8 月 NCC 暫緩公聽會、退回檢討 | https://www.bnext.com.tw/article/70351/ncc-inter-li-june ；https://www.inside.com.tw/article/28659-moda-tiea-dma-deat |
| 10 | 紐約時報 2022：父親看診照片被判兒少性剝削、警方查無犯罪、Google 未恢復、連電話號碼都失去（未核實） | **已核（二手）**。2022-08-21 Kashmir Hill；Daring Fireball 等轉述：帳號連同 Google Fi 門號一起刪除；警方結案。NYT 原文打不開 | https://daringfireball.net/linked/2022/08/22/hill-csam ；https://www.nytimes.com/2022/08/21/technology/google-surveillance-toddler-photo.html（未開） |
| 11 | 台灣：消保申訴或民事訴訟（推論，未核實） | **仍未核**。沒找到消保會受理平台帳號停權爭議的統計或案例。保留標記 | — |
| 12 | 簡訊擴大起始日：照貼文推 11/30、媒體寫 12/1；貼文時間沒核到 | **已核**。Pichai 原貼文 2026-11-30 04:06 UTC（美西 11/29 晚上），寫「Starting tomorrow」，即美國時間 11/30；Google 官方帳號 02:03 UTC 也寫「will start rolling out tomorrow」 | https://x.com/sundarpichai/status/2127253022636130380 ；https://x.com/NewsFromGoogle/status/2127222026578563134 |
| 13 | Pichai 和 Google 官方的 X 原文（工具打不開，暫用媒體引述） | **已核**，兩句引文一致。**新增**：Google 寫「False positives are rare」，以及暫時鎖住時不刪信件、照片和檔案 | 同上 |
| 14 | Engadget：Google 說正在改進以減少誤判（媒體報導，沒重開） | **已核**（改以 Google 原貼文為據：「rolling out improvements to ensure fewer false positives」） | https://x.com/NewsFromGoogle/status/2127222026578563134 |
| 15 | 報告寫 Google 說誤判「偶爾」 | **更正**為「罕見」（原文 rare） | 同上 |
| 16 | 當事人認識 DeepMind 的人（Windows Latest） | **已核**。當事人更新貼文（經 Google 官方貼文引用）自己寫了，也寫希望幫到「沒有事先人脈」的人 | 同上 |
| 17 | Ed Andersen 原貼文 | **已核**（2026-11-29 12:09 UTC，原文一致，只寫 Family Mart，沒寫日本） | https://x.com/edandersen/status/2127012038471987306 |
| 18 | 微軟：帳號被鎖可用簡訊解鎖，任何門號都行（媒體報導） | **更正**。12/5 重開微軟現行說明頁，只寫登入 account.microsoft.com 照指示解鎖、不行填復原表單；「任何門號」只見於媒體引述和搜尋摘錄的舊版 | https://support.microsoft.com/en-us/account-billing/account-has-been-locked-805e8b0d-4141-29b2-7b65-df6ff6c9ce27 |
| 19 | 救援聯絡人可指定信任的人找回帳號（Yahoo Tech，媒體報導） | **已核並限縮**。Google 官方部落格 2025-10-15；講的是被鎖在帳號外（忘記密碼、手機遺失），沒說適用於被 Google 停用的帳號 | https://blog.google/technology/safety-security/recovery-contacts-verify-google-account/ |
| 20 | 歐盟專頁（未開） | **已核**。專頁：受 DSA 保護者在特定服務的限制上，可內部申訴、找認證的庭外爭議解決機構或上法院；Google 不受庭外機構決定拘束 | https://support.google.com/european-union-digital-services-act-redress-options/answer/13535501?hl=en |
| 21 | 家庭群組：管理員被停會不會連家人（沒查到文件，推論） | **部分核**。家庭說明頁：群組「被停用」時要由管理員修復自己的帳號；群組「被刪」時家庭付款方式不能用、共用 Google One／AI 方案權益沒了，成員保留帳號和已買內容。「管理員帳號被停」這個情境**仍沒直接寫**，推論保留但方向一致 | https://support.google.com/families/answer/6317858?hl=en |
| 22 | 付款 → AdSense 中間那段沒查到文件 | **部分核**。AdSense 說明頁：身分或地址沒驗證、沒設付款方式、合規審查會暫停撥款；YouTube 的 AdSense 保護性暫停最長 35 天。「付款帳戶凍結 → AdSense 停 → YPP 暫停」這條串法**仍沒有文件** | https://support.google.com/adsense/answer/164602?hl=en ；https://support.google.com/youtube/answer/14727845?hl=en |
| 23 | Apple 在台灣的停用申訴頁（沒查到） | **已核**（英文說明頁，台灣版沒另開）。因安全理由停用：不能登入、不能用任何 Apple 服務；另有只停「媒體與購買項目」一級；拿不回來時建議另開帳號 | https://support.apple.com/en-us/102640 |
| 24 | LINE 在台灣的停用申訴頁（沒查到） | **部分核（媒體）**。2025-04 今周刊：數發部表示，LINE 在使用者沒涉不法時未先通知就停權或刪帳號，違反《即時通訊軟體服務定型化契約應記載及不得記載事項》，可依消保法要求改正。LINE 官方停權申訴頁**仍沒找到**（help.line.me 首頁沒有這一節） | https://www.businesstoday.com.tw/article/category/183027/post/202504090002/ ；https://www.ey.gov.tw/Page/DFB720D019CCCB0A/e7aa2917-9d6f-46fa-be22-1af18c644ae9 |

## 「多常發生」：補到的數字

Google EU DSA VLOSE/VLOP 透明度報告，「Multi-Services」（跨服務）一類。報告的註解寫明，這一類就是「Google-wide account-level terminations」：所有 Google 產品和服務都不能登入。

| 期間（歐盟） | 主動停掉整個帳號 | 其中垃圾訊息 | 跨服務類申訴：維持／推翻／無須裁決 | 推翻比例（自己算） | 申訴處理中位數 | 來源 |
|---|---|---|---|---|---|---|
| 2025-01～06（2025-08-28 發布） | 1,459,718 | 1,435,316（約 98%） | 525,731／40,727／153（收到 568,273） | 約 7.2% | <1 天 | https://storage.googleapis.com/transparencyreport/report-downloads/pdf-report-27_2025-1-1_2025-6-30_en_v1.pdf |
| 2024-07～12（2025-02-28 發布） | 976,168 | 964,496（約 99%） | 806,196／173,583／44,017（收到 1,036,152） | 約 17% | — | https://storage.googleapis.com/transparencyreport/report-downloads/pdf-report-27_2024-7-1_2024-12-31_en_v1.pdf |

口徑：只算歐盟；跨服務類申訴也包含廣告相關（Article 16 通報）的申訴；申訴推翻不等於當初誤判；申訴和停權不是同一批，不能相除。2025 下半年、2026 上半年的報告，第三方目錄列為已發布（H2 2025 為 2026-02-28），但用同樣檔名格式找不到檔案，下載中心是 JS 頁面讀不到，所以這次用的是開得到的最新一份。歐盟 DSA 透明度資料庫沒查。Google 全球的帳號停用數字沒找到。

## 立論檢查

- 「被鎖的後果是整個帳號」：**撐得住**，而且更強了。除了停用說明頁，DSA 報告的定義也寫明整個帳號被停就是所有產品和服務都不能登入。要補的但書（已寫進報告）：Google 說「暫時鎖住」時不刪資料，驗證或申訴成功就全部拿回；Apple 也一樣分兩級。
- 「機率沒有數字」：**說過頭，已改**。誤判率確實沒有，但歐盟有停權件數和申訴推翻比例。h2 改成「誤判率沒有數字」，頁 00 第三格改成 7.2%，頁 07 整段改寫。新數字反而替反方加分：被整個停掉的帳號約 98% 被判定是垃圾訊息帳號。頁 10 已把這點寫進反方。
- 「先替收信、登入、收款各留一條不經過這個帳號的路」：屬於做法建議，不是投資建議。「登入」和「收信」有停用說明頁為據（用 Google 帳號登入會失效）。「收款」那一條原本建議把日常付款和收款分開，沒有官方依據，已改成先把 AdSense 說明頁列的身分、地址、付款方式驗證做完；分開付款只寫成沒有官方說明的保守做法。救援聯絡人的適用範圍也縮回官方部落格寫的範圍。

## 仍未核（保留標記或寫明）

1. 台灣消保申訴或民事訴訟能不能受理 Google 帳號停權（SVG 和表裡的「推論，未核實」保留）。
2. 「管理員帳號被停用」時的家庭群組。說明頁沒寫這個情境，推論保留。
3. 「付款帳戶凍結 → AdSense 停」這條串法沒有文件。
4. LINE 官方的停權申訴頁。
5. 南德日報、紐約時報原文：網站打不開，只有二手。
6. 2025 下半年以後的 Google DSA 報告檔案。
7. Anthropic、OpenAI 違規時停權範圍。
8. 沒動的：BetaNews、9to5Google（仍標「媒體報導，這次沒重開」）、簡訊解鎖適用條件、Google 中文說明頁的兩次上限、消保統計、台灣 YouTube 創作者人數、Antigravity FAQ、總條款現行頁截斷。

## 改了哪幾處（Q68-report.raw.html，共 82 處替換）

- 頁 00：h2「誤判率沒有數字」；第三格 0 個 → 7.2%（DSA）；pull「被誤鎖的機率」；四種答案的第 2、3、4 段（AdSense 中段、「罕見」、家庭和台灣改為「文件只寫到一半」）。
- 頁 01：SVG 家庭群組標籤文字；資料表家庭群組列；圖說補家庭說明頁。
- 頁 02：Google 官方原貼文（罕見、不刪資料、時間）取代 Engadget 那句；Pichai 原貼文已開；當事人自述人脈。
- 頁 03：圖標題、SVG 中段標籤文字、圖說、資料表 AdSense 列；新增 AdSense 撥款暫停一段；家庭群組兩段改寫；結論句。
- 頁 04：OpenClaw 段更正；其他 AI 公司條款段。
- 頁 05：申訴處理時間補 DSA 中位數；結論句。
- 頁 06：起始日；簡訊四條的前言；FBI、SS7、NIST、MAS 四列；FBI 圖說；微軟更正；台灣 OTP 段。
- 頁 07：eyebrow、h2、首段、圖標題、SVG 第四列標籤文字、資料表三列、Google 官方一條；「該去哪裡找」整段改成 DSA 數字與口徑；結論句。
- 頁 08：歐盟專頁內容；h3；數位中介服務法；新增 LINE／數發部、Apple 兩條；救援聯絡人；收款建議。
- 頁 09：炸雞那條的「對不上的地方」。
- 頁 10：反方第一條補 DSA；紐約時報案；結論句。
- 頁 11：前言與 14 列。
- 附錄：說明句；歐盟專頁、Google 官方說明、減少誤判、Pichai、起始日、OpenClaw、Ed Andersen、FBI、SS7、NIST、MAS、微軟、台灣 OTP、救援聯絡人、紐約時報、數位中介服務法各列；新增 AdSense 暫停撥款、家庭群組、LINE、Apple 四列，以及「多常發生（歐盟 DSA）」一組四列。
- 沒動：結構、CSS、SVG 座標與 class；只改了 SVG 內三處 `<text>` 文字（頁 01 家庭標籤、頁 03 中段標籤、頁 07 第四列標籤）。HTML 標籤已檢查配對無誤。新文字沒有讀者名字，也沒有新增一般個人的帳號名稱。
- 沒做：390px 實機截圖。新增內容都在既有的段落、清單和 `.table-scroll` 表格裡，沒有不能斷行的長字串，照理不會溢出，但沒有實際載入確認。
