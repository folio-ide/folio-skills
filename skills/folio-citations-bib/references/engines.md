# Engine Bibliography Reference

- **Typst**: Centralize `#bibliography("references.bib", style: "ieee")` (or chosen CSL) in `main.typ` / `templates/style.typ`; cite with `@key`.
- **LaTeX**: Centralize `\bibliography{references}` or `\addbibresource{references.bib}` in `main.tex` / `preamble.tex`; cite with `\cite{key}` or `\autocite{key}`.
- **Quarto / Pandoc**: Set `bibliography: references.bib` in `_quarto.yml` or document frontmatter; cite with `[@key]`.
