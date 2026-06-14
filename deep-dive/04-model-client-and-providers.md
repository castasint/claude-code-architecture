# 04 — Model Client, Providers & Auth

All line numbers reference `../raw/cli_bundle.pretty.js` / `../raw/cli_bundle.js`.

The networking core is the vendored **Anthropic TypeScript SDK** wrapped by a
Claude-Code-specific provider/model/auth layer (default `maxRetries:2` at the SDK level;
`CLAUDE_CODE_MAX_RETRIES` default 10 at the app level).

## 1. The `l8()` provider switch (first truthy wins)

```js
function l8(){return q_(CLAUDE_CODE_USE_BEDROCK)?"bedrock":
  q_(CLAUDE_CODE_USE_FOUNDRY)?"foundry":
  q_(CLAUDE_CODE_USE_ANTHROPIC_AWS)?"anthropicAws":
  q_(CLAUDE_CODE_USE_MANTLE)?"mantle":
  q_(CLAUDE_CODE_USE_VERTEX)?"vertex":"firstParty"}
```
**Precedence:** `bedrock > foundry > anthropicAws > mantle > vertex > firstParty`.

| Provider | Trigger | Base URL → default | Region | Auth | Skip override |
|---|---|---|---|---|---|
| **firstParty** | (default) | `ANTHROPIC_BASE_URL` → `api.anthropic.com` | n/a | `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN` / OAuth | n/a |
| **bedrock** | `CLAUDE_CODE_USE_BEDROCK` | `ANTHROPIC_BEDROCK_BASE_URL` → `bedrock-runtime.{region}.amazonaws.com` | `AWS_REGION`→`AWS_DEFAULT_REGION`→`us-east-1` | `AWS_BEARER_TOKEN_BEDROCK` (Bearer) else SigV4 | `CLAUDE_CODE_SKIP_BEDROCK_AUTH` |
| **vertex** | `CLAUDE_CODE_USE_VERTEX` | `ANTHROPIC_VERTEX_BASE_URL` → `{region}-aiplatform.googleapis.com` | `CLOUD_ML_REGION`→`us-east5` (+per-model `VERTEX_REGION_CLAUDE_*`) | Google ADC bearer | `CLAUDE_CODE_SKIP_VERTEX_AUTH` |
| **foundry** | `CLAUDE_CODE_USE_FOUNDRY` | `ANTHROPIC_FOUNDRY_BASE_URL` → `{ANTHROPIC_FOUNDRY_RESOURCE}.services.ai.azure.com/anthropic/` | n/a | `ANTHROPIC_FOUNDRY_API_KEY` else `DefaultAzureCredential` | `CLAUDE_CODE_SKIP_FOUNDRY_AUTH` |
| **anthropicAws** | `CLAUDE_CODE_USE_ANTHROPIC_AWS` | `ANTHROPIC_AWS_BASE_URL` → `aws-external-anthropic.{region}.api.aws` | AWS | `ANTHROPIC_AWS_API_KEY` else SigV4; needs `ANTHROPIC_AWS_WORKSPACE_ID` | `CLAUDE_CODE_SKIP_ANTHROPIC_AWS_AUTH` |
| **mantle** | `CLAUDE_CODE_USE_MANTLE` | `ANTHROPIC_BEDROCK_MANTLE_BASE_URL` → `bedrock-mantle.{region}.api.aws/anthropic` | AWS | `ANTHROPIC_BEDROCK_MANTLE_API_KEY` else SigV4 | `CLAUDE_CODE_SKIP_MANTLE_AUTH` |

A **gateway** provider (`CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY`) and a **CCR proxy**
path also exist (see [07](07-communication-and-transport.md)).

### Model-id mapping
The master model table (`uz`) carries a per-provider id column. Indexing the active
provider's column resolves the wire id, e.g. Opus 4.8:
```
firstParty:"claude-opus-4-8"  bedrock:"us.anthropic.claude-opus-4-8"
vertex:"claude-opus-4-8"      mantle:"anthropic.claude-opus-4-8"
```
- **Bedrock** bakes the cross-region prefix (`us.`/`eu.`/`apac.`) into the id; also does
  live **inference-profile discovery** (`GetInferenceProfileCommand`, 8 s timeout) when a
  model id contains `application-inference-profile`. Service tier via
  `ANTHROPIC_BEDROCK_SERVICE_TIER` → header `X-Amzn-Bedrock-Service-Tier`.
- **Vertex** injects the id into the URL path
  `/projects/{p}/locations/{r}/publishers/anthropic/models/{id}:rawPredict`.
- `ANTHROPIC_MODEL` resolution: `env ?? settings.model ?? undefined`.

### Credential resolution diagram
```
                          l8() — first truthy CLAUDE_CODE_USE_* wins
        ┌──────────────┬─────────────────┬──────────────┬──────────────────┬──────────────┐
   firstParty       BEDROCK           VERTEX         FOUNDRY         anthropicAws       MANTLE
        │              │                 │              │                  │               │
   API_KEY/        SKIP? →skipAuth   SKIP? →skip    SKIP? →token=""   SKIP?              SKIP?
   AUTH_TOKEN/        │ no              │ ADC          │ no               │                 │
   OAUTH_TOKEN        ▼                 ▼              ▼                  ▼                 ▼
                AWS_BEARER_TOKEN_   Google ADC     FOUNDRY_API_KEY?   ANTHROPIC_AWS_    MANTLE_API_KEY?
                BEDROCK? Bearer hdr     │            │ yes→key          API_KEY? yes→key   │ yes→key
                 │ no                   │            │ no               │ no                │ no
                 ▼                      │            ▼                  ▼                  ▼
            AWS SigV4 chain ────────────┼──── DefaultAzureCredential  AWS SigV4 chain   AWS SigV4
   1 fromEnv (skip if AWS_PROFILE)      │     Env→Workload→MI→        (+ workspace)
   2 fromSSO  3 fromIni  4 fromProcess  │     CLI→PowerShell→AzDev
   5 fromTokenFile (IRSA)               │     (AZURE_TOKEN_CREDENTIALS=prod|dev)
   6 remoteProvider: ECS / EC2 IMDS     │  ADC: GOOGLE_APPLICATION_CREDENTIALS file →
      (AWS_EC2_METADATA_DISABLED)       │       ~/.config/gcloud/... → GCE metadata
   region: AWS_REGION→AWS_DEFAULT→us-e1 │  project: GCLOUD_PROJECT→GOOGLE_CLOUD_PROJECT→...
                                        │  quota: GOOGLE_CLOUD_QUOTA_PROJECT → x-goog-user-project
```

