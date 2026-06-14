# Logical Architecture — How the Components Interact

> The atlas in [DIAGRAMS.md](DIAGRAMS.md) shows *what the parts are*. **This file shows
> how they talk to each other** — the calls, the data on each edge, and the feedback loops.
> Read §A for the map, §B for the numbered edge legend, §C for the four flows that matter
> most, and §D for "which diagram answers my question".

Every numbered edge `①②③…` is defined once in the legend (§B) and reused in the flows (§C).

---

## A. The interaction map — the AGENT LOOP is the hub; everything is a call to/from it

```
                      GOVERNANCE  ⓰   managed-policy > flag > local > project > user · env · flags
                                  │   configures every gate, client & sandbox  (top-down, policy wins)
   CONTEXT PLANE                  ▼                                           MODEL I/O
 ┌────────────────┐   ④ build request   ┌──────────────────────┐   ⑥ stream   ┌────────────────┐
 │ Context Mgr    │────────────────────►│                      │─────────────►│ Model Client   │
 │ System-prompt  │   ③ budget? / ⑤     │      AGENT  LOOP     │              │ Provider (l8)  │
 │ Attachments    │◄────────────────────│      ── the hub ──   │◄─────────────│ → CLOUD  API   │
 │ Message History│   rewritten history │  ③budget ④build ⑥send │  ⑦ reply +   └───────┬────────┘
 └────────────────┘                     │  ⑧dispatch ⑨gate ⑪run │    usage      ⑬ usage │ feeds
   ▲ reads & writes the transcript      │  ⑭append  ↺ next_turn  │              next ③  ◄┘
   │                                    └──┬─────────┬────────┬──┘
   │ ① prompt                        ⑨/⑪ │    ⑫    │     ⓱  │ events
   │ ⑮ bg result                     tool │   spawn │        ▼
 ┌─┴──────────────┐  ②                    ▼         ▼   ┌──────────────────────────────────────┐
 │ USER / TUI  ⟷  │──────────────────► (see below)     │ EVENT STREAM → TUI · SDK(stream-json) │
 │ COMMAND QUEUE  │◄── ⓱ events                         │              · remote bridge · IDE    │
 │ now/next/later │◄── ⑮ task_notification (bg)         └──────────────────────────────────────┘
 └────────────────┘
                    CONTROL + EXECUTION (what ⑨/⑪/⑫ reach)
 ┌──────────────────────┐  ⑨ gate   ┌──────────────┐  ⑫ spawn   ┌──────────────────────────────┐
 │ PERMISSION ENGINE    │◄──────────│ TOOL  RUNNER │───────────►│ SUB-AGENT MANAGER            │
 │  ◄⑩ hooks · policy   │           │ RO ∥ ·       │            │  fresh · fork · background    │
 │     rules · MCP-ceil │──allow/──►│ writes serial│◄── ⑫ inline─┤  → child runs the SAME loop ↺ │
 └──────────────────────┘   deny    └──────┬───────┘   result   └───────────────┬──────────────┘
                                       ⑪ │ call                       ⑮ bg result → COMMAND QUEUE
                                          ▼
 ┌─────────────────────────────────────────────────────────────┐   ⑭ tool_result → Message History
 │ TOOLS  Read·Edit·Write·Bash·Grep·Glob·WebFetch·TodoWrite·…   │──────────────► back into the LOOP ↺
 │   Bash → safety pipeline → SANDBOX + MITM egress proxy        │
 │   Edit/Write → read-before-write + FILE-HISTORY (/rewind)     │
 │   MCP tool → MCP CLIENT → MCP servers                         │
 └─────────────────────────────────────────────────────────────┘
                      OBSERVABILITY  ⓲   taps every box  →  tengu_* → Anthropic · OTEL → your collector
```

**The six relationships (each spoke of the hub):**

1. **LOOP ⟷ USER/QUEUE** `①②⑮⓱` — prompts come in via the queue (priority `now/next/later`);
   every produced message goes out via the event stream; background-agent results re-enter
   through the queue as `task_notification`.
2. **LOOP ⟷ CONTEXT** `③④⑤⑬` — before each turn the loop asks the Context Mgr "are we near
   budget?"; if so it compacts; **response token-usage feeds back into that budget check
   (⑬→③)** — this loop *is* context management. The system prompt (cached) + memory +
   per-turn reminders are assembled here.
3. **LOOP ⟷ MODEL I/O** `⑥⑦` — streams the request to a provider (`l8`) and receives
   `text/thinking/tool_use + stop_reason + usage`, with a retry/fallback ladder.
