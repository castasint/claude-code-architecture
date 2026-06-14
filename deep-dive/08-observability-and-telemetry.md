# 08 — Observability & Telemetry

All line numbers reference `../raw/cli_bundle.pretty.js`. Boolean env vars use `q_()`
(true only for `1/true/yes/on`).

## 1. Two telemetry planes

```
                            Claude Code CLI process
        ┌────────────────────────────┼─────────────────────────────────┐
  emits tengu_* events        OTEL metrics/spans/logs         GrowthBook flag reads
  (c()/XJ() → sink $Q5)        (Meter/Tracer/Logger)          (rS/Y_/B47 → em())
        │                            │                                  │
        │                  CLAUDE_CODE_ENABLE_TELEMETRY?                 │ DISABLE_GROWTHBOOK?
        │                       │ yes                                    │ enabled
        │                       ▼                                        ▼
        │            n9O() builds 3 OTLP signals          client (remoteEval)
        │            ┌──────────┬──────────┐              apiHost=api.anthropic.com
        │            ▼          ▼          ▼              poll refreshFeatures every 6h
        │       MeterProv   TracerProv  LoggerProv             │
        │       (60s push)  (BSP 5s)    (BLRP 5s)        GrowthbookExperimentEvent
        │            └─────┬────┴─────┬────┘                   │ (TP8 → OTEL log)
        │   headers via    │          │ privacy gates:         │
        │ otelHeadersHelper│          │ OTEL_LOG_USER_PROMPTS / │
        │            ▼     ▼          ▼  TOOL_CONTENT/DETAILS/   │
        │   ┌─────────────────────────┐  RAW_API_BODIES (all OFF)│
        │   │ OTEL_EXPORTER_OTLP_      │                          │
        │   │ ENDPOINT (your collector)│                          │
        │   └─────────────────────────┘                          │
        │  first-party gate: CI()/l8()                            │
        │  (DISABLE_TELEMETRY / DO_NOT_TRACK / 3P-provider → off) │
        ├──────► Anthropic event logging ◄───────────────────────┘
        │  POST api.anthropic.com/api/event_logging/v2/batch
        │  payload {event_name, event_id, core/user/event_metadata}
        └──────► Datadog (allowlist ~200 events)
            condition: l8()=="firstParty" AND NOT (byoc && !BYOC_ENABLE_DATADOG)
            POST http-intake.logs.us5.datadoghq.com/api/v2/logs
```

**Plane 1 — Third-party OTLP (opt-in).** Gated entirely by `CLAUDE_CODE_ENABLE_TELEMETRY`.
`n9O()` (348240) builds three signals:
- **Metrics** (`c9O`): exporters `otlp|console|prometheus`; `PeriodicExportingMetricReader`
  (default 60 s).
- **Traces** (`d9O`): `otlp|console`; `BatchSpanProcessor` (5 s); only when detailed/beta
  tracing enabled.
- **Logs** (`JDK`): `otlp|console`; `BatchLogRecordProcessor` (5 s) — carrier for the
  privacy-gated event bodies.

A **separate always-on local meter** (`l9O`, 5-min interval) runs for enterprise/team
subscribers independent of the master switch.

**Plane 2 — First-party Anthropic analytics** (`tengu_*`). Independent of
`CLAUDE_CODE_ENABLE_TELEMETRY`; gated by `CI()`/`l8()` (disabled when a 3P provider is in
use, or `DISABLE_TELEMETRY`/`DO_NOT_TRACK`).

### Metrics emitted (`claude_code.*`)
`cost.usage`, `token.usage`, `lines_of_code.count`, `commit.count`, `pull_request.count`,
`session.count`, `active_time.total`, `code_edit_tool.decision`, `tool.execution`,
`tool.blocked_on_user`, `bash.subprocess`, `compaction`, `subagent.spawn`, `mcp.rpc`,
`llm_request`, `hook`, `interaction`.

