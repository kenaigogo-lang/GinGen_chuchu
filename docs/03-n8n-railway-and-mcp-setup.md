# 03. 自架 n8n ＋ Claude Desktop MCP 串接（Phase 2 以後）

> [!IMPORTANT]
> **達到 Phase 1.5 門檻之前不需要做這份文件的內容。** 前期用 Meta Business Suite 與 Threads 內建排程手動發文就夠了。
> 門檻見 [01. 路線圖](./01-roadmap-and-architecture.md)。

本文件說明如何架設 n8n 自動化中樞，並讓電腦上的 Claude Desktop 透過 MCP 協助新增、修改、除錯 n8n 流程。

---

## 一、先在本機試跑 n8n

雲端主機要付月費，先在自己電腦確認流程可行再上雲。

- [ ] 安裝 Node.js（LTS 版），執行 `npx n8n` 啟動，瀏覽器開 `http://localhost:5678`。
- [ ] 建立第一個測試流程（例如：手動觸發 → 寫一列到 Google Sheets）。
- [ ] 確認要做的流程都能在本機跑通，再進入第二節。

> [!NOTE]
> 本機 n8n 沒有公開 HTTPS 網址，所以**無法接收 Meta Webhook**（Phase 3 的留言自動私訊需要雲端版）。Phase 2 的排程發文在本機就能測試。

---

## 二、部署到 Railway

> [!WARNING]
> 原企劃提到「Zeabur 已公告 2026 年底停運」，此說法 ⚠️ **待查證**。本計畫採用 Railway，不依賴 Zeabur。
> Railway 方案與價格請以 [Railway 官網](https://railway.com/pricing) 當下公告為準。

### 部署步驟
- [ ] 用 GitHub 帳號登入 [Railway](https://railway.com/)。
- [ ] **New Project → Deploy a Template**，選擇附 **PostgreSQL** 的 n8n 模板（避免重啟後資料遺失）。
- [ ] 設定環境變數：
  * `N8N_ENCRYPTION_KEY`：隨機長字串，**另外備份在密碼管理器**，遺失後所有已存的帳號授權都無法解開。
  * `GENERIC_TIMEZONE` 與 `TZ`：`Asia/Taipei`。
  * `WEBHOOK_URL`：Railway 配發的 `https://...up.railway.app` 網址。
- [ ] 開啟網址建立 n8n 管理員帳號，使用強密碼並**啟用兩步驟驗證（2FA）**。
- [ ] 在 Railway Billing 設定**用量上限與通知**，避免流程寫錯無窮迴圈燒錢。

### 備份
- [ ] 建一條每週執行的流程，把所有 Workflow JSON 匯出到 Google Drive 或**私人** GitHub repo（不含 Credentials）。

---

## 三、讓 Claude Desktop 透過 MCP 修改 n8n 流程

接上後可以用白話請 Claude 新增流程、改節點參數、讀執行紀錄找錯誤。

> [!NOTE]
> n8n 與 Claude Desktop 的 MCP 支援更新很快，以下設定以 n8n 官方文件與 Claude Desktop 當下版本為準。

### 方式 A：n8n 內建 MCP（優先嘗試）
- [ ] 在 n8n 後台 **Settings** 找到 MCP 相關設定（依版本名稱可能不同），啟用並取得 MCP 端點網址與驗證資訊。
- [ ] 在要讓 Claude 操作的流程開啟「可供 MCP 使用」選項。
- [ ] 在 Claude Desktop 的 **設定 → Connectors** 新增遠端連接器，填入 n8n 的 MCP 端點網址。新版 Claude Desktop 可直接連遠端 MCP，通常**不需要**再用 `supergateway` 之類的橋接工具。

### 方式 B：開源 `n8n-mcp`（需要更完整的建立與除錯功能時）
- [ ] 在 n8n 後台 **Settings → n8n API** 建立 API Key。
- [ ] 編輯 `%APPDATA%\Claude\claude_desktop_config.json`：

```json
{
  "mcpServers": {
    "n8n-mcp": {
      "command": "npx",
      "args": ["-y", "n8n-mcp"],
      "env": {
        "N8N_API_URL": "https://你的-n8n-網址",
        "N8N_API_KEY": "填入你的 API Key"
      }
    }
  }
}
```

> [!CAUTION]
> 這個設定檔含有 API Key，**不要**複製進這個 repo。

### 驗收
- [ ] 重新啟動 Claude Desktop，確認 n8n 工具已出現。
- [ ] 請 Claude：「列出我 n8n 裡的所有流程，並建立一個叫 `Test_Ping` 的測試 Webhook 流程。」

> [!TIP]
> 流程節點可以交給 Claude 改，但 Google、Instagram、Threads 等**帳號授權**一律由你本人登入 n8n 網頁手動綁定。

---

## 四、手機遠端操作（取代原 Meta Muse 規劃）

> [!WARNING]
> 原企劃使用「Meta Muse」的 Space、Custom Connector 等功能，⚠️ **無法確認該產品與這些功能存在**，因此暫不採用。若你確認有這個 App 且功能屬實，可再補回。

替代方案（擇一即可）：

| 方案 | 做法 | 適合用途 |
| :--- | :--- | :--- |
| **手機瀏覽器開 n8n** | 直接登入 n8n 網頁版 | 查執行紀錄、手動執行流程 |
| **Telegram Bot** | n8n 建一條 Telegram Trigger 流程，傳訊息給 Bot 就觸發 | 隨手把靈感寫進審稿表、查本週數據 |
| **Google 表單** | 表單送出 → n8n 讀取新回應 | 不想裝 App，用手機填表單就好 |

- [ ] 所有對外的 Webhook 都要加上驗證（Header Secret 或 Telegram 只接受你自己的 chat ID），避免陌生人觸發。
