# 10 — Kill-Switch & Feature-Flag Quick Reference

## Truthy/falsy parser semantics (read this first)

| Parser | True for | Notes |
|---|---|---|
| **`q_(x)`** | `1`, `true`, `yes`, `on` (case-insensitive) | Standard opt-in. **`=0`/`=false` → false (no-op).** Unknown strings → false. |
| **`P4(x)`** | `0`, `false`, `no`, `off` | Default-ON kill switch — only an explicit-false value disables. |
| **plain truthiness** | any non-empty string | Used by `DISABLE_TELEMETRY` & `DISABLE_ERROR_REPORTING` — even `=0` disables! |
| **`triBool`** | `q_`-true / `P4`-false / else unset | Three-state. |

`oH.*` is a Proxy; each property re-reads `process.env` live via `q_`.

> **The #1 gotcha:** For a `q_`-based `DISABLE_*` flag, `DISABLE_X=0` does **not** enable X
> — it leaves X in its default state (usually ON). To *enable* something default-off,
> `q_` needs `=1`/`true`. To *disable* a `P4` default-ON feature, you need `=0`/`false`.

---

## Most-wanted kill switches

| Variable | Parser | Default | Effect when activated |
|---|---|---|---|
| `DISABLE_AUTOUPDATER` (`DISABLE_UPDATES`) | q_ | autoupdate on | Disable the self-updater |
| `DISABLE_AUTO_COMPACT` | q_ | on | Disable automatic compaction |
| `DISABLE_COMPACT` | q_ | on | Disable compaction **entirely** (UI hint → `/clear`) |
| `DISABLE_TELEMETRY` | **plain** | — | Disable first-party analytics (even `=0` disables) |
| `DISABLE_ERROR_REPORTING` | **plain** | on | Disable crash/error uploads |
| `DISABLE_GROWTHBOOK` | q_ | flags on | Disable feature flags **+ Remote Control** |
| `DO_NOT_TRACK` | q_ | — | Industry-standard no-telemetry |
| `DISABLE_INTERLEAVED_THINKING` | q_ | beta on | Drop the interleaved-thinking beta header |
| `DISABLE_PROMPT_CACHING` | q_ | caching on | Disable ALL prompt caching |
| `DISABLE_PROMPT_CACHING_{OPUS,SONNET,HAIKU,FABLE,MYTHOS}` | q_ | — | Per-model cache disable |
| `DISABLE_INSTALLATION_CHECKS` | q_ | on | Skip install-integrity warnings |
| `DISABLE_BUG_COMMAND` / `DISABLE_FEEDBACK_COMMAND` | q_ | on | Disable `/bug` / `/feedback` |
| `DISABLE_COST_WARNINGS` | q_ | on | Disable cost/usage warnings |
| `DISABLE_AUTOUPDATER` migration | — | — | Also written into userSettings as `"1"` |

## ENABLE_* / USE_* that are actually default-ON (set `=0`/false to disable)

| Variable | Parser | Default | `=0`/false effect |
|---|---|---|---|
| `USE_BUILTIN_RIPGREP` | **P4** | builtin rg | Use system `rg` instead |
| `ENABLE_CLAUDEAI_MCP_SERVERS` | **P4** | on | Disable claude.ai MCP discovery |
| `ENABLE_MCP_LARGE_OUTPUT_FILES` | **P4** | on | Truncate instead of spilling large MCP output to disk |
| `CLAUDE_CODE_ENABLE_TASKS` | **P4** | on | Disable tasks |
| `MCP_CONNECTION_NONBLOCKING` | **tri** | on | Force blocking MCP connect |

## Opt-ins (default off; set `=1`)

`CLAUDE_CODE_ENABLE_TELEMETRY`, `CLAUDE_CODE_ENABLE_AUTO_MODE`, `CLAUDE_CODE_ENABLE_XAA`,
`CLAUDE_CODE_ENABLE_SDK_FILE_CHECKPOINTING`, `CLAUDE_CODE_ENABLE_FINE_GRAINED_TOOL_STREAMING`,
`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS`, `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY`,
`CLAUDE_CODE_ENABLE_BACKGROUND_PLUGIN_REFRESH`, `CLAUDE_CODE_ENABLE_PROXY_AUTH_HELPER`,
`CLAUDE_CODE_ENABLE_APPEND_SUBAGENT_PROMPT`, `CLAUDE_CODE_ENABLE_EXPERIMENTAL_ADVISOR_TOOL`,
`CLAUDE_CODE_ALWAYS_ENABLE_EFFORT`, `CLAUDE_AUTO_BACKGROUND_TASKS`,
`CLAUDE_ENABLE_BYTE_WATCHDOG`, `ENABLE_PROMPT_CACHING_1H` / `_1H_BEDROCK`,
`ENABLE_BETA_TRACING_DETAILED` (needs `BETA_TRACING_ENDPOINT`).

## `CLAUDE_CODE_DISABLE_*` family (all q_; default off → feature on)

