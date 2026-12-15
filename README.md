# TSLA · Stock Radar

以 Node.js、SQLite 和 EJS 建立的美股新聞監測工具，包含新聞擷取、Gemini 摘要、儀表板、LINE 與 Telegram 通知。儲存庫內的報表是歷史快照，不能當作即時行情或投資建議。

## 先看介面

下載後用瀏覽器開啟 `index.html` 即可查看靜態快照，不需 API 金鑰。部分外部資源需連網。

## 執行前注意

`npm start` 會啟動伺服器和排程。`src/reporter/exporter.js` 的備份流程會執行 `git add .`、提交並推送到 `origin main`，可能一併公開其他檔案。請先在沒有推送權限的獨立副本測試，檢查備份路徑及排程，並移除或調整自動推送流程。測試通知可能向真實收件人發送訊息。

1. 安裝 Node.js 和 npm，在專案根目錄執行 `npm ci`。
2. 依 `config/config.js` 在本機建立 `.env`，按需設定 GEMINI_API_KEY、TAVILY_API_KEY、APIFY_TOKEN、LINE_CHANNEL_ACCESS_TOKEN、LINE_USER_ID、TELEGRAM_BOT_TOKEN、TELEGRAM_CHAT_ID 和 PORT。請勿提交憑證、個人資料或私人報表。
3. 檢查監測清單、時區、通知對象與備份設定，再執行 `npm start`。預設網址為 http://localhost:3001 。

## 授權

本專案的原創程式碼與相關技術文件採用 [MIT License](LICENSE)。第三方套件、外部工具、新聞與市場資料、圖片、品牌素材及產生的報表內容不在此授權範圍內。使用前請另行確認相關權利與服務條款。
