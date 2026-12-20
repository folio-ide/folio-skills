# LaTeX (Tectonic) Reference

## Directory Layout
- `.folio/config.toml`
- `main.tex` (or `preamble.tex` imported by `main.tex`)
- `chapters/*.tex`
- `assets/images/`, `references.bib`, `outputs/`

## Rules
- Centralize `\documentclass`, `\usepackage{...}`, geometry, colors, and custom macros in `main.tex` / `preamble.tex`.
- Keep `chapters/*.tex` strictly pure LaTeX content (no `\documentclass`, no duplicated `\usepackage`, no raw Markdown/HTML).
- Point `\graphicspath{{assets/images/}}` or use relative paths from workspace root.

## Verification
```bash
tectonic main.tex
```
