# Visual Atlas — Claude Code v2.1.177

One clean diagram per concept, then **one holistic diagram comprising all of them**
(§16). Each diagram links to the file with the detailed write-up.

Legend: `─►` data/control flow · `····►` background/deferred · `▣` blocking step ·
`◄──` feedback/inbound · `[gate]` conditional.

---

## 1. Runtime & packaging  → [ARCHITECTURE.md](../ARCHITECTURE.md)

```
                    claude  (Mach-O arm64, 225 MB, Developer-ID signed)
   ┌──────────────────────────────────────────────────────────────────────┐
   │ __TEXT  __DATA  __LINKEDIT          __BUN  (144 MB module graph)        │
   │                                       │                                 │
   │   Bun runtime + JavaScriptCore        ├─ /$bunfs/root/src/entrypoints/  │
   │                                       │     cli.js   (17 MB app code)    │
   │   native .node addons (NAPI):         ├─ image-processor.node (sharp)    │
   │   loaded from /$bunfs/root/           ├─ computer-use-swift/-input.node  │
   │                                       ├─ audio-capture.node (voice)      │
   │                                       └─ url-handler.node (deep links)   │
   └──────────────────────────────────────────────────────────────────────┘
        auto-update: ~/.local/share/claude/versions/<semver>  (newest wins)
```

## 2. Startup / bootstrap lifecycle  → [13](13-startup-and-other-subsystems.md)

```
 spawn ─► nyT() ▣ exit-handler, --handle-uri?, ENTRYPOINT, eager settings
        ─► ryT() build commander
            ├─ preAction ▣  settings(user<proj<local<flag<policy) · migrate ·
            │               remote-settings[gate] · provider l8() · creds vA() ·
            │               plugin early-kick ····►
            ├─ parse   ─► --print? FAST PATH : subcommands(mcp|config|doctor|update|…)
            ├─ action ▣  setup+SessionStart · tools/skills/agents · model resolve ·
            │            GrowthBook(≤1.5s) · MCP connect(3/20) · ar6 bg-work ····►
            └─ FIRST RENDER ▣  Ink mount · onboarding/trust · resume-offer · REPL
 ────────────────────────────────────────────────────────────────────────────
 shutdown ─► SessionEnd hooks(1.5s) ─► OTEL flush(30s) ─► IDE/MCP/LSP teardown
```

## 3. Agent main loop / turn state machine  → [01](01-harness-and-loop.md)

```
        ┌──────────────── while(R_)  turn state machine  (state J) ───────────────┐
        │                                                                          │
   user │  1 autocompact gate ──[near budget]──► compact (file 3)                  │
   turn ▼  2 stream model request (file 4) ──► accumulate text/thinking/tool_use   │
        │  3 dispatch on stop_reason:                                              │
        │       tool_use & 0 tools ─► malformed_tool_use_retry (×1) ──┐            │
        │       max_tokens         ─► max_output_tokens_recovery (×3) ─┤ continue   │
        │       no tools, clean     ─► Stop hooks ─► completed / stop_hook_blocking │
        │       tool_use present    ─► 4 run tools (file 1 §5) ◄─ permissions(5)    │
        │  5 inject tool_result + queued msgs + attachments(11)                    │
        │  6 transition:next_turn ──────────────────────────────────► recurse      │
        └──────────────────────────────────────────────────────────────────────────┘
   errors ─► retry ladder: 429 cooldown · 529×3→fallback · ctx-overflow→shrink ·
             model chain v[C+1] swap · server_fallback ─► result{success|error_*}
```

## 4. Tool system & execution scheduler  → [01](01-harness-and-loop.md) §5, [13](13-startup-and-other-subsystems.md) §6

```
   assistant tool_use blocks ─► NH.addTool() ─► inputSchema.safeParse
        │  unknown tool ─► <tool_use_error>No such tool available
        ▼
   queue (status:queued) ── canExecuteTool(): nothing running OR (safe & all-running-safe)
        │                                            │
        ▼ read-only / concurrency-safe               ▼ mutating (not safe) = BARRIER
   ┌────────────┬────────────┐                  ┌──────────────┐
   │ Read  Grep │ Glob  …    │ run in PARALLEL  │ Edit/Write/  │ runs ALONE
   └────────────┴────────────┘                  │ Bash-write   │
        │                                        └──────────────┘
        ▼  getRemainingResults() interleaves progress (Promise.race)
   tool_result blocks {tool_use_id, content, is_error}  ─► back to model
   (errors wrapped <tool_use_error>… ; stripForStorage strips base64/file content)
```

