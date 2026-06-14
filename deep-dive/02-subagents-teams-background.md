# 02 — Sub-Agents, Forks, Teams & Background Tasks

All line numbers reference `../raw/cli_bundle.pretty.js`.

## 1. The Agent/Task tool (`Fb6`) — spawn mechanics

Definition `Fb6=c9({...})` at L422217. Name `G9="Agent"`, alias `Cg="Task"`.
`searchHint:"delegate work to a subagent"`, `maxResultSizeChars:1e5`.

**Input schema** (layered, lazy):
- `MXO` (422175): `description`, `prompt`, `subagent_type?`, `model?`, `run_in_background?`
- `XXO` (422178): + team fields (`name`, `team_name`, `mode`) + `isolation:enum(["worktree"])` + `cwd`
- `m7q` (422197): the actual `inputSchema` — `XXO` minus `cwd`; strips `run_in_background` if `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` or fork enabled

**Model enum** (422176): `k.enum(["sonnet","opus","haiku","fable"]).optional()`. Precedence:
per-call param > agent-definition frontmatter > inherit from parent. **Ignored for forks**
(forks always inherit).

**Output schema** `PXO` (422207): union of
`{status:"completed", …}` (sync) or
`{status:"async_launched", agentId, resolvedModel?, prompt, outputFile, canReadOutputFile?}` (background).

### Message-history seeding (the crux)

- **Fresh agent** (else branch, 422438): system prompt via `VI_([systemPrompt], model, ...)`
  (601497). Seed messages = just the prompt: `a=[U6({content:H})]` (422456). **Zero
  conversation context.** `VI_` prepends a fixed **Notes** block (cwd resets between bash
  calls / use absolute paths / no emojis / return findings directly, don't Write report
  .md files).
- **Fork** (422427): inherits the parent's rendered system prompt + prompt cache; seed
  messages from `Am8(H,j)` (227160). Launched with `forkContextMessages:w.messages` and
  `useExactTools:!0`.

### Model resolution `re` (301009), precedence

1. **`CLAUDE_CODE_SUBAGENT_MODEL`** — global override. `"inherit"` → parent model;
   else if not in allowlist (`N4`) warn + inherit.
2. per-call `model` param
3. agent-definition `model` frontmatter (`l$H`)
4. default → parent `mainLoopModel`

`l$H` special-cases **Explore** to `"haiku"` unless GB flag `tengu_quartz_heron` flips it.
The `model` param is suppressed in **coordinator mode** (`dg()` = `CLAUDE_CODE_COORDINATOR_MODE==="1"`).

### agentType resolution

- `i4_` (486005): normalize (NFKC → lowercase → strip whitespace/dashes/underscores) for fuzzy match.
- `call` lookup (422309): `R.find(f=>f.agentType===XH)`, default `general-purpose`. On miss, normalize-rematch: one match → use it (`tengu_subagent_type_normalized`), multiple → throw `AgentTypeError` "ambiguous", zero → "not found. Available agents: …".
- Error classes: `EI_`=AgentTypeError, `gGH`=AgentPreconditionError.
- `CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS` (485554) + `u8()` (SDK) → empties the built-in list.

## 2. Built-in agent types

| Agent | id | agentType | tools | model | Notes |
|---|---|---|---|---|---|
| General-purpose | `zAH` (418109) | `general-purpose` | `["*"]` | inherit | default when type omitted |
| Explore | `$KH` (305154) | `Explore` | all except `[Agent,Edit,Write,NotebookEdit,ExitPlanMode]` | `haiku` (or inherit via `tengu_quartz_heron`) | `omitClaudeMd:true`; read-only |
| Plan | `im6` (477428) | `Plan` | same as Explore | `inherit` | `omitClaudeMd:true`; read-only architect |
| Fork | `Lx` (227256) | `fork` (`Ui`) | `["*"]` | inherit | `maxTurns:200`, `permissionMode:"bubble"`, empty sysprompt |

**Plan-mode v2 fan-out:** `CLAUDE_CODE_PLAN_V2_AGENT_COUNT` (`yoK`, clamp 1–10, default
1, or 3 for max/enterprise/team plans) and `CLAUDE_CODE_PLAN_V2_EXPLORE_AGENT_COUNT`
(`voK`, clamp 1–10, default 3).

**Custom agents** from `.claude/agents/*.md` (`bsK`, 485816): YAML frontmatter `name`→type,
`description`→whenToUse, `tools`/`disallowedTools`, `model` (`inherit` special),
`permissionMode`, `maxTurns`, `isolation`, `memory`, `mcpServers`, `hooks`. Plugin agents
ignore `permissionMode`/`hooks`/`mcpServers`.

