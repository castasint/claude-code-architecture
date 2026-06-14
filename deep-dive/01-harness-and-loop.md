# 01 — The Agent Harness & Main Loop Internals

All line numbers reference `../raw/cli_bundle.pretty.js`.

## 1. Two stacked async generators

The harness is built from two nested generators plus an outer driver:

| Layer | Identifier | Lines | Role |
|---|---|---|---|
| Turn loop | `iNO(H,_)` (wrapped by `cB`) | 459407–460590 | The `while(!0)` turn state machine; returns a `{reason}` object |
| API/stream loop | `while(R_)` inside `iNO` | 459548–460590 | Per-API-call loop: fallbacks, refusal-continuations, streaming |
| Result driver | outer | 718700–719090 | Consumes the loop and emits the `type:"result"` envelope |

`cB` (459386) wraps `iNO`, fires `subagent_exit` cleanup, replays queued
`command_lifecycle` events, and classifies the return reason into telemetry buckets.

The turn-loop **state object `J`** carries:
`{messages, toolUseContext, compactTracking, maxOutputTokensRecoveryCount,
hasAttemptedReactiveCompact, maxOutputTokensOverride, pendingToolUseSummary,
stopHookActive, stopHookBlockingCount, turnCount, transition}` (init 459411).

The four span markers emitted via `eO(...)`: `query_autocompact_start`,
`query_api_streaming_start`, `query_tool_execution_start`, `query_recursive_call`
(plus `query_fn_entry`, `query_setup_start/end`, `query_api_loop_start`).

## 2. The turn state machine — every `transition.reason`

`transition.reason` is stamped on the next `J` when the loop `continue`s instead of returning.

| `transition.reason` | Set at | Trigger | Effect |
|---|---|---|---|
| `next_turn` | 460582 | Normal completion: assistant produced tool_use(s), tools ran, results gathered. | Recurse with `[...input, ...assistant, ...results]`; `turnCount++` |
| `malformed_tool_use_retry` | 460298 | `stop_reason==="tool_use"` but **zero** parsed tool_use blocks (`fH.length===0`) and not an API error. | Injects meta "retry the tool call"; **once only** (guarded) |
| `max_output_tokens_recovery` | 460269 | Assistant msg has `apiError==="max_output_tokens"` and attempt `< lNO=3`. | Injects "Output token limit hit. Resume directly… Break remaining work into smaller pieces."; bumps counter |
| `stop_hook_blocking` | 460358 | A Stop/SubagentStop hook returned blocking errors. | Re-injects errors, sets `stopHookActive`; bounded by `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` (default 8) |
| `reactive_compact_retry` | 460234 | Prompt-too-long / 413 recovery: reactive autocompact succeeded. | Replaces messages with compacted set |
| `precomputed_compact_swap` | 460234 | Same recovery, but a **precomputed** compaction was swapped in. | Re-arm blocked after this |

### Terminal return reasons (`R_K`, L298729)
```
["blocking_limit","rapid_refill_breaker","prompt_too_long","image_error",
 "model_error","aborted_streaming","aborted_tools","stop_hook_prevented",
 "hook_stopped","tool_deferred","max_turns","completed"]
```
- `completed` — normal end / malformed-retry exhausted / API-error terminal / no-tool end (460310/460321/460367)
- `max_turns` — `turnCount > A` (460342 / 460578)
- `aborted_streaming` (460150) / `aborted_tools` (460438/460503) — abort during stream vs tool phase
- `stop_hook_prevented` (460330) — hook `preventContinuation`
- `hook_stopped` (460447/460511) — PostToolBatch/Stop hook stop
- `tool_deferred` (460443) — a hook deferred a tool
- `prompt_too_long` / `image_error` (460202/460257) — compaction impossible
- `model_error` (460121) — thrown error
- `blocking_limit` (459535), `rapid_refill_breaker` (459466) — prompt-too-long guards

### ASCII state diagram

