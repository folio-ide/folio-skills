# Markdown & Dual Mode Reference

## Markdown-Only Layout
- `.folio/config.toml`
- `content/index.md`, `content/*.md`
- `assets/images/`, `outputs/`

## Generic Dual Layout (Any Engine)
- `.folio/config.toml` (plus `.folio/pdf.toml` when using Typst)
- `markdown/index.md`, `markdown/*.md`
- `<engine_id>/...` (e.g., `typst/`, `latex/`, `quarto/`, or `<custom_engine>/`)
- `assets/images/`, `outputs/`

## Syntax Rules
- `.md` files **may** include light HTML/CSS (e.g., `<div align="center">`, `<img>`, simple inline layout) when needed for GitHub/web/live preview.
- Use `$...$` / `$$...$$` for math and ```` ```mermaid ```` for diagrams.
- In **Dual** mode (`markdown/` + `<engine_id>/`), never mix engine syntax into `markdown/` and never mix Markdown/HTML into `<engine_id>/`. Share only `assets/images/`.
