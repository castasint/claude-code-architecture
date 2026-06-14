# Claude Code v2.1.177 — Architecture

> A reverse-engineering study of the Claude Code CLI binary at
> `~/.local/share/claude/versions/2.1.177`.
> Derived by extracting and analyzing the embedded JavaScript module graph
> (the Bun `__BUN` segment). All identifiers in `monospace` are the actual
> minified symbol names found in the bundle; line numbers reference the
> beautified copy `raw/cli_bundle.pretty.js` in this folder.

---

## 0. How this document was produced

The shipped binary is **not** readable source — it is a Bun single-file
executable. The analysis pipeline was:

1. Parse the Mach-O header → locate the `__BUN` segment
   (`fileoff 72368128`, `filesize 150765568` ≈ 144 MB).
2. Carve the segment out (`raw/bun_segment.bin`).
3. Extract the contiguous JS module graph — one ~17 MB region tagged
   `// @bun @bytecode @bun-cjs` is the entire application
   (`raw/cli_bundle.js`); everything else in the segment is syntax-highlighter
   grammar tables (shiki/highlight.js).
4. Beautify for navigation (`raw/cli_bundle.pretty.js`, ~755k lines).
5. Map subsystems by static analysis (grep over identifiers, schemas,
   prompt strings, telemetry event names).

Build metadata embedded in the binary:

| Field | Value |
|-------|-------|
| Version | `2.1.177` |
| Build time | `2026-06-13T00:21:57Z` |
| Git SHA | `6fae7a072b111776fc95ca221caac31b7439eb25` |
| Package | `@anthropic-ai/claude-code` |
| Bundle ID | `com.anthropic.claude-code` |
| Signature | Developer ID Application: Anthropic PBC (Q6L2SF6YDW) |

---

## 1. System overview

Claude Code is a **terminal-native agent**: a React/Ink TUI driving an
agentic loop that streams from the Claude API, executes local tools under a
permission-and-sandbox layer, and is extensible through MCP servers, skills,
hooks, and plugins.

```
┌──────────────────────────────────────────────────────────────────────┐
│                         Bun single-file binary                          │
│  Mach-O (arm64) · JavaScriptCore runtime · /$bunfs virtual filesystem   │
│                                                                          │
│   ┌───────────────┐   entrypoint: src/entrypoints/cli.js                │
│   │  TUI (React + │                                                      │
│   │  Ink fork +   │◀────── render stream ───────┐                       │
│   │  Yoga)        │                             │                       │
│   └──────┬────────┘                             │                       │
│          │ user input / queued messages          │                       │
│          ▼                                       │                       │
│   ┌─────────────────────────────────────────────┴───────────────┐      │
│   │              AGENT LOOP  (async generator, while(R_))         │      │
│   │  autocompact ▸ stream API ▸ parse tool_use ▸ run tools ▸      │      │
│   │  inject results ▸ re-enter                                    │      │
│   └───┬───────────────┬───────────────┬──────────────┬───────────┘      │
│       │               │               │              │                  │
│       ▼               ▼               ▼              ▼                  │
│  ┌─────────┐   ┌────────────┐   ┌──────────┐   ┌────────────┐          │
│  │  Model  │   │   Tool     │   │ Permission│   │   Context  │          │
│  │ client  │   │  registry  │   │  + Hooks  │   │  manager   │          │
│  │ (SDK +  │   │ + scheduler│   │ + Sandbox │   │ (compaction)│         │
│  │ providers)│  └─────┬──────┘   └────┬─────┘   └────────────┘          │
│  └────┬────┘         │               │                                  │
│       │              ▼               ▼                                   │
│       │        ┌──────────┐   ┌──────────────┐                          │
│       │        │ Built-in │   │ macOS seatbelt│                          │
│       │        │  tools   │   │ / Linux bwrap │                          │
│       │        │ + MCP    │   │  + MITM proxy │                          │
│       │        └────┬─────┘   └──────────────┘                          │
│       │             │                                                    │
│  ┌────▼─────────────▼───────────────────────────────────────┐          │
│  │ Extensibility: MCP servers · Skills · Slash commands ·    │          │
│  │ Plugins/Marketplaces · Output styles · CLAUDE.md/memory   │          │
│  └──────────────────────────────────────────────────────────┘          │
│                                                                          │
│  Native addons: audio-capture · computer-use-input ·                     │
│  computer-use-swift · image-processor (sharp) · url-handler              │
└──────────────────────────────────────────────────────────────────────┘
            │                                   │
            ▼                                   ▼
   api.anthropic.com / Bedrock /        OpenTelemetry + GrowthBook
   Vertex / Foundry / Mantle
```

