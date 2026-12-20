# Typst, Dual & Hybrid Reference

## Directory Layouts
- **Typst**: `.folio/config.toml`, `.folio/pdf.toml`, `templates/style.typ`, `main.typ`, `chapters/*.typ`, `assets/images/`, `outputs/`
- **Dual**: `.folio/config.toml`, `.folio/pdf.toml`, `markdown/*.md`, `typst/templates/style.typ`, `typst/main.typ`, `typst/chapters/*.typ`, `assets/images/`, `outputs/`
- **Hybrid**: `.folio/config.toml`, `.folio/pdf.toml`, `content/*.md`, `templates/style.typ`, `assets/images/`, `outputs/`

## Centralized `style.typ`
All `#set page(...)`, `#set text(...)`, `#set par(...)`, heading rules, and `// folio:theme:start ... // folio:theme:end` markers live **only** in `templates/style.typ` (or `typst/templates/style.typ`).

```typst
#let project(title: "", body) = {
  set page(paper: "a4", margin: 2.2cm, numbering: "1 / 1")
  set text(size: 11pt, fill: rgb("#18181B"))
  set par(leading: 0.65em, justify: false)
  // folio:theme:start
  // folio-theme: accent=#2563EB, heading=numbered, callout=left_bar
  set heading(numbering: "1.1")
  show heading: it => block(below: 0.7em)[#text(fill: rgb("#2563EB"))[#it]]
  // folio:theme:end
  align(center)[#text(size: 20pt, weight: "bold")[#title]]
  v(1em)
  body
}
```

## Manifests
- `.folio/config.toml`: `[preview]` (`open_by_default = true`, `auto_compile = true`, `sync_scroll = true`)
- `.folio/pdf.toml`: `files`, `paper`, `orientation`, `margin`, `page_break_between_files`, `show_page_numbers`, `include_toc`, `font_size_tenths`, `style_template`

## Verification
```bash
typst compile main.typ outputs/main.pdf
```