## 5. Sub-agent topology  → [02](02-subagents-teams-background.md)

```
                    MAIN / COORDINATOR  (mainLoopModel, taskRegistry)
        Agent(Fb6) │ sync          │ async (run_in_background/fork)   │ team_name (wK gate)
        ┌──────────▼──┐      ┌──────▼───────────┐            ┌────────▼─────────┐
        │ FRESH        │      │ BACKGROUND        │           │ TEAMMATE (flat)   │
        │ seed=[prompt]│      │ detached p8_      │           │ tmux/iTerm pane   │
        │ ZERO context │      │ stall 600s        │           │ SendMessage(name) │
        │ model: re()  │      │ outputFile bY(id) │           │  → pendingMessages│
        └──────────────┘      │ se()→task_notif ──┼─► surfaces │  (next round)     │
        ┌──────────────┐      │  (queue mode=next)│   as USER  └──────────────────┘
        │ FORK         │      └───────────────────┘   msg later
        │ inherits ctx │       BG infra: rendezvous .sock + rv/pty/claim auth tokens
        │ +cache       │       (self-deleting token file)
        │ no recursion │  isolation:worktree → agent-{id} (kept if dirty)
        └──────────────┘  CRON → .claude/scheduled_tasks.json · RemoteTrigger → claude.ai
```

## 6. Context budget zones + compaction  → [03](03-context-and-compaction.md)

```
 200k window, reserve 20k → budget 180k:
 0 ───────────────────── 147k ──────── 167k ────── 177k ──── 180k ──── 200k
 |         OK            | WARN        | COMPACT   | BLOCKED | reserved output
                     budget-33k     budget-13k   budget-3k

 COMPACT fires:  summarize RECENT msgs (9-section prompt, TEXT-ONLY)
   ─► keep: compact_boundary · is_compact_summary · messagesToKeep ·
            re-read 5 most-recent files (≤50k tok) · reset REPL/nested-memory
   microcompact (separate): clear OLD tool-result content if saves ≥20k tok
   speculative: precompute ~20% early ; circuit-breaker after 3 failures
```

## 7. Model client / provider selection + credentials  → [04](04-model-client-and-providers.md)

```
                 l8() first truthy CLAUDE_CODE_USE_* wins
   bedrock > foundry > anthropicAws > mantle > vertex > firstParty
      │         │          │            │         │          │
   SigV4 /   Azure      AWS SigV4    AWS SigV4  Google ADC  API_KEY/AUTH_TOKEN/OAuth
   bearer    DefaultAzure  +workspace            (file→gcloud  (→ apiKeyHelper → keychain)
   token     Credential                          →GCE meta)
      │      (Env→WI→MI→CLI…)                         │
   AWS chain: env→sso→ini→process→tokenFile→ECS/IMDS  │
   region: AWS_REGION→DEFAULT→us-east-1               region: CLOUD_ML_REGION→us-east5
      └──────────── model-id table uz: per-provider id column ────────────┘
   tiers: main(Opus 4.8 / Sonnet 4.6) · small/fast(Haiku 4.5) · subagent · classifier
   caching: ephemeral breakpoints on system prompt / CLAUDE.md / tools  (5m / 1h)
```

## 8. Permissions decision flow  → [05](05-permissions-and-controls.md)

```
   tool call ─► PreToolUse hooks ─[deny]─► DENY (bypasses canUseTool)
        │ allow/ask/none → re-validate (deny-rule overrides hook)
        ▼  INNER CORE aSO:
   1 deny rules (all sources, Ap6 order) ─► DENY   ◄ deny ALWAYS wins
   2 ask rules                            ─► ASK
   3 tool.checkPermissions  deny/ask/passthrough
   4 MCP ceiling: blocked(filtered) / ask / allow
   5 mode: bypass|plan+bypass ─► ALLOW   (EXCEPT dangerous rm ─► ASK)
   6 allow rules ─► ALLOW
   7 else ─► coerce to ASK
        ▼  OUTER X4_:
   dontAsk→DENY · auto→classifier(LLM) · headless→DENY(asyncAgent) · else→prompt
        ▼  ASK path: PermissionRequest hook ⟂ SDK can_use_tool ⟂ TUI prompt
   ALLOW / DENY  (+ updatedInput / updatedPermissions)
```

