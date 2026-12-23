# Typst + Pandoc Reference

## 1. Typst + Pandoc (Default — Academic Layout)
- `.folio/config.toml`: `engine = "typst"`, `pandoc = true`, `preset = "<id>"`, `language = "es" | "en"`
- `.folio/pdf.toml`: `preset`, `language`, `paper`, `margin`, `style_template = "templates/style.typ"`, `include_toc = true`, `show_page_numbers = true`
- `templates/style.typ`: single source of truth for `#set page`, `#set text`, `#set par`, `#show` rules, and `// folio:theme:start ... // folio:theme:end` markers
- `references.bib`: centralized BibTeX database
- `front-matter/01-cover.md`
- `chapters/10-introduction.md`, `chapters/20-*.md`, ...
- `back-matter/90-conclusions.md`, `back-matter/99-references.md`
- `annexes/`
- `assets/images/`
- `dist/` (exported PDF / `.docx` outputs)

## 2. Typst + Pandoc (Simple Layout)
- `.folio/config.toml`, `.folio/pdf.toml`, `templates/style.typ`, `references.bib`
- `content/index.md`, `content/01-intro.md`, ...
- `assets/images/`, `dist/`

## 3. Typst Native (Pure `.typ` — Secondary)
- `.folio/config.toml`, `.folio/pdf.toml`, `templates/style.typ`, `main.typ`, `chapters/*.typ`, `assets/images/`, `outputs/`

## Conversion & Authoring Rules
- Keep prose in standard Markdown (`#`, `**`, lists, simple tables, `$...$`, `[@key]`).
- Use ```` ```{=typst} ... ``` ```` only when Markdown cannot express the layout (e.g., `#grid(...)`, `#figure(...)`, complex tables).
- Never write raw HTML (`<div>`, `<table>`, `<br>`) in `.md` chapters.
- Never place `#set page(...)` or `#set text(...)` inside `.md` chapters or `{=typst}` blocks; put all global styling in `templates/style.typ`.
- Verify with:
  ```bash
  pandoc -f markdown -t typst --wrap=none chapters/10-introduction.md
  typst compile --root . main.typ dist/output.pdf
  ```
