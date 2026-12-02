# AGENTS.md

## 專案目標與交接

- Coffee Survivors / 咖啡 RO 本機遊戲專案，主要開發環境為 Windows，另保留 macOS 啟動入口。
- 使用繁體中文與使用者溝通，提供可驗證的結果。
- 每次接續工作時，先讀取 `PROJECT_STATUS.md`、`DEVELOPMENT.md` 與相關程式碼，並確認目前 Git 分支及工作目錄狀態。
- GitHub 預設分支為 `master`。尊重已有修改；切換電腦前提交已完成且適合公開的變更，並同步至 GitHub。

## 技術與日常操作

- 環境依據：`compose.yaml`、`Dockerfile`、`Start-Coffee.ps1`。容器使用 Python 3.12、Node.js 22、PostgreSQL 18。
- Windows 使用 `Start-Coffee.cmd` 或 `.\Start-Coffee.ps1` 啟動；角色搬家入口是 `Move-Coffee.cmd`。macOS 有對應的 `.command`。
- 已有的測試及驗收矩陣記錄在 `DEVELOPMENT.md`，依本次改動選擇回歸集合，先核對測試是否需要隔離資料庫。
- 修復應涵蓋實際入口、持久化與重登等相關流程。清楚記錄實測、未測及測試限制。
- 若改變啟動方式或使用者操作步驟，同步核對 `CHARACTER-TRANSFER.md` 與玩家教學。

## 資料保護

- 本機 PostgreSQL 的 `coffee-data` volume 保存玩家資料，保留既有資料、遷移快照及交易收據。任何可能刪除或覆寫玩家資料的操作須先取得使用者同意。
- `.env`、`var/`、匯出的角色 JSON、帳密、token、資料庫備份與私人測試資料不得提交到公開 Repository。
- 測試使用隔離資料庫與合成資料。使用真實帳號前取得使用者授權。
- Git 同步的是專案程式及文件，各電腦的遊戲存檔與環境設定需另行管理。

## 每次完成工作

更新 `PROJECT_STATUS.md`，包含完成事項、最新基線、實際驗證、未完成事項及下一步。詳細技術決策與回歸結果更新至 `DEVELOPMENT.md`。確認差異與 Git 狀態，依使用者的指示提交並推送。