---

## 2. Runtime & packaging

- **Bun standalone compile.** The whole app is bundled into the `__BUN`
  Mach-O segment and mounted at a virtual root `/$bunfs/root/`. The real
  entrypoint is `file:///$bunfs/root/src/entrypoints/cli.js`. Runtime is
  Bun + a JavaScriptCore (oven-sh/webkit) fork; the binary reports
  `Bun-Version` and `WebKit-Version`.
- **`@bytecode` is Bun's, not Claude's.** The `@bytecode`/`Quick DFG
  tier-up` strings are Bun runtime/CLI text and JSC tier-up logging — there
  is no separate Claude `.jsc` cache; the payload ships as JS.
- **Five native `.node` addons** (rpath-linked), each with a thin CJS shim:

  | Addon | Purpose |
  |-------|---------|
  | `audio-capture` | Microphone capture for `/voice` (AVAudio on macOS) |
  | `computer-use-input` | Synthetic keyboard/mouse injection (computer-use) |
  | `computer-use-swift` | Swift macOS automation: windows, displays, screenshots |
  | `image-processor` | `sharp`/libvips image resize/encode (downscale screenshots) |
  | `url-handler` | Deep-link / custom URL scheme dispatch (`--handle-uri`) |

- **Auto-update model.** `versions/<semver>` holds numbered binaries; the
  launcher (`ClaudeCode.app`, an `LSUIElement` background agent) runs the
  newest.

---

## 3. The agent loop (core control flow)

The heart is a single **async generator** that drives one query and
re-enters itself via state reassignment + `continue` (outer `while(R_)`,
L459548), not literal recursion. The per-turn state object `J` carries
`{messages, toolUseContext, compactTracking, turnCount, transition:{reason}, …}`.

**One turn:**

1. **Auto-compact gate** (`query_autocompact_start`, L459444) — compact if the
   token budget is near the limit (§7).
2. **Stream the API request** (`query_api_streaming_start`, L459578) — accumulate
   `text` / `thinking` / `tool_use` blocks; capture `stop_reason` from
   `message_delta`; register each `tool_use` with the tool runner
   (`NH.addTool`).
3. **Dispatch on `stop_reason`:**
   - `tool_use` but **no valid tool block** → tombstone the message, inject
     *"The previous response failed to produce a valid tool call…"*, re-loop
     (`malformed_tool_use_retry`).
   - `max_tokens` → inject *"Output token limit hit. Resume directly… Break
     remaining work into smaller pieces."*, re-loop
     (`max_output_tokens_recovery`).
   - clean stop, no tools → run **Stop hooks**; if none block,
     `return {reason:"completed"}`.
4. **Execute tools** (`query_tool_execution_start`, L460371) — the tool runner
   yields `tool_result` user messages through an async iterator
   (`getRemainingResults`), respecting concurrency rules (§4).
5. **PostToolBatch hook**, then **drain the queued-message queue** (user input
   typed mid-turn, background-agent completions) into the next turn.
6. **Re-enter** (`query_recursive_call`, L460581): next `messages` =
   `[...input, ...assistantThisTurn, ...toolResults]`, `transition.reason =
   "next_turn"`. `max_turns` guards the recursion.

The generator yields a typed stream (`assistant`, `user`/`tool_result`,
`tombstone`, `command_lifecycle`, …) consumed by the TUI/SDK.

### Streaming (SSE)

`tb.fromSSEResponse` (L5066) parses line-oriented SSE. A field decoder
accumulates `event:`/`data:` and flushes on blank lines. The accumulator
(`Xvq`, L7317) folds the **Anthropic protocol** (`message_start`,
`content_block_delta` → `text_delta`/`input_json_delta`/`thinking_delta`/
`signature_delta`/`citations_delta`, `message_delta`, `message_stop`) **plus a
cloud-agent protocol** (`agent.*`, `session.*`, `span.*`) and a Claude-Code
`compaction_delta` for server-streamed compaction. `message_delta` also folds
in `usage` and `context_management`.

