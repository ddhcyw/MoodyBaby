# Moody Baby 情緒陪伴 LINE Bot

給學生的情緒陪伴 LINE Bot。學生不必打字描述自己的心情，只要點選對應的情緒，就能收到一張 Moody Baby 的回饋卡片，用輕鬆的方式抒發與被接住。

▶️ Demo 影片：https://youtu.be/GpwoKHT8Z-Y

## 功能

- **雙圖文選單**：聊天室下方的圖文選單有兩頁，點按鈕即可切換（LINE 的 rich menu switch）
- **情緒選擇**：輸入「心情」，Bot 會以 Quick Reply 列出六種情緒（樂、怒、憂、焦、羞、厭），每個選項都附上預覽圖
- **情緒回饋卡**：選擇情緒後，Bot 回覆對應的 Moody Baby 回饋卡片

## 技術

- Python、Flask
- LINE Messaging API（`line-bot-sdk` v3）：Webhook、Quick Reply、圖片訊息、Rich Menu 與 Rich Menu Alias
- ngrok（本機開發時提供公開的 Webhook 網址）
- Cloudinary（存放情緒圖片）

## 專案結構

```
AI-Line-Bot/
├── app.py               # Flask 主程式：Webhook 簽章驗證與訊息處理
├── richmenu_switch.py   # 一次性設定腳本：建立兩頁可切換的圖文選單
├── static/              # 圖文選單圖片
├── requirements.txt
└── workshop_template/   # LINE Bot 工作坊提供的範本程式，本專案未使用
```

## 執行方式

1. 安裝套件

   ```bash
   cd AI-Line-Bot
   pip install -r requirements.txt
   ```

2. 設定金鑰：在 `AI-Line-Bot/` 資料夾建立 `.env` 檔（已列入 `.gitignore`，不會被上傳）

   ```
   CHANNEL_ACCESS_TOKEN=你的 Channel Access Token
   CHANNEL_SECRET=你的 Channel Secret
   ```

3. 建立圖文選單（只需執行一次）

   ```bash
   python richmenu_switch.py
   ```

4. 啟動 Bot，並用 ngrok 對外開放

   ```bash
   flask run --port 5000
   ngrok http 5000
   ```

5. 到 LINE Developers Console，把 Webhook URL 設為 `https://<ngrok 網址>/callback`

## 安全性

- Webhook 以 Channel Secret 驗證 `X-Line-Signature` 簽章，簽章不符的請求一律回傳 400
- 金鑰皆由環境變數讀取，不寫在程式碼中
- 不將使用者訊息內容寫入 log
