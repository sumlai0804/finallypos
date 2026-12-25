# FINALLY · 花莉廚房 iPad POS v3

專為 **FINALLY · 花莉廚房 (Savory.Coffee.Pastry)** 設計的 iPad 收銀系統，已內建 Google Sheets 即時同步、平日／週末自動切換、3 部 Printer 分單（Kitchen Bar / Sandwich Bar / Bar 水吧）及顧客收據預覽。

## 檔案結構
- `index.html` — 主 POS 系統（已內嵌官方 Logo 及 Google Sheets 同步連結）
- `manifest.json` — iPad 全螢幕網頁 App 設定檔
- `assets/logo.png` — iPad 主畫面 App 圖示及網頁 Favicon
- `.nojekyll` — 告知 GitHub Pages 直接提供靜態檔案

## 上傳至 GitHub Pages 步驟
1. 在 GitHub 建立一個新的 Repository（例如 `finally-ipad-pos`）。
2. 將解壓縮後的全部檔案（`index.html`、`manifest.json`、`.nojekyll`、`README.md` 及 `assets/` 資料夾）上傳至 Repository 根目錄並 Commit。
3. 前往 Repository 的 **Settings → Pages**。
4. 在 **Build and deployment → Source** 選擇 **Deploy from a branch**，Branch 選擇 `main`、資料夾選擇 `/ (root)`，按 **Save**。
5. 等待約 1–2 分鐘，頁面上方會顯示正式網址（例如 `https://<你的帳號>.github.io/finally-ipad-pos/`）。

## iPad 設為全螢幕 App
1. 在 iPad 上用 **Safari** 打開 GitHub Pages 網址。
2. 點擊右上角「**分享**」圖示 → 選擇「**加入主畫面 (Add to Home Screen)**」→ 按「**新增**」。
3. 之後直接點擊主畫面的 **FINALLY POS** 圖示，即會以全螢幕 App 模式開啟。
