# 05 — Permissions & Controls (Full Reference)

All line numbers reference `../raw/cli_bundle.pretty.js`.

## 1. Permission modes

Six modes — array `hl` (L62436): `["acceptEdits","auto","bypassPermissions","default","dontAsk","plan"]`.
`x0(H)` normalizes unknown → `"default"`.

### Mode → action mapper `zlH` (62458)
```js
zlH(H,_)=>  // _ = isBypassPermissionsModeAvailable
  H==="auto"             ? "classify" :
  H==="bypassPermissions"||(H==="plan"&&_) ? "allow" :
  H==="dontAsk"          ? "deny" :
                           "ask"
```

| Mode | Behavior | Edit/Write | decisionReason |
|---|---|---|---|
| **default** | full pipeline; unmatched → interactive prompt | prompts unless allow rule | — |
| **acceptEdits** | same pipeline; edits inside working dir auto-allowed | allow if path in dir | `{type:"mode",mode:"acceptEdits"}` |
| **bypassPermissions** | short-circuits to allow nearly all | all allowed | `{type:"mode",mode:"bypassPermissions"}` — **except dangerous rm/rmdir still asks** |
| **plan** | reads as default; writes blocked | "Cannot write … while in plan mode" | `{type:"mode",mode:"plan"}` |
| **auto** | LLM classifier per ask-worthy call; acceptEdits/allowlist fast-paths | acceptEdits fast-path | `{type:"classifier",classifier:"auto-mode"}` |
| **dontAsk** | any would-be prompt → denial | non-allowed edits denied | `{type:"mode",mode:"dontAsk"}` |

### Transition guards
- **`setMode→bypassPermissions`** rejected unless `isBypassPermissionsModeAvailable`
  (`UA`, 236428). Default false; true only when launched with
  `--dangerously-skip-permissions` (`JRq`). Revoked if later disabled by settings.
- **`$x()`** (199673): bypass disabled if gate `tengu_disable_bypass_permissions_mode` OR
  `permissions.disableBypassPermissionsMode==="disable"`.
- **CLI flag resolution `Mg9`** (1234): `--dangerously-skip-permissions` →
  bypass candidate; **`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` forces mode `default`** (hard);
  `CLAUDE_CODE_REMOTE` restricts `defaultMode` to `acceptEdits/plan/default/auto`; `auto`
  via `defaultMode` only honored from policy/user/flag settings.
- **`CLAUDE_CODE_SAFE_MODE`** (`C4`, 3493): NOT a permission mode — orthogonal hardening
  (disables plugins, custom skills/keybindings, agent create/edit).
- **`plan_mode_floor`** (483669): in auto mode, when the resolved reason is plan-mode, the
  classifier is bypassed → manual ask.

## 2. PermissionResult union & every decisionReason

Behaviors: `allow` | `deny` | `ask` | `passthrough` (internal default, coerced to `ask`).

**decisionReason enum `L38`** (62437):
```
["rule","mode","subcommandResults","permissionPromptTool","hook",
 "asyncAgent","sandboxOverride","workingDir","safetyCheck","classifier","other"]
```

| Type | Meaning |
|---|---|
| `rule` | a permission rule matched (`{rule}`) |
| `mode` | resolved by current mode |
| `subcommandResults` | Bash compound aggregation (`{reasons:Map<subcmd,reason>}`) |
| `permissionPromptTool` | external MCP permission tool decided |
| `hook` | a hook decided (`{hookName, hookSource, reason}`) |
| `asyncAgent` | headless / non-interactive auto-deny (no prompt available) |
| `sandboxOverride` | `dangerouslyDisableSandbox` on Bash |
| `workingDir` | "Path is outside allowed working directories" |
| `safetyCheck` | dangerous-op safety check (`classifierApprovable` flag) |
| `classifier` | auto-mode classifier verdict |
| `other` | catch-all w/ free-text reason (MCP org cap, path heuristics, …) |

## 3. Rule system

**Format `Tool(specifier)`** — parser `d$` (63379): split on first unescaped `(`, last
char must be `)`; `()`/`(*)` ≡ bare tool; tool name canonicalized via alias map.

**Three buckets** (context factory `OL`, 158684): `alwaysAllowRules`, `alwaysDenyRules`,
`alwaysAskRules` — each keyed by **source**.