`_1M_CONTEXT`, `_ADAPTIVE_THINKING`, `_THINKING`, `_NONSTREAMING_FALLBACK`,
`_REFUSAL_FALLBACK`, `_AUTO_MEMORY` (tri), `_CLAUDE_MDS`, `_FILE_CHECKPOINTING`,
`_TERMINAL_TITLE`, `_CRON`, `_WORKFLOWS`, `_BUNDLED_SKILLS`, `_CLAUDE_API_SKILL`,
`_CLAUDE_CODE_SKILL`, `_POLICY_SKILLS`, `_GIT_INSTRUCTIONS` (tri), `_MOUSE`, `_FAST_MODE`,
`_ALTERNATE_SCREEN`, `_VIRTUAL_SCROLL`, `_ARTIFACT`, `_ADVISOR_TOOL`, `_AGENT_VIEW`,
`_ATTACHMENTS`, `_LEGACY_MODEL_REMAP`, `_OFFICIAL_MARKETPLACE_AUTOINSTALL`,
`_FEEDBACK_SURVEY`, `_PRECOMPACT_SKIP`, `_EXPERIMENTAL_BETAS`, `_BACKGROUND_TASKS`,
`_NONESSENTIAL_TRAFFIC` (master privacy lockdown).

## SKIP_* / auth & gating bypass (q_)

`CLAUDE_CODE_SKIP_{BEDROCK,VERTEX,ANTHROPIC_AWS,MANTLE,FOUNDRY}_AUTH`,
`CLAUDE_CODE_SKIP_PLUGIN_MCP_SERVERS`, `CLAUDE_CODE_SKIP_PROMPT_HISTORY`,
`CLAUDE_CODE_IDE_SKIP_AUTO_INSTALL`, `CLAUDE_CODE_IDE_SKIP_VALID_CHECK`,
`CLAUDE_CODE_SKIP_FAST_MODE_{ORG_CHECK,NETWORK_ERRORS}`.

## Permission / sandbox bypass (CLI flags, not pure env)

| Switch | Effect |
|---|---|
| `--dangerously-skip-permissions` (mode `bypassPermissions`) | Bypass tool permission prompts |
| `--allow-dangerously-skip-permissions` | Allow the bypass flag in restricted contexts |
| `dangerouslyDisableSandbox:true` (Bash param) | Run a command outside the sandbox (still forces an `ask` unless `allowUnsandboxedCommands`) |
| `--dangerously-load-development-channels` | Load dev plugin channels |
| `CLAUDE_CODE_SAFE_MODE` / `--safe-mode` | Inverse hardening: disable plugins/skills/keybindings/agent-edit |

## Numeric tuning knobs

| Variable | Default |
|---|---|
| `CLAUDE_CODE_MAX_RETRIES` | 10 |
| `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` | 10 |
| `CLAUDE_CODE_MAX_TURNS` | unlimited |
| `MAX_THINKING_TOKENS` | model default (`>0` also force-enables thinking) |
| `MAX_MCP_OUTPUT_TOKENS` | 25000 |
| `MAX_STRUCTURED_OUTPUT_RETRIES` | 5 |
| `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` | 8 |
| `CLAUDE_ASYNC_AGENT_STALL_TIMEOUT_MS` | 600000 |
| `CLAUDE_SUBAGENT_BG_SHELL_MAX_MS` | 3600000 |
| `CLAUDE_STREAM_IDLE_TIMEOUT_MS` | 300000 (floor) |
| `CLAUDE_SLOW_FIRST_BYTE_MS` | 30000 |
| `API_TIMEOUT_MS` | 600000 (client) / 120000 (remote) / 300000 |
| `MCP_TIMEOUT` / `MCP_TOOL_TIMEOUT` | 30000 / 1e8 |

## Dead / counterintuitive switches (gotchas)

- **`USE_API_CONTEXT_MANAGEMENT` is dead** — compiled `q_(env) && !1` → always false.
- **`FORCE_AUTOUPDATE_PLUGINS` is inverted** — in `jXH()` it *suppresses* plugin autoupdate.
- **`MCP_TOOL_TIMEOUT` default ≈ infinite** (1e8 ms) — no real per-tool timeout unless set.
- **`ENABLE_TOOL_SEARCH` is not boolean** — takes `auto:N` (0–100); `0`→tst-forced, `100`→standard.
- **`DISABLE_NON_ESSENTIAL_MODEL_CALLS` / `ENABLE_BACKGROUND_TASKS` don't exist** under
  those names — use `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` and
  `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` (background tasks are ON by default).

## Recipes

**Maximum privacy / air-gapped-ish:**
```
DISABLE_TELEMETRY=1 DO_NOT_TRACK=1 DISABLE_ERROR_REPORTING=1 DISABLE_GROWTHBOOK=1 \
CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1 DISABLE_AUTOUPDATER=1
```
(Note: `DISABLE_GROWTHBOOK` also disables Remote Control.)

**Deterministic / reproducible runs:**
```
CLAUDE_CODE_MAX_TURNS=N DISABLE_AUTO_COMPACT=1 CLAUDE_CODE_DISABLE_THINKING=1 \
CLAUDE_CODE_DISABLE_FAST_MODE=1 DISABLE_PROMPT_CACHING=1
```

**Locked-down enterprise (managed-settings.json, policy-only):**
`disableBypassPermissionsMode:"disable"`, `allowManagedHooksOnly`,
`allowManagedMcpServersOnly`, `allowManagedPermissionRulesOnly`, `strictKnownMarketplaces`,
`requiredMinimumVersion`, `permissions.deny:[...]`, `sandbox.failIfUnavailable`.
