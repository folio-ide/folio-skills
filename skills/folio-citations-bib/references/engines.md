# Citations & Bibliography Reference (Pandoc + Typst)

- **Bibliography file**: Place BibTeX entries in `references.bib` at the workspace root.
- **In-text citations (Markdown)**: Cite keys using Pandoc syntax `[@key]` or `[@key1; @key2]`.
- **Rendering**:
  - In `back-matter/99-references.md` (or at the end of the document), render the bibliography via a `{=typst}` block:
    ````markdown
    ```{=typst}
    #bibliography("../references.bib")
    ```
    ````
  - Style rules (e.g., APA 7 CSL) are configured in `.folio/pdf.toml` / `templates/style.typ` or the active Style Pack.
- **Pure Typst**: Declare `#bibliography("references.bib")` once in `main.typ` or `back-matter/99-references.typ`.
