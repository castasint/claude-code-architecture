# Claude Code v2.1.177 — Engineering Deep-Dive (Knowledge Transfer Dossier)

> **Audience:** a new engineer who needs to understand *everything* about how this
> binary works internally — the agent harness, sub-agents, compaction, permissions,
> safety, communication plumbing, telemetry, and **every** `process.env` knob and
> kill-switch.
>
> **Source of truth:** reverse-engineered from the shipped Bun binary
> `~/.local/share/claude/versions/2.1.177` (build `2026-06-13T00:21:57Z`, git
> `6fae7a072b111776fc95ca221caac31b7439eb25`). All `monospace` identifiers are the
> real minified symbol names; line numbers reference `../raw/cli_bundle.pretty.js`.
>
> **Caveat:** this is black-box static analysis of a minified bundle. Symbol names are
> compiler-assigned and line numbers are approximate to this exact build. Behaviour is
> inferred from code/strings, not from instrumenting a running process. Verify before
> relying on any single detail in production.

## How to read this dossier

Start with `../ARCHITECTURE.md` for the 10,000-ft map and **[DIAGRAMS.md](DIAGRAMS.md)**
for the visual atlas (one diagram per concept + a holistic master). Then read these in order:

| # | File | What it covers |
|---|------|----------------|
| — | [**LOGICAL-ARCHITECTURE.md — How components interact**](LOGICAL-ARCHITECTURE.md) | **The hub-and-spoke interaction map, a numbered edge legend (who→who, when, what), four end-to-end flows (turn · context lifecycle · tool gating · sub-agent round-trip), and a question→diagram index** |
| — | [**DIAGRAMS.md — Visual Atlas**](DIAGRAMS.md) | One clean diagram per concept + the single holistic master diagram (§16) |
| 01 | [The Agent Harness & Main Loop](01-harness-and-loop.md) | The turn state machine, every `transition.reason`, watchdogs, the tool-runner, retry/fallback ladder, `result` envelope subtypes |
| 02 | [Sub-Agents, Forks, Teams & Background Tasks](02-subagents-teams-background.md) | How sub-agents spawn & get seeded, built-in agent types, forks, worktree isolation, agent teams + mailbox, background agents, cron |
| 03 | [Context Management & Compaction](03-context-and-compaction.md) | Token-budget math, the verbatim summarization prompt, what survives compaction, microcompact, speculative compaction, resume |
| 04 | [Model Client & Providers](04-model-client-and-providers.md) | The 6 providers, credential chains, model-id mapping, prompt caching, beta headers, auth precedence |
| 05 | [Permissions & Controls (full reference)](05-permissions-and-controls.md) | All 6 modes, the decision pipeline, every `decisionReason`, rule system, settings precedence, policy-only keys |
| 06 | [Safety, Checks & Validation](06-safety-and-validation.md) | The Bash safety pipeline, file protection, input validation, hook controls, egress controls, secret scrubbing, prompt-injection defenses |
| 07 | [Communication, Transport & Process Infra](07-communication-and-transport.md) | The message/event stream, the command queue, PTY host + rendezvous sockets, remote bridge, CCR proxy, IDE IPC |
| 08 | [Observability & Telemetry](08-observability-and-telemetry.md) | The two telemetry planes, OTEL signals, `tengu_*` events, GrowthBook, Datadog, privacy flags |
| 09 | [**The Complete Environment Variable Reference**](09-env-vars-reference.md) | All ~648 referenced env vars, annotated, by cluster |
| 10 | [Kill-Switch & Feature-Flag Quick Reference](10-kill-switches.md) | Every disable/enable/override switch, truthy semantics, gotchas |
| 11 | [**System-Prompt Assembly & Attachments/Reminders**](11-system-prompt-and-attachments.md) | *(the previously-missed concept)* what the model actually sees: `mL()` section pipeline + `miK` `<system-reminder>` engine |
| 12 | [MCP, Extensibility & Memory](12-mcp-extensibility-memory.md) | MCP internals, skills/commands/plugins/marketplaces, the 29-event hook system, CLAUDE.md + auto-memory |
| 13 | [Startup Lifecycle & Other Subsystems](13-startup-and-other-subsystems.md) | Boot/shutdown sequence, file-history/`/rewind`, LSP, native addons, TUI, tool internals, credentials/updates/doctor |

## The 60-second mental model

```
 You type ─► TUI (React/Ink) ─► main agent loop (async generator, while(R_))
                                      │
   ┌──────────────────────────────────┼───────────────────────────────────┐
   │  per TURN:                        │                                   │
   │   1. autocompact gate  ───────────┼─► (03) compaction if near budget   │
   │   2. stream model request ────────┼─► (04) model client → provider     │
   │   3. parse tool_use blocks        │                                   │
   │   4. gate each tool   ────────────┼─► (05) permissions → (06) safety   │
   │   5. run tools (parallel if safe) ┼─► (01) tool-runner NH              │
   │   6. inject tool_result + queued  ┼─► (07) command queue, attachments  │
   │   7. recurse (transition:next_turn)                                    │
   └────────────────────────────────────────────────────────────────────────┘
              every step emits (08) telemetry; everything is tunable by (09/10) env
```

## Key facts a fresher should memorize

- **One process, one binary.** Bun single-file compile; app code is the 144 MB `__BUN`
  segment; entrypoint `src/entrypoints/cli.js`.
- **The loop is an async generator that re-enters itself** via state reassignment +
  `continue`, not recursion. The outer loop variable is `while(R_)` at L459548.
- **Two truthy parsers govern every boolean env var:** `q_()` (true for `1/true/yes/on`)
  for opt-ins, and `P4()` (true for `0/false/no/off`) for default-ON kill switches. Get
  these backwards and your flag silently does nothing. See [10](10-kill-switches.md).
- **Deny always wins** in permissions; the resolution order is deny-rules → ask-rules →
  tool's own check → MCP ceiling → mode → allow-rules → coerce-to-ask. See [05](05-permissions-and-controls.md).
- **Bash is gated by an LLM** (prefix extraction) plus a hand-written bash parser, with
  `command_injection_detected` blocking allowlist-spoofing. See [06](06-safety-and-validation.md).
- **Compaction is token-absolute** (budget − 13000 triggers it on a 200k window),
  preserves a structured 9-section summary, and re-reads your 5 most-recent files. See [03](03-context-and-compaction.md).
- **Email is exported unconditionally** to first-party analytics — there is no flag to
  suppress it (only `DISABLE_TELEMETRY`/`DO_NOT_TRACK` turn off the whole plane). See [08](08-observability-and-telemetry.md).

## Files in the parent folder

| Path | What |
|------|------|
| `../raw/claude-2.1.177.bin` | Original signed Mach-O binary (225 MB) |
| `../raw/bun_segment.bin` | Extracted `__BUN` module-graph segment (144 MB) |
| `../raw/cli_bundle.js` | Carved minified application bundle (~17 MB) |
| `../raw/cli_bundle.pretty.js` | Beautified, line-navigable copy (~755k lines) |
| `../ARCHITECTURE.md` | The high-level architecture overview |
| `./*` | This deep-dive dossier |