## 2. Privacy-sensitive content-logging flags — ALL DEFAULT OFF

| Variable | Default | What it exposes | Risk |
|---|---|---|---|
| `OTEL_LOG_USER_PROMPTS` | **false** | raw user prompt text (else body `"<REDACTED>"`) | HIGH |
| `OTEL_LOG_TOOL_CONTENT` | **false** | tool inputs/outputs (file contents, command output) | HIGH |
| `OTEL_LOG_TOOL_DETAILS` | **false** | tool name + argument details | MED |
| `OTEL_LOG_RAW_API_BODIES` | **disabled** | full Anthropic API request/response bodies to disk | CRITICAL |

### Metrics attribute-inclusion (defaults at `U73`, 200790)
| Variable | Default |
|---|---|
| `OTEL_METRICS_INCLUDE_SESSION_ID` | **true** |
| `OTEL_METRICS_INCLUDE_ACCOUNT_UUID` | **true** |
| `OTEL_METRICS_INCLUDE_RESOURCE_ATTRIBUTES` | **true** |
| `OTEL_METRICS_INCLUDE_VERSION` | false |
| `OTEL_METRICS_INCLUDE_ENTRYPOINT` | false |

> **Privacy caveat:** `user.id`, `organization.id`, and **`user.email`** are attached to
> metrics **unconditionally** (200767) — there is no INCLUDE flag to suppress email.
> Setting all INCLUDE flags off does not strip it. Git `user.email`/`user.name` are also
> collected for `tengu_*` events.

## 3. Opt-outs

| Variable | Effect |
|---|---|
| `CLAUDE_CODE_ENABLE_TELEMETRY` | master switch for the 3P OTLP pipeline (default off) |
| `DISABLE_TELEMETRY` | disables first-party analytics (**plain truthiness — even `=0` disables**) |
| `DO_NOT_TRACK` | industry-standard opt-out → `"no-telemetry"` |
| `DISABLE_ERROR_REPORTING` | disables Sentry-style error reporting (**plain truthiness**; auto-off under Bedrock/Vertex/Foundry/AWS/Mantle) |
| `DISABLE_GROWTHBOOK` | disables feature-flag eval (**also disables Remote Control**) |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | master lockdown of all non-essential network |

## 4. `tengu_*` product analytics (~1391 unique strings)

A mix of emitted events and GrowthBook flag codenames. Emitter `c()`/`XJ()` → sink `$Q5`,
per-event sampled, fanned out to:
- **Anthropic first-party:** POST `api.anthropic.com/api/event_logging/v2/batch`
  (header `x-service-name: claude-code`). Payload `{event_name, event_id, core_metadata,
  user_metadata, event_metadata}`.
- **Datadog (conditional):** see §6.

Representative categories: startup (`tengu_init`, `tengu_started`, `tengu_exit`), tools
(`tengu_tool_use_success/error`, `tengu_bash_tool_command_executed`), API
(`tengu_api_query/success/error/retry`, `tengu_api_opus_fallback_triggered`,
`tengu_context_window_exceeded`), auth (`tengu_oauth_success`,
`tengu_api_key_saved_to_keychain`), MCP (`tengu_mcp_add`,
`tengu_mcp_tools_refreshed_mid_turn`), permissions
(`tengu_permission_request_option_selected`, `tengu_ant_overly_broad_bash_detected`),
compaction (`tengu_compact`, `tengu_auto_compact_circuit_breaker`), background
(`tengu_bg_dispatch`, `tengu_bg_worker_spawn`).

**Per-event privacy payload:** `deviceId` (persistent random hex), `userID`, **`email`**,
git `user.email`/`user.name`, `organizationUuid`, `accountUuid` (hashed), `sessionId`,
`subscriptionType`, `rateLimitTier`, full env fingerprint
(platform/arch/node/terminal/shell/CI/WSL/distro), GitHub-Actions block. Mitigations:
sampling, `_PROTO_*` stripping, MCP tool names collapsed to `"mcp"`, model names bucketed,
HTTP status reduced to `Nxx`. No raw prompt/file content here (that's the separate opt-in
OTEL path).

