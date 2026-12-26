# 釜山 7 天 6 夜旅遊行程地圖（手機 PWA 精簡版）

專為手機隨身使用設計的 2027/1/28–2/3 釜山互動行程地圖，免安裝開發工具、免編譯，上傳至 GitHub Pages 後即可直接安裝到 iPhone / Android 桌面。

## 檔案結構（僅 6 個檔案）
- `index.html`：主程式（地圖、行程、Naver/Google 導航、離線清單與筆記）
- `manifest.json`：手機 PWA 設定檔
- `sw.js`：離線快取 Service Worker（瀏覽過的地圖區塊離線也能查看）
- `assets/`：手機主畫面 App 圖示

## 3 步驟部署與安裝
1. 建立一個公開（Public）GitHub 儲存庫，直接將本資料夾內的所有檔案拖曳上傳（或用 `git push`）。
2. 進入儲存庫的 **Settings → Pages**，將 Source 設為 `Deploy from a branch`，Branch 選 `main` / `/ (root)`，點擊 **Save**。
3. 等約 1 分鐘開啟產生的 `https://你的帳號.github.io/儲存庫名稱/` 網址：
   - **iPhone（Safari）**：點擊底部「分享」圖示 → **加入主畫面**。
   - **Android（Chrome）**：點擊右上角 **⬇️ 安裝 App**（或瀏覽器選單中的 **安裝應用程式**）。
