# 09 — The Complete Environment Variable Reference

~648 environment variables are read by this build (extracted from `process.env.X` /
`env["X"]` access patterns). This file annotates them by cluster. Boolean parsers:

- **`q_(x)`** — true only for `1/true/yes/on` (the standard opt-in parser). Unknown values, `0`, `false` → false.
- **`P4(x)`** — true only for `0/false/no/off` (the default-ON kill-switch parser).
- **`BH.bool()`/`oH.*`** — proxy over `q_`. **`BH.triBool()`** — `q_`-true / `P4`-false / else unset.
- **`BH.int()`** — `parseInt(,10)`, NaN→undefined, optional clamp.

> ⚠ Two `DISABLE_*` vars use **plain JS truthiness**, not `q_`: `DISABLE_TELEMETRY` and
> `DISABLE_ERROR_REPORTING`. For those, even `=0` / `=false` disables the feature. Every
> other `DISABLE_*` uses `q_` (so `=0` is a no-op). See [10](10-kill-switches.md).

---

## A. `CLAUDE_CODE_*` — Models, context, thinking

| Variable | Type | Default | Purpose |
|---|---|---|---|
| `CLAUDE_CODE_DISABLE_1M_CONTEXT` | bool | off | Set → disable the 1M-token context window |
| `CLAUDE_CODE_DISABLE_LEGACY_MODEL_REMAP` | bool | off | Set → pass legacy model aliases through verbatim |
| `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY` | bool | off | Discover models from a configured gateway |
| `CLAUDE_CODE_HOST_PLATFORM` | enum | `process.platform` | Override OS (`win32/darwin/linux`) for gating |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | int | model-dep (opus-4-8: 64000, cap 128000) | Cap output tokens/request |
| `CLAUDE_CODE_MAX_CONTEXT_TOKENS` | int | model-dep | Override max context (only with `DISABLE_COMPACT`) |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | int | settings | Token threshold for auto-compaction (clamp 100k–1M) |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | float | — | Override compaction trigger % |
| `CLAUDE_CODE_COLD_COMPACT` | bool | off | Cold-start compaction path |
| `CLAUDE_CODE_BLOCKING_LIMIT_OVERRIDE` | int | — | Override the blocking/compaction limit |
| `CLAUDE_CODE_DISABLE_PRECOMPACT_SKIP` | bool | off (skip on) | Set → force full transcript parse (no >5 MB skip) |
| `CLAUDE_CODE_DISABLE_THINKING` | bool | off | Set → disable extended thinking |
| `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING` | bool | off | Set → disable adaptive thinking |
| `CLAUDE_CODE_EFFORT_LEVEL` | enum | model-default | `low/medium/high/xhigh/max` |
| `CLAUDE_CODE_ALWAYS_ENABLE_EFFORT` | bool | off | Force effort feature on |
| `CLAUDE_CODE_FORCE_MID_CONVERSATION_SYSTEM` | bool | off | Force mid-conversation system injection |
| `CLAUDE_CODE_CLASSIFIER_SUMMARY` | bool | off | Classifier-based compaction summary |
| `CLAUDE_AFTER_LAST_COMPACT` | bool | — | Memory fetch adds `after_last_compact=true` |

## B. `CLAUDE_CODE_*` — Sandbox, permissions, filesystem, shell

| Variable | Type | Default | Purpose |
|---|---|---|---|
| `CLAUDE_CODE_SANDBOXED` | bool | false | Mark process sandboxed |
| `CLAUDE_CODE_SAFE_MODE` | bool | false | Disable all customizations (CLAUDE.md, skills, plugins, hooks, MCP, themes, custom commands) |
| `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` | bool | auto | Force all subprocesses to `default` perm mode + scrub secret env |
| `CLAUDE_CODE_ADDITIONAL_PROTECTION` | bool | off | Adds `x-anthropic-additional-protection` header (server-side) |
| `CLAUDE_CODE_DONT_INHERIT_ENV` | bool | inherit | Child shells start with stripped env |
| `CLAUDE_CODE_GLOB_HIDDEN` | bool(P4) | on | `=0` → exclude hidden files in Glob |
| `CLAUDE_CODE_GLOB_NO_IGNORE` | bool(P4) | on | `=0` → respect `.gitignore` in Glob |
| `CLAUDE_CODE_GLOB_TIMEOUT_SECONDS` | int | 20s WSL / 60s | Glob/ripgrep timeout |
| `CLAUDE_CODE_FILE_READ_MAX_OUTPUT_TOKENS` | int | 25000 | Read tool per-file token cap |
| `CLAUDE_CODE_GIT_BASH_PATH` | path | auto | Windows Git-Bash path |
| `CLAUDE_CODE_SHELL` | string | system | Override bash-tool shell (bash/zsh) |
| `CLAUDE_CODE_SHELL_PREFIX` | string | — | Prefix wrapper for all shell commands |
| `CLAUDE_CODE_USE_POWERSHELL_TOOL` | bool | auto(Win) | Force-enable PowerShell tool |
| `CLAUDE_CODE_POWERSHELL_RESPECT_EXECUTION_POLICY` | bool | false | Remove `-ExecutionPolicy Bypass` |
| `CLAUDE_CODE_PWSH_PARSE_TIMEOUT_MS` | int | 5000 | PowerShell parse timeout |
| `CLAUDE_CODE_PERFORCE_MODE` | bool | false | Treat workspace as Perforce |
| `CLAUDE_CODE_SCRIPT_CAPS` | JSON | — | Numeric script capability limits |
| `CLAUDE_CODE_BASH_SANDBOX_SHOW_INDICATOR` | bool | off | Show `[Sandboxed Bash]` indicator |