```
                         ┌─────────────────────────────────────────────┐
                         │  iNO turn-loop  (while(!0))   state = J       │
                         └─────────────────────────────────────────────┘
                                          │
                                  query_autocompact_start
                                          │  autocompact / reactive gate
                                          ▼
              ┌───────────────────────────────────────────────────────────┐
              │  query_api_loop_start :  while(R_)   (inner API loop)        │
              │  ┌──────────────┐                                            │
              │  │ callModel(...)│  query_api_streaming_start                │
              │  └──────┬───────┘                                            │
              │   server_fallback ─► tombstones / refusal_continuation ─► continue
              │   fallback_request ─► dialog? retry_fallback ─► swap model ─► continue
              │   onStreamingFallback ─► tombstone orphans ─► continue       │
              │   throw nzH & chain has next ─► model_fallback ─► continue   │
              └──────┬──────────────────────────────────────────────────────┘
                     │ stream ended
        ┌────────────┼───────────────────────────────────────────────┐
        ▼            ▼                ▼              ▼                  ▼
  apiError==        stop_reason     isApiError    no tool_use      tool_use present
  max_output        ==tool_use      Message       (end_turn)       (hH=true)
  _tokens?          & 0 tools?         │              │                  │
   attempt<3?        │   │         return            run Stop hooks    query_tool_execution
   │  │              │   └►return  "completed"          │                  │
   │  └►max_output   │     "completed"             blockingErrors?       getRemainingResults()
   │    _tokens_     └►malformed_tool             │  turn>maxTurns?      │
   │    recovery       _use_retry                 │   ►max_turns         PostToolBatch hook
   │    (continue)     (continue)                 │  cap exceeded?       │
   ▼                                              │   ►completed         aborted? ►aborted_tools
  ──────── prompt_too_long / 413 ─────────────────│  else stop_hook      deferred? ►tool_deferred
   reactive_compact_retry | precomputed_compact_swap  _blocking         hook_stop? ►hook_stopped
        (continue)                                 ▼  (continue)         │
                                            stop_hook_prevented          ▼
                                                                   next_turn (continue)
                                                                  query_recursive_call
```

## 3. Turn / budget limits

- **maxTurns (`A`):** `Ryq` (3474) reads explicit option else `CLAUDE_CODE_MAX_TURNS`
  (positive int, else throws). Built-in agents default `maxTurns:200`. Schema
  `maxTurns:k.number().int().positive()`. Checked at 460335/460433/460574 → yields a
  `max_turns_reached` attachment and returns `{reason:"max_turns"}`.
- **Max-output-token recovery:** cap `lNO=3` (460635). Up to 3 "resume directly"
  injections, then the raw error is surfaced.
- **Task budgets** (`task-budgets-2026-03-13` beta `AK6`): when `taskBudget` set,
  `remaining = max(0, total - consumed)`, decremented per compaction, sent on the wire
  as `taskBudget:{total, remaining}`. USD budget enforced by the driver:
  `VX() >= f` → `error_max_budget_usd`.

### `result` envelope subtypes (schema 299087; dispatch 718955–719090)

| subtype | Condition |
|---|---|
| `success` | normal end; `result` = final assistant text |
| `error_max_budget_usd` | `VX() >= f` ("Reached maximum budget ($f)") |
| `error_max_structured_output_retries` | `MAX_STRUCTURED_OUTPUT_RETRIES` (default 5) exhausted |
| `error_max_turns` | `max_turns_reached` attachment seen (`O8={turnCount,maxTurns}`) |
| `error_during_execution` | last message not a clean assistant turn; includes `[ede_diagnostic]` errors |

## 4. Watchdogs & timeouts

| Concern | Identifier | Default |
|---|---|---|
| Stream idle timeout | `Wk8()` | `max(CLAUDE_STREAM_IDLE_TIMEOUT_MS, 300000)` — floor 300 s |
| Byte-stream idle watchdog | `MF5` / enable `QK7` | `CLAUDE_BYTE_STREAM_IDLE_TIMEOUT_MS`; GB-default ON; backoff `[15s,30s,60s,120s]` |
| Byte watchdog enable | `CLAUDE_ENABLE_BYTE_WATCHDOG` / `_BEDROCK` | flag-driven default ON |
| Slow first byte | `CLAUDE_SLOW_FIRST_BYTE_MS` | 30000 (warns + `tengu_api_slow_first_byte`, does not abort) |
| Client timeout | `API_TIMEOUT_MS` | `parseInt||600000`; `yOT()` = env else 120000 (remote) / 300000 |
| Non-streaming fallback | gated by `CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK` (or GB `tengu_disable_streaming_to_non_streaming_fallback`) | on stream idle/error, retry non-streaming; if partials already yielded, rethrow instead |
| Retry watchdog | `CLAUDE_CODE_RETRY_WATCHDOG` | off |

## 5. Tool-runner internals — class `LAH` (instance `NH`)

Constructed per turn `new LAH(tools, T, x, now)` (459515); recreated whenever the message set is discarded (server/refusal/model fallback).

- **`addTool(H,_)`** (455500): resolves tool def; unknown → synthetic
  `<tool_use_error>No such tool available`. Else `inputSchema.safeParse`, computes
  `isConcurrencySafe`, enqueues `"queued"`, calls `processQueue()`.
- **Concurrency:** `N0O()` (438739) = `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` or **10**.
  `canExecuteTool(H)` runs only if nothing executing, OR (`H` safe AND all in-flight
  safe). A non-concurrency-safe tool is a **barrier** (`break`) → runs alone.