4. **LOOP ⟷ TOOL RUNNER → CONTROL** `⑧⑨⑩⑪` — each `tool_use` is gated by the Permission
   Engine (hooks → rules → MCP-ceiling → mode) before the runner executes it (read-only in
   parallel, writes serial).
5. **TOOL RUNNER ⟷ EXECUTION** `⑪⑭` — tools do the work (Bash jailed by the sandbox, edits
   snapshotted by FileHistory, MCP tools proxied to servers) and return `tool_result`.
6. **TOOL RUNNER ⟷ SUB-AGENTS** `⑫⑮` — the Task tool spawns a child that runs the *same*
   loop recursively; it returns either inline (`⑫`, sync) or via the queue (`⑮`, background).

Cross-cutting: **GOVERNANCE ⓰** configures every gate/client/sandbox from the top;
**OBSERVABILITY ⓲** taps every box from the bottom.

---

## B. Interaction legend (every edge: who → who, when, what flows)

| # | From → To | When | What flows / why |
|---|-----------|------|------------------|
| ① | User/TUI → **Command Queue** | you press enter (even mid-turn) | `{prompt, priority: now\|next\|later, pastedContents}` |
| ② | Command Queue → **Agent Loop** | each turn boundary | `getCommandsByMaxPriority("next")` drains queued msgs into the turn's history |
| ③ | Agent Loop → **Context Mgr** | start of every turn | "current tokens vs window → status = ok/warn/compact/blocked?" |
| ④ | Context Mgr → **History + readFileState** | status = compact | summarize RECENT msgs *(separate 1-turn model call, TEXT-ONLY)*; snapshot readFileState |
| ⑤ | Context Mgr → **Message History** | after summary | rewrite = `[compact_boundary + is_compact_summary + messagesToKeep]` + **re-read 5 most-recent files** (≤50k tok); microcompact variant clears OLD tool-result content (≥20k saved) |
| — | **System Prompt (mL)** ◄ Memory | once, then cached | identity·security·tone·`<env>`·git + CLAUDE.md/rules/@import → the cached `system` block |
| — | **Attachments (miK)** ◄ files/todo/plan/memory/listings | **every turn** | ~30 producers (parallel, 1s budget) → `<system-reminder>` `isMeta` user msgs |
| ⑥ | Agent Loop → **Model Client → Provider(l8) → Cloud** | send | streamed `request = {cached system, tools, (compacted) history, attachments, betas, cache_control}` |
| ⑦ | Cloud → **Model Client → Agent Loop** | streaming | SSE deltas → `text · thinking · tool_use`; `stop_reason`; `usage`. Retry/fallback on 429/529/overflow (tombstone + re-stream, may swap model chain) |
| ⑧ | Agent Loop dispatch on **stop_reason** | reply done | `tool_use`→gate/run; `max_tokens`→recovery inject; clean+no-tools→Stop hooks→`completed`/loop; malformed→retry |
| ⑨ | Tool Runner → **Permission Engine (aSO)** | per tool_use | `checkPermissions(tool, input)` |
| ⑩ | Permission Engine ◄ **Hooks / Settings-Policy / MCP ceiling** | during gate | `PreToolUse` hook may deny/allow/ask (overrides); deny>ask>allow rules in `Ap6` precedence; MCP `effectiveMaxPermission` caps |
| — | Permission Engine → **User/SDK** | result = ask | prompt the user (or SDK `canUseTool` / `permissionPromptTool`); allow/deny may carry `updatedInput` |
| ⑪ | Tool Runner → **Tools.call()** | allowed | read-only/concurrency-safe run in **parallel**; mutating run **serial** (barrier) |
| — | Bash → **Safety Pipeline → Sandbox → egress proxy** | bash | parse→inject-check→LLM-prefix→rules→danger→jail; network via MITM proxy |
| — | Edit/Write → **readFileState + FileHistory** | file write | read-before-write guard; snapshot prior content by msg-UUID (enables `/rewind`); LSP `didChange`→diagnostics |
| ⑪ | Tool → **MCP Client → MCP server** | MCP tool | `tools/call` over stdio/sse/http/ws; result back |
| ⑫ | Tool Runner → **Sub-agent Mgr** ; child → loop | Task (sync) | spawn child Agent Loop (fresh seed / fork inherits ctx+cache); **its final message** returns inline as the tool_result |
| ⑭ | Tools → **Tool Runner → Agent Loop** | tool done | `tool_result{content, is_error}`; `PostToolUse` hook fires; appended to history → `transition:next_turn` → back to ③ |
| ⑮ | Sub-agent (bg) → **Command Queue** | background agent finishes | `se()` → `task_notification` enqueued `mode=next` → surfaces as a user-role msg next turn (→ ②) |
| ⑬ | Model Client → **Context Mgr (budget)** | each response | `usage{input, output, cache}` accumulates → **feeds the next ③ budget check** (the context-management feedback loop) |
| ⓰ | Governance → **all gates/clients** | startup + on change | settings precedence (policy wins) + env (~648) + GrowthBook gates configure permissions, sandbox, provider, hooks, features |
| ⓱ | Agent Loop → **Event Stream → clients** | every message | yields `assistant/user/tool_result/system/tombstone/stream_event` as stream-json → TUI · SDK · remote bridge · IDE · PTY |
| ⓲ | All components → **Observability** | continuously | `tengu_*` → Anthropic event log; OTEL metrics/traces/logs → your collector (privacy-gated) |