## C. `CLAUDE_CODE_*` — Agents, tasks, plan, loop, coordination

| Variable | Type | Default | Purpose |
|---|---|---|---|
| `CLAUDE_CODE_SUBAGENT_MODEL` | string | inherit | Model for subagents (`inherit` or id) |
| `CLAUDE_CODE_FORK_SUBAGENT` | enum | gb_rollout | Fork subagents (`env`/`disabled`/gb) |
| `CLAUDE_CODE_ENABLE_APPEND_SUBAGENT_PROMPT` | bool | off | Append `appendSubagentSystemPrompt` |
| `CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS` | bool | off | SDK: no built-in agents |
| `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` | bool | off | Enable agent teams (+ `tengu_amber_flint`) |
| `CLAUDE_CODE_COORDINATOR_MODE` | bool | off | Coordinator role for multi-process |
| `CLAUDE_CODE_PLAN_V2_AGENT_COUNT` | int | 1 (3 max/ent) | Plan-v2 parallel agents (1–10) |
| `CLAUDE_CODE_PLAN_V2_EXPLORE_AGENT_COUNT` | int | 3 | Plan-v2 explore agents (1–10) |
| `CLAUDE_CODE_ENABLE_TASKS` | bool(P4) | on | `=0` → disable tasks |
| `CLAUDE_CODE_DISABLE_WORKFLOWS` / `CLAUDE_CODE_WORKFLOWS` | bool | on | Workflows feature |
| `CLAUDE_CODE_DISABLE_CRON` | bool | off | Disable scheduled/cron agents |
| `CLAUDE_CODE_PROACTIVE` | bool | off | Proactive/autonomous mode |
| `CLAUDE_CODE_ENABLE_AUTO_MODE` | bool | off | Autonomous auto mode |
| `CLAUDE_CODE_ENABLE_AWAY_SUMMARY` | bool | flag | Summary while user away/idle |
| `CLAUDE_CODE_INVESTIGATE_FIRST` | enum | off | `additive/compact/off` reasoning slate |
| `CLAUDE_CODE_LOOP_KEEPALIVE` / `_LOOP_PERSISTENT` | bool | flag | Loop keepalive / persistent mode |
| `CLAUDE_CODE_TASK_LIST_ID` | string | chain | Task-list identifier |
| `CLAUDE_CODE_SUPERVISED` | bool | off | Exit on any unhandled error |
| `CLAUDE_CODE_RETRY_WATCHDOG` | bool | off | Retry watchdog for 429s |
| `CLAUDE_CODE_IDLE_THRESHOLD_MINUTES` | int | 75 | Idle notification threshold |
| `CLAUDE_CODE_IDLE_TOKEN_THRESHOLD` | int | 100000 | Idle token threshold |
| `CLAUDE_CODE_EXIT_AFTER_STOP_DELAY` | int(ms) | — | Auto-exit after idle |
| `CLAUDE_CODE_EXIT_AFTER_FIRST_RENDER` | bool | off | Exit after first render (CI) |
| `CLAUDE_AUTO_BACKGROUND_TASKS` | bool | off | Auto-background long tasks (120000ms) |
| `CLAUDE_ASYNC_AGENT_STALL_TIMEOUT_MS` | int | 600000 | Async-agent stall watchdog |
| `CLAUDE_SUBAGENT_BG_SHELL_MAX_MS` | int | 3600000 | BG shell cap in subagents |
| `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` | int | 8 | Max consecutive Stop-hook blocks |

## D. `CLAUDE_CODE_*` — Networking, retries, streaming, proxy/TLS

