# Engine Diagnostics Reference

- **Typst (Native / Dual)**:
  - `path would escape the project root`: Pass/resolve relative to workspace root (`assets/images/...`), or check `--root` when compiling subfiles (`typst/main.typ` in Dual mode).
  - Undefined functions in chapters: Import from `templates/style.typ` (`#import "../templates/style.typ": *`).
- **LaTeX / Tectonic (Native / Dual)**:
  - `File not found`: Check `\input` / `\include` / `\graphicspath` relative to `main.tex` (or `latex/main.tex` in Dual mode).
  - Undefined control sequence: Add missing `\usepackage{...}` in `main.tex` / `preamble.tex`, never in chapters.
- **Quarto / Markdown / Generic Engines**:
  - Broken image/link paths: Resolve relative to workspace `assets/` or the engine's `<engine_id>/` directory.
