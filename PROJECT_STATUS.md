# PROJECT_STATUS.md

更新日期：2026-12-02（台灣時間）

## 目前狀態

- Repository：`dragon6615/coffee-surviors`，預設分支 `master`。
- 交接前的程式基線：`060f5cde19e6eb30d49616339d11ce02cf7efb2c`。
- 現階段目的是在個人電腦啟動本機遊戲，保留玩家資料並接續維護。
- 詳細實作與歷次驗收請讀 `DEVELOPMENT.md`。本報告依 GitHub 現有提交及開發手冊整理，交接時未重新執行遊戲測試。

## 已完成（依既有驗收紀錄）

| 項目 | 狀態 |
|---|---|
| 本機啟動與儲存 | 已有 Docker Compose 架構；隔離帳號註冊、創角、副本、結算及重登讀檔已有驗收紀錄 |
| 角色搬家 | 已提供匯入工具、Windows／macOS 啟動入口及中文操作教學 |
| GitHub ZIP | 已修正缺少客戶端必要檔案的封裝問題，乾淨封裝檢查通過 |
| 二轉 | 14 職規則、6 個隔離 HTTP 案例及代表性巫師戰鬥有通過紀錄 |
| 大型存檔登入 | `057a59b` 修復子程序 JSON 回覆截斷，隔離 Linux／PostgreSQL 回歸通過 |
| 裝備卸下後無法重穿 | `060f5cd` 修復回覆契約，23 職裝備規則、460 個 HTTP 投影及代表性登入後裝備 UI 有通過紀錄 |

## 待確認或未完成

- 優先在家用 Windows 電腦確認乾淨下載、Docker 啟動、登入、角色及儲存流程。
- macOS 入口已有 Bash 語法檢查；依原先使用者指示保留入口，無須做 Mac 實機驗收。
- 魔物終結塔先暫停，尚未完成驗收。社交／多人、歷史特殊物品格式等仍有未驗證項目。
- 二轉其他職業尚未全部逐一進行瀏覽器長局實測；既有 CI 自動化尚未完成。
- 公司機器的私人資料、未提交修改與當前容器狀態不在這次 GitHub 交接可確認的範圍。

## 回家後接續

1. 若尚未下載，使用 `git clone https://github.com/dragon6615/coffee-surviors.git`；已有 Git 工作目錄則先確認 `git status`，再 `git pull --ff-only`。
2. 在 Codex 開啟專案資料夾，讀取 `AGENTS.md`、本文件、`DEVELOPMENT.md`。
3. 確認 Windows 硬體虛擬化、WSL 2、Docker Desktop Linux 容器及 Python Launcher（`py -3`）。啟動前確認家中是否有既有容器及玩家資料。
4. 執行 `Start-Coffee.cmd` 啟動，首次建立的預設網址是 `http://127.0.0.1:8787/`；現有環境以啟動輸出的網址為準。
5. 依照根目錄 `咖啡_玩家搬家教學.html` 操作。若已有玩家資料，先確認備份與目前狀態，再進行搬家或測試。

## 文件入口

- `AGENTS.md`：Codex 專案指令。
- `DEVELOPMENT.md`：開發歷史、變更、測試及驗收矩陣。
- `CHARACTER-TRANSFER.md`：搬家工具說明。
- `咖啡_玩家搬家教學.html`：玩家操作手冊。
- `compose.yaml`、`Dockerfile`、`Start-Coffee.ps1`：啟動與環境設定。
