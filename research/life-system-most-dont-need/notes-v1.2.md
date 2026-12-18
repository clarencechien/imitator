# Q161 v1.2 核對紀錄（2026-12-18）

觸發：Clarence 12/18 貼了一段「台灣用戶已可在 Muse 綁 Stripe Link 代購結帳」的整理（帶 abmedia、ai.com.tw、兩則 Threads 連結），跟 v1.1 頁 07「Link 這條路兩頭都沒接上」相反。

## 逐條核對
| 貼文說法 | 結果 | 依據 |
|---|---|---|
| Settings > Wallet > Add > Link by Stripe（官方推薦） | 證實（社群回覆） | Threads @meta.ai 12/10 回覆 rio_lifetv（Playwright 開頁面讀到原文） |
| 每筆一張限單次、限金額虛擬卡 | 證實 | 同上；abmedia；Stripe 新聞稿（v1.1 已有） |
| 已在 PChome 成功下單、要做發卡行 3D 驗證 | 證實，但有條件 | abmedia 2026-12-10（WebFetch；Cloudflare 擋 curl/Playwright，沒繞）：NT$5,120、上限 TWD 5,500、Mastercard Identity Check。**測試在台灣上架前，用美國 VPN 註冊** |
| 核准卡、換店要重新核准 | 證實 | abmedia（核准 12 小時有效、綁單一商店） |
| momo 雲端瀏覽器加不進購物車 | 證實 | abmedia |
| 海外交易手續費約 1.5% | **查不到**，abmedia 沒寫，其他來源也沒有；報告只寫「會不會多收手續費查不到原文」 | — |
| ai.com.tw 實測 | **不成立**：該文只轉述 Meta 官方說可用 Link，沒有台灣實測 | ai.com.tw 2026-12-10 |
| clementtang Threads「Muse 在台灣是透過 Stripe 的 LINK 來支付」 | 證實是他說的（個人貼文） | Threads |

反方：free.com.tw 2026-12-10（12/16 修改）問 Muse，回答還不能用 Muse 錢包代付；vocus、aiposthub 12/13 也說台灣查無官方付款資料。Stripe 文件（11 國、只限美國消費者）沒變。

## 改了什麼（v1.1 → v1.2）
- 主軸註解、頁 00 pull、結論「站得住的」第 5 條、頁 07 h2／h3／圖標題／圖內「賣的人」一行／圖的數字加一列、頁 07 尾段 mark：從「兩頭都沒接上」改成「賣的人那端通（台灣店家收得到虛擬卡），卡在買的人帳號在不在名單；官方沒開、有人走通」。
- 頁 07 新增 h3「實測：Link 的虛擬卡在 PChome 刷過了」三段（abmedia 實測、meta.ai Threads 回覆與 free.com.tw 反方、合起來讀）。
- 原本「台灣商家理論上收得到」的推論，現在有實測支持，拿掉「理論上」。
- report-finish：規格 10/10、製作痕跡 0；手機寬度無橫向捲動。
