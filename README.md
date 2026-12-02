# MindAR + A-Frame STL 檢視器 (v3 修正版)

## 本次修正內容
- **內建 STL 解析器**：移除外部 `STLLoader.js` CDN 模組相依，改用原生 JavaScript 直接解析 Binary/ASCII `.stl`，徹底解決手機瀏覽器載入模組失敗的問題。
- **左上角即時狀態列**：可直接在手機畫面上看到 `AR 引擎`（`targets.mind` 是否載入成功）與 `模型`（`AcqMan.stl` 下載與解析進度）。
- **綠色測試方塊**：若模型尚未下載完但已辨識到圖卡，會先顯示半透明綠色方塊，模型載入完成後自動切換為 `AcqMan.stl`。

## 上傳至 GitHub 的檔案清單
1. `index.html`
2. `manifest.json`
3. `icon-192.png`、`icon-512.png`
4. `AcqMan.stl`
5. `targets.mind`（**請自行將編譯好的 `targets.mind` 放到同一層目錄**）
