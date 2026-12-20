# Engine Design Files Reference

- **Typst / Dual / Hybrid**: `templates/style.typ` or `typst/templates/style.typ` (keep `// folio:theme:start ... // folio:theme:end` markers intact for PDF Studio).
- **LaTeX (Native / Dual)**: `main.tex` or `preamble.tex` / `style.sty` (in Dual mode: `latex/main.tex` or `latex/preamble.tex`).
- **Quarto (Native / Dual)**: `_quarto.yml` (in Dual mode: `quarto/_quarto.yml`) plus optional `styles.css`.
- **mdBook / Zola / Hugo**: theme/CSS overrides (`theme/`, `static/css/`, `sass/`).
- **Generic / Custom Engines**: centralize layout/theme configuration in the engine's root config or style file (`<engine_id>/...` in Dual mode).
