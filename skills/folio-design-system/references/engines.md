# Design File Conventions (Typst + Pandoc)

- **Centralized style file**: `templates/style.typ` (referenced by `style_template` in `.folio/pdf.toml`).
  - Keep `// folio:theme:start ... // folio:theme:end` markers intact for PDF Studio preset updates.
  - Centralize `#set page(...)`, `#set text(...)`, `#set par(...)`, `#show heading: ...`, and `#show table: ...` here.
- **Style Packs**: Reusable presets live outside the workspace in `~/.folio/styles/<preset>/` (`style.toml`, `style.typ`, `fonts/`, optional `docx/`).
- **Content chapters**: `.md` files in `front-matter/`, `chapters/`, `back-matter/`, `annexes/` (or `content/`) must never contain `#set page`, `#set text`, or raw HTML.
