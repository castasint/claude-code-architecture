# 12 — MCP, Extensibility (Skills/Commands/Plugins/Hooks) & Memory

All line numbers reference `../raw/cli_bundle.pretty.js`.

## 1. MCP subsystem internals

Not a thin wrapper — a production-grade MCP client. Protocol version sent `2025-11-25`
(back-compat through `2024-10-07`).

### Transports — factory map `Wl7` (269892)
| Transport | id | Notes |
|---|---|---|
| `stdio` | `_J_` | spawned child, newline-delimited JSON-RPC; injects `CLAUDE_PLUGIN_ROOT/DATA` |
| `sse` | `V38` | EventSource + POST; bespoke auto-reconnecting variant (620252) with liveness timers |
| `http` / `streamable-http` | `st_` | POST + SSE; `mcp-session-id` + `mcp-protocol-version` headers |
| `ws` | `y38` | WebSocket |
| `sdk` | `v38` | in-process |
| `claudeai-proxy` | `E38` | claude.ai-hosted; `anthropic-mcp-client-capabilities` header |
| `sse-ide` / `ws-ide` | — | IDE variants (lockfile-discovered) |

### Namespacing
`mcp__<server>__<tool>` built by `Vl`/`Wm`/`O1` (63276–63315); reverse-parsers tolerate
`__` inside tool names; the full `mcp__server__tool` string is required as a literal prefix
in permission rules.

