<!--
=== SYNC IMPACT REPORT ===
Version Change: (template) → 1.0.0
Added Sections:
  - Core Principles (I~V)
  - 架構規範與資料夾結構
  - 品質門檻與安全合規
  - Governance
Modified Principles: N/A (initial ratification)
Removed Sections: All placeholder tokens replaced
Templates Requiring Updates:
  - .specify/templates/plan-template.md  ✅ Constitution Check section already present
  - .specify/templates/spec-template.md  ✅ FR-XXXX requirement mapping aligned
  - .specify/templates/tasks-template.md ✅ TDD/ATDD task pattern compatible
Follow-up TODOs:
  - TODO(RATIFICATION_DATE): 已設定為本文件首次產出日期 2026-03-10，
    如需更正為正式簽核日請手動更新。
=== END SYNC IMPACT REPORT ===
-->

# 新安東京視訊協作平台 Constitution

> 本文件為開發團隊最高指導合約。所有功能開發、測試撰寫、Commit 提交及
> 架構決策，皆須以本文件為最終依據。如有衝突，本文件優先於任何口頭協議或
> 臨時慣例。

---

## 核心原則 (Core Principles)

### I. 雙軌並行開發（TDD/ATDD × SRS 功能需求）

開發任何功能時，開發者 MUST 同時滿足兩條軌道：

- **業務軌（SRS）**：每個實作單元 MUST 對應 SRS 文件中的一個功能 ID
  （格式：`FR-<模組>-<編號>`，例如 `FR-APP-1010`、`FR-TECH-2030`）。
- **工程軌（DB）**：MUST 嚴格遵守 TDD 紅燈→綠燈→重構循環；
  驗收場景（ATDD）MUST 在實作前由需求方確認。

**不可協商規則：**

1. 沒有測試案例（Test Case），禁止提交實作程式碼。
2. 測試案例描述 MUST 包含 FR 功能 ID，
   例：`test('FR-APP-1010: 首次登入應強制導向密碼重設', ...)`。
3. 針對複雜跨模組邏輯（FR-CORE-4020 派案、FR-TECH-2040 回撥鎖定），
   MUST 撰寫端對端（E2E）或整合測試。

### II. 瀏覽器實機驗證（Browser Real-Device Validation）

技術員 PWA 與管理後台 Web 的 UI 互動行為，MUST 通過瀏覽器實機驗證，
**不得僅依賴單元測試**。以下場景為強制驗證清單：

| 驗證場景 | 對應功能 ID | 驗證方式 |
|---|---|---|
| PWA 載體強制校驗（非 PWA 模式應阻斷登入） | FR-CORE-4010 | Chrome/Edge 實機安裝 PWA 後測試 |
| 全螢幕顯示與背景推播（Web Push） | FR-TECH-2020 | 技術員 PWA 實機操作 |
| Loading 透明遮罩（Toggle Switch/批次操作） | FR-ADM-3010 | 管理後台實機點擊測試 |
| 斷線遮罩（連線嘗試中）與 Canvas 標註鎖定 | FR-APP-1020 | DevTools 模擬離線觸發 |
| 管理後台行動裝置導引提示 | FR-CORE-4010 | 手機瀏覽器開啟後台驗證 |
| StandardTable 分頁切換自動回頁首 | SRS §1.4 | 管理後台實機操作 |

### III. 追蹤合規性（Traceability Compliance）

- 所有 Git Commit Message MUST 包含所修改功能對應的 FR 功能 ID，
  格式：`feat(FR-TECH-2030): 實作遠端標註 WebSocket 座標同步`。
- Pull Request 描述 MUST 列出本次變更所覆蓋的功能 ID 清單。
- 測試覆蓋率報告 MUST 能對應至功能 ID 層級，而非僅有檔案層級。

### IV. 資安與加密合規（Security & Encryption Compliance）

以下規則不得以任何理由豁免：

- 資料庫個資欄位（`device_id`、錄音檔路徑等）MUST 採 **AES-256** 對稱加密儲存
  （對應 FR-SEC-5020）。
- 所有 API 端點 MUST 採用 **Bearer Token（JWT）** 驗證。
- APP 端 MUST 實作 **SSL Pinning** 與 **Root/JailBreak 偵測**；
  `security_scanner.dart` 測試通過後方可發布（FR-SEC-5010）。
