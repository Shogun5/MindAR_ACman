# MindAR + A-Frame STL 檢視器

## 上傳至 GitHub 的檔案清單
請確保你的 GitHub Repository 根目錄包含以下所有檔案：

- `index.html` — 主網頁（已自動連結 `manifest.json`、`targets.mind` 與 `AcqMan.stl`）
- `manifest.json` — PWA 應用程式設定檔
- `icon-192.png`、`icon-512.png` — PWA 圖示
- `AcqMan.stl` — 3D 模型檔案
- `targets.mind` — **（需自行補入）** 請將你用 MindAR Compiler 編譯好的 `targets.mind` 一起上傳至同一層目錄

## 開啟 GitHub Pages（HTTPS 手機測試）
1. 將解壓縮後的所有檔案與 `targets.mind` 上傳至 GitHub Repository 根目錄。
2. 進入 Repository 的 **Settings → Pages**。
3. 在 **Build and deployment → Branch** 選擇 `main` 與 `/ (root)`，點擊 **Save**。
4. 等待約 1 分鐘後，用手機開啟產生的 `https://<你的帳號>.github.io/<專案名稱>/` 網址並允許相機權限即可測試。
