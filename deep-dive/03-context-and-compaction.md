# 03 — Context Management & Compaction

All line numbers reference `../raw/cli_bundle.pretty.js`.

## 1. Window / budget math

### Core constants
```
aW_  = 200000   // base fallback window
tMH  = 200000   // default window (the "200k")
gnK  = 20000    // reserved-output cap (== sW_)
unK  = 13000    // compact threshold offset (budget - 13000)
mnK  = 3000     // blocking offset (budget - 3000)
I3q  = 100000   // min configurable window
QnK  = 1000000  // max configurable window (1M)
b3q  = 3        // circuit-breaker threshold (consecutive failures)
E3q  = 0.2      // default precompute buffer fraction
dx6  = 5        // recent files re-read after compaction
yp8  = 20000    // microcompact min tokens-saved threshold
ch4  = 5        // microcompact keepRecent
ejH  = 5242880  // precompact-skip file-size threshold (5 MB)
```

### `Pc(model)` — window resolution (462727), precedence
1. **`CLAUDE_CODE_AUTO_COMPACT_WINDOW`** → clamp `[100k, 1M]`, `source:"env"`
2. settings `autoCompactWindow` → `source:"settings"`
3. experiment `tengu_amber_redwood2` (opus-4-8 only) → `source:"experiment"`
4. model max < 1M & default/auto-1M model → `min(max, 200000)`, `source:"model-default"`
5. else override or model max → `source:"auto"`

`tK7()` (154045): **`CLAUDE_CODE_MAX_CONTEXT_TOKENS`** is only honored when
`DISABLE_COMPACT` is set; it then becomes the hard context size.

### Status state machine `pnK` (462674)
```js
O = budget - 13000             // compact threshold (gu6)
z = O - 20000                  // WARN offset = threshold - 20000
Y = budget - 3000              // BLOCKED (mnK)
if (tokens >= Y)            -> "blocked"
if (enabled && tokens >= O) -> "compact"
if (tokens >= z)           -> "warn"
else                       -> "ok"
```
`CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` (0<K≤100) → threshold `= min(floor(budget*K/100), budget-13000)`.

Effective budget `c4H` = `Pc(model).window − min(reservedOutput, 20000)`.

### Token-budget zones (200k window, opus-4-8 default; reserve 20k → budget 180k)
```
tokens:  0 ........................ 147,000 ...... 167,000 ... 177,000 .. 180,000
         |          OK             |   WARN       | COMPACT  | BLOCKED |
         0                    budget-33000   budget-13000  budget-3000
                              (warn=z)       (compact=O)   (blocked=Y)
                              =147,000       =167,000      =177,000
Reserved output (gnK=20000): 180,000 .......................... 200,000
  OK      : < 147,000
  WARN    : 147,000 – 166,999
  COMPACT : 167,000 – 176,999   (auto-compact fires)
  BLOCKED : >= 177,000          (hard stop)
```

### 1M context
- Beta `context-1m-2025-08-07`. `Uj(H)` (154015): active when model id matches `/\[1m\]/i`
  and `CLAUDE_CODE_DISABLE_1M_CONTEXT` unset.
- `eK7` (154055): returns 1e6 for `[1m]` models or opus-4.7/4.8/fable/mythos on
  firstParty/anthropicAws/mantle. `kk8` caps 1M models' **auto-compact** window back to
  200000 unless `CLAUDE_CODE_MAX_CONTEXT_TOKENS` set.
- `CLAUDE_CODE_MAX_OUTPUT_TOKENS`: resolved via `X7H` (opus-4-8 → default 64000, cap 128000).

## 2. The summarization prompt (module `Fp8`, L235899) — verbatim

**Preamble:**
> Your task is to create a detailed summary of the RECENT portion of the conversation — the messages that follow earlier retained context. The earlier messages are being kept intact and do NOT need to be summarized. Focus your summary on what was discussed, learned, and accomplished in the recent messages only.

**Analysis instructions:** wrap in `<analysis>` tags; analyze chronologically capturing
user requests/intents, approach, key decisions/concepts/patterns, specific details (file
names, full code snippets, function signatures, edits), errors+fixes, user feedback, and
*"any security-relevant instructions or constraints the user stated … These MUST be
preserved verbatim"*; double-check accuracy.

**The 9 sections:**
1. Primary Request and Intent
2. Key Technical Concepts
3. Files and Code Sections (full snippets + why important)
4. Errors and fixes
5. Problem Solving
6. All user messages (list ALL non-tool-result user messages; preserve security constraints verbatim)
7. Pending Tasks
8. Current Work (precisely what was being done immediately before)
9. Optional Next Step (with direct quotes from the most recent conversation)

**TEXT-ONLY reminder `kV7`** (235976), verbatim:
> REMINDER: Do NOT call any tools. Respond with plain text only — an `<analysis>` block followed by a `<summary>` block. Tool calls will be rejected and you will fail the task.

### Resume wrapper `Dh_` (235872), verbatim
> This session is being continued from a previous conversation that ran out of context. The summary below covers the earlier portion of the conversation.

Conditional appends:
- transcript path → "If you need specific details from before compaction … read the full transcript at: `${path}`"
- recent messages kept → "Recent messages are preserved verbatim."
- REPL used → "Your REPL VM state has been cleared … redefine any you still need."
- continuation (auto path) → *"Continue the conversation from where it left off without asking the user any further questions. Resume directly — do not acknowledge the summary, do not recap … Pick up the last task as if the break never happened."*

