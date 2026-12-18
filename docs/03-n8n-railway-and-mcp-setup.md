# 03. 階段二：Railway 自架 n8n ＋ Claude Desktop MCP ＋ 手機 Muse 串接

本指南說明如何把 **n8n** 放到雲端 24 小時穩定運作，並串接 **電腦版 Claude Desktop（工程師模式：改流程、修 Bug）** 與 **手機版 Meta Muse（遙控器模式：查狀態、觸發流程）**。

---

## 一、在 Railway 一鍵部署自架 n8n

> ⚠️ **2026 平台提醒**：勿使用已公告於 2026 年底停止營運的 Zeabur；本計畫採用 **Railway**（穩定、自帶 HTTPS、按量計費）。

### 部署步驟
- [ ] 註冊並登入 [Railway](https://railway.com/)（可使用 GitHub 帳號登入）。
- [ ] 點選 **New Project** → **Deploy a Template**，搜尋官方或社群維護的 **n8n（含 PostgreSQL）** 模板。
  * *提示*：建議選擇附帶 **PostgreSQL 資料庫** 的模板，避免重啟時資料遺失，也利於日後流量擴充。
- [ ] 檢查環境變數（Variables）：
  * `N8N_ENCRYPTION_KEY`：設定一組隨機長字串並**另外安全備份**（用來加密你的所有憑證）。
  * `GENERIC_TIMEZONE` 與 `TZ`：設為 `Asia/Taipei`（確保排程發文使用台灣時間）。
  * `WEBHOOK_URL`：填入 Railway 配發給你的公開 `https://...up.railway.app` 網址（Meta Webhook 必須是 HTTPS）。
- [ ] 部署完成後打開公開網址，建立你的 n8n 管理員帳號與強密碼。
- [ ] **設定費用警示**：在 Railway Billing 設定每月帳單上限提醒（例如 \$10 美元），避免寫錯無窮迴圈意外燒費。

### 定期備份建議
- [ ] 建立一條 n8n 備份工作流（每週一次），自動將所有 Workflow JSON 匯出並存到你的 Google Drive 或**私密** GitHub Repo（僅備份流程結構，不含 Credentials 密鑰）。

---

## 二、讓電腦版 Claude Desktop 透過 MCP 直接修改 n8n 流程

接上後，你不需要自己慢慢拉節點，直接對 Claude Desktop 講白話就能建新流程、改邏輯、看失敗 Log 修 Bug。

### 步驟 1：在 n8n 端開啟 API / MCP 權限
- [ ] 登入你的 Railway n8n 後台。
- [ ] 路徑 A（n8n 原生 Instance-level MCP）：前往 **Settings → Instance-level MCP**（依版本可能位於 Connectors），啟用 MCP 存取並取得 MCP Endpoint URL 與驗證憑證；在需要讓 Claude 操作的 Workflow 右上角選單開啟 **Available in MCP**。
- [ ] 路徑 B（使用 n8n REST API ＋ 開源 `n8n-mcp`）：前往 **Settings → n8n API** 建立一組 **API Key**（複製並妥善保存），搭配開源 `n8n-mcp` Server 可進行更完整的 Workflow 建立、更新與 Execution Logs 除錯。

### 步驟 2：在 Windows 電腦的 Claude Desktop 加入設定
- [ ] 打開 Claude Desktop 設定檔：
  `%APPDATA%\Claude\claude_desktop_config.json`
- [ ] 加入 n8n MCP Server 設定（依你採用的連接方式選擇其一）：

**範例 A：連接 n8n 原生遠端 MCP（透過 `supergateway` 橋接）**
```json
{
  "mcpServers": {
    "n8n": {
      "command": "npx",
      "args": [
        "-y",
        "supergateway",
        "--sse",
        "https://你的-n8n-網址/mcp-endpoint"
      ]
    }
  }
}
```

**範例 B：透過 `n8n-mcp` 串接 n8n REST API（完整管理與除錯）**
```json
{
  "mcpServers": {
    "n8n-mcp": {
      "command": "npx",
      "args": ["-y", "n8n-mcp"],
      "env": {
        "N8N_API_URL": "https://你的-n8n-網址",
        "N8N_API_KEY": "填入你的_N8N_API_KEY"
      }
    }
  }
}
```

- [ ] 重新啟動 **Claude Desktop**，確認對話框工具列已出現 n8n MCP 工具。
- [ ] **驗收測試**：對 Claude 下指令：
  > 「列出我現在 n8n 裡的所有工作流，並幫我建立一個名為 `Test_Ping` 的測試 Webhook 工作流。」

> 🔐 **分工原則**：流程節點都可以叫 Claude 幫你改，但各平台（Google、IG、Notion）的 **Credentials 登入授權**請一律由你本人登入 n8n 網頁手動綁定一次，確保資安。

---

## 三、設定手機版 Meta Muse（品牌看板 Space ＋ 遠端遙控 n8n）

Meta Muse 不適合拿來當伺服器，但它非常適合當你的**隨身創意雷達與遙控器**。

### 步驟 1：建立「GinGen_chuchu 品牌總控室」Space
- [ ] 打開手機 Meta Muse App，下達指令建立專屬 Space：
  > 「幫我建立一個名為『GinGen_chuchu 品牌總控室』的空間（Space），分成三個區塊：1. Threads 台灣寵物圈熱門話題與靈感收集、2. 每週貼文與貼圖點子清單、3. 品牌待辦進度追蹤。」
- [ ] 檢查隱私設定：將敏感操作權限設為「一律詢問」，並視個人需求關閉模型訓練資料共享。

### 步驟 2：透過 Custom Connector（自訂連接器）或 Webhook 遙控 n8n
- [ ] 先在 n8n 建立 1～3 個常用的 **Webhook 觸發工作流**（例如：`新增貼文靈感到審稿表`、`查詢本週 IG 互動與庫存摘要`），並加上 Header Secret 驗證（避免陌生人亂打你的網址）。
- [ ] 在 Meta Muse 對話框中，使用自然語言建立自訂連接器（Custom Connector）：
  > 「幫我建立一個使用 Streamable HTTP 的自訂連接器，名稱叫 `GinGen_n8n`，連到我的 n8n MCP / Webhook 端點 `https://你的-n8n-網址/...`。」
- [ ] 當 Muse 跳出**安全憑證輸入視窗（Secure Credential Store）**時，再填入你的 API Key 或 Webhook Secret（切勿直接把密鑰打在一般聊天訊息裡）。
- [ ] **驗收測試**：在手機 Muse 輸入「把這個靈感寫進我的 n8n 審稿表：鼠鼠今天為了搶葵花籽翻跟斗」，確認資料成功出現在 Notion / Google Sheets 中。