| Variable | Type | Default | Purpose |
|---|---|---|---|
| `CLAUDE_CODE_API_BASE_URL` | url | api.anthropic.com | Override API endpoint |
| `CLAUDE_CODE_MAX_RETRIES` | int | 10 | Max API retries |
| `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` | int | 10 | Max concurrent tool executions |
| `CLAUDE_CODE_MAX_TURNS` | int | — | Max conversation turns |
| `CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK` | bool | off | Disable non-streaming fallback |
| `CLAUDE_CODE_ENABLE_FINE_GRAINED_TOOL_STREAMING` | bool | off | Fine-grained tool streaming |
| `CLAUDE_CODE_EXTRA_BODY` | JSON | `{}` | Extra API request body fields |
| `CLAUDE_CODE_EXTRA_METADATA` | JSON | `{}` | Extra telemetry metadata |
| `CLAUDE_CODE_ATTRIBUTION_HEADER` | string | default | Custom attribution header |
| `CLAUDE_CODE_CERT_STORE` | enum | system | CA store (`bundled`/`system` csv) |
| `CLAUDE_CODE_CLIENT_CERT` / `_CLIENT_KEY` / `_CLIENT_KEY_PASSPHRASE` | path/str | — | mTLS client cert/key |
| `CLAUDE_CODE_ENABLE_PROXY_AUTH_HELPER` | bool | off | Proxy credential helper |
| `CLAUDE_CODE_PROXY_AUTH_HELPER_TTL_MS` | int | 300000 | Proxy auth-helper cache TTL |
| `CLAUDE_CODE_PROXY_RESOLVES_HOSTS` | bool | off | DNS resolution at the proxy |
| `CLAUDE_CODE_SIMULATE_PROXY_USAGE` | bool | off | Strip proxy beta headers (test) |
| `CLAUDE_CODE_BYTE_STREAM_IDLE_TIMEOUT_MS` | int | →`STREAM_IDLE` | Byte-stream idle timeout |
| `CLAUDE_STREAM_IDLE_TIMEOUT_MS` | int | 300000 (floor) | Stream idle timeout |
| `CLAUDE_SLOW_FIRST_BYTE_MS` | int | 30000 | Slow-first-byte warning |
| `CLAUDE_ENABLE_BYTE_WATCHDOG` / `_BEDROCK` | bool | flag | Byte-stream watchdog |

## E. `CLAUDE_CODE_*` / `CLAUDE_*` — Auth, identity, host

| Variable | Type | Purpose |
|---|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | string | Direct OAuth access token |
| `CLAUDE_CODE_OAUTH_REFRESH_TOKEN` / `_OAUTH_CLIENT_ID` / `_OAUTH_SCOPES` | string | OAuth refresh flow (scopes default `user:inference`) |
| `CLAUDE_CODE_OAUTH_TOKEN_FILE_DESCRIPTOR` | FD | Read token from FD |
| `CLAUDE_CODE_API_KEY_FILE_DESCRIPTOR` | FD | Read API key from FD |
| `CLAUDE_CODE_API_KEY_HELPER_TTL_MS` | int | Helper key cache TTL |
| `CLAUDE_CODE_CUSTOM_OAUTH_URL` | url | Custom OAuth endpoint |
| `CLAUDE_CODE_HOST_AUTH_ENV_VAR` / `_HOST_AUTH_REFRESH_TIMEOUT_MS` | string/int | Host-provided auth |
| `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST` | bool | Disable native auth; host provides |
| `CLAUDE_CODE_SDK_HAS_HOST_AUTH_REFRESH` / `_SDK_HAS_OAUTH_REFRESH` | bool | SDK refresh capabilities |
| `CLAUDE_CODE_ENABLE_XAA` | bool | Cross-account-auth (XAA) OIDC for MCP |
| `CLAUDE_CODE_ACCOUNT_UUID` / `_ACCOUNT_TAGGED_ID` / `_ORGANIZATION_UUID` / `_USER_EMAIL` / `_SUBSCRIPTION_TYPE` / `_RATE_LIMIT_TIER` / `_SESSION_ACCESS_TOKEN` | string | Identity for OAuth/telemetry |
| `CLAUDE_CODE_SKIP_{BEDROCK,VERTEX,ANTHROPIC_AWS,FOUNDRY,MANTLE}_AUTH` | bool | Skip provider auth setup |
| `CLAUDE_CODE_SKIP_FAST_MODE_{ORG_CHECK,NETWORK_ERRORS}` | bool | Fast-mode gating bypass |
| `CLAUDE_TRUSTED_DEVICE_TOKEN` | string | Trusted-device token for MFA |
| `ANTHROPIC_API_KEY` | string | Static API key (top of precedence) |
| `ANTHROPIC_AUTH_TOKEN` | string | Bearer token |
| `ANTHROPIC_IDENTITY_TOKEN` / `_IDENTITY_TOKEN_FILE` | string/path | Workload-identity/federation token |
| `ANTHROPIC_ORGANIZATION_ID` / `_WORKSPACE_ID` / `_SERVICE_ACCOUNT_ID` / `_FEDERATION_RULE_ID` | string | Scoping / federation |
| `ANTHROPIC_PROFILE` / `_SCOPE` | string | OAuth profile / scopes |

