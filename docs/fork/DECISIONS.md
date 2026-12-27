# 上游 PR / Issue 審核與決策記錄

## PR #1 - #15 (已收斂納入 v0.1.78)

- **#1 - #7**: CLI 核心重構、子命令收斂為 inherit/read/context/expand/stats、一行摘要與重複折疊（Adopt，保留於核心）。
- **#8**: 英文第一、繁中雙語文檔（Adopt，本 fork 進一步調整為繁中 README.md 為主，README.en.md 為鏡像）。
- **#9 - #14**: Harness 事件分類與 promptSource 角色推導（Adopt，核心已包含）。
- **#15**: 新增 Claude Fable 5.1 作為定價模型（Adopt，核心已包含）。

## 本 Fork 專屬架構決策 (ADR-Fork-001)

- **移除非 Windows 跨平台構建**：刪除 `install.sh`，`.goreleaser.yaml` 與 CI 只保留 Windows。
- **通用 Agent Handoff Skill**：以唯一的 `skills/agent-handoff` 實作兩階段 `HANDOFF.md` 交接；一般彙整不依賴 CLI，只有讀取歷史 Claude Code session 時使用 `cc-session`。
- **嚴格保持單一 Release / Tag**：本倉庫在 GitHub 與本機只保留唯一最新版本之單一 Tag 與 Release，升版時清理舊 Tag，不留歷史 Tag 堆疊。

## PR #16 - #19 與 Release v0.1.82 審核納入（2026-10-18）

- **#16** (`47c3c83`): 新增 Claude Opus 5.5 作為 benchmark 定價模型（Adopt）。
- **#17** (`5b20138`): 修復 2026-09-02 以後 harness 事件格式漂移（Compaction continuation 優先順序修復、CLI 2.1.257–2.1.278 事件分類擴充，Adopt）。
- **#18** (`0faa51e`): 更新 Sonnet 5.5 / Opus 5.5 定價並重設別名（Adopt）。
- **#19** (`7a60e5c`): 新增 `internal/models` 作為模型定價與別名的單一真實來源（Single Source of Truth, SSOT，Adopt）。
- **雙語文檔同步**：全面補齊 `docs/benchmark.zh-TW.md` 與 `docs/adr-008-harness-event-drift.en.md` 鏡像。
- **升版與單一 Tag 策略**：正式發布本 fork `v0.1.82`，並清理舊版 `v0.1.80` Release 與 Tag。

## Windows 本地體驗強化（2026-10-18）

- **PE 原生 App 圖示內嵌**：設計專屬多尺寸向量/圖素圖示 (`assets/icon.png`、`assets/icon.ico` 涵蓋 16~256px)，並透過 `.syso` 嵌入 Windows PE resource 段，使編譯執行檔具備原生現代化應用程式圖示。
- **獨立 Console 雙擊防閃退機制**：透過 Windows API `GetConsoleProcessList` 檢測是否由檔案總管雙擊建立獨立終端；若為雙擊且未帶參數或遇錯，自動進入 TUI 或提示暫停，徹底杜絕執行後閃退問題。
- **輕量終端互動面板 (TUI)**：實作無額外 Webview/HTTP 負擔的零依賴 TUI（`ui` / `tui` 子命令，或無參數終端自動啟動），提供數字選單、最近會話序號讀取、格式化預覽、一鍵複製至系統剪貼簿 (`clip`) 等友善按鈕化體驗。
- **Agent TUI 串流追加與方向鍵導航**：取消畫面清空行為，比照 Agent TUI 採用串流追加模式，完整保留終端歷史滾動條；並透過原生 Windows `msvcrt.dll` (`_getch`) 與 ANSI 局部游標回跳 (`\033[NA`)，支援 `↑ / ↓`、`j / k` 移動光棒游標、`Enter` 確認，且相容直接按數字鍵與管線非互動輸入。

## 2026-11-07：離開 GitHub fork 網路（已執行）