---

## 4. Tool system

### Tool shape

Every tool is built by the factory **`c9(H)`** which spreads a base defaults
object **`fQ5`** then overlays the tool's own property descriptors (preserving
getters like `get inputSchema()`):

```js
fQ5 = { isEnabled:()=>true, isConcurrencySafe:()=>false,
        isReadOnly:()=>false, isDestructive:()=>false,
        checkPermissions:(i)=>({behavior:"allow", updatedInput:i}) }
```

So tools default to **enabled, NOT concurrency-safe, NOT read-only,
allow-all** and override as needed. A full tool exposes: `name`,
`description()`/`prompt()` (model-facing), `inputSchema`/`outputSchema`
(**Zod** — vendor tag `"zod"`), `userFacingName`, rendering hooks
(`renderToolUseMessage`, `renderToolResultMessage`), `validateInput`,
`checkPermissions`/`preparePermissionMatcher`, `call(...)` (an async
generator), and `maxResultSizeChars` (Bash 30000, Grep 20000, Read ∞,
Task/Web 100000).

### Built-in tools (selected)

| Tool | Notes |
|------|-------|
| **Read** | read-only/concurrency-safe; returns `text`/`image`/`pdf`/`notebook` content blocks; images by MIME, PDFs by `%PDF` magic |
| **Write / Edit / NotebookEdit** | the file-mutating set `ZZ6`; Edit enforces match-uniqueness unless `replace_all`, applies edits sequentially, emits a `structuredPatch` + optional `gitDiff` |
| **Bash** | sandbox-wrapped (§6); read-only-ness derived from static command analysis; background/timeout folded into the Task subsystem |
| **Glob / Grep** | backed by **bundled ripgrep** (`rg --files/--glob/--type/--count`); reject NUL bytes |
| **Agent (alias Task)** | spawns subagents (§5); supports `run_in_background`, worktree `isolation`, agent teams (plan-gated) |
| **WebFetch / WebSearch** | WebFetch is deferred behind tool-search |
| **TodoWrite / ExitPlanMode / EnterPlanMode** | planning/workflow state |
| **Skill / SlashCommand / Workflow / AskUserQuestion** | extension & UX tools |
| **Task* family** | `TaskCreate/Update/List/Get/Output/Stop`; **`BashOutput`/`KillShell`/`KillBash` are aliases** of `TaskOutput`/`TaskStop` |
| **ListMcpResources / ReadMcpResource** | MCP resource access (§8) |

### Execution & concurrency

The runner queues tools and decides parallelism (`canExecuteTool` /
`processQueue` / `executeTool`):

- A queued tool runs immediately if **nothing is executing**, *or* if it is
  concurrency-safe **and every executing tool is also concurrency-safe** —
  so read-only tools (Read, Grep, Glob, read-only Bash) **fan out in
  parallel**.
- The first **non-concurrency-safe** tool serializes: the loop `break`s and
  it runs alone. Mutating tools never overlap.
- Each `call` gets an `AbortController`; results become standard
  `tool_result` blocks.

### Result format

Results are API `tool_result` content blocks
`{type:"tool_result", tool_use_id, content, is_error}` where `content` is a
string or content-block array. **Errors are wrapped in
`<tool_use_error>…</tool_use_error>`** (e.g. `InputValidationError:`,
`No such tool available:`, permission-deny messages). `stripForStorage`
strips heavy payloads (base64, file content) before transcript persistence.

---

## 5. Subagents

The **Agent** tool (canonical name `"Agent"`, alias `"Task"`) spawns
isolated subagents:

- **Fresh subagents** start with **zero context** — history seeded only with
  the `prompt` plus the agent definition's system prompt.
- **Fork subagents** (`subagent_type:"fork"`, flag-gated) inherit the
  parent's full context + prompt cache and always use the parent model.
- **Built-in types:** `general-purpose` (all tools), `Explore` (read-only,
  Haiku), `Plan` (read-only architect), `fork`.
- **Custom agents** load from `.claude/agents/*.md` via YAML frontmatter
  (`bsK`): `name`→type, `description`→whenToUse, `tools`/`disallowedTools`,
  `model` (`inherit` special), `permissionMode`, `maxTurns`, `isolation`,
  `memory`, `mcpServers`, `hooks`. Plugin agents ignore
  `permissionMode`/`hooks`/`mcpServers`.
