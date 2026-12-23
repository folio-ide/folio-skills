# Folio Agent Skills

Official [skills.sh](https://skills.sh) repository for **Folio** Docs-as-Code workspaces.

## Install with `skills.sh` CLI

```bash
# Install all Folio skills into your workspace
npx skills add MarkOne-dev/folio-skills --all -y

# Install a specific skill
npx skills add MarkOne-dev/folio-skills --skill folio-project-migration -y
```

## Included Skills

| Skill | Purpose |
| --- | --- |
| `folio-project-migration` | Interactive audit & migration into Folio's **Typst + Pandoc** structure (`Academic` or `Simple` layout, `.md` + `{=typst}`, `templates/style.typ`) |
| `folio-design-system` | Centralize visual styling into the workspace's single design file without mixing code into chapters |
| `folio-fix-diagnostics` | Diagnose and repair active compiler, LSP, and asset-path errors |
| `folio-citations-bib` | Validate, normalize, and wire `.bib` bibliographies across engines |
| `folio-document-review` | Editorial and structural review of headings, cross-references, and clarity |
