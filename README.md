# 黃亞芬個人履歷網站

這是一個純靜態網站，適合直接放在 GitHub 倉庫並透過 GitHub Pages 部署。

## 檔案結構

- `intro.html`: 首頁（個人簡介）
- `index.html`: 完整履歷頁
- `profile.json`: 個人資料來源檔

## 本機預覽

直接用 VS Code Live Server 或任何靜態伺服器開啟即可。

## GitHub Pages 部署步驟

1. 將整個專案推到 GitHub 倉庫（建議使用 `main` 分支）。
2. 進入 GitHub 倉庫的 `Settings` -> `Pages`。
3. 在 `Build and deployment` 選擇 `GitHub Actions`。
4. 首次 push 後，Actions 會自動執行 `Deploy static pages` workflow。
5. 部署完成後，Pages 會提供網址。

## 入口頁

建議以 `intro.html` 作為網站入口。如果要讓根目錄自動顯示首頁，可將 `intro.html` 複製為 `index.html`，或把目前履歷頁改名為 `resume.html` 後再調整連結。

## 注意事項

- 本專案使用相對路徑，適合直接部署於子路徑。
- 已加入 `.nojekyll`，避免靜態檔案在 GitHub Pages 被 Jekyll 規則影響。
