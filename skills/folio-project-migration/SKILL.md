---
name: folio-project-migration
description: Interactive Docs-as-Code migration skill for Folio IDE. Audits an external repository, asks the user which engine and structure to adopt, centralizes engine design in a single file, keeps native engine directories pure, and verifies builds.
---

# Folio Project Migration

Use this workflow when a user opens an external workspace that does not yet follow Folio's Docs-as-Code structure. Works identically from Folio's Agent Panel or external CLI/ACP agents.

## Phase 1: Audit (Read-Only)
Before moving, creating, or editing any file:
1. Inspect the directory tree, existing manifests (`.folio/`, `book.toml`, `config.toml`, `hugo.toml`, `_quarto.yml`), and source files.
2. Detect:
   - Whether design rules are duplicated across chapter files instead of centralized in a single style file.
   - Whether native engine files contain foreign syntax (e.g., raw Markdown/HTML inside `.typ` or `.tex`). Note: `.md` files in Markdown/GitHub workflows **may** contain light HTML/CSS where appropriate, whereas the **target engine directory** must remain strictly pure native syntax.
   - Broken asset paths pointing outside `assets/`.
3. Check which document engines are available on `PATH`.

## Phase 2: Ask the User Before Restructuring
Present a concise audit summary and **explicitly ask the user** to choose:
1. **Target Engine**: any installed or registered engine (e.g., Typst, LaTeX, Quarto, Markdown, mdBook, Zola, Hugo, or any custom installed engine such as AsciiDoctor, SILE, Sphinx).
2. **Project Architecture**:
   - **Native**: pure engine layout (or pure Markdown).
   - **Dual (`markdown/` + `<engine_id>/`)**: separated `markdown/` (light HTML/CSS allowed) + strictly pure `<engine_id>/` directory sharing `assets/images/` and `outputs/`. Works for **any** engine.
   - **Hybrid**: Markdown content paired with a centralized engine style template (when supported).
3. **Design preference**: preserve/extract existing styling into the single style file, or apply Folio's clean default.

Load the matching reference guide under `references/` once the user chooses:
- `references/markdown-and-dual.md` (Markdown-only & Dual/Hybrid separation rules for any engine)
- `references/typst.md` (Typst native, Dual, and Hybrid conventions)
- `references/latex.md` (LaTeX / Tectonic native and Dual conventions)
- `references/quarto-and-ssg.md` (Quarto, mdBook, Zola, Hugo)
- `references/generic-engine.md` (any newly installed or custom engine without a dedicated template)

Do **not** move or rewrite files until the user confirms.

## Phase 3: Strict Architecture Rules
1. **Single-file centralized design**: All page geometry, typography, colors, headers/footers, and theme markers live in **one** engine style file. Chapter/content files must contain pure content only.
2. **Strict engine purity**: Files inside the engine directory (`.typ`, `.tex`, `.qmd`, etc.) must use pure native syntax with zero mixed code. Markdown files may keep light HTML/CSS (`<div>`, `<img>`, alignment) when targeting GitHub/web/preview.
3. **Preserve content & assets**: Never delete user prose or git history (`git mv` when tracked). Consolidate media under `assets/images/` and update relative links.

## Phase 4: Verify
Run the chosen engine's compiler/validator from the workspace root and confirm zero errors before finishing.