## F. `ANTHROPIC_*` — Models & endpoints

| Variable | Purpose |
|---|---|
| `ANTHROPIC_MODEL` | Primary-model override (`env ?? settings.model`) |
| `ANTHROPIC_SMALL_FAST_MODEL` / `_AWS_REGION` | Small/fast (Haiku-class) model + Bedrock region |
| `ANTHROPIC_DEFAULT_{OPUS,SONNET,HAIKU,FABLE}_MODEL` (+ `_NAME`/`_DESCRIPTION`/`_SUPPORTED_CAPABILITIES`) | Per-tier model slot override + picker metadata |
| `ANTHROPIC_CUSTOM_MODEL_OPTION` (+ `_NAME`/`_DESCRIPTION`/`_SUPPORTED_CAPABILITIES`) | Register an arbitrary model as a picker option |
| `ANTHROPIC_BASE_URL` | First-party API base URL |
| `ANTHROPIC_{AWS,BEDROCK,VERTEX,FOUNDRY}_BASE_URL`, `ANTHROPIC_BEDROCK_MANTLE_BASE_URL` | Per-provider endpoints |
| `ANTHROPIC_BEDROCK_SERVICE_TIER` | Bedrock `X-Amzn-Bedrock-Service-Tier` |
| `ANTHROPIC_VERTEX_PROJECT_ID` | GCP project for Vertex |
| `ANTHROPIC_FOUNDRY_RESOURCE` / `_FOUNDRY_API_KEY` / `_FOUNDRY_AUTH_TOKEN` | Azure Foundry |
| `ANTHROPIC_AWS_API_KEY` / `_AWS_WORKSPACE_ID` | anthropicAws provider |
| `ANTHROPIC_ENVIRONMENT_ID` / `_ENVIRONMENT_KEY` | Managed-environment binding |
| `ANTHROPIC_UNIX_SOCKET` | Route API over a Unix socket |
| `ANTHROPIC_BETAS` | Beta flags appended to `anthropic-beta` |
| `ANTHROPIC_CUSTOM_HEADERS` | Extra HTTP headers (newline `Name: value`) |
| `ANTHROPIC_LOG` | SDK log level (default `warn`) |
| `ANTHROPIC_CONFIG_DIR` | SDK credential/config dir |

## G. Provider credential vars (consumed by bundled SDKs)

**AWS** (Bedrock/anthropicAws/mantle SigV4): `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`,
`AWS_SESSION_TOKEN`, `AWS_REGION`, `AWS_DEFAULT_REGION`, `AWS_PROFILE` (set → skips
`fromEnv`), `AWS_BEARER_TOKEN_BEDROCK` (Bearer, bypasses SigV4), `AWS_CONFIG_FILE`,
`AWS_SHARED_CREDENTIALS_FILE`, `AWS_CONTAINER_CREDENTIALS_{RELATIVE,FULL}_URI`,
`AWS_EC2_METADATA_DISABLED`, `AWS_CA_BUNDLE`, `AWS_LOGIN_CACHE_DIRECTORY`,
`AWS_EXECUTION_ENV` (ECS detect), `AWS_LAMBDA_FUNCTION_NAME` (Lambda detect).
Chain order: env → SSO → ini → process → tokenFile(IRSA) → container/IMDS.

**GCP Vertex** (`google-auth-library`/`gcp-metadata`): `GOOGLE_APPLICATION_CREDENTIALS`,
`GCLOUD_PROJECT` → `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_QUOTA_PROJECT`
(→`x-goog-user-project`), `CLOUD_ML_REGION` (→us-east5), per-model
`VERTEX_REGION_CLAUDE_4_8_OPUS` / `_4_5_SONNET` / `_3_5_HAIKU` (versioned), GCE metadata
`GCE_METADATA_HOST`/`_IP`, `METADATA_SERVER_DETECTION`, `DETECT_GCP_RETRIES`, gRPC
`GRPC_*` (roots/ciphers/verbosity/trace/resolver/outlier-detection).

**Azure Foundry** (`@azure/identity`): `AZURE_TENANT_ID`, `AZURE_CLIENT_ID`,
`AZURE_CLIENT_SECRET` (ClientSecret flow), `AZURE_CLIENT_CERTIFICATE_PATH`/`_PASSWORD`
(ClientCert), `AZURE_USERNAME`/`AZURE_PASSWORD` (ROPC), `AZURE_FEDERATED_TOKEN_FILE`
(Workload), `AZURE_AUTHORITY_HOST`, `AZURE_ADDITIONALLY_ALLOWED_TENANTS`,
`AZURE_TOKEN_CREDENTIALS` (`prod`/`dev` chain selection), `AZURE_REGIONAL_AUTHORITY_NAME`,
`AZURE_POD_IDENTITY_AUTHORITY_HOST`. See [04](04-model-client-and-providers.md) for the
selection diagram.

