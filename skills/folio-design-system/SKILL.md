---
name: folio-design-system
description: Centralize document styling, typography, and layout rules into templates/style.typ (and Style Packs) while keeping Markdown chapters clean and preserving Folio theme markers.
---

# Folio Design System

Use this skill when creating, refactoring, or auditing visual styling in a Folio workspace (**Typst + Pandoc**).

## Phase 1: Inspect Active Design (Read-Only)
1. Read `.folio/config.toml` and `.folio/pdf.toml` to identify the active `preset`, `language`, and `style_template` (`templates/style.typ`).
2. Inspect `templates/style.typ` (see `references/engines.md`).
3. Scan `.md` chapters and `{=typst}` blocks for leaked or duplicated layout rules (`#set page`, `#set text`, `#set par`, raw HTML).

## Phase 2: Rules & Guardrails
- **Single source of truth for design**: All page geometry, margins, typography, color palettes, headings, headers/footers, and `#set`/`#show` rules must live in `templates/style.typ` (or the active Style Pack in `~/.folio/styles/<preset>/`).
- **Preserve theme markers**: Keep `// folio:theme:start ... // folio:theme:end` intact for PDF Studio.
- **Pure content chapters**: Strip duplicated `#set page` / `#set text` or raw HTML from `.md` chapters; keep only clean Markdown and minimal `{=typst}` layout blocks.
- **Never** break relative `assets/` paths or overwrite user prose.

## Phase 3: Verify
Recompile via Folio PDF Studio or `typst compile --root .` and confirm zero errors or visual regressions.
