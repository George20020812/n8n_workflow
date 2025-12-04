## 🛠️ LINE Bot / n8n / GraphRAG 專案環境建置指南

本指南將引導您完成部署 LINE 聊天機器人、n8n 工作流程以及 GraphRAG API 所需的環境設定。

### 一、 ngrok 配置與啟動

由於 LINE Messaging API 需要一個公開且可訪問的 HTTPS 終端點來傳送 Webhook，我們將使用 ngrok 進行穿透。

1.  **下載與註冊 ngrok：**
    * 請先前往 ngrok 官方網站：[https://ngrok.com/](https://ngrok.com/)。
    * 下載適合您作業系統的 ngrok 應用程式。
    * 完成帳號註冊與認證，以便取得您的認證 Token（Auth Token）。

2.  **啟動 ngrok 服務：**
    * 請開啟您的終端機（Terminal/Command Prompt），並使用 ngrok 服務將本地的 **5678** 連接埠公開。
    * 執行以下指令：

    ```bash
    ngrok http 5678
    ```

    > **💡 備註：** 這裡假設您的 **n8n** 服務或接收 Webhook 的應用程式運行在本地的 `5678` 連接埠上。請確認 ngrok 成功啟動後，記下 ngrok 提供的 **公開 HTTPS 連結**（例如：`https://xxxxxxxx.ngrok-free.app`）。

---

### 二、 LINE Developers Webhook 配置

接下來，您需要將 LINE 機器人的 Webhook URL 指向 ngrok 提供的公開連結。

1.  **登入 LINE Developers Console：**
    * 前往 LINE Developers 網站：[https://developers.line.biz](https://developers.line.biz)。
    * 選擇您要使用的機器人，並進入其設定頁面。

2.  **配置 Messaging API：**
    * 點擊左側導航欄的 **`Messaging API`**。
    * 找到 **`Webhook URL`** 配置區塊，將其更改為：

    ```
    {你的ngrok連結}/webhook/callback
    ```

    * **或**使用另一個可能的路徑：

    ```
    {你的ngrok連結}/webhook-test/callback
    ```

    > **⚠️ 注意：** 請將 `{你的ngrok連結}` 替換為您在第一步中取得的 **ngrok 公開 HTTPS 連結**（例如：`https://xxxxxxxx.ngrok-free.app/webhook/callback`）。

---

### 三、 後端服務環境啟動

本專案的核心功能依賴於 n8n 和 GraphRAG API，請確認它們已依序啟動。

1.  **n8n 服務：**
    * 我們預設使用 **Docker 版本的 n8n** 來管理工作流程。詳細配置說明參照官方github(https://github.com/n8n-io/n8n)
    * 請確認您的 n8n 服務已成功啟動，並且能夠通過 `http://host.docker.internal:5678`（或您指定的端口）訪問，以與 ngrok 的配置保持一致。

2.  **GraphRAG API 服務：**
    * 請確保 **`graphrag_api`** 服務已開啟並正常運行。
    * 該服務的 GitHub 連結為：[https://github.com/George20020812/graphrag_api](https://github.com/George20020812/graphrag_api)

> **✅ 總結檢查：** 在開始測試您的 LINE Bot 之前，請確認以下三項服務皆已成功啟動：
> 1.  **ngrok**（已連線至您的本地 n8n 端口，如 5678）
> 2.  **`graphrag_api`** 服務
> 3.  **n8n** 服務（Docker 版）
