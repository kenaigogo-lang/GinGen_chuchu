# 04. 階段三＆四：社群自動排程、IG 導流、品牌官網與周邊電商自動化

本指南涵蓋品牌對外曝光與變現的四大核心管線：**IG / Threads 排程發文**、**IG 留言自動私訊導流**、**Cloudflare Pages 免費商用官網**，以及**周邊電商記帳與庫存自動化**。

---

## 一、Meta 開發者後台前置準備（IG ＋ Threads 官方 API）

> 💡 **觀念提醒**：Instagram Graph API 與 Threads API 在 Meta 開發者後台屬於**兩套獨立的 Use Case（應用程式使用案例）**，都需要將帳號設為專業／創作者帳號。

- [ ] 前往 [Meta for Developers](https://developers.facebook.com/) 建立開發者帳號與應用程式。
- [ ] **Instagram 串接設定**：
  - [ ] 確認 IG 帳號已切換為「專業帳號（創作者或商業）」並綁定對應的 Facebook 粉絲專頁。
  - [ ] 勾選必要權限：`instagram_basic`、`instagram_content_publish`、`instagram_manage_comments`、`instagram_manage_messages`。
- [ ] **Threads 串接設定**：
  - [ ] 建立／加入「存取 Threads API」Use Case。
  - [ ] 勾選權限：`threads_basic`、`threads_content_publish`、`threads_manage_replies`。
  - [ ] 留意 Threads API 規格限制：單則文字上限 **500 字元**、最多 **5 個不重複連結**、24 小時最多 250 則發文，且採用「**建立媒體容器 (`creation_id`) → 發布容器**」兩段式發文。
- [ ] **長效 Token 自動續期**：
  - [ ] 將短效 Token 換成 **60 天長效 Token**。
  - [ ] 在 n8n 設一條每 45 天執行一次的排程工作流自動刷新 Token，避免每兩個月手動重授權。

---

## 二、工作流 A：審稿表打勾 → 自動排程發 IG & Threads

讓內容保有「**真實寵物鼠照片 ＋ 手繪反差萌 OS**」，同時把重複的排版與準點發文交給系統。

### 1. 建立審稿排程表（Google Sheets 或 Notion）
建議欄位：
- `ID` / `預計發文時間`（例如 `2026-12-20 20:00`）
- `圖片網址`（公開可讀取的圖片連結，可存於 Cloudflare R2 / Google Drive / Imgur 等）
- `IG 文案`（長文＋Hashtags）
- `Threads 文案`（500 字內、口語互動感、結尾丟問題引發討論）
- `人工審稿狀態`（`草稿` / `✅ 已核准` / `略過`）
- `發布狀態`（`待發布` / `已發布` / `失敗`）

### 2. 在 n8n 建置排程流程（可直接請 Claude Desktop 幫你建立）
- [ ] **Trigger**：`Schedule Trigger`（每 10 分鐘檢查一次）。
- [ ] **讀取資料**：撈取「`人工審稿狀態 == 已核准`」且「`發布狀態 == 待發布`」且「`預計發文時間 <= 現在時間`」的列。
- [ ] **IG 發布分支**：呼叫 Instagram Graph API 兩段式建立容器並發布。
- [ ] **Threads 發布分支**：呼叫 `graph.threads.net` 兩段式建立容器（若含圖檔等待數秒）並發布。
- [ ] **回寫狀態**：發布成功後將狀態更新為 `已發布`，若失敗則發送通知到你的 Telegram / Discord / Email。

---

## 三、工作流 B：IG 貼文留言「鼠鼠」→ 自動私訊送 LINE 貼圖連結

用自架 n8n 直接接 Meta Webhook，取代 2026 年免費額度大砍至 25 人的 ManyChat，爆文也不必多付按人頭算的月費。

### 建置步驟
- [ ] 在 n8n 建立一個 **Webhook Trigger**，取得你的 Railway 公開 HTTPS 網址（例如 `https://你的-n8n-網址/webhook/ig-comment`）。
- [ ] 在 Meta 開發者後台 → Webhooks 填入該網址與 Verify Token，訂閱 Instagram 的 `comments` 事件（n8n 需同時處理 Meta 初次驗證的 `GET hub.challenge` 請求）。
- [ ] 在 n8n 設計處理邏輯：
  1. **過濾條件（IF 節點）**：
     * 排除自己帳號的留言（避免無窮迴圈）。
     * 檢查留言文字是否包含關鍵字清單（例如：`鼠鼠`、`貼圖`、`+1`、`連結`）。
  2. **去重保護**：紀錄已回覆過的 `comment_id`（避免重複傳送私訊）。
  3. **呼叫 Instagram Messaging API（Private Reply）**：自動私訊回覆該粉絲，附上你的 LINE 貼圖商店購買連結（與品牌官網連結）。
  4. **公開留言輕回覆（選配）**：順手在留言區回覆「已經私訊把鼠鼠傳送給你囉 🐹✨」（可進一步拉高互動率）。
  5. **數據留存**：將觸發時間、貼文 ID、關鍵字寫入 Google Sheets，分析哪篇貼文導購轉換最好。

---

## 四、免費商用品牌官網（Cloudflare Pages）

> 💡 採用 **Cloudflare Pages** 而非 Vercel 免費版，確保 **100% 合法商用** 且 **靜態流量無上限**。

### 建置步驟
- [ ] 在 `GinGen_chuchu/website/` 建立輕量靜態品牌網站（HTML/CSS/JS、Astro 或 Vite，可請 AI 協助設計符合手繪鼠鼠風格的視覺）。
- [ ] 官網必備區塊：
  * 🐹 寵物鼠角色故事與手繪展示畫廊
  * 💬 **LINE 貼圖全系列卡片**（點擊直連 LINE STORE 購買頁）
  * 🛍️ **品牌周邊專區**（初期導連 7-11 賣貨便 / 蝦皮；未來可升級官網結帳）
  * 📱 IG / Threads 官方追蹤按鈕與商業合作聯絡方式
- [ ] 登入 [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages** → **Create** → 連接 GitHub `GinGen_chuchu` Repo。
- [ ] 設定 Root Directory 為 `website`（以及對應 Build Command / Output Directory），按下部署即可獲得免費 `*.pages.dev` HTTPS 網址。
- [ ] （選配）於 Cloudflare 購買品牌專屬網域並一鍵綁定，未來每次 `git push` 即自動更新官網。

---

## 五、階段四：周邊電商自動化（自動記帳・扣庫存・補貨提醒）

依照你販售周邊的成長階段，分兩段實施：

### 階段 4A：個人起步期（7-11 賣貨便 / 蝦皮 — 半自動最穩）
由於 7-11 賣貨便未對個人賣家開放即時 API，切勿冒險寫暴力爬蟲，建議採用最穩定的 **CSV 丟雲端自動化**：

- [ ] 在 Google Drive 建立 `周邊訂單_待處理` 資料夾。
- [ ] 在 Google Sheets / Notion 建立兩張表：
  * **庫存表**：`商品 SKU`、`品名`、`現有庫存`、`安全庫存水位`、`成本`、`售價`。
  * **帳本表**：`日期`、`訂單編號`、`通路`、`品項與數量`、`收款總額`、`平台手續費`、`淨利`。
- [ ] 在 n8n 建立 **工作流 C：訂單報表處理**：
  1. **Trigger**：`Google Drive Trigger`（偵測新上傳的賣貨便 / 蝦皮訂單 CSV）。
  2. **解析與拆單**：逐筆讀取訂單明細（以訂單編號去重，避免重複記帳）。
  3. **自動扣庫存**：依 SKU 扣減庫存表數量。
  4. **低庫存預警**：若 `現有庫存 <= 安全庫存水位`，立即發送 **Telegram / Discord / Email 通知**（⚠️ 注意：LINE Notify 已於 2025 年退場，請改用 Telegram Bot、Discord Webhook 或 LINE Messaging API）。
  5. **自動記帳**：自動計算扣除手續費後的實收淨利並寫入帳本表，月底可再串 AI 產出月度毛利與熱銷品分析。

### 階段 4B：規模成長期（獨立官網直購 — 即時全自動）
- [ ] 當每月周邊訂單量成長到值得擁有獨立購物車時，可升級至支援 **Webhook** 與 **台灣超取金流（綠界／藍新 7-11 交貨便）** 的系統（例如在固定月費 VPS 上架設 WooCommerce，或採用 Shopify / Shopline / Portaly）。
- [ ] 將工作流 C 的 Trigger 從「Google Drive 讀 CSV」直接換成「**電商平台 Order Created Webhook**」，後段的扣庫存、記帳、補貨通知節點**完全沿用不需重寫**！