## 2. Model tiers

- **Main loop** (`getMainLoopModel`): Opus `claude-opus-4-8` in opus/max mode, else
  Sonnet `claude-sonnet-4-6`.
- **Small/fast** (`getSmallFastModel`): Haiku `claude-haiku-4-5` (background classification,
  summaries); `ANTHROPIC_SMALL_FAST_MODEL` overrides.
- **Subagent / classifier / auto-mode** each have env overrides
  (`CLAUDE_CODE_SUBAGENT_MODEL`, `CLAUDE_CODE_BG_CLASSIFIER_MODEL`, …).
- **Fable 5** / **Mythos 5** families behind availability checks.
- Tier aliases `opus`/`sonnet`/`haiku`/`fable` map to the newest ids; each exposes
  `_NAME`/`_DESCRIPTION`/`_SUPPORTED_CAPABILITIES` env siblings + the
  `ANTHROPIC_CUSTOM_MODEL_OPTION` quartet.

## 3. Auth precedence

`ANTHROPIC_API_KEY` (`x-api-key`) → `ANTHROPIC_AUTH_TOKEN` (Bearer) →
`CLAUDE_CODE_OAUTH_TOKEN` / stored OAuth → `apiKeyHelper`/`CLAUDE_CODE_API_KEY_HELPER`
external command (TTL `CLAUDE_CODE_API_KEY_HELPER_TTL_MS`) → provider-managed creds.

OAuth config: client `9d1c250a-e61b-44d9-88ed-5944d1962f5e`; token endpoint
`platform.claude.com/v1/oauth/token`; JWT-exp-aware refresh; 401-triggered refresh-retry.
Scopes incl. `user:inference`, `user:sessions:claude_code`, `user:mcp_servers`.

## 4. Prompt caching

Breakpoints are `{type:"ephemeral"}` (optional `ttl` + `scope:"global"`) on the **stable
prefixes** (system prompt, CLAUDE.md, tool defs). Default 5-minute TTL; 1-hour via
`ENABLE_PROMPT_CACHING_1H` / `_1H_BEDROCK` or an allowlist; `FORCE_PROMPT_CACHING_5M`
pins 5 m. Beta `extended-cache-ttl-2025-04-11`; new global scope
`prompt-caching-scope-2026-01-05`. Per-model kill switches `DISABLE_PROMPT_CACHING_*`
(OPUS/SONNET/HAIKU/FABLE/MYTHOS), global `DISABLE_PROMPT_CACHING`.

## 5. Resilience

SDK `shouldRetry` retries on `408/409/429` and any `≥500` (incl. **529 overloaded**),
honoring `x-should-retry` / `retry-after(-ms)`; exponential backoff `min(0.5·2^n, 8)s`
with jitter. Usage accounting tracks `input_tokens`, `output_tokens`,
`cache_creation_input_tokens`, `cache_read_input_tokens`, `service_tier`.

## 6. Beta-header registry (`R25`, L108780)

`claude-code-20250219`, `oauth-2025-04-20`, `interleaved-thinking-2025-05-14`,
`context-1m-2025-08-07`, `context-management-2025-06-27`, `structured-outputs-2025-12-15`,
`web-search-2025-03-05`, `advanced-tool-use-2025-11-20` + `tool-search-tool-2025-10-19`,
`effort-2025-11-24`, `task-budgets-2026-03-13`, `prompt-caching-scope-2026-01-05`,
`extended-cache-ttl-2025-04-11`, `fast-mode-2026-02-01`, `redact-thinking-2026-02-12`,
`thinking-token-count-2026-05-13`, `mcp-servers-2025-12-04`, `files-api-2025-04-14`,
`environments-2025-11-01`, `ccr-byoc-2025-07-29`, `mid-conversation-system-2026-04-07`,
`server-side-fallback-2026-06-01`, `fallback-credit-2026-06-01`. Override via
`ANTHROPIC_BETAS`; custom headers via `ANTHROPIC_CUSTOM_HEADERS`.

## 7. Thinking / extended reasoning

Old keyword→budget tiers are gone. Only `ultrathink` is detected (→ a prompt nudge).
Depth is governed by **adaptive thinking** (`thinking:{type:"adaptive"}` on
Fable-5/Opus-4.6–4.8/Sonnet-4.6) and the **`effort`** parameter
(`low|medium|high|xhigh|max`, env `CLAUDE_CODE_EFFORT_LEVEL`); legacy models use
`{budget_tokens}` (env `MAX_THINKING_TOKENS`). Interleaved thinking on by default unless
`DISABLE_INTERLEAVED_THINKING`; redacted thinking first-class (`<REDACTED>` in logs).
Kill switches: `CLAUDE_CODE_DISABLE_THINKING`, `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING`.