- 稽核日誌（`audit_logs`）MUST 保存至少 **6 個月**，且不可竄改（FR-SEC-5030）。
- 密碼原則：長度 8–12 位、含大小寫英數特殊符號、禁止重用最近 3–5 次、效期 90 天。

### V. 架構規範遵從（Architecture Conformance）

所有程式碼 MUST 遵守 SRS 第 5 章定義的資料夾結構，禁止自行新增頂層目錄：

**後端（Node.js）—— Modular + Layered：**

```
/src
  /config        # 環境變數與 MSSQL (Sequelize) 設定
  /database
    /migrations  # YYYYMMDDHHMMSS-create-table.js
    /seeders     # 初始角色、權限、區域資料
  /modules
    /auth        # 身份驗證、載體校驗 (UA Check)
    /video_call  # WebRTC 信令、WebSocket 標註同步
    /dispatch    # 派案邏輯、未接回撥鎖定
      /controllers
      /services
      /repositories
      /models
      /sockets
```

**前端（React）—— Feature-Based：**

```
/src
  /features      # auth / video-call / management
    /api
    /components
    /hooks
  /components    # 全域共用（StandardTable 等）
  /service-worker
```

**APP（Flutter）—— Clean Architecture：**

```
lib/
  models/    services/    views/    widgets/    utils/
```

---

## 架構規範細則

### StandardTable 組件規範

凡涉及資料條列之畫面，MUST 統一使用 `/src/components/StandardTable` 組件，
並滿足以下規格：

- 支援後端分頁（預設每頁 10/20/50 筆）。
- 切換分頁時 MUST 自動 Scroll to Top。
- 批次操作功能：左側首欄固定 Checkbox，選取後頂部滑入批次操作工具列。
- 空狀態 MUST 顯示「查無匹配資料」繁體中文提示與圖示，禁止呈現空白畫面。

### 命名規範

- 資料庫欄位與 API 回傳欄位 MUST 統一使用 **snake_case**。
- 變數命名須具備語意化，嚴禁無意義縮寫（如 `tmp`、`d`、`x`）。
- Migration 檔案命名格式：`YYYYMMDDHHMMSS-create-<table-name>.js`。

---

## 品質門檻

| 指標 | 門檻值 | 適用範圍 |
|---|---|---|
| 行覆蓋率 | ≥ **80%** | Service / Repository / Model 層 |
| 標註同步延遲 | < **200ms** | WebSocket 標註座標同步 |
| 最大併發通話 | ≥ **100 線** | WebRTC 信令伺服器 |
| 帳號鎖定門檻 | 連續失敗 **5 次** → 鎖定 15 分鐘 | 所有登入入口 |
| 連線逾時判定 | 發起後 **30 秒** 無人接聽 | APP 呼叫流程 |
| 回撥鎖定時效 | **30 秒** 撥號鎖定 | FR-TECH-2040 連鎖鎖定 |

---

## Governance（治理規範）

1. **最高效力**：本憲章優先於所有口頭約定、臨時 PR 慣例及個人偏好。
2. **修訂程序**：任何原則變更 MUST 更新本文件版本號，並於 PR 描述中說明
   修訂理由與影響範圍，需經技術負責人審核合併。
3. **版本控制語意**：
   - MAJOR：原則被移除或根本性重定義（破壞性變更）。
   - MINOR：新增原則或章節，或實質性擴充指導內容。
   - PATCH：措辭澄清、錯字修正、非語意性精煉。
4. **合規審查**：每個 Sprint 結束時，技術負責人 SHOULD 抽查不少於 3 個
   PR，驗證 FR 功能 ID 引用、測試覆蓋率及瀏覽器驗證紀錄是否符合本憲章。
5. **豁免申請**：如有正當理由需要豁免某項原則，MUST 在 PR 中以
   `CONSTITUTION-WAIVER:` 前綴說明豁免事由，並取得技術負責人明確核准。
6. **參考文件**：
   - 業務需求：`視訊協作平台系統需求說明書.md`（SRS）
   - 工程標準：`開發行為規範.md`（DB）
   - 執行時指導：`.specify/memory/` 目錄下各功能規格文件

**Version**: 1.0.0 | **Ratified**: 2026-03-10 | **Last Amended**: 2026-03-10