- **`getRemainingResults()`** (455698): loops while `hasUnfinishedTools()`, `Promise.race`-ing
  in-flight tool promises against a progress gate to interleave progress events.
- **Abort/discard:** `discardAndAbortInFlight(H)` (455481) aborts only executing tools'
  abort controllers; returns `{aborted, completedBeforeEvent, queuedNeverStarted,
  toolUseIds}`. Discard yields a synthetic `Streaming fallback - tool execution
  discarded` error. Per-tool `interruptBehavior()` decides cancel vs block.
- **Fine-grained tool streaming:** `CLAUDE_CODE_ENABLE_FINE_GRAINED_TOOL_STREAMING`
  (601699) sets `eager_input_streaming=true` on each tool wire definition (also
  GB `tengu_fgts`; vertex/bedrock `eagerInputStreaming`).

## 6. Assistant messages, tombstones, refusal-continuations

- **Assistant messages:** streamed blocks accumulate; tool_use blocks pushed to `fH`
  and registered via `NH.addTool` (459960–962). Completed tool results yield their
  `message` and append user `tool_result` messages.
- **Tombstones:** `yield {type:"tombstone", message}` retracts an already-shown message.
  Produced on server fallback, refusal-fallback, orphan cleanup
  (`tengu_orphaned_messages_tombstoned`), model fallback. `displayOnly:!0` variants
  retract from the UI only.
- **Refusal-continuations:** `yield {type:"refusal_continuation", phase:"begin"|"end",
  salvageText, …}`. Salvaged partial text is re-prefixed onto the next assistant's first
  text block; `supersedesUuids` recorded. Telemetry `tengu_convolute_arcades_retry_outcome`.

## 7. The retry / error-recovery ladder

**API layer** (233540–233665):
1. model-not-found / permission-denied / server_error + `fallbackModel` → throw `nzH(model, fallback, reason)` immediately.
2. 429 / rate-limit → honor overage-disabled header; short retry-after (`<20000`) → sleep & continue; else cooldown `max(retryAfter, 1800000)`.
3. **529 overloaded** → after 3 (`gA3`), if `fallbackModel` → throw `nzH(…,"overloaded")` + `tengu_api_opus_fallback_triggered` (**the opus-fallback path**); else `tengu_api_custom_529_overloaded_error`. Background 529s dropped.
4. retries exhausted → non-retryable `OV(P)`.
5. context overflow → recompute `maxTokensOverride`, retry.
6. last-resort: non-retryable + `fallbackModel` → throw `nzH(…,"last_resort")`.
7. backoff: exponential, capped 300000 / 21600000; persistent 429 chunked in 30 s slices with progress events.

**Loop layer** (inner `while(R_)`): `nzH` caught at 460060 — if a next model exists in
chain `v[C+1]`: `C++`, tombstone everything, recreate `NH`, swap `mainLoopModel`, fire
`tengu_model_fallback_triggered`, yield a `system/model_fallback` notice, `continue`.
No next model → rethrow → `{reason:"model_error"}`.

**Server-side fallback** (`server-side-fallback-2026-06-01`): `Z6.type==="server_fallback"` —
server reroutes mid/pre-stream; if target outside org `availableModels` allowlist it's
**declined** (discards), else swap accepted.

```
API error
  ├─ model_not_found/perm_denied/server_error + fallbackModel ─► nzH ─┐
  ├─ 429/overage ─► honor cooldown / sleep ─► retry                   │
  ├─ 529 ×3 + fallbackModel ─► nzH("overloaded")  [opus-fallback]  ───┤
  ├─ context overflow ─► shrink max_tokens ─► retry                   │
  ├─ retryable ─► exp backoff (cap 300s / 6h) ─► retry                │
  └─ last-resort + fallbackModel ─► nzH("last_resort") ───────────────┤
                                                                      ▼
                                  inner loop catch (460060): nzH?
                                    ├─ v[C+1] exists ─► model_fallback, tombstone all, continue
                                    └─ none ─► rethrow ─► {reason:"model_error"}
  server stream reroute ─► server_fallback ─► allowlist? accept-swap : decline+tombstone ─► continue
```

## 8. Key constants

`lNO=3` (max-output recovery) · `yu6=3` rapid-refill breaker · default concurrency `10` ·
`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` default `8` · `MAX_STRUCTURED_OUTPUT_RETRIES` default `5` ·
stream idle floor `300000` · slow-first-byte `30000` · `gA3=3` (529→fallback) ·
`Aw3=1800000` (rate-limit cooldown) · `RN7=300000` & `fp8=21600000` (backoff caps).