## 9. Bash command safety pipeline  → [06](06-safety-and-validation.md)

```
   command ─► PARSE (in-proc bash grammar WC→CO3; >10k chars or ERROR node = unsafe)
        ─► SPLIT subcommands (cA: && || | ; & \n)
        ─► INJECTION CHECK (BaK: ` $( ${ } $VAR =( {a,b} ; SSO/CSO metachars)
        ─► LLM PREFIX EXTRACTION (tengu_bash_prefix; --help fast-path)
              → prefix | "none" | command_injection_detected | shell-name→dangerous
        ─► RULE MATCH (exact ▸ prefix deny ▸ ask ▸ allow, per subcommand)
        ─► DANGER DETECTORS (Q06 rm critical-path · c06 /dev/tcp,UNC · sed · cd+rm)
              └─► ASK / DENY (non-auto-allowable)
        ─► READ-ONLY AUTO-ALLOW (l06: all verbs read-only, safe redirs/env)
        ─► SANDBOX AUTO-ALLOW (acK/dhO: reject /dev/tcp, env-write, heredoc, cd+rm)
        ─► else PASSTHROUGH → "requires approval" → user prompt
```

## 10. OS sandbox (the jail)  → [06](06-safety-and-validation.md) §5

```
   Bash command (sandboxed)
        macOS                              Linux
   sandbox-exec -p <SBPL profile>     bwrap --ro-bind / / --bind <writable>
   default-deny; allow process-exec,    --unshare-net/-pid + seccomp(block unix sock)
   mach-lookup/sysctl allowlist,         + in-namespace socat ─► host proxy
   file read/write subpaths,             force-deny .gitconfig/.bashrc/.mcp.json/.git/hooks
   network-outbound → local proxy only        │
        └───────────────► MITM proxy ◄─────────┘  (domain allow/deny enforced here,
                          allowedDomains/deniedDomains/allowManagedDomainsOnly)
```

## 11. System prompt + attachments / system-reminders  → [11](11-system-prompt-and-attachments.md)

```
   ONCE (cached):  mL() ─► identity·security·tone·concise·doing-tasks(VERSION)·
                          output-style·tools·CLAUDE.md·<env>·git-snapshot
                          → request `system` (cache_control ephemeral)

   EVERY TURN:     miK getAttachments ─ ~30 producers, parallel, 1s budget ─►
                   todo·memory·file-freshness·plan/auto·diagnostics·token-usage·
                   queued-commands·skill/agent/mcp listings·relevant-memories·…
                   each ─► T0(): <system-reminder>…</system-reminder>
                   ─► isMeta:true USER-role message  (framed "context, not instructions")
```

## 12. MCP integration  → [12](12-mcp-extensibility-memory.md) §1

```
   config (managed > local > project .mcp.json > user > plugin .mcpb)
     [approval gate] ─► connect (batch 3 local / 20 remote)
        transports: stdio · sse · http · ws · sdk · claudeai-proxy · sse-ide/ws-ide
        initialize → capabilities(roots,elicitation) → notifications/initialized
        OAuth: PKCE→DCR→refresh (.oauth_refresh.lock) ; XAA enterprise SSO
        ▼
   tools/list → validate → wrap mcp__server__tool (mcpInfo, annotations.*Hint)
        merge with built-ins → perm-filter (effectiveMaxPermission ceiling)
   resources/list|read · prompts/list|get → /mcp__server__prompt
   IDE-over-MCP: ~/.claude/ide/<port>.lock → mcp__ide__{executeCode,getDiagnostics}
```

## 13. Extensibility: skills / commands / plugins / hooks  → [12](12-mcp-extensibility-memory.md) §2–3

```
   ONE frontmatter format (parser NY) ── 3 flavors: skill | slash-command | output-style
     fields: name·model·allowed-tools·argument-hint·context(inline|fork)·user-invocable·hooks
        │  Skill tool: context:fork→subagent ; inline→expand ($ARGUMENTS/$n)
        ▼
   PLUGINS plugin.json ─► commands/ agents/ skills/ hooks/ output-styles/ themes/ .mcp.json
        manifest shadows directory ; namespaced plugin:skill / /plugin:command
        ▼
   MARKETPLACES: url|github|git|npm|file|directory → name@marketplace
        governance: strictKnownMarketplaces / blockedMarketplaces (policy-only)

   HOOKS (29 events): PreToolUse PostToolUse(+Failure,Batch) Subagent* Pre/PostCompact
     Permission* Setup Task* Elicitation* Worktree* Cwd/File/Config Session* Stop* …
     types: command(shell) | prompt(LLM) → permissionDecision / decision / additionalContext
```

## 14. Communication / transport topology  → [07](07-communication-and-transport.md)

```
        ANTHROPIC CLOUD / CCR  (api.anthropic.com · /v1/code/sessions · work/poll · egress)
            ▲ ingress token   ▲ worker_epoch   ▲ workSecret    ▲ egress proxy
   ┌────────┴──────┐  ┌────────┴───────────────┴───────────────┴──┐
   │ REMOTE BRIDGE │◄─┤            MAIN CLI PROCESS                 │
   │ (web/mobile)  │  │ agent loop → event stream (Hn8 + QueryEvents)│
   │ REATTACH_SEQ  │  │ command queue jf3 (now/next/later)          │
   └───────────────┘  │ SDK stdout: stream-json                     │
                      └──┬──────────────┬──────────────┬────────────┘
              rendezvous │ rvAuth       │ PTY ptyAuth  │ SSE/WS (ide lock)
                      ┌──▼──────────────▼──┐        ┌──▼──────────────┐
                      │ PTY HOST            │        │ IDE / EDITOR    │
                      │ heartbeat 60s       │ spawns │ MCP over SSE/WS │
                      │  └ BACKGROUND WORKER│        └─────────────────┘
                      └─────────────────────┘  claimAuth → adopt spare
              principle: auth tokens NEVER reach the shell (FD / in-proc OAuth / temp file)
```

## 15. Telemetry data flow  → [08](08-observability-and-telemetry.md)

```
   Claude Code
     ├─ tengu_* events ─[CI()/l8() gate]─► api.anthropic.com/api/event_logging/v2/batch
     │                                     (+ Datadog allowlist if firstParty & !byoc-off)
     │     payload: deviceId·email(ALWAYS)·org·acct·session·env-fingerprint
     ├─ OTEL signals ─[CLAUDE_CODE_ENABLE_TELEMETRY]─► your OTLP collector
     │     metrics(60s) · traces(5s) · logs(5s)
     │     privacy gates (ALL OFF): LOG_USER_PROMPTS/TOOL_CONTENT/DETAILS/RAW_API_BODIES
     │     headers via otelHeadersHelper (rotating tokens)
     └─ GrowthBook flags ─[!DISABLE_GROWTHBOOK]─► api.anthropic.com (remoteEval, 6h poll)
   opt-outs: DISABLE_TELEMETRY · DO_NOT_TRACK · DISABLE_ERROR_REPORTING · DISABLE_GROWTHBOOK
```

---

## 16. HOLISTIC MASTER DIAGRAM — the whole system, one picture

> This diagram shows the **structure** (boot → loop → four planes). For how the components
> **interact** — the calls, data, and feedback loops between them — see
> [LOGICAL-ARCHITECTURE.md](LOGICAL-ARCHITECTURE.md).

**How to read it:** top-to-bottom. `BOOT` runs once. Then `THE AGENT LOOP` repeats for
every message — each numbered step `1…7` calls into one of the **four planes** drawn
below it (follow the `→ PLANE` tag). The three **cross-cutting layers** and `SHUTDOWN`
wrap around everything. Every box maps to a per-concept diagram above and a dossier file.

```
 ╔═════════════════════════════════════════════════════════════════════════════════════╗
 ║  BOOT  (runs once)                                                                  ║
 ║  load settings (user < project < local < flag < policy)  →  choose provider + auth  ║
 ║  →  load tools / skills / agents  →  connect MCP  →  render the terminal UI         ║
 ╚════════════════════════════════════════╤════════════════════════════════════════════╝
                                          │  session ready
              you type ─► TUI ─► command queue  (now / next / later)
                                          │
 ┌──────────────────────  THE AGENT LOOP   ·   one turn, repeats  ─────────────────────┐
 │                                                                                     │
 │   1  TRIM    → CONTEXT     near the token budget? summarise + re-read recent files  │
 │   2  PROMPT  → CONTEXT     build system prompt + CLAUDE.md/memory + ~30 reminders   │
 │   3  SEND    → MODEL I/O   stream the request to the chosen model & provider        │
 │   4  RECV                  model streams back:  text · thinking · tool calls        │
 │   5  GATE    → CONTROL     each tool call: hooks → rules → sandbox → allow/deny/ask │
 │   6  RUN     → EXECUTION   run allowed tools  (read-only parallel · writes serial)  │
 │   7  FEED                  add tool results + queued messages ─► back to step 1     │
 │                                                                                     │
 │            no tools left  ─►  emit final RESULT  { success | error_* }              │
 └─────────────────────────────────────────────────────────────────────────────────────┘
              ▼  the loop calls into these FOUR PLANES  ▼

 ┌─ CONTEXT  · what the model sees ───────┐   ┌─ MODEL I/O  · talk to the model ──────┐
 │  system-prompt assembly                │   │  provider switch:  firstParty /       │
 │  attachments → <system-reminder>s      │   │    Bedrock / Vertex / Foundry / …     │
 │  CLAUDE.md  +  auto-memory             │   │  streaming  ·  retry & fallback ladder│
 │  compaction (keep it under budget)     │   │  prompt caching  ·  model tiers       │
 └────────────────────────────────────────┘   └───────────────────────────────────────┘
 ┌─ CONTROL  · may this tool run? ────────┐   ┌─ EXECUTION  · do the work ────────────┐
 │  permissions  (deny > ask > … > allow) │   │  tools: Read Edit Write Bash Grep Glob│
 │  bash safety pipeline                  │   │  sub-agents: fork · background · teams│
 │  OS sandbox  +  MITM egress proxy      │   │  MCP tools (stdio/sse/http/ws/sdk/ide)│
 │  hooks (29 events)                     │   │  file-history / rewind                │
 └────────────────────────────────────────┘   └───────────────────────────────────────┘

   ── cross-cutting · active on EVERY turn, around the loop ──────────────────────────
     COMMUNICATION   event stream (stream-json)  ↔  SDK · remote bridge · PTY · IDE
     OBSERVABILITY   tengu_* → Anthropic    ·    OTEL → your collector    ·  GrowthBook
     GOVERNANCE      ~648 env vars  ·  kill switches (q_ / P4)  ·  managed-settings policy

 ╔═════════════════════════════════════════════════════════════════════════════════════╗
 ║  SHUTDOWN   run SessionEnd hooks (1.5s)  →  flush telemetry (30s)  →  tear down     ║
 ║             IDE / MCP / LSP  →  reset terminal                                      ║
 ╚═════════════════════════════════════════════════════════════════════════════════════╝
```

### The four planes in one sentence each
- **CONTEXT** — decides *what the model sees*: the system prompt, the per-turn
  `<system-reminder>` attachments, project memory, and compaction to stay under budget.
- **MODEL I/O** — *talks to the model*: picks a provider, streams the request, and handles
  retries/fallbacks and caching.
- **CONTROL** — *decides whether each tool may run*: permissions, the Bash safety pipeline,
  the OS sandbox, and hooks. **This is the security boundary.**
- **EXECUTION** — *does the work*: the built-in tools, sub-agents, MCP tools, and the
  file-history that makes edits reversible.

### What ties it together
The **AGENT LOOP is the spine**; everything else is something it calls. CONTEXT and the
model's reply flow *in*; CONTROL+EXECUTION turn tool calls into results that flow *back*.
COMMUNICATION carries it all to the user/SDK/IDE, OBSERVABILITY watches it, and GOVERNANCE
(env vars, kill switches, managed policy) silently shapes every box.
