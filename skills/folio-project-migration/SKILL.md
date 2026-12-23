---
name: folio-project-migration
description: Interactive Docs-as-Code migration skill for Folio IDE. Audits an external repository, asks the user which layout, language, and style preset to adopt, converts content to Markdown + {=typst} via Pandoc + Typst, centralizes design in templates/style.typ, and verifies builds.
---

# Folio Project Migration

Use this workflow when a user opens an external workspace (LaTeX, Quarto, legacy Markdown, or multi-engine) that does not yet follow Folio's **Typst + Pandoc** Docs-as-Code structure. Works identically from Folio's Agent Panel or external CLI/ACP agents.

## Phase 1: Audit (Read-Only)
Before moving, creating, or editing any file:
1. Inspect the directory tree, existing manifests (`.folio/`, `book.toml`, `config.toml`, `hugo.toml`, `_quarto.yml`, `Makefile`), and source files.
2. Detect:
   - Whether design rules (`#set page`, `\documentclass`, inline CSS/HTML) are duplicated across chapter files instead of centralized in `templates/style.typ`.
   - Whether chapters use legacy syntax (`.tex`, `.qmd`, raw HTML in `.md`, or duplicated `markdown/` + `typst/` folders).
   - Broken asset paths pointing outside `assets/images/`.
   - Bibliography files (`.bib`) and citation styles (`\cite{...}` vs `[@key]`).
3. Check that `typst` and `pandoc` are available (or installed by Folio under `~/.folio/toolchains/`).

## Phase 2: Ask the User Before Restructuring
Present a concise audit summary and **explicitly ask the user** to choose:
1. **Target Pipeline**:
   - **Typst + Pandoc (Recommended)**: Modular Markdown (`.md`) chapters with raw ```` ```{=typst} ... ``` ```` blocks only where advanced layout is needed, compiled via Pandoc → Typst.
   - **Typst Native (`.typ`)**: Pure Typst chapters when the user prefers writing 100% Typst directly.
2. **Project Structure**:
   - **Academic**: `front-matter/`, `chapters/`, `back-matter/`, `annexes/`, `references.bib`, `templates/style.typ`, `assets/images/`, `dist/`.
   - **Simple**: `content/`, `references.bib`, `templates/style.typ`, `assets/images/`, `dist/`.
3. **Style Preset & Language**: Style Pack from `~/.folio/styles/` (e.g. `apa-7`, `ieee`, `clean-report`, `minimal`, or `default`) and primary language (`es` or `en`).

Load `references/typst.md` for exact file templates and conversion rules. Do **not** move or rewrite files until the user confirms.

## Phase 3: Migration & Architecture Rules
1. **Single-file centralized design**: All page geometry, margins, typography, colors, headers/footers, and `#set`/`#show` rules live in `templates/style.typ` (configured in `.folio/pdf.toml`). Chapter `.md` files must contain pure content only.
2. **Clean Markdown + `{=typst}`**: Convert legacy LaTeX/HTML/Quarto chapters into clean `.md` prose, `[@key]` citations, `$...$` math, and ```` ```{=typst} ... ``` ```` blocks only for complex layout (multi-column grids, custom figures, complex tables). Never write raw HTML in `.md` chapters.
3. **Preserve content & assets**: Never delete user prose or git history (`git mv` when tracked). Consolidate media under `assets/images/` and update relative links.

## Phase 4: Verify
Test the migrated chapters with `pandoc -f markdown -t typst --wrap=none` and `typst compile --root .` (or Folio's PDF Studio), confirming zero errors before finishing.
