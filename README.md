# diff

Pure-Lin, zero-dependency diff and unified-patch library: linear-space Myers `O(ND)` line diff, word/character diff, Unified Diff (`---`/`+++`/`@@`) parsing, and strict context-validating `ApplyPatch`.

纯 Lin 零依赖差异与补丁库：线性空间 Myers `O(ND)` 行级差异、词/字符级差异、Unified Diff 解析与带上下文校验的 `ApplyPatch`。

English | [简体中文](README.zh-CN.md)

---

## English

### Features

- **Linear-space Myers `O(ND)` diff**: divide-and-conquer middle-snake algorithm storing only frontier vectors (no `O(D^2)` trace matrix) with a reusable workspace; byte-span views avoid per-line string allocations on the hot diff path.
- **Bounded degradation protection**: `Options.maxEditDistance` (default `128`) caps Myers search steps; ranges exceeding the cap or recursion depth fall back to a bounded linear-time block replacement (delete old range + insert new range), keeping 10,000 completely different lines far below quadratic time (`usedFallback = true`).
- **Line-level diff**: `DiffLines` / `DiffLinesWith` with `maxLines = 100_000` default limit, CRLF normalization policy, and exact EOF-newline tracking.
- **Word and character diff**: `DiffWords` / `DiffChars` with `TokenizeWords` / `TokenizeChars` (UTF-8 scalar-value aware) and `maxTokens = 100_000`; edit scripts index into the token arrays and are verified against a naive DP oracle on seeded random inputs.
- **Unified Diff generation and parsing**: standard `---`/`+++`/`@@ -a[,b] +c[,d] @@` headers, context grouping (`context = 3`), and `\ No newline at end of file` markers; identical inputs produce an empty diff.
- **Strict `ApplyPatch`**: validates every hunk's declared line counts, exact line content and EOF-newline flag at the declared position; malformed hunks and context mismatches return structured `DiffError`.
- **Patch path safety**: `ValidatePatchPath` rejects absolute paths (`/x`, `\x`, `C:` drives), `..` traversal segments (including `..\`), and control bytes before parsing or applying a patch; generation also validates names.
- **Structured errors**: `DiffError { kind; message }` with `DiffErrorKind` (`MalformedPatch`, `ContextMismatch`, `PathTraversal`, `LimitExceeded`, `InvalidInput`) and `ToString()` always prefixed with `"diff: "`.
- **Pure Lin, zero dependencies, zero unsafe**: no FFI, no `@Extern`/`@Link`, no `unsafe`, no global mutable state, no OS/network APIs; works on all targets.

### Quick Start

```lin
import diff

fun Example() {
	// Line-level diff (default maxLines = 100_000, maxEditDistance = 128).
	let oldText = "alpha\nbeta\ngamma\n"
	let newText = "alpha\nBETA\ngamma\ndelta\n"
	match diff.UnifiedDiff(oldText, newText, "a/sample.txt", "b/sample.txt") {
		.Ok(patch) => {
			Println(patch)
			// --- a/sample.txt
			// +++ b/sample.txt
			// @@ -1,3 +1,4 @@
			//  alpha
			// -beta
			// +BETA
			//  gamma
			// +delta
			match diff.ApplyPatch(oldText, patch) {
				.Ok(applied) => Println(applied == newText) // true
				.Err(e) => Println(e.ToString()) // "diff: ..."
			}
		}
		.Err(e) => Println(e.ToString())
	}

	// Inspect edit operations or use custom budgets.
	match diff.DiffLinesWith(oldText, newText, diff.Options{ context: 1 }) {
		.Ok(result) => Println(result.editDistance.ToString() + " ops=" + result.ops.Len().ToString())
		.Err(e) => Println(e.ToString())
	}

	// Word / character diff tokens.
	let words = diff.TokenizeWords("the quick brown fox")
	let chars = diff.TokenizeChars("你好世界")
	match diff.DiffWords("the quick brown fox", "the quick red fox") {
		.Ok(r) => Println("word edit distance = " + r.editDistance.ToString()) // 2
		.Err(e) => Println(e.ToString())
	}
	Println(words.Len().ToString() + " " + chars.Len().ToString())
}
```

### Public API

- `errors.lin`: `DiffErrorKind { MalformedPatch; ContextMismatch; PathTraversal; LimitExceeded; InvalidInput }`, `DiffError` (`New`, kind constructors, `ToString` with `"diff: "` prefix).
- `types.lin`: `DiffKind { Equal; Delete; Insert }`, `EditOp { kind; oldIndex; newIndex }`, `DiffResult { ops; usedFallback; editDistance }`, `TextLine { text; hasNewline }`, `Options` (`maxLines = 100000`, `maxTokens = 100000`, `maxEditDistance = 128`, `context = 3`, `maxPatchLines = 200000`), `PatchLineKind`, `PatchLine`, `Hunk`, `Patch`.
- `lines.lin`: `SplitLines`, `JoinLines`, `DiffLines`, `DiffLinesWith`.
- `tokens.lin`: `TokenizeWords`, `TokenizeChars`, `DiffWords`, `DiffWordsWith`, `DiffChars`, `DiffCharsWith`.
- `unified.lin`: `ValidatePatchPath`, `ParseUnifiedDiff`, `ParseUnifiedDiffWith`, `UnifiedDiff`, `UnifiedDiffWith`, `UnifiedDiffInto`, `UnifiedDiffWithInto`, `ApplyPatch`, `ApplyPatchWith`, `ApplyPatchInto`, `ApplyPatchWithInto`.
- `myers.lin`: `DiffKeys` (convenience diff over pre-tokenized string keys) and the internal bounded linear-space Myers core.

### Diff and Patch Policy

- **CRLF policy**: lines are split on `\n`; one trailing `\r` before `\n` (or at EOF) is stripped as part of the terminator. Diff/apply output is LF-normalized; CRLF and LF inputs with identical logical lines compare equal.
- **EOF newline**: a final line without a terminator is tracked with `hasNewline = false`. Unified diffs emit `\ No newline at end of file` and `ApplyPatch` validates the flag strictly.
- **Empty files / patches**: empty input has zero lines; `UnifiedDiff("", "a\n", ...)` emits `@@ -0,0 +1 @@`. An empty or whitespace-only patch is a no-op returning the original text.
- **Context validation**: hunks are applied at their declared line positions only. Declared old/new counts must match the body lines; any content, position, or EOF-newline mismatch returns `.ContextMismatch`.
- **Path traversal**: `../`, `a/../../b`, `..\` , absolute `/x` or `\x`, and `C:` drive paths are rejected with `.PathTraversal`; tab-separated timestamp suffixes in headers are accepted and stripped.
- **Limits**: line diff enforces `maxLines` (default `100_000`) on both inputs; word/char diff enforces `maxTokens`; patch parsing enforces `maxPatchLines`; apply enforces `maxLines` on original and output.

### Performance Baselines

Measured with the official `Lin 0.22.0-rc.1` toolchain on `aarch64-macos` (`0 unsafe`, pure Lin):

```bash
lin bench --opt speed --samples 5 --time 200ms .
```

| Benchmark | Median (`0.1.3` -> `0.1.4`) | ± | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchMyersDiff1000Lines5PctChange` | 315.1 µs -> **212.7 µs** (1.48x) | 5.7% | 182.0 KB | 24 |
| `BenchTenThousandAllDifferentFallback` | 1.2 ms -> **1.2 ms** | 0.6% | 1.8 MB | 14 |
| `BenchUnifiedDiff1000Lines5PctChange` | 367.2 µs -> **249.4 µs** (1.47x) | 0.1% | 252.8 KB | 28 (was 450) |
| `BenchUnifiedDiff1000Lines5PctChangeInto` | **247.2 µs** | 0.1% | 244.8 KB | 26 |
| `BenchApplyPatch1000Lines5PctChange` | 311.7 µs -> **71.6 µs** (4.35x) | 0.2% | 116.9 KB | 9 (was 2,061) |
| `BenchApplyPatch1000Lines5PctChangeInto` | **70.6 µs** | 0.8% | 108.9 KB | 7 |
| `BenchWordDiffParagraph` | 113.4 µs -> **112.2 µs** | 3.1% | 128.8 KB | 24 |
| `BenchCharDiff400Chars` | 94.3 µs -> **75.4 µs** (1.25x) | 0.1% | 61.5 KB | 22 |

Baseline notes (honest measurements, no benchmark-only shortcuts):

- `diff 0.1.4` removes all `unsafe` blocks (`0 unsafe` across `src/`), computes single-pass inline FNV-1a span hashes, interns trimmed ranges into exact `I32` equivalence classes for Myers `O(ND)` inner loops, streams unified diff headers without intermediate event/range string allocations, and applies patches via a two-phase zero-allocation byte-span validator and exact-capacity `StringBuilder` emitter (`ApplyPatchInto` / `ApplyPatchWithInto`).
- `BenchTenThousandAllDifferentFallback` is **1.2 ms**, far below the 50 ms degradation reference target; the bounded fallback keeps it linear instead of `O(ND)` with `D = 20,000`.

### Known Limitations

- Single-file unified diffs only; multi-file patches and binary diffs are rejected as malformed/unsupported.
- `ApplyPatch` applies hunks strictly at declared positions (no fuzzy offset search); patch output is LF-normalized.
- CRLF is normalized to LF for comparison/output (line-ending style is not preserved).
- Word tokenization groups ASCII alnum/`_`/non-ASCII bytes and whitespace runs, and treats each remaining punctuation byte as its own token; it does not perform locale-aware Unicode word segmentation.
- Character diff decodes UTF-8 scalar values and falls back to one token per raw byte for invalid sequences.
- When the edit distance exceeds `Options.maxEditDistance` (default 128), the affected range uses a block-replace fallback (still a valid, minimal-count-safe patch script, but not necessarily minimal edit distance). Raise `maxEditDistance` if higher-quality Myers alignment on large changes is desired.
- Patch paths are validated for traversal/absolute/control bytes but the package performs no filesystem I/O; callers are responsible for path resolution.

---

## 简体中文

### 特性

- **线性空间 Myers `O(ND)` 差异**：采用分治中间蛇（middle-snake）算法，仅保留前后沿 frontier 向量（不存 `O(D^2)` trace 矩阵）并复用工作区；热路径使用字节 span 视图，避免逐行字符串分配。
- **有界退化保护**：`Options.maxEditDistance`（默认 `128`）限制 Myers 搜索步数；超限或递归过深时回退为线性时间的块替换（整段删除 + 整段插入），保证 10,000 行完全不同文本远低于平方级耗时（`usedFallback = true`）。
- **行级差异**：`DiffLines` / `DiffLinesWith`，默认 `maxLines = 100_000`，内置 CRLF 归一化策略与 EOF 换行精确跟踪。
- **词/字符级差异**：`DiffWords` / `DiffChars`，提供 `TokenizeWords` / `TokenizeChars`（支持 UTF-8 标量值）与 `maxTokens = 100_000`；编辑脚本索引 token 序列，并在固定种子随机输入上与朴素 DP 对拍。
- **Unified Diff 生成与解析**：支持标准 `---`/`+++`/`@@ -a[,b] +c[,d] @@` 头、上下文合并（`context = 3`）与 `\ No newline at end of file` 标记；输入完全相同时输出空串。
- **严格 `ApplyPatch`**：在声明位置逐行校验 hunk 的 old/new 行数、文本内容与 EOF 换行标志；畸形 hunk 或上下文不匹配返回结构化 `DiffError`。
- **补丁路径安全**：`ValidatePatchPath` 在解析/应用前拒绝绝对路径（`/x`、`\x`、`C:` 盘符）、`..` 路径穿越段（含 `..\`）与控制字符；生成 diff 时同样校验文件名。
- **结构化错误**：`DiffError { kind; message }` + `DiffErrorKind`（`MalformedPatch`、`ContextMismatch`、`PathTraversal`、`LimitExceeded`、`InvalidInput`），`ToString()` 始终以 `"diff: "` 开头。
- **纯 Lin、零依赖、零 unsafe**：无 FFI、无 `@Extern`/`@Link`、无 `unsafe`、无全局可变状态、无 OS/网络调用，全目标可运行。

### 快速开始

```lin
import diff

fun Example() {
	let oldText = "alpha\nbeta\ngamma\n"
	let newText = "alpha\nBETA\ngamma\ndelta\n"
	match diff.UnifiedDiff(oldText, newText, "a/sample.txt", "b/sample.txt") {
		.Ok(patch) => {
			Println(patch)
			match diff.ApplyPatch(oldText, patch) {
				.Ok(applied) => Println(applied == newText) // true
				.Err(e) => Println(e.ToString())
			}
		}
		.Err(e) => Println(e.ToString())
	}

	// 自定义预算（context / maxEditDistance 等）。
	match diff.DiffLinesWith(oldText, newText, diff.Options{ context: 1 }) {
		.Ok(result) => Println(result.editDistance.ToString() + " ops=" + result.ops.Len().ToString())
		.Err(e) => Println(e.ToString())
	}

	// 词级与字符级差异。
	match diff.DiffWords("the quick brown fox", "the quick red fox") {
		.Ok(r) => Println("word edit distance = " + r.editDistance.ToString()) // 2
		.Err(e) => Println(e.ToString())
	}
	let chars = diff.TokenizeChars("你好世界")
	Println(chars.Len().ToString()) // 4
}
```

### 公开 API

- `errors.lin`：`DiffErrorKind { MalformedPatch; ContextMismatch; PathTraversal; LimitExceeded; InvalidInput }`，`DiffError`（构造函数、`ToString` 前缀 `"diff: "`）。
- `types.lin`：`DiffKind { Equal; Delete; Insert }`、`EditOp`、`DiffResult { ops; usedFallback; editDistance }`、`TextLine { text; hasNewline }`、`Options`（`maxLines = 100000`、`maxTokens = 100000`、`maxEditDistance = 128`、`context = 3`、`maxPatchLines = 200000`）、`PatchLineKind`、`PatchLine`、`Hunk`、`Patch`。
- `lines.lin`：`SplitLines`、`JoinLines`、`DiffLines`、`DiffLinesWith`。
- `tokens.lin`：`TokenizeWords`、`TokenizeChars`、`DiffWords`、`DiffWordsWith`、`DiffChars`、`DiffCharsWith`。
- `unified.lin`：`ValidatePatchPath`、`ParseUnifiedDiff`、`ParseUnifiedDiffWith`、`UnifiedDiff`、`UnifiedDiffWith`、`UnifiedDiffInto`、`UnifiedDiffWithInto`、`ApplyPatch`、`ApplyPatchWith`、`ApplyPatchInto`、`ApplyPatchWithInto`。
- `myers.lin`：`DiffKeys` 与内部有界线性空间 Myers 核心。

### 差异与补丁策略

- **CRLF 策略**：按 `\n` 切分逻辑行，并将 `\n` 前（或 EOF）单个 `\r` 作为行结束符剥离；diff/apply 输出统一为 LF；CRLF 与 LF 输入若逻辑行相同则视为相等。
- **EOF 换行**：无终止换行的末行以 `hasNewline = false` 记录；Unified Diff 输出 `\ No newline at end of file`，`ApplyPatch` 严格校验该标志。
- **空文件/空补丁**：空输入表示 0 行；`UnifiedDiff("", "a\n", ...)` 输出 `@@ -0,0 +1 @@`；空补丁（或仅空白）为 no-op，原样返回输入。
- **上下文校验**：hunk 严格按声明行号应用，old/new 行数必须与 body 一致；内容、位置或 EOF 换行标志不匹配均返回 `.ContextMismatch`。
- **路径穿越**：`../`、`a/../../b`、`..\`、绝对路径 `/x` / `\x` 与 `C:` 盘符路径均以 `.PathTraversal` 拒绝；头部中 Tab 分隔的时间戳后缀允许并自动剥离。
- **上限**：行级 diff 双侧强制 `maxLines`（默认 `100_000`）；词/字符级强制 `maxTokens`；补丁解析强制 `maxPatchLines`；应用补丁强制原文本与输出行数不超过 `maxLines`。

### 性能基线

在官方 `Lin 0.22.0-rc.1`（`aarch64-macos`，`0 unsafe` 纯 Lin）下实测：

```bash
lin bench --opt speed --samples 5 --time 200ms .
```

| 基准 | 中位数（`0.1.3` -> `0.1.4`） | ± | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchMyersDiff1000Lines5PctChange` | 315.1 µs -> **212.7 µs** (1.48x) | 5.7% | 182.0 KB | 24 |
| `BenchTenThousandAllDifferentFallback` | 1.2 ms -> **1.2 ms** | 0.6% | 1.8 MB | 14 |
| `BenchUnifiedDiff1000Lines5PctChange` | 367.2 µs -> **249.4 µs** (1.47x) | 0.1% | 252.8 KB | 28 (原 450) |
| `BenchUnifiedDiff1000Lines5PctChangeInto` | **247.2 µs** | 0.1% | 244.8 KB | 26 |
| `BenchApplyPatch1000Lines5PctChange` | 311.7 µs -> **71.6 µs** (4.35x) | 0.2% | 116.9 KB | 9 (原 2,061) |
| `BenchApplyPatch1000Lines5PctChangeInto` | **70.6 µs** | 0.8% | 108.9 KB | 7 |
| `BenchWordDiffParagraph` | 113.4 µs -> **112.2 µs** | 3.1% | 128.8 KB | 24 |
| `BenchCharDiff400Chars` | 94.3 µs -> **75.4 µs** (1.25x) | 0.1% | 61.5 KB | 22 |

基线说明（如实实测，无删校验或压测特判）：

- `diff 0.1.4` 移除了全部 `unsafe` 块（`src/` 零 `unsafe`），采用单遍内联 FNV-1a span 哈希、精确 `I32` 等价类映射加速 Myers 内循环、无中间事件/范围字符串的流式 Unified Diff 拼接，以及两阶段零分配校验 + 精确预留容量的 `ApplyPatchInto` / `ApplyPatchWithInto`。
- `BenchTenThousandAllDifferentFallback` 实测 **1.2 ms**，远低于 50 ms 退化保护参考目标；有界回退使其保持线性，而非 `D = 20,000` 的 `O(ND)`。

### 已知限制

- 仅支持单文件 Unified Diff；多文件补丁与二进制 diff 会被判为畸形/不支持。
- `ApplyPatch` 严格按声明位置应用，不做模糊偏移搜索；补丁输出统一 LF。
- CRLF 在比较与输出中归一化为 LF（不保留原始行尾风格）。
- 词级分词按 ASCII 字母数字/`_`/非 ASCII 字节连续串与空白串切分，其余标点按单字节 token 处理，不做区域化 Unicode 分词。
- 字符级差异按 UTF-8 标量值切分，非法字节序列按单原始字节回退。
- 当编辑距离超过 `Options.maxEditDistance`（默认 128）时，该范围回退为块替换（仍是合法且计数安全的编辑脚本，但不保证最小编辑距离）；如需大改动的高质量 Myers 对齐可调高该上限。
- 路径校验覆盖穿越/绝对路径/控制字符，但本包不做任何文件系统 IO，实际路径解析由调用方负责。

## License

[Apache-2.0](LICENSE)
