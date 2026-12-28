# 技術規格書（SPEC）

- **版本**：v0.1.0
- **狀態**：Draft | Frozen（確認後改為 Frozen 即可啟動 Orca 平行開發）

## 1. 系統架構與目錄結構
```text
src/
  ├── main / cli       # 入口點與參數解析
  ├── core/            # 核心商業邏輯（無外部副作用）
  └── adapters/        # 外部 API / 檔案系統 / 系統呼叫隔離層
tests/
  ├── unit/            # 針對 core/ 的單元測試
  └── integration/     # 端對端與 CLI 煙霧測試
```

## 2. 公開介面與資料合約（Contracts）
### CLI / API 介面
- **指令 / 端點**：
- **輸入參數與型別**：
- **輸出格式（JSON / stdout / HTTP Response）**：
- **錯誤碼與例外處理**：

### 核心資料結構（Schema）
```yaml
# 在此定義設定檔格式、核心物件欄位與必填/選填規則
```

## 3. 任務拆解（供 Orca 平行 Worktree 派工）
- [ ] **Track A（核心實作）**：完成 `src/` 內所有符合上述合約的模組。
- [ ] **Track B（測試驗證）**：根據下方驗收條件完成 `tests/` 測試案例與 Mock 資料。
- [ ] **Track C（文件與部署）**：完成 `README.md`、範例設定檔與 `Dockerfile`（如適用）。

## 4. 驗收條件（Acceptance Criteria）
- [ ] AC-1：（例如：輸入有效設定檔時，程式應回傳 exit code 0 並輸出預期結果）
- [ ] AC-2：（例如：輸入缺失必要欄位時，應回傳明確錯誤訊息且不產生崩潰堆疊）
- [ ] AC-3：（例如：透過 `README.md` 的單行指令可在乾淨環境 30 秒內跑通 Demo）