- **Result:** only the subagent's **final assistant message** returns as the
  tool result ("not visible to the user"). Background agents return
  `{status:"async_launched", outputFile}` and notify on completion via the
  queued-message queue (`mode:"task-notification"`).
- The model is instructed to batch multiple Agent tool_uses in one message
  for parallel fan-out.

---

## 6. Model client, API & providers

### SDK & endpoints

The networking core is the vendored **Anthropic TypeScript SDK**. Primary
endpoint `https://api.anthropic.com/v1/messages` (`?beta=true` variant) plus
`/v1/messages/count_tokens`, `/v1/sessions`, `/v1/agents`, `/v1/files`, etc.
Standard headers: `anthropic-version: 2023-06-01`, `x-api-key` (or
`authorization: Bearer`), and a comma-joined `anthropic-beta`.
`ANTHROPIC_BASE_URL` overrides the host.

### Six providers

Selected by `l8()`:

```
CLAUDE_CODE_USE_BEDROCK  → bedrock
CLAUDE_CODE_USE_FOUNDRY  → foundry        (Azure AI Foundry)
CLAUDE_CODE_USE_ANTHROPIC_AWS → anthropicAws
CLAUDE_CODE_USE_MANTLE   → mantle         (Bedrock variant)
CLAUDE_CODE_USE_VERTEX   → vertex
else                     → firstParty
```

A single canonical→per-provider model-id registry (`uz`) maps each model
across providers, e.g. Opus 4.8:
`{firstParty:"claude-opus-4-8", bedrock:"us.anthropic.claude-opus-4-8",
vertex:"claude-opus-4-8", mantle:"anthropic.claude-opus-4-8", …}`.
Bedrock additionally discovers live **inference profiles**. There is also a
**gateway** provider and a **CCR proxy** path.

### Model tiers

- **Main loop** (`getMainLoopModel`): Opus `claude-opus-4-8` in opus/max mode,
  else Sonnet `claude-sonnet-4-6`.
- **Small/fast** (`getSmallFastModel`): Haiku `claude-haiku-4-5` (background
  classification, summaries); `ANTHROPIC_SMALL_FAST_MODEL` overrides.
- **Subagent / classifier / auto-mode** models each have env overrides
  (`CLAUDE_CODE_SUBAGENT_MODEL`, `CLAUDE_CODE_BG_CLASSIFIER_MODEL`, …).
- Newer **Fable 5** / **Mythos 5** families gated behind availability checks.
- Both client-side `fallbackModel` and new **server-side fallback** exist.

### Auth precedence

`ANTHROPIC_API_KEY` → `ANTHROPIC_AUTH_TOKEN` → OAuth
(`CLAUDE_CODE_OAUTH_TOKEN` / stored creds) → `apiKeyHelper` external command →
provider-managed creds. OAuth client `9d1c250a-…`, token endpoint
`platform.claude.com/v1/oauth/token`, JWT-exp-aware refresh, and a
401-triggered refresh-and-retry. Scopes include `user:inference`,
`user:sessions:claude_code`, `user:mcp_servers`.

### Prompt caching

`cache_control` breakpoints are `{type:"ephemeral"}` (optionally `ttl` +
`scope:"global"`), placed on the **stable prefixes** — system prompt,
CLAUDE.md, tool definitions. Default 5-minute TTL; 1-hour via
`ENABLE_PROMPT_CACHING_1H` or an allowlist; gated by the
`extended-cache-ttl-2025-04-11` beta, with new global-scope caching
(`prompt-caching-scope-2026-01-05`).

### Resilience

`shouldRetry` retries on `408/409/429` and any `≥500` (incl. **529
overloaded**), honoring `x-should-retry` and `retry-after(-ms)`; exponential
backoff `min(0.5·2^n, 8)s` with jitter; default `maxRetries: 2`. Usage
accounting tracks `input_tokens`, `output_tokens`,
`cache_creation_input_tokens`, `cache_read_input_tokens`, `service_tier`.

### Beta headers (registry `R25`)

