# 07 — Communication, Transport & Process Infrastructure

All line numbers reference `../raw/cli_bundle.pretty.js`. Env-alias tables at 46339, 51800, 51828, 51856.

## 1. The message / event stream protocol

### Public SDK message union `Hn8` (299398)
Discriminated union yielded to stdout / SDK consumers; each carries `uuid` + `session_id`:

| `type` | notes |
|---|---|
| `user` | priority `["now","next","later"]`, `origin`, `is_meta`, `is_compact_summary` |
| `assistant` | `supersedes[]` (refusal fallback), `is_api_error_message` |
| `bash_command` | input-only, never emitted on stdout |
| `rate_limit_event` | five_hour / seven_day / overage utilization |
| `result` | subtypes `success` / `error_during_execution` / `error_max_turns` / `error_max_budget_usd` / `error_max_structured_output_retries`; carries cost, usage, `terminal_reason` |
| `stream_event` | wraps raw API `event` + `ttft_ms` — the partial-message channel |
| `system` | large subtype family (below) |
| `tool_progress` | elapsed seconds per tool_use_id |
| `tool_use_summary` | gated by `CLAUDE_CODE_EMIT_TOOL_USE_SUMMARIES` |
| `auth_status`, `prompt_suggestion` | UX |

**`system` subtypes:** `init` (full handshake: tools, mcp_servers, model, slash_commands,
skills, plugins, memory_paths), `compact_boundary`, `status`, `post_turn_summary`,
`task_summary`, `permission_retry`, `stop_hook_summary`, `memory_saved`, `agents_killed`,
`away_summary`, `thinking`, `api_retry`, `model_refusal_fallback`, `model_fallback`,
`file_snapshot`, `scheduled_task_fire`, `api_metrics`, `turn_duration`, `api_error`,
`local_command_output`, `hook_started/progress/response`, `plugin_install`,
`files_persisted`, `task_notification`, `task_started`, `task_updated`,
`session_state_changed` (idle/running/requires_action), `commands_changed`,
`notification`, `task_progress`, `thinking_tokens`, `memory_recall`,
`elicitation_complete`, `permission_denied`.

### Internal QueryEvent channel (wider than the public union)
`attachment` (at-mentions, IDE selections, pasted media, structured output, deferred
tool-use), `tombstone` (retract a yielded message), `command_lifecycle`
(`state:["started","completed"]` for queued slash commands), plus `conversation_reset`,
`os_notification`, `apply_flag_settings`, `set_expanded_view`, `active_goal`,
`compact_progress`, `stream_mode`, `refusal_continuation`, `transcript_mirror`.

### Emit plumbing
- **`Y2(H)`** (237184): pushes a frame into a ring buffer (cap 1000); `ni()` drains it,
  stamping fresh uuid + session_id. Side-channel for loop-generated system messages.
- **SDK serializer** activates when `sdkUrl || outputFormat==="stream-json"`.
- **RemoteIO transport** (717848): `isBridge = CLAUDE_CODE_ENVIRONMENT_KIND==="bridge"`;
  `teeStdout = CLAUDE_CODE_TEE_SDK_STDOUT`. The CCR client wraps the transport.

### The five stdout-protocol env vars
| Var | Effect |
|---|---|
| `CLAUDE_CODE_INCLUDE_PARTIAL_MESSAGES` | emits `stream_event` frames (raw API deltas) on an ephemeral channel, buffered + flushed before each `assistant` frame |
| `CLAUDE_CODE_EMIT_SESSION_STATE_EVENTS` | gates `system/session_state_changed` |
| `CLAUDE_CODE_EMIT_TOOL_USE_SUMMARIES` | enables `tool_use_summary` frames (skipped for subagents) |
| `CLAUDE_CODE_FORCE_SYNC_OUTPUT` | TUI: forces DEC-2026 synchronized output (disabled under TMUX) |
| `CLAUDE_CODE_TEE_SDK_STDOUT` | debug: tees SDK stdout to stderr (only when `isBridge && isDebug`) |

## 2. The command queue `jf3` (mid-turn messages, 236963–237169)

Singleton with priority map `{now:0, next:1, later:2}`:
- `enqueue` default `"next"`; `enqueuePendingNotification` default `"later"`.
- `dequeue` pops the lowest priority-number item.
- **`getCommandsByMaxPriority`** returns all commands with `priority <= arg` (ask for
  `"next"` → get `now`+`next`, skip `later`) — the drain selector used in the turn loop.
- Items carry `{agentId, mode, value, priority, pastedContents?}`. **Modes:** `"prompt"`
  (queued slash commands) and **`"task-notification"`** (worker-result wake signals, the
  `<task-notification>` XML user-role frames). All mutations publish an immutable frozen
  snapshot + emit a subscribe event + telemetry.

