# Diagnostics Reference (Pandoc + Typst)

- **Pandoc (`markdown -> typst`)**:
  - Unclosed `{=typst}` block: Ensure every ```` ```{=typst} ```` fence has a matching closing ```` ``` ```` on its own line.
  - Malformed inline raw Typst: Use `` `...`{=typst} `` with no spaces between the closing backtick and `{=typst}`.
- **Typst (`typst compile`)**:
  - `path would escape the project root`: Resolve image/asset paths relative to the workspace root (`assets/images/...`) or check `--root .`.
  - Missing font warnings: Install the font via **Settings → Appearance → Font Directory (Fontsource)** (`~/.folio/fonts`) or place `.ttf`/`.otf` files in `assets/fonts/`.
  - Undefined symbol in `{=typst}`: Check imports/definitions in `templates/style.typ` before duplicating helpers into chapters.
- **LSPs**:
  - `marksman` handles `.md` links and headings.
  - `tinymist` handles `.typ` files (`templates/style.typ`, `main.typ`).
