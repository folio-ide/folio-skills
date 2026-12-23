---
name: folio-skill-adapter
description: ALWAYS invoke this skill when adapting, auditing, or rewriting an external third-party SKILL.md (from skills.sh or community repos) so it strictly complies with Folio's AGENTS.md, .folio/config.toml, .folio/pdf.toml, and Typst + Pandoc single-file design system.
---

# Folio Skill Adapter

Use this skill to audit and adapt any external third-party skill in `.agents/skills/<target>/SKILL.md` so it works natively inside a Folio **Typst + Pandoc** Docs-as-Code workspace without breaking Folio's structure.

## Phase 1: Inspect Workspace & Target Skill (Read-Only)
1. Read `AGENTS.md`, `.folio/config.toml`, and `.folio/pdf.toml` to identify:
   - The active pipeline (`Typst + Pandoc`), `preset`, and `language`.
   - Centralized single design file path (`templates/style.typ`).
   - Workspace layout (`front-matter/`, `chapters/`, `back-matter/`, `annexes/` or `content/`, plus `assets/images/` and `references.bib`).
2. Read the target `.agents/skills/<target>/SKILL.md` completely and list every conflicting pattern:
   - Hardcoded root entrypoints (`main.typ`, `main.tex`, `index.qmd`) or legacy multi-engine workflows (LaTeX, Quarto, Dual mode).
   - Global layout/styling directives (`#set page`, `#set text`, `\documentclass`) placed inside `.md` chapters or `{=typst}` blocks instead of `templates/style.typ`.
   - Raw HTML (`<div>`, `<table>`, `<br>`) recommended in `.md` chapters instead of clean Markdown + `{=typst}` blocks.
   - Destructive or global package-install shell commands (`rm -rf`, `npm install -g`, `pip install`) that bypass workspace boundaries.

## Phase 2: Adapt `SKILL.md` Preserving Value
1. **Preserve YAML frontmatter**: Keep `name` and `description` intact so `agentskills.io` discovery continues working.
2. **Preserve technical knowledge**: Keep all valid Typst, Pandoc, and Markdown syntax, API references, and examples.
3. **Rewrite conflicting workflows**:
   - Direct all global styling/typography/page rules to `templates/style.typ`, keeping `.md` chapters focused on content.
   - Replace raw HTML or LaTeX layout snippets with clean Markdown or ```` ```{=typst} ... ``` ```` blocks.
   - Keep assets under `assets/images/` and citations in `references.bib` (`[@key]`).
   - Remove or update `<!-- FOLIO-EXTERNAL-SKILL -->` only after all conflicts are resolved, and add a short `Folio Workspace Compliance` note at the top of the body.
4. **Scope**: Only edit `.agents/skills/<target>/SKILL.md` (and its local `references/` if they contain conflicting entrypoints). Never modify user document chapters during skill adaptation.

## Phase 3: Verify Compliance
1. Re-read the adapted `.agents/skills/<target>/SKILL.md` and confirm:
   - Valid YAML frontmatter (`name`, `description`) is present.
   - Zero references to LaTeX/Quarto/Dual mode, raw HTML in chapters, or placing `#set page` inside chapters.
   - Compilation/check instructions match Folio's `Pandoc -> Typst` pipeline.