`claude-code-20250219`, `oauth-2025-04-20`,
`interleaved-thinking-2025-05-14`, `context-1m-2025-08-07`,
`context-management-2025-06-27`, `structured-outputs-2025-12-15`,
`web-search-2025-03-05`, `advanced-tool-use-2025-11-20` +
`tool-search-tool-2025-10-19`, `effort-2025-11-24`,
`task-budgets-2026-03-13`, `fast-mode-2026-02-01`,
`redact-thinking-2026-02-12`, `thinking-token-count-2026-05-13`,
`mcp-servers-2025-12-04`, `files-api-2025-04-14`,
`mid-conversation-system-2026-04-07`, `server-side-fallback-2026-06-01`,
`fallback-credit-2026-06-01`, and more.

---

## 7. Context management & compaction

Compaction is **token-absolute**, computed against the model's context window:

- **Window** `Pc(model)` resolves env → `autoCompactWindow` setting →
  experiment → model default (200000) → clamped to true max.
- **Usable budget** = window − reserved output (cap 20000).
- **Threshold** = budget − 13000 (safety margin). Status `pnK` returns
  `ok` / `warn` / `compact` / `blocked` (`blocked` at budget − 3000).
- **Speculative compaction** is precomputed ahead of need.

**Summarization** (module `Fp8`) uses a strict *TEXT-ONLY, do-not-call-tools*
preamble and a 9-section structure (Primary Intent, Key Technical Concepts,
Files and Code, Errors & fixes, Problem Solving, All user messages, Pending
Tasks, Current Work, Optional Next Step). On resume it injects
*"This session is being continued from a previous conversation…"* with the
transcript path and *"Resume directly — do not acknowledge the summary."*

**Preserved across compaction** (`iYH`): a `compact_boundary` marker
(`preserved_messages` UUIDs + `pre_compact_discovered_tools`), the summary as
a synthetic `is_compact_summary` user message, recent verbatim messages, and a
**re-read of the 5 most-recently-read files** (≤50000 tokens) fresh from disk.

**Microcompact** (`YV7`) is a lighter pass that replaces old tool-result
content with `"[Old tool result content cleared]"` (keeping recent ones),
firing only if it saves ≥20000 tokens; tied to the `context-hint-2026-04-09`
beta. The server-side `context_management` beta is `context-management-2025-06-27`.

### Thinking / extended reasoning

The old keyword→fixed-budget tiers are gone. Only `ultrathink` is detected
(and becomes a prompt nudge). Depth is governed by **adaptive thinking**
(`thinking:{type:"adaptive"}` on Fable-5/Opus-4.6–4.8/Sonnet-4.6) and the
**`effort`** parameter (`low|medium|high|xhigh|max`); legacy models use
`{budget_tokens}`. **Interleaved thinking**
(`interleaved-thinking-2025-05-14`) is on by default for modern models;
**redacted thinking** is first-class (`<REDACTED>` in logs). Thinking blocks
are re-sent with signatures; signature-rejection recovery strips and retries.

### System reminders & queued messages

`<system-reminder>` blocks are produced as **attachments** (`miK` /
`getAttachments`), not baked into the system prompt — a parallel set of
delta-producers each turn (changed files, nested memory, skill/agent
listings, plan-mode, todo reminders, diagnostics, token/budget usage, …).
A **command queue** (`jf3()`, priorities `now|next|later`) lets messages typed
mid-turn — and background-agent completions — fold into the next request
rather than interrupt the in-flight turn.

---

## 8. MCP integration

Embeds the official `@modelcontextprotocol/sdk`. Protocol version sent:
`2025-11-25` (back-compat through `2024-10-07`).

- **Transports:** `stdio` (spawned child, newline-delimited JSON-RPC),
  `sse`, `http` (Streamable HTTP), `ws`, `sse-ide`/`ws-ide` (IDE), `sdk`
  (in-process), `claudeai-proxy` (claude.ai-hosted).
- **Config & scopes** (narrowest wins): enterprise/managed, local, project
  (`.mcp.json`), user, dynamic, claudeai. Project servers from `.mcp.json` are
  `pending` until approved via `enabledMcpjsonServers` /
  `enableAllProjectMcpServers`.
- **Handshake:** `initialize` (protocolVersion + capabilities) →
  `notifications/initialized`; `assertCapabilityForMethod` gates later calls;
  timeouts via `MCP_TIMEOUT` / `MCP_TOOL_TIMEOUT`; connections via
  `Promise.allSettled` with batch-size envs.