### Lifecycle & config
Sources (precedence, narrowest wins): enterprise/managed `managed-mcp.json` → local →
project `.mcp.json` (walk 217285) → user `.claude.json` → plugin `.mcpb` bundles.
Project servers from `.mcp.json` are `pending` until approved
(`enabledMcpjsonServers`/`enableAllProjectMcpServers`). Connect: `initialize`
(protocolVersion + capabilities) → `notifications/initialized`;
`assertCapabilityForMethod` gates later calls. Batching: local `MCP_SERVER_CONNECTION_BATCH_SIZE`
(3), remote `MCP_REMOTE_SERVER_CONNECTION_BATCH_SIZE` (20); timeouts `MCP_CONNECT_TIMEOUT_MS`
(5000) / `MCP_TIMEOUT` (30000) / `MCP_TOOL_TIMEOUT` (~∞). Capabilities advertised:
`roots` (file://cwd) and `elicitation`; **sampling NOT advertised**.

### OAuth (per-server `OAuthClientProvider`, 271480–271700)
PKCE/S256 → dynamic client registration / OIDC discovery (238281) → token exchange →
refresh (lock-serialized via `.oauth_refresh.lock`, 155440). Tokens in on-disk `mcpOAuth`
store. **XAA / Cross-App Access (SEP-990)** adds enterprise SSO via RFC 8693 token
exchanges (gated by `CLAUDE_CODE_ENABLE_XAA`).

### Resources / prompts / IDE
`ListMcpResourcesTool` (240129) + `ReadMcpResourceTool` (273248); prompts surface as
`/mcp__server__prompt` slash commands. **IDE-over-MCP:** lockfile discovery
(`~/.claude/ide/<port>.lock`, 274085) → `sse-ide`/`ws-ide` → restricted toolset
`mcp__ide__{executeCode,getDiagnostics}` + push notifications `selection_changed`,
`at_mentioned`.

```
   MCP config (managed > local > project .mcp.json > user > plugin .mcpb)
        │  approval gate (enabledMcpjsonServers / enableAllProjectMcpServers)
        ▼
   connect (batched 3 local / 20 remote) ── transport factory Wl7 ──┐
        │ initialize → capabilities → notifications/initialized      │
        ▼                                              stdio sse http ws sdk claudeai-proxy sse-ide
   tools/list → validate schema → wrap as mcp__server__tool          │
        │ (drop bad: tengu_mcp_degraded; carry mcpInfo;              │
        │  isReadOnly/Destructive from annotations.*Hint)            │
        ▼                                                            OAuth (PKCE→DCR→refresh,
   merge + perm-filter (effectiveMaxPermission ceiling) ─► toolset   .oauth_refresh.lock) + XAA
        │  resources/list|read · prompts/list|get → /mcp__s__p
        ▼
   dispatch tools/call (OTel span claude_code.mcp.rpc, timeout watchdog)
```

## 2. Extensibility: one file format, three flavors

**Key insight:** skills, custom slash commands, and output styles are **three
discriminated flavors of one shared frontmatter file format**. `.claude/commands/` is the
**deprecated** single-file path (tag `commands_DEPRECATED`, 444612). Shared allow-list
`Hc5` (159737), Zod schema (~198887), parser `NY()` (159791).

### Frontmatter fields
`name`, `description`, `model` (haiku/sonnet/opus/fable/inherit), `allowed-tools` /
`disallowed-tools`, `argument-hint`, `arguments`, `disable-model-invocation`,
`user-invocable`, `effort`, `shell` (bash/powershell), `when_to_use`, `paths`
(glob-gated), `context` (`inline`|`fork`), `agent`, `hooks`.

### Argument substitution (289648)
`$ARGUMENTS`, `$ARGUMENTS[n]`, `$n`, named placeholders, escaping; legacy inline `!`-bash
(gated by `disableSkillShellExecution`).

### Plugins (`plugin.json`, schema 62940)
Six auto-loaded component dirs: `commands/`, `agents/`, `skills/`, `hooks/hooks.json`,
`output-styles/`, `themes/` (+ `.mcp.json`, `lspServers`). Manifest entries are *additive*;
the **manifest-shadows-directory** rule is `lm6` (475157). Env: `CLAUDE_PLUGIN_ROOT`,
`CLAUDE_PLUGIN_DATA`, `CLAUDE_PLUGIN_OPTION_<KEY>`. Namespacing: `/plugin:command`,
`plugin:skill`.

### Marketplaces (`marketplace.json`, 63065)
Six source types: `url` / `github` / `git` / `npm` / `file` / `directory` — with git
sparse-checkout/LFS mechanics (471064). Plugin IDs `name@marketplace`. Enterprise
governance: `strictKnownMarketplaces`, `blockedMarketplaces`, reserved Anthropic
namespaces.

```
   ~/.claude/skills/*/SKILL.md ─┐
   .claude/skills/*/SKILL.md    ├─ one frontmatter format, parsed by NY() (159791)
   .claude/commands/*.md  (DEPRECATED) ┘  allow-list Hc5 (159737)
        │                                  flavors: skill | slash-command | output-style
        ▼
   Skill tool (K2)  ── context:fork → subagent ;  inline → expand prompt
        │  $ARGUMENTS / $n substitution (289648)
        ▼
   plugins: plugin.json (62940) → commands/ agents/ skills/ hooks/ output-styles/ themes/ .mcp.json
        │  manifest shadows directory (lm6 475157)
        ▼
   marketplaces: url|github|git|npm|file|directory (63065)  → name@marketplace
        governance: strictKnownMarketplaces / blockedMarketplaces (policy-only)
```

## 3. Hooks — 29 events (far more than the public 9)

Registry `Uy` (62501) has **29 events**, not ~6:
`PreToolUse PostToolUse PostToolUseFailure PostToolBatch SubagentStart SubagentStop
PreCompact PostCompact PermissionRequest PermissionDenied Setup TeammateIdle TaskCreated
TaskCompleted Elicitation ElicitationResult ConfigChange WorktreeCreate WorktreeRemove
InstructionsLoaded CwdChanged FileChanged MessageDisplay UserPromptSubmit
UserPromptExpansion Notification Stop StopFailure SessionStart SessionEnd`.

Engine ~596640 (one `execute*Hooks` per event + `getMatchingHooks`,
`HOOK_EVENT_REGISTRY`, `shouldSkipHookDueToTrust`). **Two hook types:** `command` (shell,
exec-form `args[]`, 62703) and **`prompt`** (LLM-evaluated, `$ARGUMENTS`, per-hook
`model`/`timeout`/`once`, 62710). Output: `hookSpecificOutput`, `permissionDecision`,
`decision:approve|block`, `continueOnBlock`, `additionalContext`, `terminalSequence`, plus
async "rewake" hooks. (Behavior/exit-code semantics: [06](06-safety-and-validation.md) §4.)

## 4. CLAUDE.md / memory — two conflated subsystems

### (a) CLAUDE.md loader `O2` (231446)
Bottom-up **collect**, top-down **inject** directory walk (231475). Five-source precedence:
**Managed (policy `claudeMd`) → User (`~/.claude/CLAUDE.md`) → Project (`./CLAUDE.md`) →
Local (`./CLAUDE.local.md`)**. Plus `.claude/rules/*.md` with `paths`-frontmatter
conditional globbing (231225). **`@import` parser `uY3`** (231123): inlines `@path` /
`@~/path`, **depth cap 5** (`mY3`, 231379), cycle/symlink protection, external-include
approval gate, `claudeMdExcludes`. Kill switch `CLAUDE_CODE_DISABLE_CLAUDE_MDS`.

### (b) Agent-driven auto-memory (separate)
Taxonomy 160058–160654; `/memory` command (507576); store under
`~/.claude/projects/<cwd>/memory/`; controlled by `autoMemoryEnabled` /
`autoMemoryDirectory` / `autoDreamEnabled`; team-memory mounts via `CLAUDE_MEMORY_STORES`.
Recalled memories surface as `relevant_memories` reminders ([11](11-system-prompt-and-attachments.md)).

```
   CLAUDE.md loader O2 (231446)            Auto-memory (separate)
   walk dirs: collect bottom-up,           ~/.claude/projects/<cwd>/memory/
   inject top-down (231475)                autoMemoryEnabled / autoDreamEnabled
   precedence: Managed→User→Project→Local  /memory command (507576)
   .claude/rules/*.md (paths-gated)        team mounts: CLAUDE_MEMORY_STORES
   @import uY3 (231123), depth cap 5       │
        │                                  └─► surfaces as relevant_memories reminder
        └─► joined into system prompt (mL)      (via miK, see file 11)
```
