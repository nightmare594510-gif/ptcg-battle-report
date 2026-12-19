# PTCG 對戰紀錄戰報生成器（PWA 版）

記錄每局對手套牌（主打手＋副打手）、先攻／後攻、勝／敗，產生 Pokeca.GG 風格的深色戰報圖。
可安裝到手機主畫面、離線使用；紀錄自動存在使用者自己的裝置（localStorage），不經過任何伺服器。

## 部署到 GitHub Pages

1. 在 GitHub 建立一個新的 **public** repository，例如 `ptcg-battle-report`。
2. 解壓縮這個 zip，把**解壓後的全部檔案**（`index.html`、`manifest.webmanifest`、`sw.js`、`assets/`、`icons/`、`.nojekyll` 等）上傳到 repo 根目錄（網頁上傳：Add file → Upload files；或用 git push）。
   - 注意：`index.html` 必須在 repo 根目錄，不要多包一層資料夾。
3. 到 repo 的 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
4. 等 1–2 分鐘，網站網址會是：

   `https://<帳號>.github.io/<repo>/`

   例如帳號 `nightmare594510-gif`、repo 名 `ptcg-battle-report`，網址就是
   `https://nightmare594510-gif.github.io/ptcg-battle-report/`

5. 把這個網址分享給朋友即可，不需要登入。

## 安裝到主畫面（像 APP 一樣用）

- **Android（Chrome）**：打開網址後，頁面下方會出現「安裝到主畫面」按鈕；或用瀏覽器選單的「安裝應用程式／加入主畫面」。
- **iPhone（Safari）**：點下方「分享」→「加入主畫面」。
- 安裝後第一次開啟需要網路（下載圖示與寶可夢圖集約 3 MB），之後離線也能完整使用。

## 資料保存說明

- 每個人的紀錄只存在自己手機／瀏覽器的 localStorage，互不干擾，也不會上傳。
- 關閉、重開、離線開啟，紀錄都還在；但清除瀏覽器資料、換手機、換瀏覽器會遺失。
- 重要賽事打完建議用頁面上的「匯出備份檔（JSON）」留一份備份，換裝置時用「匯入備份檔」還原。
- 戰報 PNG、Excel 也可隨時匯出保存。

## 更新網站

之後有新版時，把新版檔案覆蓋上傳到同一個 repo 即可（網址不變）。
使用者下次開啟時會看到「有新版本可用」提示，按「立即更新」就會換成新版，本機紀錄不受影響。

## 檔案說明

| 檔案 | 用途 |
| --- | --- |
| `index.html` | 主程式（單頁應用） |
| `manifest.webmanifest` | PWA 安裝資訊（名稱、圖示、顯示模式） |
| `sw.js` | Service Worker：離線快取與版本更新 |
| `assets/` | 寶可夢縮圖圖集（1,378 種）與粉圓體字型 |
| `icons/` | APP 圖示（192／512／maskable／iOS） |
| `.nojekyll` | 讓 GitHub Pages 原樣提供檔案 |