---

## C. The four flows that matter most

### C-1. One turn, end to end (the spine, across all components)

```
 QUEUE        AGENT LOOP            CONTEXT             MODEL→CLOUD        PERMISSIONS        TOOLS / EXEC
   │  ① prompt   │                     │                    │                  │                  │
   ├────────────►│ ② drain queue       │                    │                  │                  │
   │             │ ③ budget check ────►│                    │                  │                  │
   │             │                     │ ④ compact? summarize (1-turn model call)                  │
   │             │◄────────────────────┤ ⑤ rewrite history + re-read 5 files                       │
   │             │ ④ build request ───►│ system(cached)+memory + ~30 <system-reminder>s            │
   │             │◄────────────────────┤                    │                  │                  │
   │             │ ⑥ stream ───────────┼───────────────────►│ l8 → provider → API                  │
   │             │◄────────────────────┼─ ⑦ text/thinking/tool_use + stop_reason + usage ─┤        │
   │             │ ⑬ usage ───────────►│ (accumulate → next ③)                 │                  │
   │             │ ⑧ for each tool_use:│                    │                  │                  │
   │             ├─────────────────────┼────────────────────┼─ ⑨ checkPermission ►│               │
   │             │                     │                    │   ◄⑩ hooks / rules / MCP-ceiling      │
   │             │◄────────────────────┼────────────────────┼─ allow / deny / ask ┤               │
   │             ├─────────────────────┼────────────────────┼──────────────────┼─ ⑪ call() ──────►│ RO ∥ / writes serial
   │             │                     │                    │                  │   Bash→sandbox     │
   │             │                     │                    │                  │   Edit→filehistory │
   │             │◄────────────────────┼────────────────────┼──────────────────┼─ ⑭ tool_result ──┤
   │             │ ⑭ append → history ; transition:next_turn ↺ (back to ③)      │                  │
   │             ├─────────────────────────────────────────────────────────────┼──── ⓱ yield msgs ───► clients
   │◄─ ⑮ bg task_notification (mode=next) ──────────────────────────────────────┘                  │
   │             │ ⑧ no tools + clean → Stop hooks → done → final RESULT {success|error_*}          │
```

### C-2. Context-management lifecycle (the feedback loop, end to end)

```
   every response ── ⑦ usage{input,output,cache} ──► token accumulator
                                                          │
                                                          ▼ ③ before next turn
                        ┌──────────── status = pnK(tokens, window) ──────────────┐
                        │  OK (<warn)   WARN (−33k)   COMPACT (−13k)   BLOCKED (−3k) │
                        └──────┬───────────┬───────────────┬──────────────┬────────┘
                          proceed      warn UI        ▼ compact         hard stop
                                                ┌──────────────────────────────┐
                                                │ ④ summarize RECENT messages   │  (separate model
                                                │    via the 9-section prompt   │   call, maxTurns:1,
                                                │    "TEXT ONLY, no tools"      │   skipCacheWrite)
                                                └───────────────┬──────────────┘
                                                                ▼ ⑤ rewrite Message History:
                          keep ► compact_boundary · is_compact_summary · messagesToKeep (recent verbatim)
                          re-hydrate ► snapshot readFileState → re-read the 5 most-recent files (≤50k tok)
                          reset ► REPL VM · nested-memory · discovered-tools carried on the boundary
                                                                │
                                  microcompact (lighter, separate): replace OLD tool_result *content*
                                  with "[Old tool result content cleared]" if it saves ≥20k tokens
                                                                │
   what the model sees each turn  =  ┌─ system prompt (built ONCE, cached) ── mL ◄ CLAUDE.md/memory ──┐
                                     ├─ message history (possibly just-compacted) ────────────────────┤
                                     └─ attachments (rebuilt EVERY turn) ── miK → ~30 <system-reminder>┘
```

### C-3. A tool call: gate → execute → result

