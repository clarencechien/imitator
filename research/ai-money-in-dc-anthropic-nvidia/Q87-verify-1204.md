# Q87 核對紀錄（2026-12-04 核對輪）

> 利益揭露：核對者是 Claude（Anthropic 的模型），題目的指控對象是 Anthropic。原則同 12-03：只有開到一手來源才拿掉標記；對 Anthropic 有利或不利的修正一樣照改。這一輪重新驗證的 v3 數字（參議員那一圈至少 312,600、Ricketts 的 super PAC 支持 262,625）都是對 Anthropic 不利的，全部成立，照留。
> 只動了 `Q87-report.raw.html` 和這份紀錄。備份 `Q87-report.raw.v3pre.html` 沒動。沒有 commit、沒有發佈。`Q87-report.html`（精煉版）沒同步。
> 12-03 已驗證的項目（134,250 的 22 筆、LD-2 九份季報、台灣法條等）沒有重做。

## 結論

1. **v3 新增的四件全部成立。** FEC API 逐委員會重抓，312,600 的五個數都對；262,625 對到 FEC 獨立支出原始檔；2,500 萬宴會廳除了逐字稿，華郵 10 月取得的捐款表也是這個數；Breitbart 的數字照原文無誤（但這只證明它這樣寫）。
2. **一處更正（Banks 的 500 萬）。** 逐字稿上下文指的是 2025 年的 GAIN AI 法案，報告原本拿 Nvidia **2026** 前三季 469 萬對照，期間錯了。改成 Nvidia **2025** 全年自報 497 萬（外部公司另 103 萬）。量級結論不變（仍是「同一個量級」），但這筆錢花在哪個法案申報不分，仍標未核。
3. **一處拿掉標記（Nvidia 申報口徑）。** lda.gov 的 `expenses_method` 欄：Nvidia 三季都是 C（稅法 §162(e)），Anthropic、OpenAI 是 A（遊說揭露法）。彙整站說的對。這會影響頁 02 遊說圖的比較，figcaption 補一句「只能比量級」。
4. **其餘標記保留**：Mast–Amodei 閉門座談、7-17 名單、12-01 訪談「非機密」、監察院平台欄位都查不到一手。
5. **主軸不變。** 參議員那一圈的錢比三位主席的 13 萬大，仍在 FEC 逐筆那一層，查得到；「因此質詢」查不到；Banks 數字的修正不改變「Nvidia 那一邊的遊說是同一量級」。

## 逐項

| # | 項目 | 修改前 | 修改後 | 來源 | 判定 |
|---|---|---|---|---|---|
| 1 | Nvidia 申報口徑和另兩家不同（頁 11 查不到表） | 彙整站說的，未核實 | 寫明 Nvidia 勾 C（§162(e)）、Anthropic／OpenAI 勾 A（LDA），只能比量級；遊說圖 figcaption 同步補一句 | lda.gov API `filings/?client_name=…&filing_year=2026` 的 `expenses_method`；三家 Q1 申報原件 | **對，拿掉標記** |
| 2 | Banks「Nvidia spent $5 million, hired dozens of lobbyists」（頁 02 datatable、頁 06、頁 11、附錄，共 4 處） | 議員說法，未核／沒獨立核對；對照 Nvidia 2026 前三季 469 萬 | 引句對到逐字稿；法案是 2025 年 GAIN AI（參院 2025-10 放進國防授權法，12 月最終版沒收）。對照改成 Nvidia 2025 全年自報 497 萬（Q1 1A 94 萬＋Q2 62 萬＋Q3 3A 195 萬＋Q4 4A 146 萬，用修正版）＋外部公司 103 萬；2025 下半年自報表列 S.2296 國防授權法，Tiber Creek 2025 Q4 列 GAIN AI Act（H.R.5885）。469 萬那句留作參考 | TechPolicy.Press 逐字稿；lda.gov 2025 Nvidia 申報四份；Nextgov 2025-12、Lawfare | **對照期間錯，已更正**；花在他法案上多少**仍未核**（標記保留，4 處） |
| 3 | 12-01 訪談逐字稿、「非機密場合」 | 未核實 | 12-04 兩委員會新聞稿列表只有「Top Five Takeaways」，沒有逐字稿；AP（Mascaro、Tucker）寫 closed-door、transcribed，沒寫非機密 | foreignaffairs.house.gov、chinaselectcommittee.house.gov 新聞稿列表；ADN 轉 AP 12-01 | **仍未核實**（補查詢結果） |
| 4 | 2025-03 Mast 與 Amodei 閉門座談（4 處） | 未核實 | 頁 11 補一句：外委會網站最接近的是 2025-02-12 DeepSeek 與出口管制圓桌，沒列出席者，不能當同一場 | 外委會網站；新聞搜尋 | **仍未核實** |
| 5 | 7-17 廣告活動名單含 Mast、Moolenaar（3 處） | 未核實 | 頁 11 補：重開 Washington Examiner 仍只點名 Donalds、Hawley、Cotton、Moody；Crypto Briefing 同日寫 16 人沒列名字 | Washington Examiner 7-17；Crypto Briefing 7-17 | **仍未核實** |
| 6 | 監察院平台實際欄位 | 未核實 | 不變 | ardata.cy.gov.tw 是動態頁，抓不到內容 | **仍未核實** |
| 7 | 附錄定義說明 | 12-04 只寫補參院聽證 | 加一句「同日另做一輪核對」 | — | 文字更新 |
| 8 | v3：參議員 FEC 抽查 312,600 | 12-04 自查，API 額度用完前抓的 | 五個委員會重抓全對：Ricketts Victory Fund（C00832949）10 筆 8 人 100,000（2026-05-01～06-30）；Rounds 競選（C00532465）非 memo 19 筆 61,600；Rounds Victory（C00915140）5 筆 41,500；Warner 競選（C00438713）非 memo 16 筆 59,500；Warner Victory（C00895219）5 筆 50,000。Ricketts 競選委員會（C00832436）memo 15 筆 52,500 確實是分帳、沒重複算 | api.open.fec.gov schedule_a，`contributor_employer=anthropic`，2026 週期 | **對**（附錄那列補一句重抓結果） |
| 9 | v3：Defending Our Values PAC 支持 Ricketts 262,625 | Transformer 追蹤頁 | FEC 原始檔：修正版申報 1975019，250,000 電視廣告（2026-02-10）＋11,860 製作＋765 製作，初選期間；頁 09 與附錄補 FEC 連結與時間 | FEC `independent_expenditure_2026.csv`；Transformer | **對**（補細節：是 2 月初選期的廣告） |
| 10 | v3：宴會廳 2,500 萬 | 逐字稿（非官方） | 補第二個來源：華郵 10-15 取得的捐款表，Nvidia 2,500 萬，與 Apple 等並列最大 | TNW 2026-10-16 轉述華郵；逐字稿（Warren、Van Hollen、Warnock 都問，黃答 "We donated $25 million, not for President Trump's ballroom"） | **對** |
| 11 | v3：Breitbart「23 位裡 19 位」 | 單一來源 | 照原文無誤：19／23；員工 1,100,940（17 位）；PAC 30,000；說客 74,800；Ricketts 234,500（全體參議員最高）、Rounds 161,600、Warner 133,000 是員工捐款一項；Warren、Tillis、Crapo、Kennedy 零；作者引 Kevin Bass。報告補一句「三個數是員工個人捐款一項」 | Breitbart 12-03 原文 | **轉述正確**；19／23 與 110 萬總數仍沒重算（報告原本就這樣寫） |