## 3. PTY host-exec & background-shell rendezvous

**Host-exec model** (`--bg-pty-host`, 605683): args `cols(200) rows(50) -- <cmd>`. The PTY
host reads `CLAUDE_PTY_HOST_EXEC="1"`, `CLAUDE_BG_PTY_AUTH`, `CLAUDE_BG_SOCKET_TOKENS_PATH`
(all deleted after read). `CLAUDE_PTY_RECORD` records framed PTY data.
`CLAUDE_PTY_HEARTBEAT_MS` (default 60000, 3 missed pings → drop client).
`CLAUDE_PTY_ORPHAN_CHECK_MS` (default 2000; if ppid changes and no clients for ~60 s, the
orphan watchdog kills the host). Spawn env scrub strips all `CLAUDE_*`/`OTEL_*` except
JOB_DIR/CONFIG_DIR/PTY_AUTH; sets `SESSION_KIND:"bg"`, `BG_BACKEND:"daemon"`.

**Rendezvous socket** (`YNO`, 457804): main process creates a Unix-domain server at
`CLAUDE_BG_RENDEZVOUS_SOCK` (NDJSON, 1 MiB line cap, 30 s heartbeats).

**Three-token auth model** (timing-safe compare):
- **`rvAuth`** (`CLAUDE_BG_RV_AUTH`) — supervisor↔worker control channel; unauthed frames dropped except `repaint`.
- **`ptyAuth`** (`CLAUDE_BG_PTY_AUTH`) — PTY data channel.
- **`claimAuth`** (`CLAUDE_BG_CLAIM_AUTH`) — authorizes claiming a pre-spawned **spare** shell.
Tokens (16 random bytes hex each) handed off via the self-deleting **socket-tokens file**
to keep them off argv/persistent env.

## 4. Remote control / bridge

**Bridge reattach** (`v2H`, 198301): `{CLAUDE_BRIDGE_REATTACH_SESSION,
CLAUDE_BRIDGE_REATTACH_SEQ, CLAUDE_BRIDGE_REATTACH_OUTBOUND_ONLY}` — read at startup then
**immediately deleted** (one-shot); `seq` resumes the event stream at an offset.
**Gating:** requires bridge enabled + OAuth + policy `allow_remote_control`
(+ `allow_remote_sessions` for mirror), with cross-process dead-token backoff (3 strikes).

**`CLAUDE_CODE_REMOTE` family:** in remote mode only `acceptEdits/plan/default/auto`
permission modes allowed; memory disabled unless `CLAUDE_CODE_REMOTE_MEMORY_DIR` set;
settings polled with ETag/304 caching + retries. `CLAUDE_REMOTE_CONTROL_SESSION_NAME_PREFIX`
→ sanitized tmux session name.

**Work queue** (the bridge dispatch model, 559125): poll
`GET /v1/environments/{env}/work/poll` → decode `workSecret` → spawn a child with
`--print --sdk-url … --input-format stream-json --output-format stream-json` → `POST
…/work/{id}/ack`. Enables horizontal worker pools.

## 5. SSE / WebSocket / session-ingress transport

- **Session-ingress base** = `SESSION_INGRESS_URL ?? ANTHROPIC_BASE_URL`. Path prefixes:
  `/v2/session_ingress/shttp/mcp/`, `/v2/session_ingress/mcp/ws/`, `/v2/ccr-sessions/`,
  `/v1/code/`.
- **WebSocket auth via FD** (`dR5`, 119059): token read from
  `/dev/fd/{CLAUDE_CODE_WEBSOCKET_AUTH_FILE_DESCRIPTOR}`, else
  `CLAUDE_SESSION_INGRESS_TOKEN_FILE`. FD handshake keeps the token off argv/env.
- **SSE port** `CLAUDE_CODE_SSE_PORT` gates IDE auto-connect; auth priority
  `SESSION_ACCESS_TOKEN > WEBSOCKET_AUTH_FILE_DESCRIPTOR > SESSION_INGRESS_TOKEN_FILE`.

## 6. CCR proxy v2 / egress gateway / BYOC

- **CCR v2 sessions** (`CLAUDE_CODE_USE_CCR_V2` / `CLAUDE_BRIDGE_USE_CCR_V2`): worker
  registers via `POST /v1/code/sessions/{id}/worker/register` → server returns
  `worker_epoch` (monotonic version for state-sync). SDK URL `/v1/code/sessions/{id}`.
- **Egress gateway** (`g$T`): enabled by `CCR_AGENT_PROXY_ENABLED /
  CCR_EGRESS_GATEWAY_ENABLED / CCR_UPSTREAM_PROXY_ENABLED`. Opens a local WS-relay proxy,
  sets `HTTPS_PROXY=127.0.0.1:{port}`, `SSL_CERT_FILE={caBundle}`, and placeholder creds
  (`AWS_ACCESS_KEY_ID/GH_TOKEN/GITHUB_TOKEN="proxy-injected"`). All egress
  tunneled/audited server-side; real creds never touch the worker.
  `CLAUDE_CODE_WEBFETCH_USE_CCR_PROXY` routes WebFetch through it.
