# ADR-003：工具結果狀態判定與錯誤／Diff 摘要

[English](adr-003-tool-result-status-and-summaries.md) | [繁體中文](adr-003-tool-result-status-and-summaries.zh-TW.md)

## 狀態

已接受

## 背景

cc-session 會為每個工具結果顯示 `-> ok` 或 `-> FAILED`。讀取注入 context 的 LLM 會依賴這個狀態，所以錯誤的成功標記比缺少細節更危險。

現行實作只讀 `toolUseResult.success`，欄位缺失時預設為 true；真實 Claude Code JSONL 顯示這個預設不成立：

- Bash 結果只有 `stdout`、`stderr`、`interrupted`、`isImage`、`noOutputExpected`，沒有 `success`。因此非零退出碼也會顯示成自相矛盾的 `-> ok: Exit code 1`。
- `Read` 結果也沒有 `success`。
- 只有少數工具（例如 Agent lifecycle）明確設定 `success`。
- codec 沒有解析 `tool_result` content block 的 `is_error`；即使解析，它也不是可靠的成功訊號，因為真實 transcript 中有 `is_error: false` 但文字為 `Exit code 1` 的 Bash 結果。

另外，ADR-002 建議替 Edit/Write 產生 diff 摘要並改善 Bash 錯誤摘錄。真實 Edit 結果包含 `structuredPatch` hunk，因此可以不使用 LLM 就算出一行摘要。

## 決定

### 1. 狀態判定階梯

依第一個適用規則判定：

1. 有 `toolUseResult.success`：採用明確值。
2. content block 的 `is_error: true`：失敗。
3. 以保守、列舉式樣式檢查結果文字：
   - 出現 `Exit code N` 且 N 不為 0；
   - 以 `... hook error` 開頭。
4. 其餘視為成功。

文字檢查只使用已知失敗特徵的 allowlist，不做模糊啟發式。每個新樣式都必須有真實 transcript 證據與回歸測試。

### 2. 錯誤摘錄

失敗時保留第一個**有意義**的錯誤行，而不是機械式取第一行：

- 跳過 `cat -n` 行號、hook 樣板與裸 `Exit code N`。
- 失敗結果使用較大的單行預算，約 200 字元，因為錯誤最不應被丟失。

狀態文字仍維持 `ok` / `FAILED`，避免破壞既有輸出契約。

### 3. Edit/Write diff 摘要

成功的 Edit/Write 從裸 `-> ok` 升級：

- **Edit** 且 `structuredPatch` 非空：`-> ok (+A, -D @ L<newStart>)`；多個 hunk 時附加 `H hunks`。
- **Write** 新檔且 patch 為空：依 `content` 顯示 `-> ok (new file, N lines)`。
- patch 缺失或無法解析：退回 `-> ok`。

### 4. 未知工具備援

summarizer 的預設分支改為顯示前 2–3 個輸入 key/value，每個值約截至 60 字元。Claude Code 新增工具時，至少仍保留基本上下文。

## 不可刪除的負面知識

- Bash、Read 等高頻工具沒有 `toolUseResult.success`；欄位缺失時無論預設 true 或 false 都只是猜測。
- `is_error: false` 不是成功證據，只能在 true 時當成失敗證據。
- 因此不能把文字檢查簡化成「只信 flags」。

## 增補（2026-11-14）：文字檢查只看第一行

原本的規則會搜尋整段結果文字：任一行是 `Exit code N`（N ≠ 0），或任何位置出現 `hook error`。成功的結果只要引用了這些字串就會被標成 FAILED。實際遇到的案例是分頁的 `cc-session inherit` 輸出，內容來自一個碰過 hook 錯誤的 session；整頁被標成 FAILED，`internal/formatter/render.go` 的摺疊（`applyInjectResult`）也因此失效。

2026-11-14 量測 `~/.claude/projects` 下全部逐字稿：

| 結果帶有的特徵 | `is_error` | 筆數 |
|---|---|---:|
| 第一行是 `Exit code N`（N ≠ 0） | true | 3,995 |
| 第一行是 `PreToolUse:<tool> hook error` | true | 78 |
| `hook error` 出現在後面的文字 | false | 111 |
| `Exit code N`（N ≠ 0）出現在第一行以外 | 任意 | 0 |

真正的失敗都以特徵開頭，出現在後面的都是成功結果的內容。因此特徵只比對第一行，hook 特徵另外要求 harness 自己的 `PreToolUse`／`PostToolUse` 前綴，兩種已見過的寫法都收：`PreToolUse:Bash hook error:` 與較舊的 `PreToolUse:Bash [<command>] hook error:`。

最近 20 天的結果中，原本 825 筆標為 FAILED，現在 816 筆。不再標為 FAILED 的 15 筆正好都是 `is_error: false`，其餘 810 筆不變；只出現在第二次掃描的 6 筆，是兩次掃描之間新寫入的。

樣本裡沒有「`is_error: false` 卻真的失敗」的結果，所以上面的負面知識依據的是本機已不存在的舊版輸出。文字檢查因此保留；日後若出現特徵不在第一行的失敗，再連同樣本補上。

## 後果

- 注入 context 對成功／失敗的描述更可信。
- Diff 摘要雖增加少量 token，卻能直接回答「該 session 改了什麼」。
- 未知失敗形式仍可能暫時判為成功；`audit` 命令負責協助找出這些缺口。
