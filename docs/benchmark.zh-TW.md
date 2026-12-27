# 基準測試：cc-session 成本節省

[English](benchmark.md) | [繁體中文](benchmark.zh-TW.md)

比較 Claude API Prompt Cache 過期後，兩種情境的輸入 Token 成本：

- **情境 A**：留在原 session，第一次 API 呼叫重新寫入完整 context cache。
- **情境 B**：開新 session，以 cc-session 匯入壓縮歷史後繼續工作。

## 逐字稿 Token 減少量

2026-12-22 用 Anthropic token counting API（`claude-opus-5-6`）計算：同一個壓縮邊界之前的逐字稿原文，對照 `cc-session read <id> -max-lines 0` 的預設輸出。`claude-opus-5-5` 與 `claude-sonnet-5-6` 對每個檔案的結果相同。總數不含 session 固定開銷，也不含之後用 `expand` 取回的內容。

| 樣本 | 原始 token | 讀取器輸出 token | 減少 |
|---|---:|---:|---:|
| 13 個基準 session | 2,802,924 | 834,972 | 70.2% |
| 8 個長 session | 5,284,837 | 1,479,667 | 72.0% |
| 合計 21 個 session | 8,087,761 | 2,314,639 | 71.4% |

合計由 token 總數算出，個別 session 介於 39.3% 到 89.0%。下方的 benchmark 指令用的是 Claude Code 記錄的實際 context，並把新 session 的固定開銷算進 `NewCtx`。

### 輸出格式調整前後的本機比較

另一組樣本是 43 個近期 session，原始逐字稿至少 20,000 token，量到第一個壓縮邊界；沒壓縮過的量到結尾。兩個版本讀同一份凍結的輸入，用本機 `cl100k_base` 計數，依工具輸入輸出占原文 token 的比例分組。

| 樣本 | Session 數 | 調整前 token | 調整後 token | 調整前減少量中位數 | 調整後減少量中位數 |
|---|---:|---:|---:|---:|---:|
| 全部 | 43 | 3,161,487 | 3,244,747 | 72.4% | 70.4% |
| 工具內容 75% 以上 | 18 | 414,764 | 460,010 | 84.6% | 83.8% |
| 工具內容 25% 到未滿 75% | 17 | 844,202 | 882,216 | 66.4% | 64.4% |
| 工具內容未滿 25% | 8 | 1,902,521 | 1,902,521 | −0.01% | −0.01% |

調整後整組多了 83,260 token。未滿 25% 的 8 個 session，兩個版本的輸出都比原文略長。

## 快速開始

### 1. 測量固定開銷（一次即可）

開一個新的 Claude Code session，輸入簡短訊息後執行：

```bash
cc-session stats <session-id>
```

記下 `Last turn context`。這是你的 session 固定開銷，包含 system prompt、工具定義、CLAUDE.md 與規則；每位使用者不同。

### 2. 執行基準測試

基準測試會把過濾後的歷史送到 Anthropic token counting API，**送出前不另外遮蔽內容**。用 API 計數必須設定 `ANTHROPIC_API_KEY` 或 `anthropic_api_key_file`；加 `--no-api` 則只在本機估算。

```bash
cc-session benchmark --overhead <你的數值>
```

其他參數會從真實 session 資料自動推導。

### Flags

