# Generic / Custom Engine Reference

Use this layout when migrating a project for any newly installed or custom engine without a dedicated built-in template (e.g., AsciiDoctor, SILE, Sphinx, custom CLI).

## Native Layout
- `.gitignore`
- `README.md`
- `.folio/config.toml`
- `main.<ext>` (`.adoc`, `.sil`, `.rst`, `.typ`, `.tex`, `.qmd`, or `.md`)
- `assets/images/`, `outputs/`

## Dual Layout (`markdown/` + `<engine_id>/`)
- `.gitignore`, `README.md`, `.folio/config.toml`
- `markdown/index.md`
- `<engine_id>/main.<ext>` (strictly pure native engine syntax)
- `assets/images/`, `outputs/`
