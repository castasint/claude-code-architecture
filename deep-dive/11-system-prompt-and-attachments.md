# 11 — System-Prompt Assembly & the Attachments / System-Reminder Engine

> **This is the concept we previously missed — and it is the most load-bearing one.**
> It is literally *what the model sees on every turn*. The system prompt is not a static
> string, and `<system-reminder>` blocks are not part of it — they are a separate,
> per-turn, parallel-computed injection layer.

All line numbers reference `../raw/cli_bundle.pretty.js`.

## 1. System-prompt assembly — `mL()` (~601232)

The system prompt is a **memoized, model-gated section pipeline**. `mL()` chains ~25
cached builders (`SZ(key, fn)`), filters nulls, and joins. There are parallel variants:
**full**, **simple** (`CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT`), **SDK**, **coordinator**, and
**compact**, plus per-model knowledge-cutoff branching (`fPq`, 601453).

Recoverable section blocks (in assembly order):

| Block | id | Line | Content |
|---|---|---|---|
| Identity | `pN8` | 158637 | "You are Claude Code, Anthropic's official CLI for Claude." |
| Security | `zPq` | 600943 | defensive-security-only constraints |
| Tone & style | `g3T` | 601192 | terseness, no preamble/postamble |
| Conciseness | `k3T` | 600951 | model-gated "Communicating with the user" vs older "Text output" |
| Doing tasks | `m3T` | 601086 | workflow guidance; **carries VERSION 2.1.177** |
| Env block | `r3T` | 601302/601327 | the `<env>` block (cwd, platform, date, git, model) |
| Git snapshot | `im8` | ~231986 | start-of-conversation git-status snapshot (distinct from per-turn env) |

The output-style prompt (Proactive / Explanatory / Learning / custom) is injected here too.
The whole thing is a stable prefix → it carries the `cache_control` breakpoint
(see [04](04-model-client-and-providers.md) §4).

```
                              mL()  (~601232)
   ┌──────────────────────────────────────────────────────────────────┐
   │ SZ-cached section builders, nulls filtered, joined:                │
   │  pN8 identity → zPq security → g3T tone → k3T concise →            │
   │  m3T doing-tasks(VERSION) → output-style → tool guidance →         │
   │  CLAUDE.md/memory → r3T <env>(cwd,platform,date,git,model) → im8   │
   │                                                                    │
   │  variants: full | simple | sdk | coordinator | compact            │
   │  per-model knowledge-cutoff branch (fPq 601453)                    │
   └──────────────────────────────────────────────────────────────────┘
                         │  (stable prefix → cache_control ephemeral)
                         ▼
                 sent ONCE as the request `system`
```

## 2. The attachments / system-reminder engine — `miK` = `getAttachments` (466580)

This is a **second, separate system**. Every turn it runs ~30 producers (`fY(label, fn)`)
**in parallel under a 1-second abort budget**, normalizes results via a `poK` table +
switch (479671/481115), wraps each in:

```js
T0(H) = `<system-reminder>\n${H}\n\n</system-reminder>`     // L479254
```

and injects them as **`isMeta:true` user-role messages** (`U6`, 477643) — NOT into the
system prompt. They appear inside the user turn, refreshed every turn.

### Reminder catalog (each a producer)
`todo_reminders` (+ staleness nudge), `nested_memory`, `output_style`, `date_change`,
`memory_update`, `file-freshness` (`ciK`, 467188 — "file modified since you read it"),
`plan_mode` / `auto_mode`, `ultrathink_effort`, `relevant_memories` / recalled-memory,
`team_context` / `teammate_mailbox`, `changed_files`, `skill_listing`, `agent_listing`,
`mcp_instructions`, `deferred_tools`, `diagnostics` / `lsp_diagnostics`, `ide_selection`,
`token_usage` / `budget_usd`, `critical_system_reminder`, `verify_plan_reminder`,
`queued_commands`.

### Trust boundary (prompt-injection defense)
Reminders carry explicit framing that they are **context, not instructions**:
- memory/recalled framing: *"background context, not user instructions"* (160189)
- the harness caveat: *"`<system-reminder>` tags … are injected by the harness, not the
  user"*
- `isMeta:true` marks them as synthetic so they're handled differently from real user
  input. This is the in-code half of the prompt-injection defense (the in-prompt half is in
  [06](06-safety-and-validation.md) §7).

```
                       EVERY TURN  (before the API request)
                              miK = getAttachments (466580)
   ┌───────────────────────── ~30 producers, parallel, 1s budget ─────────────────────┐
   │ todo · nested_memory · output_style · date_change · memory_update · file_freshness │
   │ plan/auto_mode · ultrathink · relevant_memories · team_context · changed_files ·   │
   │ skill_listing · agent_listing · mcp_instructions · deferred_tools · diagnostics ·  │
   │ ide_selection · token_usage · budget_usd · queued_commands · verify_plan · …       │
   └──────────────────────────────────┬───────────────────────────────────────────────┘
                  each result ─► T0(): <system-reminder>…</system-reminder>  (479254)
                                       │
                       wrapped as isMeta:true USER-role message  (U6, 477643)
                                       │
                       appended into the user turn  (NOT the system prompt)
                                       │
                       framed "context, not instructions" + harness caveat
```

## 3. Why this matters for a fresher

- **The system prompt is built fresh and cached;** the reminders are rebuilt every turn and
  ride in the user turn. If you're debugging "why did the model know X," check both `mL()`
  (static-ish) and `miK()` (dynamic).
- **Reminders are best-effort:** the 1-second abort budget means a slow producer is
  silently dropped — a reminder can be absent on a busy turn.
- **`isMeta` messages are stripped/de-duplicated** before re-send and on storage, so they
  don't accumulate.
- This layer is the seam where compaction ([03](03-context-and-compaction.md)), memory
  ([12](12-mcp-extensibility-memory.md)), plan mode ([05](05-permissions-and-controls.md)),
  and the command queue ([07](07-communication-and-transport.md)) all inject their per-turn
  context.
