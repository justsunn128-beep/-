# 雲林縣低碳永續家園成果儀表板

## 檔案結構

- `index.html`：網站版面與查詢程式
- `data.json`：村里成果資料
- `README.md`：GitHub Pages 部署及更新說明
- `.nojekyll`：避免 GitHub Pages 額外處理檔案

## 第一次上傳至 GitHub Pages

1. 登入 GitHub。
2. 進入要使用的 Repository。
3. 點選 `Add file` → `Upload files`。
4. 將本資料夾內全部檔案上傳。
5. 點選頁面下方的 `Commit changes`。
6. 進入 Repository 的 `Settings`。
7. 左側選單點選 `Pages`。
8. 在 `Build and deployment` 設定：
   - Source：`Deploy from a branch`
   - Branch：`main`
   - Folder：`/ (root)`
9. 點選 `Save`。
10. 等待約 1～5 分鐘，重新整理 Pages 頁面，即可看到公開網址。

## 未來更新資料

網站程式與資料已分離。更新成果時，只需更換 `data.json`，不必重做 `index.html`。

1. 先產生新版 `data.json`。
2. 進入 GitHub Repository。
3. 點選 `Add file` → `Upload files`。
4. 上傳新版同名 `data.json`。
5. GitHub 顯示檔案將被取代後，點選 `Commit changes`。
6. 約 1～3 分鐘後重新整理網站。
7. 若仍顯示舊資料，按 `Ctrl + F5` 強制重新整理。

## 重要注意事項

- `index.html` 與 `data.json` 必須放在 Repository 根目錄的同一層。
- 檔名大小寫必須完全一致。
- 不要把檔案再放進第二層資料夾，否則 Pages 根目錄可能找不到 `index.html`。
- 直接在電腦上雙擊 `index.html`，瀏覽器可能阻擋 JSON 載入；部署至 GitHub Pages 後可正常使用。