| Flag | 預設值 | 說明 |
|---|:---:|---|
| `--overhead` | 40000 | 實測的 session 固定開銷 token |
| `--days` | 30 | 回溯 session 的天數 |
| `--min-kb` | 100 | JSONL 最小檔案大小（KB） |
| `--n` | 10 | 最多回報幾個成功結果 |
| `--no-api` | 關 | 不呼叫 token counting API，改用字元數估算，見[離線估算](#離線估算--no-api) |
| `--model` | opus | 定價與 token counting 模型：`opus`（`opus-5-6`）、`opus-5-5`、`opus-5`、`opus-4-8`、`opus-4-7`、`opus-4-6`、`sonnet`（`sonnet-5-6`）、`sonnet-5-5`、`sonnet-5`、`sonnet-4-6`、`haiku`（`haiku-5-5`）、`fable`（`fable-5-2`）、`fable-5-1` 或 `fable-5` |

`cc-session stats <session-id> --overhead <你的數值>` 會印出 Token Savings 區段，定義與壓縮表的 `Saved` 欄相同：原 context 減去新 context（`overhead + C`），不是只減 `C`。沒給 `--overhead` 時，用與 `benchmark` 相同的預設值。

### 輸出範例

```text
=== Compression ===
Session        Context      NewCtx   Saved
e61060b1       403,129     125,089  69.0%
977b7360       381,032      76,808  79.8%

Median: 74.4%   Mean: 74.4%   Range: 69.0% — 79.8%

=== Cost Savings Per Session (opus) ===
Session        Context      NewCtx      K  1h-write  Break-even   10-turn   100-turn
e61060b1       403,129     125,089    4.5      100%      turn 1       66%        52%
977b7360       381,032      76,808    5.5      100%      turn 1       73%        45%

Median break-even: turn 1 | 10-turn saving: 69% | 100-turn saving: 48%
```

200 輪內都沒有回本的 session 顯示 `never`，計算中位數時視為無限晚；超過一半的 session 都沒回本時，中位數就是 `never`。只要有一個沒回本，摘要行會加上數量，例如 `Median break-even: turn 1 (1 of 3 sessions never break even)`。冷快取與熱快取兩張表的規則相同。

## 成本模型

### 定價

依 [Anthropic Prompt Caching 文件](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)：

| 類別 | API 欄位 | Opus 4.x 費率 | Opus 5.5、5.6 費率 |
|---|---|:---:|:---:|
| Cache read | `cache_read_input_tokens` | $0.50/M（基礎費率 0.1 倍） | $0.20/M（0.05 倍） |
| Cache write，5 分鐘 TTL | `cache_creation.ephemeral_5m_input_tokens` | $6.25/M（1.25 倍） | $5.00/M（1.25 倍） |
| Cache write，1 小時 TTL | `cache_creation.ephemeral_1h_input_tokens` | $10.00/M（2 倍） | $8.00/M（2 倍） |
| 未快取 input | `input_tokens` | $5.00/M（1 倍） | $4.00/M（1 倍） |
| Output | `output_tokens` | $25/M；兩情境相同，因此排除 | $20/M；排除 |

### Cache write 的 TTL

所有模型的 cache write，5 分鐘 TTL 都是基礎 input 的 1.25 倍，1 小時 TTL 是 2 倍。Claude Code 的主對話用 1 小時，子代理與 SDK 啟動的 session 用 5 分鐘，所以基準測試逐一量測，不假設單一費率。

**1h-write** 欄是該 session 的 cache write token 中使用 1 小時 TTL 的比例：全部 API 呼叫的 `ephemeral_1h_input_tokens` 除以 `cache_creation_input_tokens`。同一個回應連續記了好幾行時只算一次，與 `stats` 的算法相同。兩個 TTL 欄位沒有涵蓋到的 token 當作 5 分鐘計，這也是 Claude Code 的計價方式。

兩個情境的所有 cache write（growth、工具 I/O、新 session 建立與匯入分頁）都用混合費率：

```text
writeRate = (1 - share) × write5m + share × write1h
```

新 session 與原 session 由同一種呼叫者啟動，所以比例相同。usage 沒有 TTL 細項的 session（舊格式，或完全沒有 cache write）會略過，原因顯示 `no cache write TTL breakdown in usage`，因為比例未知，不用猜的。比例為 0 時，結果與只用 5 分鐘費率完全相同。

1 小時費率讓新 session 的一次性建立成本變高，因此熱快取的回本點較晚、節省較少；冷快取的結果幾乎不變，因為兩個情境的寫入量相近。

### 每次 API 呼叫的計費

每個請求的輸入 token 分成：

- **cache read**：與先前 cache 相符的 prefix；
- **cache write**：寫入 cache 的新內容，直到自動 breakpoint；
- **uncached**：最後 breakpoint 之後的內容，自動快取下通常接近零。

### 多輪 cache 行為

| 請求 | Cache 行為 |
|---|---|
| Request 1 | 全部寫入 cache |
| Request N | 從 cache 讀取 system 到 User(N-1)，把 Asst(N-1) + User(N) 寫入 cache |

跨輪 cache write 等於上一輪回覆 R 加上新 prompt P。

### 工具呼叫的 cache

依 [tool-use-with-prompt-caching](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-use-with-prompt-caching)：

- bash/read/edit 等 client-side tools 是不同 API 呼叫，各自計算 cache。
- server-side tools 有自動 breakpoint，但不適用於 Claude Code 的 client tools。

若每個 user turn 有 K 次工具呼叫，就會有 K 次 API 請求，每次都對完整 prefix 付 cache-read 成本。K 為小數時，模擬器會計算完整額外呼叫，再按比例加入下一個呼叫，不做整數四捨五入。

### 公式

**情境 A**（cache 過期後留在原 session）：

```text
Turn 1:
  Call 1: (X + P) × CacheWrite
  Calls 2..K: prefix × CachedRead + s × CacheWrite

Turn N (N≥2):
  prefixFromPrev = (X + P) + (N-1)×toolIOPerTurn + (N-2)×growth
  Call 1: prefixFromPrev × CachedRead + growth × CacheWrite
  Calls 2..K: (prefixFromPrev + growth + s×(c-2)) × CachedRead + s × CacheWrite
```

以下公式的 `CacheWrite` 都是上述的混合費率。

**情境 B**（新 session + cc-session）：

```text
Setup:
  injectPages <= 1:
    (overhead + C) × CacheWrite

  injectPages > 1:
    overhead × CacheWrite
    每一頁 i:
      (overhead + 先前頁 token) × CachedRead
      + pageTokens × CacheWrite

  pageTokens ≈ C / injectPages

Turn 1:
  Call 1: base × CachedRead + P × CacheWrite
  Calls 2..K: (base + P + s×(c-2)) × CachedRead + s × CacheWrite

Turn N (N≥2): 與 A 相同，但 base 較小
```

### 參數

| 參數 | 來源 | 說明 |
|---|---|---|
| X | `stats.LastContextTokens` | 原 session context 大小 |
| C | 對 `filteredText` 呼叫 Anthropic token counting API | cc-session 壓縮歷史大小 |
| overhead | `--overhead` | System + tools + CLAUDE.md |
| NewCtx | `overhead + C` | 匯入後的新 session 總 context |
| injectPages | `inject.SplitPages(inject.RenderFullOutput(...))` | 匯入壓縮歷史需要的頁數 |
| K | `APICallCount / UserTurnCount` | 每個 user turn 的 API 呼叫數 |
| toolIOPerCall（s） | `Σ(InputChars + ResultChars)` 的估算 token 除以 `Σ(CallCount)`，見[離線估算](#離線估算--no-api) | 每次 API 呼叫的平均工具 I/O |
| avgResponse | `TotalOutputTokens / APICallCount` | 每次 API 呼叫平均 output token |
| prompt（P） | `(LastContext - overhead) / turns - avgResp - toolIO×(K-1)` | 平均 user prompt |
| growth | `avgResponse + prompt` | 跨輪 cache write（R + P） |
| share | 全部 API 呼叫的 `ephemeral_1h_input_tokens / cache_creation_input_tokens` | 以 1 小時費率計價的 cache write 比例（`1h-write` 欄） |

壓縮表比較相同層級的總 context：X 與 NewCtx。成本模擬仍分開保留 C、overhead 與 injectPages，因為 NewCtx 是匯入後的最終大小，不一定是單一請求成本。`cc-session inject` 會以每頁不超過 20K bytes 分頁，每頁都建模為獨立 API 呼叫；單頁則維持歷史的一次性 `NewCtx × CacheWrite` 行為。

X 來自 transcript API usage；C 來自 Anthropic token counting API。`--model` 同時控制定價與 tokenizer：`opus` 是 `opus-5-6`，`sonnet` 是 `sonnet-5-6`，`haiku` 是 `haiku-5-5`，`fable` 是 `fable-5-2`；其他別名都是在前面加上 `claude-`，例如 `opus-4-8` 對應 `claude-opus-4-8`。Opus 5 與 Opus 4.6、4.7、4.8 費率相同；Opus 5.5、5.6 較低，見上方定價表。Sonnet 5.5、5.6 每百萬 token 為 input $2.00、cache read $0.10、5 分鐘 cache write $2.50、1 小時 cache write $4.00、output $10。

只有 transcript 無法直接提供的行為，例如工具 I/O 資料太稀疏時，才使用 fallback 常數。

Haiku 5.5 依每個 API 請求的 prompt 長度計價，長度包含 cache read 與 cache write。超過 100,000 token 的請求，全部 token 都用較高費率；剛好 100,000 仍是標準費率。每個請求各自計價，前面的請求不會因為後來超過門檻而改變。模擬器對每個請求都套用這個規則，包括每輪的每次呼叫與 `cc-session inject` 的每一頁。

| Prompt 大小 | 未快取 input | Cache read | 5 分鐘 cache write | 1 小時 cache write |
|---|:---:|:---:|:---:|:---:|
| 100,000 token 以內 | $0.10/M | $0.01/M | $0.125/M | $0.20/M |
| 超過 100,000 token | $0.50/M | $0.05/M | $0.625/M | $1.00/M |

來源：[Anthropic 定價，長 context 計價](https://platform.claude.com/docs/en/about-claude/pricing#long-context-pricing)。

Cache read 占基礎 input 的比例因模型而異：Fable 5.2、5.1 是 2.5%，Opus 5.5、5.6 與 Sonnet 5.5、5.6 是 5%，其他模型是 10%（Haiku 5.5 兩種費率都是）。只有比例相同的模型，節省數字才能直接比較。

### 離線估算（`--no-api`）

`--no-api` 不呼叫 token counting API，改為估算 `C`（壓縮歷史）與 `toolIOPerCall` 的工具 I/O。單一的「每 token 字元數」不適合中文多的 session，所以 CJK 字元（漢字、假名、諺文、CJK 標點與全形字）與其他字元分開算：

```text
tokens ≈ 1.4 × (CJK 字元數) + (其他字元數) / 2.2
```

係數以 token counting API（5.5 的 tokenizer）對 40 個近期 session 的過濾後文字擬合，CJK 占比從 1% 到 44%。每個 session 的誤差都在 8.7% 以內，平均 2.6%；先前的「字元數 ÷ 2」平均誤差 15.7%，中文多的 session 最多低估 40%。用一半 session 擬合、另一半驗證時，誤差在 9.7% 以內。

係數針對 Claude Code 逐字稿（程式碼、路徑、JSON、時間戳）。純英文散文大約每 token 3.2 個字元，以散文為主的 session 會高估數十個百分點。需要精確數字時請用 API。

### 簡化假設

- **省略未快取 input**：自動快取會把 breakpoint 放在最後可快取區塊，未快取尾端接近零。這是由文件推論，不是明確保證；敏感度分析估計影響低於 2%。
- **排除 output token**：兩情境相同。
- **略過已 compact 的 session**：若有 `compact_boundary`，原 context 已被摘要，兩情境不再可比。
- **每個 session 一個寫入費率**：量到的比例套用到所有寫入，包括新 session 的建立；未來 session 的實際比例可能不同。

## 內部運作方式

```text
parser.ListAllSessions
  掃描 ~/.claude/projects/* 與 session-meta
        │
        ▼
reader.ReadAll(path)
  解析 JSONL、工具呼叫、compact boundary 與 API usage
        │
        ▼
analyzer.ComputeStats(events)
  累計 RawText、FilteredText、LastContextTokens、API 呼叫、turn 與工具 I/O
        │
        ▼
tokens.NewCounter(model)
  解析 API key 並重用 token counter
        │
        ▼
counter.Count(filteredText)
  跳過 compact 或缺 usage 的 session，直到取得 n 個成功結果
        │
        ▼
inject.RenderFull + SplitPages
  以實際匯入格式與分頁限制計算頁數
        │
        ▼
推導 K、toolIOPerCall、avgResponse、prompt、growth
        │
        ▼
cumulativeCostA / costBWithPages
  模擬 N turns × K API calls，累加 cache read/write
        │
        ▼
輸出壓縮表與成本節省表
```

### 主要資料來源

- **Session JSONL**：`~/.claude/projects/<project>/<session-id>.jsonl`，包含訊息、工具呼叫、結果與 API usage。
- **Session metadata**：`~/.claude/usage-data/session-meta/<session-id>.json`，提供專案路徑、時間與訊息數等索引。
- **API usage 欄位**：assistant message 事件內的 `input_tokens`、`cache_read_input_tokens`、`cache_creation_input_tokens`、`output_tokens`，用來計算真實 `LastContextTokens` 與 `TotalOutputTokens`；`cache_creation.ephemeral_5m_input_tokens` 與 `cache_creation.ephemeral_1h_input_tokens` 依 TTL 拆分 cache write，得出 `1h-write` 比例。