- **判準**：維護者 2026-11-07 定的：與上游差異大、本線有獨有功能、已分叉獨立發展，就可以脫離；與上游有沒有共用歷史、上游活不活躍都不列入（repo-fleet-ops `docs/PLAYBOOK.md` §9）。
- **本線的獨有功能**：跨 Agent 兩階段交接 skill（`skills/agent-handoff`）、零依賴 TUI、PE 圖示與雙擊防閃退、Windows 兩種架構的發行包。
- **決定**：建議在 Settings → General → Danger Zone 按 Leave fork network（https://github.com/SanHsien/cc-session-reader/settings）。不可逆，由維護者本人按。
- **來源 credit 不靠 fork 標示**：README 開頭、`NOTICE.md`、`FORK.md` 都寫明 fork 自 [`Mapleeeeeeeeeee/cc-session-reader`](https://github.com/Mapleeeeeeeeeee/cc-session-reader) 與授權，脫離後原樣保留。
- **上游追蹤照舊**：`tools/upstream_baseline.json` 與 `Upstream check` workflow 不依賴 fork 標示；repo-fleet-ops 的 `audit` 認水位檔，換台電腦重新 clone 也照樣要求上游檢查。
- **會遺失**：GitHub 文件說不保留 issue、PR、wiki、star、watcher。2026-11-07 查：PR 1 筆（已結束）、issue 0、star 0、wiki 沒有內容。release `v0.1.82` 是否保留文件沒寫，資產與說明已備份到維護者的 `OneDrive\文件\電腦維護\2026-11 fork 脫離前 release 備份\`（雜湊已核對）。
- **結果**：維護者 2026-11-07 已按。驗收：`gh api repos/SanHsien/cc-session-reader --jq .fork` 回 `false`、`parent` 為空；PR 1 筆、release v0.1.82（3 個資產）都還在（GitHub 文件說 PR 不保留，實際保留）；Dependabot 告警與 Actions 照常；分支保護仍在；repo-fleet-ops `audit` 0 缺口。

## 2026-11-14：TUI Windows 主控台實機驗收與兩個修正

- **做法**：以假造的長會話（241 則訊息、讀取輸出約 725 行，不含私人會話）在傳統 `conhost.exe` 啟動 `cc-session ui`，用 agent-desktop 送鍵並截圖核對；實體按鍵前確認目標主控台在前景。
- **第一輪發現兩個缺陷**：
  - TUI 讀取吃到 `read` 子命令預設的 200 行上限，按 a「全部顯示」只到第 200 行，結尾印出要使用者下 `--offset 200` 的 CLI 提示，TUI 內無法續看；[C] 複製也只到截斷處。
  - 傳統主控台沒有開 `ENABLE_VIRTUAL_TERMINAL_PROCESSING`，列表的色碼原樣印成 `[1;36m`、`[0m`。
- **修正**：TUI 的讀取與 Context 都改帶 `--max-lines 0`（CLI `read`、`context` 預設 200 行不變）；Windows 啟動 TUI 時對 stdout 開 VT 處理，離開時還原原本的主控台模式，開不起來就不輸出色碼與游標控制碼。測試 `TestReadAndDisplaySession_GivenOver200Lines_ThenShowAllReachesLastMessageWithoutTruncation`、`TestHandleContextForSession_GivenOver200Lines_ThenShowAllReachesLastMessageWithoutTruncation`、`TestANSISequence_GivenUnavailableVT_ThenOmitsColorAndCursorEscapes`。
- **修正後重驗（同一份假會話、同一種主控台）**：列表中文預覽不亂碼、選取列以青色顯示、沒有色碼亂字；按 a 一路顯示到尾行，沒有截斷提示，第 118～120 則與尾訊息依序出現、沒有重複；q 返回會話列表；再按 q 離開後，啟動前印的標記與整段輸出都還在終端歷史裡。列表按 C 進 Context、再按 a，也一路顯示到尾訊息，沒有截斷提示。VT 開不起來時（例如 stdout 被導向）不送游標上移碼，代價是每次移動選取都會把列表往下重印一次。
- **操作注意**：注音輸入法開著時，送進主控台的 `a` 會被組字成「ㄇ」，要先切成英文模式；這是輸入法行為，不是本程式的問題。

## 2026-12-25：上游 v0.1.94 審查（`7a60e5c`..`53f136d`，12 個 commit、PR #20–#31）

整批採用，以 `git diff v0.1.82 基線..v0.1.94` 三方套用。12 筆 commit 與 PR #20–#31 一一對應，沒有新 issue。

| 項目 | 判定 | 內容 |
| --- | --- | --- |
| #21、#25、#29 | 採用 | 會話判讀修正：只有 user／assistant 紀錄算對話、harness 文字不再標成使用者、排隊送出的提示不再遺失、去掉假的 FAILED 標記。 |
| #24、#27、#28、#30 | 採用 | `read`／`expand` 可看到 advisor 諮詢、子代理交回的報告、延後的 task 結果，以及存在會話旁的 Bash 輸出。 |
| #22 | 採用 | 新增 `drift` 指令，列出讀取器還沒有規則的紀錄形狀。與本線的 `ui`／`tui` 指令並存。 |
| #20、#23、#26、#31 | 採用 | 價格表對齊官方、快取寫入依實測 1 小時 TTL 比例計價、估算校正；加入 Opus 5.6、Sonnet 5.6。 |

- **衝突**：`README.md` 保留本線版本；`commands.go` 兩邊指令都留；`docs/benchmark.md` 保留語言切換列、內文用上游版。`README.zh-TW.md` 本線沒有此檔，略過。
- **安全檢查**：掃新增行的行程啟動、網路呼叫、刪檔、環境變數與編碼內容，只有測試用的假圖片資料與文件網址，沒有新端點或行程。
- **驗收**：`go build ./...`、`go vet ./...`、`go test ./...` 通過；完整 `tools/dev_check.ps1` 通過。沒有用真實私人會話比對輸出。
- **同名分支**：本機 `feat/models-5-6`（`26d5cef`，未推送）也加了 5.6 模型，內容已被 #31 涵蓋；該分支不是本輪建立，未動。
- **文件鏡像**（2026-12-27 補完）：`benchmark.zh-TW.md` 與 `adr-003` 的中文版已補到 v0.1.94。ADR-008 之後的工程紀錄不再逐段翻譯，原因是上游每次更新都會改，讀者是維護程式的人；`adr-008` 英文版已標明停在哪一版。
- **水位**：commit → `53f136d`，release v0.1.82 → v0.1.94，PR 19 → 31，issue 維持 0。