**Source precedence `Ap6`** (483884):
```
["userSettings","projectSettings","localSettings","flagSettings","policySettings",
 "cliArg","command","session","toolsNarrowing","mcpServerPolicy"]
```
**Resolution is deny > ask > allow**, each a separate pass over `Ap6` — so a deny in *any*
source beats an allow in any source. Within a behavior, first match in `Ap6` order wins.

**Specifier classification `bM6`** (236792): trailing `:*` → **prefix**; unescaped `*` →
**wildcard** (glob→regex via `eg`, 236763); else → **exact**. Bash prefix matches if the
command equals the prefix or starts with `prefix + " "` (also `xargs <prefix>`).

## 4. Settings precedence & policy-only keys

**`t2`** (62177): `userSettings < projectSettings < localSettings < flagSettings <
policySettings` — **last-wins for scalars/objects** (policy overrides all); **arrays
concat+dedupe** (allow/deny/ask, additionalDirectories, hooks union across tiers — denies
cumulative). `flag`+`policy` always present.

**Managed/policy file paths (`zc1`):**
| OS | Path |
|---|---|
| macOS | `/Library/Application Support/ClaudeCode/managed-settings.json` (+ `.d/`, + MDM plist `com.anthropic.claudecode`) |
| Linux | `/etc/claude-code/managed-settings.json` (+ `.d/`) |
| Windows | `C:\Program Files\ClaudeCode\managed-settings.json` (+ registry `HKLM\SOFTWARE\Policies\ClaudeCode`) |

**Policy-only keys** (honored only from managed settings):
`strictKnownMarketplaces`, `blockedMarketplaces`, `pluginSuggestionMarketplaces`,
`requiredMinimumVersion`/`requiredMaximumVersion`, `claudeMd`, `claudeMdExcludes`,
`pluginTrustMessage`, `forceLoginOrgUUID`/`forceLoginMethod`/`forceLoginGatewayUrl`,
`forceRemoteSettingsRefresh`, `parentSettingsBehavior`, `allowManagedHooksOnly`,
`allowManagedMcpServersOnly`, `allowManagedPermissionRulesOnly`, `allowAllClaudeAiMcps`,
`strictPluginOnlyCustomization`, `allowManagedReadPathsOnly`, `allowManagedDomainsOnly`,
`bwrapPath`/`socatPath`, `wslInheritsWindowsSettings`, `skipWebFetchPreflight`,
`sandbox.failIfUnavailable`.

## 5. `permissions` settings keys

`allow`, `deny`, `ask`, `additionalDirectories`, `defaultMode` (enum of 6),
`disableBypassPermissionsMode` (`"disable"`), `disableAutoMode` (`"disable"`).

## 6. Tool-level controls

- **allowedTools / disallowedTools** (CLI `--allowed-tools`, `--disallowed-tools`,
  `--tools`): a disallowed tool becomes a **deny rule** (source `toolsNarrowing`).
- **Per-tool checkPermissions:** Bash `pb_` (453707), Read `OKH` (593860), Edit/Write
  `auH` (593948), WebFetch `eC` (384116).
