# Visual Perfection Loop — Audit Summary

Target: `index.html` (single-page Claude Code architecture dossier), dark + light themes.
Method: per-band adversarial multi-agent visual audit (9 bands × 2 themes = 18 auditors per round),
fix highest-impact defects, re-render, re-audit until clean.

## Acceptance criteria
1. Section 3 (Agent harness) has a dedicated diagram for each concept.
2. No overlaps / clipping / broken arrows in any SVG diagram.
3. All text ≥ readable contrast in **both** dark and light themes.
4. No console errors; JS parses clean.

## Added in this pass — five harness diagrams (section 3)
- **Turn cycle** — 8-step pipeline (TRIM→…→APPEND) with a `↺ next_turn` loop-back arc, steps tinted by plane.
- **Turn state machine** — TURN → DISPATCH → `↺ RECURSE` / `■ TERMINAL` outcome boxes.
- **Retry / fallback ladder** — escalating rungs (429 → 529×3 → overflow → model-chain → server → exhausted).
- **Watchdogs & timeouts** — log-scaled bars (slow-first-byte 30s … bg shell cap 3600s).
- **Tool-runner concurrency** — parallel read-only lane vs serial mutating lane (with barriers).

## Defects found & fixed
### Round 1 — 0 critical · 3 major · 5 minor
- [major, dark] Budget-gauge zone labels ~1:1 contrast + `COMPACT`/`BLK` collision → **replaced in-bar labels with a colored legend above the gauge.**
- [major, light] Turn-cycle loop arrow striking its caption → **caption moved below the curve (viewBox raised).**
- [minor, dark] TERMINAL node text touching the right border → **lines shortened to fit.**
- [minor, light] Permissions NOTE / meta text < 4.5:1 → **darkened light `--muted`/`--faint`; removed `--faint` on the modes table.**
- [major/minor, light] "faint tabs" & "dark node text" → **false positives** (screenshot artifact from setting the theme *after* the SVG built; a properly-initialized light render shows both correct).

### Round 2 — 0 critical · 2 major · 2 minor (all one defect)
- [×4, both themes] `continue` edge label clipped by the RECURSE box border & crossed by arrows → **removed the redundant `continue`/`ends` edge labels** (the box titles `↺ RECURSE → next turn` / `■ TERMINAL → result{}` already convey it).

### Round 3 — verification
- State machine + turn cycle re-rendered in **both** themes: clean, no clipping/overlap. JS parses clean.

## Result
All `fail`-level checks resolved. Diagrams and full UI verified in dark and light.
Note: black-box static-analysis content; symbol names/numbers are specific to build 2.1.177.

---

## Round 4 — per-section diagrams (2026-06-14)

Added a diagram to **every** section that lacked one — built by a 10-agent Workflow,
then run through the adversarial audit loop (build → audit → fix) until clean.

**New diagrams (10):**
- Flow tabs (each tab now leads with its own diagram): **One Turn** (8-step turn loop +
  next_turn return rail), **Context Lifecycle** (token-budget axis with OK/WARN/COMPACT/
  BLOCKED/RESERVED zones + the compaction fold), **Tool Call** (gate sequence with
  deny/allow/ask branches + red short-circuit), **Sub-agent** (FRESH/FORK/BG spawn modes +
  inline vs task_notification return).
- Sections: **Model** (l8() first-truthy provider switch), **Permissions** (deny-wins
  precedence ladder + 6 modes), **Safety** (7-stage bash pipeline → OS jail + egress proxy),
  **Communication/Observability** (two planes around the loop hub), **Extensibility**
  (29 hook events across the turn lifecycle), **Env** (q_ / P4 / plain parser-semantics mini).

**Audit trail (22 bands × build, both themes):**
- Round A: 0 critical · 5 major · 4 minor — clustered in 3 defects:
  token-axis right-edge label collisions/truncation (dgCtx); ellipsis-truncated stage
  headers + clipped code body (dgSafety); `bypassPermissions` wrapping (dgPerm).
  Fixes: zone legend + de-collided ticks; header/body wrapping; fitted modes label column.
- Round B (full 22-band re-audit): 0 critical · 0 major · 4 minor — safety headers still
  broke mid-word (the flex name shrank to 32px instead of filling its column) + one
  kill-switch recipe line touched the card border.
  Fixes: `flex:1` on the stage name (now fills 56px → whole-word 2-line wrap) + smaller
  badge/font; reduced recipe font (scrollWidth now == width, no overflow).
- Round C (focused re-audit, both themes): **0 / 0 / 0 — clean.**

All builders are self-contained, theme-aware (CSS custom properties → dark+light for free),
and HTML/CSS-first to match the page's existing `.ladder`/`.lanes`/`.wbars` idiom. JS
validated with `node --check` after every change.

---

## Round 5 — Prompts section (2026-06-14)

Added a new **§12 · Prompts** section: a searchable, filterable catalog of **196 distinct
prompt/instruction strings** extracted verbatim from the bundle by a 6-agent Workflow
(`extract-prompts`) — the assembled **system prompt** and its ~17 section builders
(identity, security/zPq, # System, # Communicating, # Doing tasks, # Tone, # Executing
actions with care, # Using your tools, session guidance, language, output-style, hooks,
autonomous, environment), every **tool description**, the **sub-agent / agent-type**
prompts (general-purpose, Explore, Plan, …), the **compaction / classifier** prompts
(summary, resume, bash-prefix, security monitor), ~60 **`<system-reminder>`** bodies, and
the operational & safety blocks. Each entry shows purpose, trigger, source location, and the
verbatim text (lazy-rendered, with a copy button). Wired into the nav, command palette, and
scroll-spy.

Verbatim fidelity: text sourced so the minified bundle's true content wins (the pretty
file inserts line-wrap artifacts after `;`); soft-wraps collapsed, HTML entities/`\u`
escapes decoded, exact-duplicate strings deduped (205 → 196).

**Audit trail (10 bands × build, both themes):**
- Round A: 0 critical · 4 major · 2 minor — washed-out filter-chip labels/counts (light),
  copy button overlapping the first code line, low-contrast card location text (dark).
  Fixes: solid chip counts, copy button moved out of the text flow, location → `--muted`.
- Round B: 0 critical · 1 major · 3 minor — Trigger line still `--faint` (dark), copy button
  reading as detached / low-contrast, one location string hard-clipped.
  Fixes: Trigger → `--muted`/`--text`; copy button anchored to the code-block corner with an
  **opaque** background (occludes scrolled text — no overlap) + top-padding; header name &
  location single-line ellipsis.
- Round C: 0 critical · 0 major · 2 minor — JetBrains Mono fused `===` into one glyph;
  location text borderline at AA.
  Fixes: disabled mono ligatures site-wide (`font-feature-settings:"liga" 0,"calt" 0`);
  removed the location-text dimming opacity. **Visually verified clean in both themes.**

Page is now `index.html` (~558 KB; the 216 KB prompt corpus embedded as JSON). JS validated
with `node --check` after every change.