## 3. Fork subagents (`CLAUDE_CODE_FORK_SUBAGENT`)

Exports (227122): `isForkSubagentEnabled→vp`, `buildForkedMessages→Am8`,
`FORK_SUBAGENT_TYPE→Ui("fork")`.

- **Enablement** `T$3()` (227125): disabled in coordinator mode; env truthy → `"env"`,
  falsy → `"disabled"`, disabled under SDK; else GB gate `tengu_copper_fox`.
- **Context inheritance** (422427): reuses parent rendered system prompt + **prompt
  cache** ("shares your cache"); `replHydration:{kind:"fork", log:[...parent replayLog]}`.
- **Seed** `Am8` (227160): clones the triggering assistant message, converts each
  `tool_use` block to a `tool_result` stub ("Fork started — processing in background"),
  appends a `<worker-fork>` directive ("You are a worker fork; execute ONE directive then
  stop; do NOT spawn subagents; one-shot; stay in scope").
- **Isolation rules:** forks can't use `isolation:"remote"`; **no recursive forks**
  (detected via the fork marker tag `Ym8`).

## 4. Worktree isolation (`isolation:"worktree"`)

Tools `EnterWorktree` (`pzH`, 429520) / `ExitWorktree` (`uD6`, 429770). `EnterWorktree`
deferred when `CLAUDE_CODE_SESSION_KIND==="bg"`.

In the Agent tool, `isolation==="worktree"` → `EmH(zKq(id))` creates an **agent
worktree** `agent-{id}`. Creation `dI_` (599970): `WorktreeCreate` hook or `git worktree
add` at `baseRef` ("fresh"=origin/default, "head"=current HEAD), optional sparse checkout.

**Cleanup** (`mHH`, 600459) is **skipped (worktree kept)** if: hook-based; uncommitted
changes (`git status --porcelain`); commits diverge from base; or cleanup `source` not in
`exit_tool/exit_dialog/job_delete_force/agent_tool`. Removal: `git worktree remove --force`.

## 5. Agent Teams (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS`)

**Gate** `wK()` (293810): requires the env var (or `--agent-teams`) **and** GB
`tengu_amber_flint`. Predicates: `wz()`=is-teammate, `dg()`/`BW()`=coordinator mode.

**Tools:** `TeamCreate` (`EWO`), `TeamDelete` (`CWO`), `SendMessage` (`lWO`, 434523).
Config persists at `~/.claude/teams/{name}/config.json`. Color palette
`["red","blue","green","yellow","purple","orange","pink","cyan"]`.

**Spawn** (422284): team context + `name` + not-a-fork routes to `iIK→AXO` (421315):
1. Create a tmux/iTerm split pane, register it.
2. Build a child CLI with `--agent-id --agent-name --team-name --agent-color
   --parent-session-id` (optionally `--plan-mode-required --agent-type --model`).
3. Write the prompt to the team file, launch the pane, register an in-process task.
4. Return `{status:"teammate_spawned", …{teammate_id, color, tmux_pane_id}}`.

**Mailbox — `SendMessage`** (434523): `to` is a **bare teammate name**. Resolves via
`agentNameRegistry`. If the target is `"running"`, the message is **queued** (`II6`,
446605) onto `task.pendingMessages` (delivered next tool round); else re-invokes the
agent loop. `message` can be plain text or a structured union:
`shutdown_request|shutdown_response|plan_approval_response|idle_notification|task_assignment|task_completed`.
Companions: `SendUserMessage`/`SendUserFile`. Only pushed into the toolset in
coordinator mode.

**Guards:** team_name without `wK()` → "Agent Teams is not yet available on your plan";
teammate spawning a teammate → "Teammates cannot spawn other teammates — the team roster
is flat"; in-process teammates can't spawn background agents.

## 6. Background agents (`run_in_background`)

**Trigger** (422421): async if `run_in_background==true` OR `background==true` OR
coordinator OR fork — unless `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`. Forks & coordinator
spawns are always async.

**Launch** (422583): registers a task via `r4_` (`type:"local_agent", status:"running",
isBackgrounded:true, pendingMessages:[], keepaliveReasons:Set`), runs the stream detached.
Returns immediately `{status:"async_launched", agentId, outputFile:bY(agentId),
canReadOutputFile}` (true only if parent holds Read/Bash).

**Stall watchdog** `p8_` (304770): `CLAUDE_ASYNC_AGENT_STALL_TIMEOUT_MS || 600000` (**10
min**). Timer restarts on each message; aborts on no-progress.

**BG infra env** (getters near 51828):
| Var | Role |
|---|---|
| `CLAUDE_BG_BACKEND` | e.g. `"daemon"` |
| `CLAUDE_BG_RENDEZVOUS_SOCK` | Unix socket; parent runs a `net.createServer` rendezvous, 30 s heartbeats |
| `CLAUDE_BG_RV_AUTH` / `_PTY_AUTH` / `_CLAIM_AUTH` | 16-byte random hex auth tokens (control / data / claim channels) |
| `CLAUDE_BG_SOCKET_TOKENS_PATH` | self-deleting file carrying the three tokens |
| `CLAUDE_BG_ISOLATION` | `worktree` |
| `CLAUDE_BG_STARTUP_WEDGE_MS` | default 45000 |
| `CLAUDE_JOB_DIR` | job state/logs dir |
| `CLAUDE_SUBAGENT_BG_SHELL_MAX_MS` | bg shell cap, default **3600000 (1 h)** |

**Completion surfacing** `se()` (446633): marks task `notified`, builds an XML
`task_notification` (`<agent_id> <tool_use_id> <output_file> <status> <result> <usage>`),
enqueues via `AT({mode:"task-notification", priority:"next"})` → surfaces as a **user-role
system message** in a later turn. `PushNotification` / `ScheduleWakeup` are the standalone
surfacing primitives. `TaskStop` kills a task by `task_id`.

## 7. Cron / scheduled agents

`CronCreate` (`pW`, 430866): `{cron, prompt, recurring?=true, durable?=false}`.
`CronList` (read-only), `CronDelete` (by id, ownership-checked). Max **50** jobs. Durable
jobs persist to `.claude/scheduled_tasks.json`; non-durable live in a session store.
Recurring jobs expire after 7 days. Disabled via `CLAUDE_CODE_DISABLE_CRON`.

`RemoteTrigger` (`WpH`, 431311): HTTP wrapper over `claude.ai/v1/code/triggers` (beta
`ccr-triggers-2026-01-30`); actions `list|get|create|update|run`; requires claude.ai OAuth.

## 8. Agent topology

```
                         CLAUDE_CODE_COORDINATOR_MODE=1
                          ┌──────────▼───────────┐
                          │   MAIN / COORDINATOR  │  mainLoopModel
                          │  rendered sysprompt   │  taskRegistry / agentNameRegistry
                          └─┬───────┬────────┬────┘
        Agent(Fb6) sync     │       │ async  │ team_name+name (wK() gate)
   ┌────────────────────────▼─┐  ┌──▼────────▼──────────────┐
   │ FRESH SUBAGENT            │  │  BACKGROUND AGENT        │   TEAMMATE (flat roster)
   │ seed [U6(prompt)]         │  │  r4_→p8_ detached        │   AXO → tmux/iTerm pane
   │ sysprompt VI_(...)        │  │  status async_launched   │   child CLI --agent-id …
   │ ZERO context              │  │  outputFile bY(id)       │   ┌──────────────────────┐
   │ model: re() resolution    │  │  stall 600000ms          │   │ SendMessage(to:name) │
   └───────────────────────────┘  │  ┌ CLAUDE_BG_BACKEND ─┐  │   │ → II6 → pendingMsgs  │
                                   │  │ rendezvous sock+auth│  │   └──────────────────────┘
   ┌───────────────────────────┐  │  │ RV/PTY/CLAIM tokens │  │   plan-gated: mode:"plan"
   │ FORK (Ui="fork")           │  │  └─────────────────────┘  │
   │ inherits messages + cache  │  │  se()→task_notification ──┼──► surfaces as USER-ROLE
   │ seed Am8() tool_result     │  │  (XML, AT mode=next)      │      msg in a later turn
   │ stubs + worker directive   │  └──────────────────────────┘        ▲
   │ no recursive forks         │            ▲ PushNotification         │
   │ model: ALWAYS inherit      │            │ ScheduleWakeup           │
   └───────────────────────────┘            └── TaskStop kills ─────────┘
        isolation:"worktree" → agent-{id} worktree (kept if dirty/diverged)
   CRON: CronCreate/List/Delete → .claude/scheduled_tasks.json
   RemoteTrigger → claude.ai/v1/code/triggers
```
