# 04. 社群經營、IG 導流、品牌官網與周邊電商

本文件依階段排列：先手動經營（Phase 1.5），再自動排程（Phase 2）、留言自動導流與官網（Phase 3），最後是周邊電商（Phase 4）。

---

## 一、Phase 1.5：手動經營 SOP（免開發）

### 內容支柱
| 類型 | 比例 | 範例 |
| :--- | :--- | :--- |
| **實拍＋手繪 OS** | 約 60% | 小金針塞頰囊的照片，旁邊畫插畫版吐槽「這些都是本鼠的退休金」 |
| **插畫小漫畫** | 約 30% | 四格：白天叫不醒 → 半夜狂跑滾輪 → 主人被吵醒 → 「這是本鼠的上班時間」 |
| **貼圖宣傳** | 約 10% | 新貼圖介紹、貼圖使用情境 |

### 每週節奏
- [ ] 每週固定時段拍照（配合小金針傍晚以後活動的時間，不在白天叫醒牠）。
- [ ] 每週發 3 篇，用 **Meta Business Suite** 預約 IG、用 **Threads 內建排程**預約 Threads。
- [ ] 每篇結尾丟一個問題（例：「你家鼠鼠也會這樣嗎？」），引導留言。
- [ ] 親自回覆前 1 小時內的留言。
- [ ] 每週日把數據記到 Google Sheets（追蹤數、按讚、留言、分享、貼圖銷量）。

---

## 二、Meta API 前置準備（Phase 2 起）