- **MCP `effectiveMaxPermission` ceiling** (set at 283689, enum `["allow","ask","blocked"]`):
  `"ask"` forces ask even if a rule allows ("Your organization requires approval for this
  tool"); `"blocked"` filters the tool out of the list entirely.
- **allowedMcpServers / deniedMcpServers** (deny precedence; `[]`=none).
  `allowManagedMcpServersOnly` reads allowlist from policy only.
- **Dangerous-rm `Q06`** (295518): rm/rmdir → ask when cd+relative-glob,
  unresolvable target, critical system dir, working-dir/ancestor, unenumerable glob, or
  `$VAR`-expansion. `classifierApprovable:false` → **not auto-allowable even under
  bypassPermissions**.
- **WebFetch/WebSearch domains:** `WebFetch(domain:…)` rules; preflight blocklist to
  `api.anthropic.com/api/web/domain_info` (skip via `skipWebFetchPreflight`); successful
  fetch auto-grants the `domain:<host>` rule.

## 7. permissionPromptTool / canUseTool SDK hook

- **`--permission-prompt-tool <tool>`** (`--print` only) → external MCP permission tool;
  mutually exclusive with `canUseTool` (which forces `--permission-prompt-tool stdio`).
- **`canUseTool`** (`createCanUseTool`, 300518): base decider first; ask → races the
  PermissionRequest hook vs the SDK `can_use_tool` control request. The user callback gets
  `{signal, suggestions, blockedPath, decisionReason, toolUseID, agentID}` and returns
  `{behavior, …}`.
- **PreToolUse hook** (596970): `hookSpecificOutput.permissionDecision ∈
  {allow,deny,ask,defer}` (legacy `decision:approve/block` mapped). A hook **deny
  short-circuits and bypasses canUseTool**; allow/ask is re-validated against rules (a deny
  rule overrides the hook).

## 8. Decision-flow diagram (how a tool call resolves)

```
                          TOOL CALL (tool, input, ctx)
                                    ▼
                     ┌──────────────────────────────┐
                     │  PreToolUse HOOKS  (AI6)       │
                     │  permissionDecision?           │
                     └──────────────┬─────────────────┘
              deny ◄────────────────┤ (short-circuit, bypasses canUseTool)
                                    │ allow / ask / none → re-validate (P0H): deny-rule overrides hook
                                    ▼
        ╔═══════════════════ INNER CORE  aSO (483478) ════════════════════╗
        ║ 1. abort check ──────────────────────────────► throw            ║
        ║ 2. DENY RULES (Ap6 order, all sources) ──────► DENY {rule}       ║
        ║ 3. ASK RULES (unless sandboxed-bash auto-allow)► ASK {rule}      ║
        ║ 4. TOOL.checkPermissions(input, ctx)                            ║
        ║      ├ deny ──────────────────────────────────► DENY            ║
        ║      ├ ask (safetyCheck/workingDir/sandboxOverride)► ASK         ║
        ║      └ passthrough ▼                                             ║
        ║ 5. MCP CEILING effectiveMaxPermission                          ║
        ║      ├ "blocked" ─► (already filtered out)                      ║
        ║      ├ "ask" ──────────────────────────────────► ASK {other}    ║
        ║      └ "allow" ▼                                                 ║
        ║ 6. MODE (bypassPermissions | plan+bypass)                      ║
        ║      └ allow ─► ALLOW {mode}  (EXCEPT dangerous rm → ASK)        ║
        ║ 7. ALLOW RULES ───────────────────────────────► ALLOW {rule}    ║
        ║ 8. default passthrough ─► coerce to ASK                         ║
        ╚════════════════════════════╤═════════════════════════════════════╝
                                    │ behavior=ASK
                                    ▼
              ┌──────────── OUTER  X4_ (483632) ─────────────┐
              │ mode==dontAsk ─► DENY {mode}                 │
              │ mode==auto/plan-auto ─► CLASSIFIER:          │
              │   floors(safety/ask/MCP/plan_mode_floor)─►ask│
              │   fast-path acceptEdits/allowlist ─► ALLOW   │
              │   $y_ LLM ─► allow / DENY {classifier}       │
              │ headless (no prompt) ─► DENY {asyncAgent}    │
              └───────────────────────┬──────────────────────┘
                                    │ interactive ASK
                                    ▼
        ┌──────────────── ASK PATH (one of) ─────────────────┐
        │ • canUseTool: PermissionRequest hook RACE SDK       │
        │   can_use_tool control_request                      │
        │ • named MCP permissionPromptTool                    │
        │ • interactive TUI prompt (default)                  │
        └────────────────────────────────────────────────────┘
                    ALLOW │ DENY  (+ optional updatedInput / updatedPermissions)
```

### Key line index
Modes `hl`/`zlH`: 62436/62458 · decisionReason `L38`: 62437 · inner core `aSO`: 483478 ·
light `P0H`: 483429 · outer `X4_`: 483632 · rule parser `d$`: 63379 · `Ap6`: 483884 ·
glob `eg`: 236763 · classifier `bM6`: 236792 · settings `t2`: 62177 · policy file `zc1`:
64418 · MCP ceiling: 283689 · dangerous-rm `Q06`: 295518 · canUseTool: 300518 ·
PreToolUse map: 596970 · safe-mode `C4`: 3493.
