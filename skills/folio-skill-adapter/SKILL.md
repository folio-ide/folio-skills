---
name: folio-skill-adapter
description: ALWAYS invoke this skill when adapting, auditing, or rewriting an external third-party SKILL.md (from skills.sh or community repos) so it strictly complies with Folio's AGENTS.md, .folio/config.toml, single-file design system, and engine directory separation.
---

# Folio Skill Adapter

Use this skill to audit and adapt any external third-party skill in `.agents/skills/<target>/SKILL.md` so it works natively inside a Folio Docs-as-Code workspace without breaking Folio's structure.

## Phase 1: Inspect Workspace & Target Skill (Read-Only)
1. Read `AGENTS.md` and `.folio/config.toml` (plus `.folio/pdf.toml` if present) to identify:
   - Configured engine(s) and exact entrypoint paths (e.g., `typst/main.typ`, `latex/main.tex`, `quarto/_quarto.yml`).
   - Centralized single design file path (e.g., `typst/style.typ`, `latex/preamble.tex`, `style.css`).
   - Directory separation (`markdown/` vs `<engine>/`, shared `assets/images/`).
2. Read the target `.agents/skills/<target>/SKILL.md` completely and list every conflicting pattern:
   - Hardcoded root entrypoints (`main.typ`, `main.tex`, `index.qmd`) that ignore `.folio/config.toml`.
   - Global layout/styling directives (`#set page`, `#set text`, `\documentclass`) placed inside chapter files instead of the single centralized design file.
   - Mixed syntax (HTML/CSS inside strict engine directories, or engine syntax inside `markdown/`).
   - Destructive or global package-install shell commands (`rm -rf`, `npm install -g`, `pip install`) that bypass workspace boundaries.

## Phase 2: Adapt `SKILL.md` Preserving Value
1. **Preserve YAML frontmatter**: Keep `name` and `description` intact so `agentskills.io` discovery continues working.
2. **Preserve technical knowledge**: Keep all valid language syntax, API references, and examples.
3. **Rewrite conflicting workflows**:
   - Replace root entrypoint references (`main.typ`, `main.tex`) with the paths configured in `.folio/config.toml`.
   - Direct all global styling/typography/page rules to Folio's single centralized design file, keeping chapter files focused on content.
   - Keep `markdown/` and `<engine>/` strictly separated, sharing only `assets/images/`.
   - Remove or update `<!-- FOLIO-EXTERNAL-SKILL -->` only after all conflicts are resolved, and add a short `Folio Workspace Compliance` note at the top of the body.
4. **Scope**: Only edit `.agents/skills/<target>/SKILL.md` (and its local `references/` if they contain conflicting entrypoints). Never modify user document chapters during skill adaptation.

## Phase 3: Verify Compliance
1. Re-read the adapted `.agents/skills/<target>/SKILL.md` and confirm:
   - Valid YAML frontmatter (`name`, `description`) is present.
   - Zero references to creating parallel root entrypoints (`main.typ`/`main.tex`) or placing `#set page` / `\documentclass` inside chapters.
   - Compilation/check instructions match `.folio/config.toml`.