> [!WARNING]
> Instagram API 在 2024～2025 年有大幅改版，原企劃寫的權限名稱可能已過時。以下為撰寫時的理解，⚠️ **請以 [Meta for Developers 官方文件](https://developers.facebook.com/docs/instagram-platform) 為準**。

- [ ] 在 [Meta for Developers](https://developers.facebook.com/) 建立應用程式。
- [ ] **Instagram**：
  - [ ] IG 帳號切換為專業帳號（創作者或商業）。
  - [ ] 新版「Instagram API（以 Instagram 登入）」不一定需要綁定 Facebook 粉絲專頁；權限名稱為 `instagram_business_basic`、`instagram_business_content_publish`、`instagram_business_manage_comments`、`instagram_business_manage_messages` 等。
- [ ] **Threads**：
  - [ ] 加入 Threads API 使用案例，權限 `threads_basic`、`threads_content_publish`、`threads_manage_replies`。
  - [ ] 規格限制：單則文字 500 字元、24 小時發文數有上限、採「建立媒體容器 → 發布」兩段式。
- [ ] **長效 Token**：短效 Token 換成 60 天長效 Token，並在 n8n 排程每 45 天自動更新。

> [!IMPORTANT]
> **App Review 與商家驗證**：應用程式在「開發模式」下，只有被加為測試人員的帳號才能觸發 Webhook 與私訊。
> 要讓一般粉絲留言也能觸發自動私訊（工作流 B），必須通過 Meta 的 **App Review** 與**商家驗證**，審核可能需要數週並要錄影說明用途。請預留時間。

---

## 三、工作流 A：審稿表打勾 → 自動發 IG 與 Threads（Phase 2）

### 審稿排程表（Google Sheets）
| 欄位 | 說明 |
| :--- | :--- |
| `ID` | 流水號 |
| `預計發文時間` | 例：`2027-01-10 20:00` |
| `圖片網址` | 公開可讀取的連結（Cloudflare R2、Google Drive 公開連結等） |
| `IG 文案` | 長文＋Hashtag |
| `Threads 文案` | 500 字內，口語、結尾丟問題 |
| `審稿狀態` | `草稿`／`已核准`／`略過` |
| `發布狀態` | `待發布`／`已發布`／`失敗` |

### n8n 流程
- [ ] **觸發**：Schedule Trigger，每 10 分鐘檢查一次。
- [ ] **篩選**：`審稿狀態 = 已核准` 且 `發布狀態 = 待發布` 且 `預計發文時間 <= 現在`。
- [ ] **IG 分支**：建立容器 → 發布。
- [ ] **Threads 分支**：建立容器 → 等待處理完成 → 發布。
- [ ] **回寫**：成功改為 `已發布`；失敗改為 `失敗` 並發 Telegram 通知。
- [ ] **防重發**：寫入 `發布狀態` 後才算完成，避免流程重跑時同一篇發兩次。

---

## 四、工作流 B：IG 留言「啾啾」→ 自動私訊貼圖連結（Phase 3）

> [!NOTE]
> 原企劃以「ManyChat 免費版已緊縮至 25 位聯絡人」作為自架的理由，此數字 ⚠️ **待查證**。無論 ManyChat 方案如何，自架 n8n 的優點是不按聯絡人數計費。

### 前置條件
- [ ] n8n 已部署在雲端（需要公開 HTTPS 網址）。
- [ ] Meta App 已通過 App Review（見第二節）。

### 建置步驟
- [ ] n8n 建立 Webhook Trigger（例：`https://你的-n8n-網址/webhook/ig-comment`），並處理 Meta 初次驗證的 `GET hub.challenge` 請求。
- [ ] Meta 後台 Webhooks 填入網址與 Verify Token，訂閱 Instagram `comments` 事件。
- [ ] 流程邏輯：
  1. **過濾**：排除自己帳號的留言；檢查是否含關鍵字（`啾啾`、`貼圖`、`+1`）。
  2. **去重**：記錄已回覆的 `comment_id`，同一則留言只私訊一次。
  3. **私訊回覆（Private Reply）**：傳送 LINE 貼圖連結與官網連結。注意 Meta 對私訊回覆有時間與次數限制，以官方文件為準。
  4. **公開回覆（選配）**：在留言下回「已經把啾啾傳送給你囉 🐹」。
  5. **數據紀錄**：記錄時間、貼文 ID、關鍵字，分析哪篇貼文帶來最多導流。

> [!CAUTION]
> **個資**：留言者的 IG 帳號屬於個人資料。數據表只記錄分析需要的欄位（建議不記帳號名稱，只記貼文 ID 與次數），資料表權限設為僅自己可看，不放進公開 repo。

---

## 五、品牌官網（Phase 3）

> 採用 **Cloudflare Pages**：免費方案可商用。Vercel 免費（Hobby）方案條款禁止商業用途，不採用。

- [ ] 在 `website/` 建立靜態網站（HTML／CSS，或 Astro）。
- [ ] 必備區塊：
  * 🐹 小金針啾啾的角色故事（取自品牌設定書）與插畫畫廊
  * 💬 LINE 貼圖與表情貼全系列，點擊連到 LINE STORE
  * 🛍️ 周邊專區（Phase 4 前先放「預購意願調查」表單）
  * 📱 IG／Threads 連結與合作聯絡方式
- [ ] Cloudflare Dashboard → **Workers & Pages** → 連接 GitHub repo，Root Directory 設為 `website`。
- [ ] （選配）購買品牌網域並綁定。

> [!NOTE]
> Cloudflare 近年也推廣以 Workers 部署靜態網站，兩者擇一即可，以當下官方建議為準。

---

## 六、周邊電商與自動記帳（Phase 4）

### 4A：小量起步（7-11 賣貨便／蝦皮）
- [ ] **先做預購調查**：用 Google 表單調查想要的品項（壓克力吊飾、貼紙、帆布袋、杯墊…）與意願數量，再決定第一批。
- [ ] Google Drive 建立 `周邊訂單_待處理` 資料夾。
- [ ] 建兩張表：
  * **庫存表**：`SKU`、`品名`、`現有庫存`、`安全庫存`、`成本`、`售價`
  * **帳本表**：`日期`、`訂單編號`、`通路`、`品項與數量`、`收款總額`、`平台手續費`、`淨利`
- [ ] n8n **工作流 C**：
  1. **觸發**：Google Drive 偵測新上傳的訂單 CSV。
  2. **拆單與去重**：以訂單編號去重，避免重複記帳。
  3. **扣庫存**：依 SKU 扣減。
  4. **低庫存通知**：`現有庫存 <= 安全庫存` 時發 Telegram／Discord／Email 通知（LINE Notify 已於 2025 年 3 月停止服務）。
  5. **記帳**：計算扣除手續費後的淨利並寫入帳本表。

> [!CAUTION]
> 訂單 CSV 含有買家姓名、電話、門市等個資，**只放 Google Drive 私人資料夾**，不要放進 repo，處理完建議定期刪除原始檔。

### 4B：規模成長（獨立官網直購）
- [ ] 訂單量穩定後，評估支援 Webhook 與台灣超商取貨金流的平台（例：Shopline、Shopify、WooCommerce＋綠界／藍新）。
- [ ] 把工作流 C 的觸發換成「平台新訂單 Webhook」，後段扣庫存與記帳節點沿用。
- [ ] 同步處理稅籍登記（見 [05](./05-ip-legal-and-business.md)）。
