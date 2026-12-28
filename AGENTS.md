# AGENTS.md

本文件定義 AI Agent（含 Orca 平行 Worktree 任務）在本專案中必須遵守的開發規範與安全邊界。開始任何修改前，請先閱讀 `docs/SPEC.md`。

## 1. 專案指令（Single Source of Truth）
- **安裝環境**：`make setup`（或對應的 `pip install -e ".[dev]"` / `npm ci`）
- **執行測試**：`make test`
- **程式碼檢查與格式化**：`make lint`
- **建置 / 打包**：`make build`

> 任何 PR 提交前，必須確保你在自己負責的範圍內已執行並通過相關檢查。

## 2. 開發邊界與禁區（Strict Boundaries）
- **嚴禁修改**：`.github/workflows/`、`LICENSE`、根目錄環境設定與密鑰範本（除非當次任務明確要求）。
- **嚴禁提交**：`.env`、任何 API Key / Token、大型測試快取、暫存 log 或本地絕對路徑（如 `C:\...` 或 `/home/...`）。
- **嚴禁擅自擴張範圍（No Scope Creep）**：只修改當次任務與 `docs/SPEC.md` 允許的目錄。若發現額外問題，請在 PR 描述中備註，不要順手重構無關程式碼。
- **新增依賴套件**：若必須引入新的第三方套件，需在 PR 描述中說明原因與必要性。

## 3. 平行開發（Worktree）職責分離
- **核心實作任務**：僅修改 `src/`，必須嚴格遵守 `docs/SPEC.md` 的介面與資料格式。
- **測試任務**：僅修改 `tests/`，覆蓋正常流程、邊界條件與錯誤處理。
- **文件與部署任務**：僅修改 `README.md`、`docs/`、`Dockerfile` 或範例設定。

## 4. 完成定義與 PR 格式（Definition of Done）
提交變更時，PR 描述必須包含：
1. **變更摘要**：條列修改的檔案與對應 `SPEC.md` 的哪個項目。
2. **驗證方式**：貼上實際執行的測試指令與結果摘要。
3. **風險 / 待辦**：如有未覆蓋的邊界條件或需人工確認的事項，請誠實列出。
