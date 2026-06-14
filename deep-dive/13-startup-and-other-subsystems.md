# 13 — Startup Lifecycle & Other Subsystems

All line numbers reference `../raw/cli_bundle.pretty.js`.

## 1. Startup / bootstrap lifecycle

The boot is driven by `nyT()` (727011, true async main) → `ryT()` (727086, commander
program). Named checkpoints `zK("<name>")` + durations `a5(name, ms)` feed
`tengu_startup_perf` (sampled 0.5%, forced by `CLAUDE_CODE_PROFILE_STARTUP`).

```
process spawn
   │
[nyT 727011] install exit handler(ayT) ; --handle-uri? ─► deep-link ─► exit  [BLOCKING]
   │  T = print|init|sdk|!TTY ; BQq() set ENTRYPOINT ; hLq() eager settings   [BLOCKING]
   ▼
[ryT 727086] build commander program; register options/subcommands
   │
   ├─ preAction 727089 ─────────────────────────────────────────────[BLOCKING spine]
   │    MDM/init (Promise.all[MlH,HX8]+Py4)            zK:after_mdm/init
   │    settings merge _O8  user<proj<local<flag<policy  (managed zW 62201)
   │    dyT() legacy ~/.claude.json migration 726983   zK:after_migrations
   │    pG6() remote settings  ─BLOCK if forceRefresh/gateway, else ····►bg
   │    l8() provider select 102152 ; vA() creds 154674
   │       (OAuth refresh qOH LAZY on 1st request — not here)
   │    nfH(--add-dir) ; oO() plugin early-kick ····►bg
   │
   ├─ parseAsync(argv)
   │    --print + no cc:// ─► FAST PATH (no subcommand tree) 728992
   │    else ─► subcommands: auth|mcp|config|plugin|doctor|update|install|setup-token
   │
   ├─ root .action() 727203
   │    setup() i8 (Setup + SessionStart:startup hooks) await   [BLOCKING]
   │    Ur4(): tools+commands+agents+skills await 727793        [BLOCKING]
   │       (CLAUDE.md/memory, skills, output-styles via cu6 ····►deferred)
   │    model resolve  flag>ANTHROPIC_MODEL>agent>cfg>default 727769
   │    GrowthBook init G5(…,1500ms).catch() 727782            [BLOCK ≤1.5s]
   │    fast-mode/effort qM8                                    [non-block]
   │    MCP connect WK.connect() batch 3/20, 5s/30s 728367      [BLOCK blocking servers]
   │       nonblocking servers ····►bg ; tools prefetch ││
   │    SessionStart hook awH({source:startup}) ····►deferred
   │    ar6() bg work ── EXIT_AFTER_FIRST_RENDER barrier 727002
   │       └► Bedrock/Vertex auth, prefetch, stall-detector ····►bg
   │
   └─ FIRST RENDER (interactive)
        createRoot(Ink) → await mount 727975                    [BLOCKING]
        showSetupScreens qa4(): onboarding/trust/theme/role 727986 [BLOCKING]
        resume-offer (70min / 100k tok) ly4 618075
        Tz_(): App → REPL 711255 ───────────────────────────► INTERACTIVE TUI
           (--print ─► runHeadless FT(), no TUI)
=============================== session runs ===============================
   SHUTDOWN:
   SessionEnd hooks WBH(reason) 596275  timeout 1500ms (CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS)
   OTEL flush GL5() 121015: forceFlush(30000) → shutdown()  (FLUSH/SHUTDOWN_TIMEOUT_MS)
   beforeExit: IDE/bridge destroy, LSP shutdown, MCP SIGTERM
   exit handler ayT() 729194: terminal reset ; tengu_startup_perf{late}
```

**Blocking vs background:** the preAction spine (settings, migration, provider, creds) and
the action's setup/tools/MCP-connect/first-render are blocking; remote-settings (usually),
plugin early-kick, cloud-auth refresh, prefetch, and CLAUDE.md/skill analysis are
background/deferred. OAuth refresh is **lazy** (first API request, not startup).

**Startup env vars:** `CLAUDE_CODE_PROFILE_STARTUP`, `CLAUDE_CODE_EXIT_AFTER_FIRST_RENDER`,
`CCR_SPAWN_TIMESTAMP_MS`/`CLAUDE_CODE_SPAWN_TIMESTAMP_MS`, `CLAUDE_CODE_DAEMON_COLD_START`.

## 2. File-history / checkpointing / `/rewind` (separate from compaction)

`FileHistory` module (363744–364310), gated by `fileCheckpointingEnabled` /
`CLAUDE_CODE_ENABLE_SDK_FILE_CHECKPOINTING`. Before each **mutating** tool runs, it
snapshots file contents (with mode) keyed by message UUID (363865); restores the
most-recent backup on rewind (363932); carries backups across resumed sessions via hard
link (364225). The `/rewind` overlay offers three modes — `both` / `conversation` / `code`
(622938); headless flag `--rewind-files <user-message-id>`. Telemetry `tengu_file_history_*`.