## H. Background / PTY / bridge / remote infra (`CLAUDE_*`)

| Variable | Purpose |
|---|---|
| `CLAUDE_BG_BACKEND` | BG transport backend (e.g. `daemon`) |
| `CLAUDE_BG_RENDEZVOUS_SOCK` | Unix control socket path |
| `CLAUDE_BG_RV_AUTH` / `_PTY_AUTH` / `_CLAIM_AUTH` | 16-byte hex auth tokens (control/data/claim) |
| `CLAUDE_BG_SOCKET_TOKENS_PATH` | Self-deleting file holding the 3 tokens |
| `CLAUDE_BG_ISOLATION` | `worktree` for bg jobs |
| `CLAUDE_BG_SOURCE` | `shell`/`spare`/`adopted` |
| `CLAUDE_BG_STARTUP_WEDGE_MS` | BG startup delay (default 45000) |
| `CLAUDE_BG_AUTH_SNAPSHOT_PATH` | Serialized auth snapshot for bg workers |
| `CLAUDE_BG_SESSION_PERMISSION_RULES` | JSON permission rules for bg session |
| `CLAUDE_BG_MEMORY_TOGGLED_OFF` / `_TCC_DISCLAIMED` | BG memory / macOS TCC disclaim flags |
| `CLAUDE_JOB_DIR` | BG job state/logs dir |
| `CLAUDE_PTY_HOST_EXEC` | PTY host exec-mode marker |
| `CLAUDE_PTY_HEARTBEAT_MS` | PTY heartbeat (default 60000) |
| `CLAUDE_PTY_ORPHAN_CHECK_MS` | PTY orphan-check interval (default 2000) |
| `CLAUDE_PTY_RECORD` | Record PTY I/O |
| `CLAUDE_BRIDGE_REATTACH_SESSION` / `_SEQ` / `_OUTBOUND_ONLY` | Bridge reattach (one-shot) |
| `CLAUDE_BRIDGE_USE_CCR_V2` | CCR v2 bridge protocol |
| `CLAUDE_CODE_REMOTE` / `_REMOTE_ENVIRONMENT_TYPE` / `_REMOTE_SESSION_ID` | Remote/CCR mode |
| `CLAUDE_CODE_REMOTE_MEMORY_DIR` / `_REMOTE_SEND_KEEPALIVES` | Remote memory / keepalives |
| `CLAUDE_REMOTE_CONTROL_SESSION_NAME_PREFIX` | Remote tmux session prefix |
| `CLAUDE_CODE_SSE_PORT` | IDE SSE port |
| `CLAUDE_CODE_WEBSOCKET_AUTH_FILE_DESCRIPTOR` | WS auth token FD |
| `SESSION_INGRESS_URL` / `CLAUDE_SESSION_INGRESS_TOKEN_FILE` | Session-ingress base/token |
| `CLAUDE_CODE_WORKER_EPOCH` | Stale-session detection epoch |
| `CCR_*` (`AGENT_PROXY_ENABLED`, `EGRESS_GATEWAY_ENABLED`, `UPSTREAM_PROXY_ENABLED`, `ENABLE_BUNDLE`, `FORCE_BUNDLE`, `OAUTH_TOKEN_FILE`, `SPAWN_TIMESTAMP_MS`) | CCR proxy/gateway/bundle/auth |

## I. Memory / cowork / config / logging (`CLAUDE_*` / `ANTHROPIC_*`)