The summary becomes a user message `{isCompactSummary:true, isVisibleInTranscriptOnly:true}`.
A `PostCompact` hook (`$RH`) can produce a `userDisplayMessage`.

## 3. What survives compaction (`iYH`, 461949)

```js
iYH(H) = [boundaryMarker, ...summaryMessages, ...messagesToKeep, ...attachments, ...hookResults]
```

- **`compact_boundary`** system marker (`px_`, 480359): `compactMetadata:{trigger, preTokens,
  userContext, messagesSummarized, postTokens, durationMs, preCompactDiscoveredTools}`.
- **`pre_compact_discovered_tools`**: deferred-tool names discovered pre-compaction, stored
  on the boundary so the post-compaction tool-schema filter keeps including them.
- **`messagesToKeep` / `preserved_messages`**: ordered UUIDs with `anchor_uuid`; readers
  relink. Empty when compaction summarizes everything.
- **`is_compact_summary`**: flags the synthetic summary message.
- **Re-read of recent files `lx6`** (462497): takes `readFileState`, drops
  plan/agent-excluded & already-cleared, sorts by timestamp desc, takes **top 5** (`dx6`),
  re-reads each capped at 5000 tokens, accumulating only while total ≤ **50000** tokens.
  Snapshot then `readFileState.clear()`.
- **REPL / nested-memory reset** (462072): `loadedNestedMemoryPaths` deleted, memory
  selector reset, REPL VM cleared (signalled into `Dh_`). Re-attached: plan file, task
  statuses, invoked skills (cap 25000, each 5000), plan-mode reminder, full tool/MCP schema.

## 4. Microcompact (`YV7`, 234999)

Constants: `fM6="[Old tool result content cleared]"`, threshold `yp8=20000`, `keepRecent=ch4=5`.

- `vp8(H, keepRecent)`: keeps the **last 5** tool results, marks older ones for clearing,
  sums their token cost.
- `YV7` aborts (`null`) if `tokensSaved < 20000`.
- For each clearable result, tries `persist(content, id)` (writes a `<persisted-output>`
  reference) else replaces content with `fM6`. Images/documents always collapse to `fM6`.
- **Keeps:** last 5 tool results verbatim, all non-tool-result content, structure, order.
  **Clears:** only old tool_result *content* (in place; no boundary inserted).
- Trigger: server-side `context-hint-2026-04-09` beta. On a context-hint reject, runs
  `YV7`. Request param `context_hint:{enabled, target_tokens_saved}` attached only when
  `tokensSaved >= 20000`. Telemetry `tengu_time_based_microcompact`.

## 5. Speculative / precomputed & cold compaction

- **`S3q(H,_)`** (462671): armed `~20%` (`E3q`, gate `tengu_amber_rokovoko`) of budget
  earlier than the hard threshold. Lifecycle `D5q` (454257): rearm capped at 3
  (`tengu_precomputed_compact_rearm_capped`); events
  `tengu_precomputed_compact_started/ready/consumed/discarded/failed`.
- **Cold compact:** `m3q()` = `CLAUDE_CODE_COLD_COMPACT` truthy.
- **`CLAUDE_AFTER_LAST_COMPACT`:** session-log fetch adds `after_last_compact:true`.
- **PreCompact-skip:** when `CLAUDE_CODE_DISABLE_PRECOMPACT_SKIP` NOT set and the
  transcript file is > 5 MB, the loader reads only the post-boundary slice. Compaction
  blocked by the PreCompact hook throws `D4_="Compaction blocked by PreCompact hook"`
  (swallowed → `wasCompacted:false`).

## 6. Server-side context_management vs client compaction

Beta `context-management-2025-06-27` (`AyH`). **`USE_API_CONTEXT_MANAGEMENT` is dead**:
```js
let T = q_(process.env.USE_API_CONTEXT_MANAGEMENT) && !1   // always false
```
But the beta header still ships for modern models via `yF5(H)` (true for opus-4.x /
sonnet-4.x / haiku-4.5 / fable / mythos / foundry). **Practical compaction is
client-side** (`M4_` / reactive `sw3`).

The reactive-compact API call (`sw3`, 235981): `maxOutputTokens:min(20000, …)`,
`querySource:"compact"`, `maxTurns:1`, `skipTranscript`, `skipCacheWrite`.

## 7. Resume / checkpoint & circuit breaker

- **`CLAUDE_CODE_RESUME_FROM_SESSION`**: seeds resume from a prior session id.
- **`CLAUDE_CODE_RESUME_INTERRUPTED_TURN`**: `"1"` on retry >1; auto-resumes an
  `interrupted_prompt` state (bg crash respawn).
- **Resume thresholds** (gate `tengu_gleaming_fair`): `CLAUDE_CODE_RESUME_THRESHOLD_MINUTES`
  (default **70**), `CLAUDE_CODE_RESUME_TOKEN_THRESHOLD` (default **100000**) — shows the
  resume affordance only when age ≥ 70 min AND est. tokens ≥ 100k.
- **Auto-compact circuit breaker:** after **3** consecutive failures it trips, logs
  `tengu_auto_compact_circuit_breaker`, and skips further auto-compaction for the session.

## 8. Master toggle

`FL()` (462838): auto-compact is off if `DISABLE_COMPACT`, `DISABLE_AUTO_COMPACT`, or
settings `autoCompactEnabled=false`. `DISABLE_COMPACT` disables compaction *entirely*
(harder than `DISABLE_AUTO_COMPACT`) and switches the UI hint to `/clear`.