```
   assistant tool_use ─► Tool Runner.addTool() ─► schema safeParse ─[bad]─► <tool_use_error>
        │ ok
        ▼ ⑨
   ┌──────────────────────────── PERMISSION ENGINE (aSO) ────────────────────────────┐
   │  PreToolUse hook ─[deny]─► DENY (skips everything)                                │
   │  else: ⑩ deny-rules(ALL sources) ► ask-rules ► tool.checkPermissions ►            │
   │        MCP ceiling ► mode(bypass/plan) ► allow-rules ► else ASK                   │
   │  ASK ► user prompt  /  SDK canUseTool  /  permissionPromptTool   (may updatedInput)│
   └───────────────┬─────────────────────────────────────────────────────────────────┘
            allow  │  deny ► tool_result is_error
                   ▼ ⑪
   ┌──── Tool Runner schedules: read-only ∥ parallel · mutating = serial barrier ─────┐
   │  Bash  ─► safety pipeline ─► OS sandbox ─► MITM egress proxy                       │
   │  Edit/Write ─► read-before-write guard ─► FileHistory.snapshot(uuid)  (→ /rewind)  │
   │  MCP tool ─► MCP Client ─► server (tools/call)                                     │
   │  Task ─► Sub-agent Manager (see C-4)                                               │
   └───────────────┬─────────────────────────────────────────────────────────────────┘
                   ▼ ⑭  tool_result {content, is_error}  +  PostToolUse hook
            appended to Message History ─► next_turn (back to the model)
```

### C-4. Sub-agent round-trip (recursion + return paths)

```
   parent Agent Loop ── Task tool ──► ⑫ Sub-agent Manager (taskRegistry)
        │                                   │  pick type & model (subagent_type, re())
        │                                   ▼
        │                     ┌─ FRESH ─ seed = [prompt] only (ZERO context), sysprompt VI_
        │                     ├─ FORK  ─ inherits parent ctx + prompt cache, worker directive
        │                     └─ BG    ─ detached; rendezvous socket + 3 auth tokens
        │                                   │
        │                          child runs the SAME Agent Loop ↺ (all of C-1 recursively,
        │                          its own context/permissions/tools; no recursive forks)
        │                                   │
        │   sync (Task)  ◄── ⑫ final assistant message returned inline as the tool_result
        └─ background    ◄── ⑮ se() → <task_notification> → Command Queue(mode=next)
                              → surfaces in the PARENT as a user-role message next turn (→ ②)
   teammates (flat roster): SendMessage(name) → target's pendingMessages, delivered next round
```

---

## D. "Which part answers my question?"

| Your question | Where it's answered |
|---|---|
| What is the overall control flow of a turn? | §A hub + **C-1** |
| How is the model request assembled (system vs history vs reminders)? | §B (mL / miK rows) + **C-2** bottom box |
| When does it compact, and what survives? How does token usage drive it? | **C-2** (the ⑬→③ feedback loop) |
| Why is the system prompt cached but reminders rebuilt every turn? | **C-2** bottom: system = once/cached, attachments = every turn |
| How is a tool authorized — hooks vs rules vs mode vs MCP? | edge ⑩ + **C-3** permission box |
| Read-only parallel vs serial writes — who decides? | edge ⑪ + **C-3** scheduler line |
| How do edits become reversible? | **C-3** `FileHistory.snapshot` → `/rewind` |
| How do sub-agents get context and return results? | **C-4** (fresh/fork/bg; inline ⑫ vs queue ⑮) |
| How does background work surface back to me? | edges ⑮ → ② (task_notification → queue) |
| Where does MCP plug in? | edge ⑪ (Tool → MCP Client → server) |
| How do settings/policy/env change behavior? | edge ⓰ (governance configures every gate) |
| What leaves the process, and to whom? | edge ⓱ (event stream) + edge ⓲ (telemetry) |
| What is the security boundary? | the CONTROL path: ⑨ permissions → ⑩ hooks/policy → sandbox (C-3) |

---

### Refinement log (iterated to completeness)
1. **v1** — structural planes only (became [DIAGRAMS.md §16](DIAGRAMS.md)). *Gap: parts, not interactions.*
2. **v2** — added a hub-and-spoke interaction map with labeled edges.
3. **v3** — added the numbered legend (§B): every edge states *who→who, when, what*.
4. **v4** — added the four flows (§C); checked against the question-checklist (§D) and added
   the **⑬→③ usage→budget feedback loop**, the **system-cached-vs-attachments-per-turn**
   split, **sync ⑫ vs background ⑮** sub-agent returns, and **FileHistory/rewind**.
5. **v5** — added §D so the artifact is self-checking: every common question maps to a region.
6. **v6** — **rebuilt §A** from a cramped wire-graph into a clean hub + six labeled
   relationships (no nested boxes, single arrows), so the headline map is readable on its own.