```
   before mutating tool (Edit/Write/NotebookEdit):
      snapshot file+mode keyed by message UUID (363865) ──► backup store
   /rewind overlay (622938):  ┌ both          → restore code + truncate conversation
                              ├ conversation  → truncate conversation only
                              └ code          → restore files only (most-recent backup 363932)
   resumed sessions: backups hard-linked forward (364225)
```

## 3. LSP integration

Real JSON-RPC LSP client (284342–288997): `textDocument/didOpen|didChange|didSave`,
`publishDiagnostics` injected into agent context after edits (surfaced as the
`lsp_diagnostics` reminder, see [11](11-system-prompt-and-attachments.md)). Crash recovery;
config schema 63012; `lspServers` contributed by plugins.

## 4. Native addons

Six embedded `.node` NAPI modules loaded from the Bun virtual FS (lines 92–111):

| Addon | Role |
|---|---|
| `image-processor` | `sharp`/libvips resize/encode (downscale screenshots) |
| `computer-use-swift` | Swift macOS automation: windows, displays, screenshots |
| `computer-use-input` | Synthetic keyboard/mouse injection |
| `audio-capture` | Microphone capture for `/voice` |
| `url-handler` | Deep-link / custom URL scheme (`--handle-uri`) |
| `modifiers` | key-modifier helper |

**Computer-use** is a locked, permission-gated MCP server spanning two addons (full
Anthropic action vocabulary, schema 14608). **Voice** = native capture + **server-side** WS
transcription (`/api/ws/speech_to_text/voice_stream`, 578586). Deep-link protocol handler
`com.anthropic.claude-code-url-handler`.

## 5. TUI / rendering stack

A customized **in-house Ink fork on React reconciler 19.2.0** (173953) with custom node
types `ink-raw-ansi`/`ink-progress`, **Yoga WASM** flexbox (`wT7`), and a **double-buffered
cell-grid compositor** with char/style/hyperlink interning pools and damage tracking
(175769–181014). Extensive terminal capability detection (51814: color depth,
synchronized-update DEC-2026 allowlist) and a full ANSI/VT input state machine (168090,
kitty keyboard protocol, bracketed paste, SGR mouse).

```
   React 19.2 reconciler (173953)
        │  host elements: ink-box/text/raw-ansi/progress/link/root
        ▼
   Yoga WASM flexbox layout (wT7) → computed geometry
        ▼
   double-buffered compositor (175769): frontFrame/backFrame
        │  char + style + hyperlink interning pools, damage tracking
        ▼
   ANSI/VT writer → stdout   (synchronized update DEC-2026, scheduleRender throttle)
   ◄── ANSI/VT input state machine (168090): kitty kbd, bracketed paste, SGR mouse
```

## 6. Core tool internals (the "factory" clarified)

The "`c9` factory" is a red herring (it's a minified AWS-SDK helper). Tools are **plain
object literals** conforming to a duck-typed interface: `name`, `prompt()`, `inputSchema`,
`call()`, `mapToolResultToToolResultBlockParam`, `isReadOnly`/`isConcurrencySafe`. Single
Zod→JSON-Schema conversion point (601676, dynamic per-model descriptions). Var map:
`V9`=Read, `xK`=Edit, `t1`=Write, `g1`=Grep, `B5`=Glob, `qV`=TodoWrite, `QJ`=WebFetch,
`Vp`=WebSearch (nested-LLM streaming design), `DL`=NotebookEdit. Cross-cutting invariants:
read-before-write + modified-since-read via `readFileState` (kill switch
`tengu_velvet_hammer`), read dedup, and the read-only/concurrency-safe sets governing
parallel execution (see [01](01-harness-and-loop.md) §5).

The diff/patch engine producing `structuredPatch` is at 234435.

## 7. Credentials, updates, /doctor

- **Credential storage** — two-backend fallback `ev9` (112221): macOS Keychain via
  `security` CLI (`oM8`, 112340) else an **unencrypted `0o600` `.credentials.json`**
  (`lK6`, 112576). **No native Windows/Linux vault** — on those platforms secrets sit in a
  mode-600 file under the config dir.
- **Updater** — dual: npm path (`OS_`, 350080) vs checksum-verified native installer
  (351339), off `downloads.claude.ai/claude-code-releases`. Kill: `DISABLE_AUTOUPDATER` /
  `DISABLE_UPDATES`.
- **`/doctor`** — engine `NuH` (350911), shared with the updater; checks
  install-method/PATH/keychain/MCP/config. **It does not probe network or node version.**
  Disable warnings with `DISABLE_INSTALLATION_CHECKS`.

## 8. Other notable subsystems (brief)

- **Structured / JSON output:** `--output-format stream-json`, `structuredOutput` beta
  (396975); retries `MAX_STRUCTURED_OUTPUT_RETRIES` (5); Ajv-validated against user schema.
- **Server-side web search:** `web_search_20250305` (427707).
- **Cost/usage:** `/cost` → `/usage` (361759).
- **Session persistence/resume:** `forkSession` can cross compaction breaks (299127); see
  [07](07-communication-and-transport.md) §9.