| Variable | Purpose |
|---|---|
| `CLAUDE_CONFIG_DIR` | Config/state dir (default `~/.claude`) |
| `CLAUDE_SECURESTORAGE_CONFIG_DIR` | Separate secret-storage dir |
| `CLAUDE_ENV_FILE` | File of extra env vars to load |
| `CLAUDE_TMPDIR` / `CLAUDE_CODE_TMPDIR` | Temp dir |
| `CLAUDE_COWORK_MEMORY_GUIDELINES` / `_EXTRA_GUIDELINES` / `_INDEX_CONTENT` / `_PATH_OVERRIDE` | Cowork memory prompt/index/path |
| `CLAUDE_MEMORY_STORES` | JSON team/user memory mounts |
| `CLAUDE_CODE_REMOTE_MEMORY_DIR` | Remote agent memory dir |
| `CLAUDE_IMPORT_CONVERSATIONS` | Enable `/import-conversations` |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` / `_DISABLE_CLAUDE_MDS` / `_ADDITIONAL_DIRECTORIES_CLAUDE_MD` / `_DISABLE_GIT_INSTRUCTIONS` | Memory/CLAUDE.md/git-instructions toggles |
| `CLAUDE_LOCAL_OAUTH_API_BASE` / `_APPS_BASE` / `_CONSOLE_BASE` | Local OAuth dev servers |
| `CLAUDE_CODE_SESSION_LOG` / `_SESSION_ID` / `_SESSION_NAME` / `_SESSION_KIND` | Session logging/identity (`bg`/`daemon`/...) |
| `CLAUDE_CODE_DEBUG_LOGS_DIR` / `_DEBUG_LOG_LEVEL` / `_DIAGNOSTICS_FILE` / `_FRAME_TIMING_LOG` / `_COMMIT_LOG` / `_PERFETTO_TRACE` | Debug/perf logging |
| `CLAUDE_CODE_PROFILE_STARTUP` / `_SLOW_OPERATION_THRESHOLD_MS` / `_STALL_TIMEOUT_MS_FOR_TESTING` | Profiling/perf |

## J. UI / TUI / voice (`CLAUDE_CODE_*`)

| Variable | Purpose |
|---|---|
| `CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN` / `_ALT_SCREEN_FULL_REPAINT` / `_DISABLE_AGENT_VIEW` / `_DISABLE_ATTACHMENTS` | TUI rendering toggles |
| `CLAUDE_CODE_FORCE_SYNC_OUTPUT` / `_NATIVE_CURSOR` / `_DECSTBM` | Output/cursor/scroll-region |
| `CLAUDE_CODE_SCROLL_SPEED` / `_SYNTAX_HIGHLIGHT` / `_QUESTION_PREVIEW_FORMAT` | Scroll / highlight theme / question preview (`markdown`/`html`) |
| `CLAUDE_CODE_TMUX_PREFIX` / `_TMUX_PREFIX_CONFLICTS` / `_TMUX_SESSION` / `_TMUX_TRUECOLOR` | tmux integration |
| `CLAUDE_CODE_TEAM_ONBOARDING` / `_TUI_JUST_SWITCHED` | Onboarding / mode-switch render |
| `CLAUDE_CODE_VOICE_FORWARD_INTERIMS_TYPED` | Forward interim voice transcripts |
| `CLAUDE_CODE_INCLUDE_PARTIAL_MESSAGES` / `_EMIT_SESSION_STATE_EVENTS` / `_EMIT_TOOL_USE_SUMMARIES` / `_TEE_SDK_STDOUT` | SDK stdout protocol (see [07](07-communication-and-transport.md)) |
| `CLAUDE_CODE_VERIFY_PROMPT` | Response-verification flow |
| `CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION` | AI prompt suggestions |

## K. Plugins / skills / marketplace (`CLAUDE_CODE_*`)

| Variable | Purpose |
|---|---|
| `CLAUDE_CODE_PLUGIN_CACHE_DIR` / `_PLUGIN_SEED_DIR` | Plugin cache / seed dirs |
| `CLAUDE_CODE_PLUGIN_GIT_TIMEOUT_MS` / `_PLUGIN_PREFER_HTTPS` / `_PLUGIN_USE_ZIP_CACHE` / `_PLUGIN_KEEP_MARKETPLACE_ON_FAILURE` | Plugin fetch behavior |
| `CLAUDE_CODE_SYNC_PLUGINS` / `_SYNC_SKILLS` (+ `_INSTALL_TIMEOUT_MS` / `_MCP_TIMEOUT_MS`) | Background plugin/skill sync |
| `CLAUDE_CODE_ENABLE_BACKGROUND_PLUGIN_REFRESH` | BG plugin refresh |
| `CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL` | Disable official marketplace autoinstall |
| `CLAUDE_CODE_DISABLE_{CLAUDE_API,CLAUDE_CODE,POLICY}_SKILL(S)` | Disable specific built-in skills |
| `CLAUDE_CODE_USE_COWORK_PLUGINS` | Use `cowork_settings.json` |
| `CLAUDE_CODE_MCP_ALLOWLIST_ENV` | Pass allowlisted env to MCP stdio servers |

## L. Modes / entrypoint / misc (`CLAUDE_CODE_*`)

| Variable | Purpose |
|---|---|
| `CLAUDE_CODE_ENTRYPOINT` | `cli`/`sdk-cli`/`sdk-ts`/`sdk-py`/`claude-vscode`/`claude-code-github-action`/`local-agent`/`remote*`/… |
| `CLAUDE_CODE_ACTION` | GitHub Action mode |
| `CLAUDE_CODE_ENVIRONMENT_KIND` | `byoc`/`anthropic_cloud`/`bridge` |
| `CLAUDE_CODE_CONTAINER_ID` / `_ENVIRONMENT_RUNNER_VERSION` / `_WORKSPACE_HOST_PATHS` / `_HOST_PLATFORM` | Env metadata |
| `CLAUDE_CODE_SIMPLE` / `_SIMPLE_SYSTEM_PROMPT` | Minimal mode (`--bare`) |
| `CLAUDE_CODE_NEW_INIT` | New `/init` with skills/hooks |
| `CLAUDE_CODE_SKIP_PROMPT_HISTORY` | Disable prompt-history tracking |
| `CLAUDE_CODE_BASE_REF` / `_BASE_REFS` | Git base ref(s) for diff |
| `CLAUDE_CODE_REPO_CHECKOUTS` | JSON map of repo checkout paths |
| `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` / `_DISABLE_FAST_MODE` | Beta/fast-mode toggles |
| `CLAUDE_CODE_IDE_HOST_OVERRIDE` / `_IDE_SKIP_AUTO_INSTALL` / `_IDE_SKIP_VALID_CHECK` | IDE integration |
| `CLAUDE_CODE_RESUME_FROM_SESSION` / `_RESUME_INTERRUPTED_TURN` / `_RESUME_PROMPT` / `_RESUME_THRESHOLD_MINUTES` (70) / `_RESUME_TOKEN_THRESHOLD` (100000) | Resume |
| `CLAUDE_CODE_ENABLE_SDK_FILE_CHECKPOINTING` | SDK file checkpointing |
| `CLAUDE_CODE_TAGS` / `_PROJECT_UUID`(`CLAUDE_PROJECT_UUID`) / `_USER_EMAIL` | Session metadata |
| `CLAUDE_CHROME_PERMISSION_MODE` | Chrome extension permission mode |
| `CLAUDE_BASH_MAINTAIN_PROJECT_WORKING_DIR` | Keep bash anchored to project dir |

## M. Telemetry / OTEL — see [08](08-observability-and-telemetry.md)

`CLAUDE_CODE_ENABLE_TELEMETRY`, `DISABLE_TELEMETRY`, `DO_NOT_TRACK`,
`DISABLE_ERROR_REPORTING`, `DISABLE_GROWTHBOOK`,
`OTEL_LOG_{USER_PROMPTS,TOOL_CONTENT,TOOL_DETAILS,RAW_API_BODIES}`,
`OTEL_METRICS_INCLUDE_*`, `OTEL_EXPORTER_OTLP_*`, `OTEL_{TRACES,METRICS,LOGS}_*`,
`OTEL_BSP_*`/`OTEL_BLRP_*`, `ANT_OTEL_*`, `CLAUDE_CODE_BYOC_ENABLE_DATADOG`,
`CLAUDE_CODE_DATADOG_FLUSH_INTERVAL_MS`, `CLAUDE_CODE_OTEL_{FLUSH,SHUTDOWN}_TIMEOUT_MS`,
`CLAUDE_CODE_OTEL_HEADERS_HELPER_DEBOUNCE_MS`, `CLAUDE_CODE_PROPAGATE_TRACEPARENT`,
`TRACEPARENT`/`TRACESTATE`, `BETA_TRACING_ENDPOINT`, `ENABLE_BETA_TRACING_DETAILED`.

## N. MCP (`MCP_*`)

| Variable | Default | Purpose |
|---|---|---|
| `MCP_TIMEOUT` | 30000 | MCP server startup/general timeout |
| `MCP_TOOL_TIMEOUT` | 1e8 (≈none) | Per-tool-call timeout (server `timeout`≥1000 wins) |
| `MCP_SERVER_CONNECTION_BATCH_SIZE` | 3 | Local MCP connect batch |
| `MCP_REMOTE_SERVER_CONNECTION_BATCH_SIZE` | 20 | Remote MCP connect batch |
| `MCP_CONNECTION_NONBLOCKING` | true | `=0` → block startup on MCP connect |
| `MCP_CLIENT_SECRET` / `MCP_XAA_IDP_CLIENT_SECRET` | — | OAuth/XAA client secrets |
| `MCP_OAUTH_CALLBACK_PORT` / `MCP_OAUTH_CLIENT_METADATA_URL` | — | OAuth callback port / CIMD URL |
| `MCP_TRUNCATION_PROMPT_OVERRIDE` | flag | MCP truncation summarizer prompt (`legacy`→old) |

## O. Environment detection (read for behavior/telemetry, not config)

- **Terminal:** `TERM`, `TERM_PROGRAM`(+`_VERSION`), `COLORTERM`, `ITERM_SESSION_ID`,
  `LC_TERMINAL`, `WT_SESSION`, `KITTY_WINDOW_ID`, `KONSOLE_VERSION`,
  `GNOME_TERMINAL_SERVICE`, `VTE_VERSION`, `XTERM_VERSION`, `TERMINATOR_UUID`, `TILIX_ID`,
  `ALACRITTY_LOG`, `ZED_TERM`, `TERMINAL_EMULATOR`, `INTELLIJ_TERMINAL_COMMAND_BLOCKS`,
  `TERMUX_VERSION`, `WSL_DISTRO_NAME`, `MSYSTEM`, `TMUX`/`TMUX_PANE`, `ZELLIJ`,
  `CURSOR_TRACE_ID`, `STY`, `COLORFGBG` → drive color depth, truecolor, alt-screen,
  hyperlinks, mouse, terminal name in telemetry.
- **CI/CD:** `CI`, `GITHUB_ACTIONS`, `GITLAB_CI`, `CIRCLECI`, `BUILDKITE`, `TRAVIS`,
  `APPVEYOR`, `DRONE`, `TEAMCITY_VERSION`, `RUNNER_ENVIRONMENT`/`RUNNER_OS` → raise color +
  flag non-interactive.
- **Cloud-host (single ordered tag resolver):** `CODESPACES`, `GITPOD_WORKSPACE_ID`,
  `CODER`, `DEVPOD`, `DAYTONA_WS_ID`, `GOOGLE_CLOUD_WORKSTATIONS`, `C9_PID`(Cloud9),
  `REPL_ID`(Replit), `PROJECT_DOMAIN`(Glitch), `VERCEL`, `RAILWAY_*`, `RENDER`, `NETLIFY`,
  `DYNO`(Heroku), `FLY_APP_NAME`, `CF_PAGES`, `DENO_DEPLOYMENT_ID`,
  `AWS_LAMBDA_FUNCTION_NAME`, `K_SERVICE`(Cloud Run), `WEBSITE_SITE_NAME`(Azure),
  `SPACE_CREATOR_USER_ID`(HF), `KUBERNETES_SERVICE_HOST`, + files `/.dockerenv`,
  `/sys/hypervisor/uuid`.
- **GitHub:** `GH_HOST`, `GH_TOKEN`/`GITHUB_TOKEN`, `GH_ENTERPRISE_TOKEN`/
  `GITHUB_ENTERPRISE_TOKEN`, `GITHUB_ACTOR(_ID)`, `GITHUB_REPOSITORY(_*)`,
  `GITHUB_EVENT_NAME`/`_PATH`, `GITHUB_WORKSPACE`, `GITHUB_ENV`, `GITHUB_ACTION_PATH`.
- **Proxy/TLS:** `HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY`/`ALL_PROXY` (+ lowercase),
  `CLAUDE_CODE_HTTP_PROXY`/`_HTTPS_PROXY`, `NODE_EXTRA_CA_CERTS`, `SSL_CERT_FILE`,
  `AWS_CA_BUNDLE`/`REQUESTS_CA_BUNDLE`/`CURL_CA_BUNDLE`/`GRPC_DEFAULT_SSL_ROOTS_FILE_PATH`,
  `ANTHROPIC_UNIX_SOCKET`. Resolution: `https_proxy || HTTPS_PROXY || http_proxy ||
  HTTP_PROXY`; `ANTHROPIC_UNIX_SOCKET` short-circuits; `NO_PROXY` `*`=bypass all.
- **Locale:** `LC_ALL > LC_TIME > LANG` for `Intl`; `TZ` forced to `UTC` for deterministic
  subprocess timestamps.
- **Shell/PATH:** `SHELL`, `COMSPEC`, `MSYSTEM`, `PATH`, `PATHEXT`, `XDG_CONFIG_HOME`,
  `XDG_RUNTIME_DIR`, `HOME`/`USERPROFILE`/`APPDATA`/`LOCALAPPDATA`, `EDITOR`/`VISUAL`/
  `BROWSER`, `SSH_CONNECTION`/`SSH_CLIENT`/`SSH_TTY` (→ `ssh-session` tag).
- **Benchmark/testing:** `SWE_BENCH_{INSTANCE,RUN,TASK}_ID`, `BUGHUNTER_FLEET_SIZE`/
  `_DEV_BUNDLE_B64`, `IS_DEMO`/`DEMO_VERSION`, `CLAUDE_CODE_TEST_FIXTURES_ROOT`,
  `CLAUDE_CODE_ULTRAREVIEW_PREFLIGHT_FIXTURE`.

## P. Runtime (`NODE_*` / `BUN_*`)

`NODE_OPTIONS`, `NODE_ENV`, `NODE_DEBUG`, `NODE_EXTRA_CA_CERTS`, `BUN_INSTALL`,
`UV_THREADPOOL_SIZE`, `SHARP_FORCE_GLOBAL_LIBVIPS`/`SHARP_IGNORE_GLOBAL_LIBVIPS` (image
processor), `COREPACK_ENABLE_AUTO_PIN`.