- **Namespacing:** `mcp__<server>__<tool>` (`Wm`/`Vl`), sanitized to
  `[a-zA-Z0-9_-]`; reverse-parsers tolerate `__` inside tool names. Tools are
  validated against their schema (bad ones dropped, `tengu_mcp_degraded`),
  carry `mcpInfo`, and derive read-only/destructive flags from MCP
  `annotations.*Hint`. Built-ins + MCP tools are merged and deduped (`To`).
- **Resources & prompts:** `resources/list|read` (binary `blob` → temp file),
  `prompts/list|get` (each prompt surfaced as `/mcp__<server>__<prompt>`),
  with `list_changed` refresh. Exposed to the model via the
  **ListMcpResources** / **ReadMcpResource** built-in tools.
- **Capabilities advertised:** `roots` (file://cwd) and `elicitation`
  (url/form modes, hook-integrated). **Sampling is NOT advertised** — Claude
  Code does not act as a sampling provider.
- **Remote auth:** full SDK OAuth (PRM discovery → PKCE → dynamic client
  registration → code → token/refresh), tokens stored in local config under
  `mcpOAuth[server]`. **Cross-App Access (XAA / SEP-990)** adds enterprise
  SSO via RFC 8693 token exchanges (gated by `CLAUDE_CODE_ENABLE_XAA`).
- **IDE over MCP:** lock-file discovery under `~/.claude/ide/<port>.lock`
  (`{pid, transport, authToken, workspaceFolders}`); validates cwd ∈
  workspace; tools `openFile`, `openDiff`, `getDiagnostics`,
  `executeCode`; push notifications `selection_changed`, `at_mentioned`.

---

## 9. Permissions, hooks & sandboxing

### Permissions

- **Modes:** `default`, `acceptEdits`, `bypassPermissions`, `plan` (+ internal
  `auto`, `dontAsk`). Context factory `OL()` carries the mode and three rule
  buckets (`alwaysAllowRules`, `alwaysDenyRules`, `alwaysAskRules`).
- **Decision** (`checkRuleBasedPermissions` → orchestrator `aSO`): **deny
  always wins**, then ask-rules, then the tool's own `checkPermissions`, then
  an MCP `effectiveMaxPermission` ceiling. `bypassPermissions` forces allow
  (except dangerous `rm`); `dontAsk` converts ask→deny; `auto` runs a
  classifier with an acceptEdits fast-path.
- **Rule format:** `Tool(specifier)` e.g. `Bash(npm run *)`, classified into
  `prefix` / `wildcard` (glob→regex) / `exact`. A `PermissionResult` has
  `behavior ∈ {allow, deny, ask, passthrough}` plus a tagged `decisionReason`
  (`rule`/`hook`/`classifier`/`sandboxOverride`/`mode`/…).
- **Source precedence (low→high):** `userSettings < projectSettings <
  localSettings < flagSettings < policySettings`. **Managed/enterprise policy
  always wins**; managed settings live at `/Library/Application
  Support/ClaudeCode` (macOS), `C:\Program Files\ClaudeCode` (Windows),
  `/etc/claude-code` (Linux), plus a `managed-settings.d/` drop-in dir and a
  remote-settings fetch.

### Hooks

- **~30 internal events**; the documented set: `PreToolUse`, `PostToolUse`,
  `UserPromptSubmit`, `Notification`, `Stop`, `SubagentStop`, `SessionStart`,
  `SessionEnd`, `PreCompact` (a `Stop` hook becomes `SubagentStop` inside
  subagents).
- **Five hook types:** `command`, `prompt`, `mcp_tool`, `http`, `agent`, each
  with optional `matcher` (alias-resolved alternation or regex) and an `if`
  pre-filter using permission-rule syntax.
- **Payload** is JSON on stdin: `{session_id, transcript_path, cwd,
  permission_mode, agent_id, hook_event_name, tool_name, tool_input, …}` with
  env `CLAUDE_PROJECT_DIR`, `CLAUDE_PLUGIN_ROOT`, `CLAUDE_EFFORT`.
- **Output:** legacy `decision:"approve"|"block"` or modern
  `hookSpecificOutput.permissionDecision` (`allow|deny|ask|defer`), plus
  `updatedInput` (rewrite args), `additionalContext`, `continue:false`.
  **Exit code 2 = blocking error** (stderr becomes the reason); a JSON
  `decision:"block"` blocks even on exit 0. A **PreToolUse deny overrides the
  normal permission system**.

### Sandboxing

Bash runs inside an OS sandbox forcing egress through a **localhost MITM
proxy** (domain allow/deny is proxy-enforced, not kernel-enforced):

- **macOS:** `sandbox-exec` with a generated default-deny SBPL profile
  (allowlisted `mach-lookup`/`sysctl-read`, file read/write subpaths, and
  `network-outbound` only to the local proxy unless unrestricted).
- **Linux:** `bwrap` (root read-only, per-path `--bind`, `--unshare-net`/`-pid`)
  + in-namespace `socat` forwarding to the host proxy + a seccomp filter
  blocking Unix-socket syscalls. A mandatory scan force-denies sensitive
  files (`.gitconfig`, `.bashrc`, `.mcp.json`, `.git/hooks`, …).
- FS write/read rules are derived from `Edit(...)`/`Read(...)` permission
  rules merged with `sandbox.filesystem.*`; cwd + additional dirs are
  writable; `.git/{HEAD,objects,refs,config}` force-denied.
- `dangerouslyDisableSandbox` is **ignored** unless
  `allowUnsandboxedCommands` is set, and even then forces an `ask`
  ("Run outside of the sandbox"). `autoAllowBashIfSandboxed` can skip the
  prompt for genuinely-sandboxed commands after extra safety filters.

### Bash command analysis

Commands are parsed with a bundled **tree-sitter bash** grammar, split on
compound separators, and evaluated per sub-command (**any sub-command deny →
whole command denied**). Allow-rules match an extracted **prefix** that is
**LLM-judged** (`git commit -m "x"` → `git commit`); anything resembling
**command injection** (backticks, `$()`, chained `;`/newline/`#`) returns
`command_injection_detected`, forcing manual confirmation — defeating
prefix-spoofing past an allowlist.

### Plan mode

`EnterPlanMode`/`ExitPlanMode` tools; in `plan` mode a system reminder forbids
non-read-only tools ("This supercedes any other instructions"), enforced at
the permission layer by a `plan_mode_floor`. Exit goes through an approval
dialog (`permission_exit_plan_mode_v2`); only `ExitPlanMode` (not
`AskUserQuestion`) triggers plan approval.

---

## 10. Extensibility model

**Skills are the unifying primitive** — slash commands, the `Skill` tool, and
the deprecated `commands/*.md` format all converge on `SKILL.md`.

- **Skills:** discovered from `./.claude/skills/`, `~/.claude/skills/`, and
  plugins. `SKILL.md` frontmatter: `name`, `description`, `model`,
  `allowed-tools`/`disallowed-tools`, `argument-hint`, `user-invocable`,
  `disable-model-invocation`, `effort`, `shell`, `when_to_use`, `paths`,
  `context` (`inline`|`fork`), `agent`, `hooks`. The `Skill` tool takes
  `{skill, args}`; `context:fork` skills run as a subagent. Plugin skills are
  namespaced `plugin:skill`.
- **Slash commands:** ~40 built-ins (`/help`, `/model`, `/compact`,
  `/context`, `/usage`, `/mcp`, `/memory`, `/ide`, `/login`, `/voice`, …).
  Custom `.claude/commands/*.md` is **deprecated** in favor of skills. The
  model invokes commands through the `Skill` tool;
  `disable-model-invocation`/`user-invocable` gate direction.
- **Output styles:** built-ins `Proactive`, `Explanatory`, `Learning` (the
  last injects `TODO(human)` markers); custom styles in
  `.claude/output-styles/*.md`; setting `outputStyle`.
- **CLAUDE.md / memory:** precedence managed `claudeMd` → user → project →
  `CLAUDE.local.md`, plus `.claude/rules/*.md` (path-gated). `@import` inlines
  files on demand. Auto-memory under `~/.claude/projects/<cwd>/memory/`.
- **Plugins:** `.claude-plugin/plugin.json` contributes
  `commands/agents/skills/hooks/outputStyles/themes/mcpServers/lspServers/…`.
  **Marketplaces** (`marketplace.json`) source from
  `github/git/url/npm/file/directory`; plugin IDs are `name@marketplace`;
  managed policy can restrict (`strictKnownMarketplaces`,
  `blockedMarketplaces`).

---

## 11. Observability & configuration

- **Telemetry = OpenTelemetry** (no Statsig). Master toggle
  `CLAUDE_CODE_ENABLE_TELEMETRY`; honors `DISABLE_TELEMETRY`/`DO_NOT_TRACK`;
  ~75 `OTEL_*` env vars (traces/metrics/logs endpoints, `OTEL_LOG_USER_PROMPTS`,
  `OTEL_LOG_TOOL_DETAILS`); custom headers via `otelHeadersHelper`; optional
  Datadog path.
- **Feature flags = GrowthBook** (`initializeGrowthBook`,
  `checkGate_CACHED_OR_BLOCKING`, `cdn.growthbook.io`).
- **~1,300 `tengu_*` product events** (`tengu_api_call`, `tengu_bash_command`,
  `tengu_mcp_server_connected`, `tengu_skill_tool_invocation`,
  `tengu_auto_compact`, `tengu_hook_executed`, …).
- **Config files:** `~/.claude/` (`CLAUDE_CONFIG_DIR` override),
  `.claude/settings.json`, `.claude/settings.local.json`, `.mcp.json`, and
  managed `managed-settings.json`.

## 12. TUI / rendering

The UI is **React on a custom Ink fork** with a full custom reconciler
(host elements `ink-box`, `ink-text`, `ink-virtual-text`, `ink-link`,
`ink-root`) and **vendored Yoga** flexbox (`Node.create()` /
`calculateLayout()`). The terminal layer manages ANSI modes (alt-screen,
bracketed paste, synchronized update 2026, mouse, focus) and detects
iTerm/WezTerm/Warp/ghostty/VSCode/JetBrains. The renderer double-buffers
(`frontFrame`/`backFrame`), throttles via `scheduleRender`, drives
`updateContainerSync` + `flushSyncWork`, and writes frames to `stdout`.

---

## Appendix A — Key identifiers

| Concern | Symbols |
|---------|---------|
| Agent loop | outer `while(R_)` L459548; spans `query_*`; accumulators `qH`/`JH`/`YH`/`fH`; tool runner `NH` |
| SSE | `tb.fromSSEResponse` L5066; accumulator `Xvq` L7317 |
| Compaction | window `Pc`, status `pnK`, assembler `iYH`, summary module `Fp8`, microcompact `YV7` |
| Tools | factory `c9`, defaults `fQ5`, scheduler `canExecuteTool`/`processQueue`; core set `OAH()` |
| Subagents | `Fb6` (Agent tool), `zAH`/`$KH` (general-purpose/Explore), parser `bsK` |
| Model/providers | provider switch `l8()` L102152; registry `uz`; resolvers `getMainLoopModel`/`getSmallFastModel`; betas `R25` L108780 |
| MCP | namespacing `Wm`/`Vl` L63276; tool-wrap `JV` L283635; connect L237566; caps `TP6` L268176 |
| Permissions | factory `OL` L158684; check `P0H` L483429; orchestrator `aSO` L483478; sources `Ap6` L483884 |
| Hooks | events `Uy` L62501; interpreter `Rd6` L596934; matcher `$3T` L597423 |
| Sandbox | gate `xV` L483009; macOS `hG7` L215271; Linux `XG7` L214878; bash core `pb_` L453707 |
| Skills/plugins | skill tool `K2`; plugin schema `PQ1`; marketplace schema `Nl` |

## Appendix B — Files in this folder

| File | What |
|------|------|
| `raw/claude-2.1.177.bin` | The original signed Mach-O binary (225 MB) |
| `raw/bun_segment.bin` | Extracted `__BUN` module-graph segment (144 MB) |
| `raw/cli_bundle.js` | Carved minified application bundle (~17 MB) |
| `raw/cli_bundle.pretty.js` | Beautified, line-navigable copy (~755k lines) |
| `ARCHITECTURE.md` | This document |

> **Caveats.** This is black-box static analysis of a minified, obfuscated
> bundle; symbol names are compiler-assigned and may differ between builds.
> Behavior is inferred from code/strings, not from running the binary. Treat
> specific line numbers as approximate to build `2.1.177`.
