# ⚡ Live Crypto Cockpit

單一檔案 HTML 即時多市場看盤台（Harmonic / Chan / Momentum / Orderflow），免安裝、免後端、零金鑰，開頁即用。

## 線上使用

👉 **https://icehang.github.io/cockpit/**

支援桌機瀏覽器、Android 平板、iPhone、Android 手機，同一個網址共用。

## 功能

- **即時行情**：OKX 公開 REST + WebSocket；OKX 無法連線時自動改用 Binance / Bybit 公開 REST 備援
- **預載快照**：9 個品種 × 10 個週期 × 200 根 K 線內嵌在頁面內，離線或連線中也能先看到圖，不空白
- **單圖 / 雙圖**：工具列右上可切換 1 或 2 個獨立圖表窗口，每格各自選品種、週期、指標與縮放
- **指標**：諧波 XABCD、纏論 1B–3S / 筆 / 中樞 / 背馳、動能背離、EMA 6/13/24/52、MACD、天象看盤、即時訂單流評分
- **提醒**：強偏買賣、結論翻轉、新諧波／纏論訊號，支援瀏覽器桌面通知與提示音

## 說明

- 僅使用公開行情 API，**不需要、也不包含任何 API key 或帳號登入**。
- 所有數據僅供參考，不構成投資建議。