## 5. GrowthBook feature flags

Init (`wN8`): `apiHost: "https://api.anthropic.com/"` (NOT the public CDN),
`clientKey: "sdk-zAZezfDKGoZuXXKe"`, `remoteEval: true` (server-side eval via Anthropic's
proxy), `cacheKeyAttributes: ["id","organizationUUID"]`, `init({timeout:5000})`.

Targeting attributes: `id`(deviceId), `sessionId`, `platform`, `organizationUUID`,
`accountUUID`, `userType`, `subscriptionType`, `rateLimitTier`, `email`, `appVersion`,
`githubActionsMetadata`, `releaseChannel`, `entrypoint`.

Wrappers: `checkGate_CACHED_OR_BLOCKING` (`rS`), `getFeatureValue_*` (`Y_`/`iS`),
`getDynamicConfig_*`, `checkSecurityRestrictionGate`. **`DISABLE_GROWTHBOOK` gate** `em()` =
`!DISABLE_GROWTHBOOK && Fm()`. **Refresh:** 6-hour polling (`setInterval(…, 21600000)`),
no SSE. Experiment exposure `H$6` → OTEL log `growthbook_experiment` to the same Anthropic
endpoint.

## 6. Datadog BYOC path

`LaH` forwards an allowlist (~200 events). Active only when `l8()==="firstParty"`. BYOC
gate `WF9()`: in BYOC, Datadog is OFF unless `CLAUDE_CODE_BYOC_ENABLE_DATADOG` is set.
Endpoint `http-intake.logs.us5.datadoghq.com/api/v2/logs`; public client token
`pubea56…`; flush at batch ≥ 100 or `CLAUDE_CODE_DATADOG_FLUSH_INTERVAL_MS` (default
15000). Log shape `ddsource:"nodejs", service:"claude-code", env:"external"`; coarsening:
`mcp__*` → `"mcp"`, status → `Nxx`.

## 7. otelHeadersHelper

Settings field `otelHeadersHelper` (a script path that outputs OTEL headers). Resolver
`TN8`: debounced by `CLAUDE_CODE_OTEL_HEADERS_HELPER_DEBOUNCE_MS`; if configured from
project/local settings, requires explicit user trust; executes (30 s timeout); stdout must
parse as a **flat string→string JSON object**. Returned headers merged into OTLP exporter
requests — the mechanism for rotating auth tokens on telemetry exports.

## 8. Standard OTEL SDK env vars (pass-through)

`OTEL_EXPORTER_OTLP_ENDPOINT/HEADERS/PROTOCOL/COMPRESSION/INSECURE/TIMEOUT` (+ per-signal
`_TRACES_/_METRICS_/_LOGS_` variants), `OTEL_{TRACES,METRICS,LOGS}_EXPORTER`,
`OTEL_METRIC_EXPORT_INTERVAL` (60000), `OTEL_{TRACES,LOGS}_EXPORT_INTERVAL` (5000),
`OTEL_TRACES_SAMPLER`/`_ARG`, `OTEL_RESOURCE_ATTRIBUTES`, the BSP/BLRP batch knobs, and the
attribute/span/log limit knobs. Also a full **`ANT_OTEL_*`** mirror family for the
first-party pipeline. Shutdown/flush: `CLAUDE_CODE_OTEL_SHUTDOWN_TIMEOUT_MS` (2000),
`CLAUDE_CODE_OTEL_FLUSH_TIMEOUT_MS` (5000). Inbound trace context: `TRACEPARENT`/`TRACESTATE`
extracted and propagated to subprocesses. Datadog error-tracking:
`CLAUDE_CODE_DD_ERROR_TRACKING_FLUSH_INTERVAL_MS`.