- **Bundle seeding** (`CCR_FORCE_BUNDLE`/`CCR_ENABLE_BUNDLE`): when teleporting a repo with
  no GitHub remote, a git bundle is uploaded → `fileId` passed instead of a git URL.
- **BYOC** (`CLAUDE_CODE_ENVIRONMENT_KIND==="byoc"`, beta `ccr-byoc-2025-07-29`):
  customer-hosted compute; skips GitHub preflight, requires explicit git source.
- **CCR OAuth** (`CCR_OAUTH_TOKEN_FILE`): ephemeral session token injected into a file by
  the host. **`CCR_SPAWN_TIMESTAMP_MS`**: host-set spawn epoch for SLA telemetry.

> Design principle repeated verbatim in the code: **auth tokens never reach the shell** —
> delivered via file descriptors, in-process OAuth, or self-deleting token files.

## 7. IDE IPC — SSE/WS lock files

IDE discovery (`gP6`, 274031) scans `~/.claude/ide/` (+ `$CLAUDE_CONFIG_DIR/ide`,
`<cwd>/.claude/ide`). Each `<port>.lock` is JSON
`{workspaceFolders, pid, ideName, transport, runningInWindows, authToken}`. Port parsed
from the filename. The CLI port-probes then connects over SSE or WS using `authToken`;
stale locks pruned. `CLAUDE_CODE_SSE_PORT` lets the CLI act as the SSE server for IDE attach.

## 8. Process / transport topology

```
                ┌────────── ANTHROPIC CLOUD / CCR ──────────┐
                │ api.anthropic.com | SESSION_INGRESS_URL    │
                │ /v1/messages  /v1/code/sessions/{id}       │
                │ /v1/environments/{env}/work/poll           │
                │ /v2/session_ingress/{shttp/mcp, mcp/ws}    │
                │ egress relay WS: /v1/code/egress/gateway   │
                └───▲────────────▲──────────────▲────────────┘
         ingress    │ worker/reg │ work poll/ack │ egress proxy
         token      │ worker_    │ workSecret    │ (creds server-side)
                    │ epoch      │ →token        │
   ┌───────────┐ ┌──┴────────────┴───────────────┴──┐
   │  REMOTE   │ │            MAIN CLI PROCESS        │
   │  BRIDGE   │◄┤  agent loop → event stream →       │
   │ (web/mob/ │ │  SDK serializer (stream-json)      │
   │  desktop) │ │   public union Hn8 + internal      │
   │ REATTACH_ │ │   QueryEvents (Y2 ring buffer)     │
   │ SESSION+  │ │   command queue jf3 (now/next/later)│
   │ SEQ       │ └──┬───────────────┬────────────┬─────┘
   └─────┬─────┘    │ rendezvous    │ PTY .sock  │ SSE/WS  (~/.claude/ide/<port>.lock)
         │ SSE/WS   │ .sock rvAuth  │ ptyAuth    │
         │ (WS auth ┌▼───────────────▼───┐    ┌──▼──────────────┐
         │  via FD) │  PTY HOST           │    │ IDE / EDITOR    │
         │          │  --bg-pty-host      │    │ (VS Code,       │
         │          │  heartbeat 60s      │    │  JetBrains)     │
         │          │  orphan 2s          │    │ MCP over SSE/WS │
         │          │   spawns            │    └─────────────────┘
         │          │ ┌─ BACKGROUND ────┐ │
         │          │ │ WORKER (bg)     │ │  claimAuth → adopt
         │          │ │ SESSION_KIND=bg │ │  pre-spawned spare
         │          │ └─────────────────┘ │
         │          └─────────────────────┘
         ▼  tokens handed off via socket-tokens file {rvAuth,ptyAuth,claimAuth} (deleted after read)
```

## 9. Session lifecycle

`CLAUDE_CODE_SESSION_ID` / `CLAUDE_CODE_SESSION_KIND` (`=="bg"` flags bg workers) /
`CLAUDE_CODE_REMOTE_SESSION_ID`. Resume: `CLAUDE_CODE_RESUME_FROM_SESSION`,
`RESUME_TOKEN_THRESHOLD`, `RESUME_INTERRUPTED_TURN`. Checkpointing:
`CLAUDE_CODE_ENABLE_SDK_FILE_CHECKPOINTING` (file rewind via backup blobs, mutually
exclusive with sessionStore). Transcript mirroring rides the `transcript_mirror` frame,
peeled off stdout by the parent and batched to the SessionStore.