另外確認（沒改動）：Ricketts "I don't believe a single word that you say"、Kim 的 Claude 蒸餾數字與黃 "These are questions probably for Anthropic" 都對到逐字稿。

## 標記數

計法：HTML 原始碼字串出現次數。「未核」含「未核實」，下表分開列。

| 標記 | 修改前 | 修改後 | 說明 |
|---|---|---|---|
| 未核實 | 11 | 11 | 拿掉 1（Nvidia 口徑）；附錄定義段多寫一次（+1）。掛在事實上的：10 → 9 |
| 未核（不含「未核實」） | 2 | 5 | Banks 原本的「沒獨立核對」「沒有獨立核對」改寫成「未核」（+2）；附錄定義段 +1 |
| 沒獨立核對／沒有獨立核對 | 2 | 0 | 改成「未核」並寫明是哪一部分未核 |
| 未獨立核對、【未核】 | 0 | 0 | |
| `<span class="unv">` | 3 | 3 | 兩個「未核實」、一個「單一來源」（Fox 會前打聽），沒動 |
| **掛在事實上的標記合計** | **14** | **13** | 只拿掉 1；Banks 4 處保留但縮小到「花在哪個法案」 |

剩下的 13：Mast–Amodei 閉門座談 4、7-17 名單 3、12-01「非機密」1、監察院平台 1、Banks 4。

結構：`<figure>` 9→9、`<details class="datatable">` 9→9、`<svg>` 9→9、`<table>` 12→12、`<section>` 13→13、`<tr>` 201→201；HTML 標籤配對檢查 0 錯。沒有刪任何有出處的數字。

## 沒做到的

- Breitbart 的 19／23、1,100,940、74,800 沒重算（要 23 位全部委員會，DEMO_KEY 額度不夠；FEC 個人捐款批次檔 2.7 GB 下載中斷後放棄，因為 API 恢復後五個數已對完）。
- Fischer-Rounds Victory、Mark Warner Action Fund、Warner Vindman Victory Fund、Ricketts-Schmitt Victory Fund 等委員會沒查，所以 312,600 仍是「至少」。
- Public First Action 7-17 原始公告、Google 政治廣告報告原件。
- 12-01 訪談逐字稿（截至 12-04 未公布）。
- Nvidia 2025 自報表上的 S.A. 3505 是不是 Banks 的 GAIN AI 修正案，沒對到（國會紀錄另有 Banks 的 SA 3714），報告沒寫這個推論。

## 發佈 slug 建議

`ai-money-in-dc-anthropic-nvidia`（31 字元）
