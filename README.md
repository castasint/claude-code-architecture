# Claude Code — Architecture Dossier (build 2.1.177)

An interactive, single-page reverse-engineering dossier of the Claude Code CLI:
the agent loop & harness, context/compaction, model providers, permissions, the
bash safety pipeline, MCP & extensibility, telemetry, a searchable ~648-entry
environment-variable explorer, a catalog of ~196 prompts found in the build, and
a high-level map of the documented product surface.

**Live site:** https://castasint.github.io/claude-code-2.1.177-dossier/

## What's here
- `index.html` — the full interactive dossier (self-contained; web fonts only).
- `architecture.html` — a focused logical-architecture page.
- `deep-dive/` + `ARCHITECTURE.md` — the underlying written analysis & diagrams.

## What's deliberately NOT here
The original Claude Code binary and the extracted code bundles are **not included**
(`raw/` is git-ignored). This repository contains only original analysis and
commentary — not Anthropic's proprietary code.

## Caveat
Independent **static analysis of a single build (2.1.177)**. Symbol names, line
numbers, and exact constants are specific to that build and will drift across
versions. Not affiliated with or endorsed by Anthropic.
