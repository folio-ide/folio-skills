---
name: folio-citations-bib
description: Validate, normalize, and connect `.bib` bibliographies and in-text citations across Folio workspaces without duplicating bibliography config across chapters.
---

# Folio Citations & Bibliography

Use this skill when managing `.bib` files, citation keys, or bibliography rendering.

## Phase 1: Audit
1. Locate all `.bib` / `.yml` bibliography files and inspect how the active engine loads them (`references/engines.md`).
2. Scan all chapters for citation keys and cross-check them against the bibliography entries.

## Phase 2: Repair & Normalize
- Fix duplicate citation keys, malformed BibTeX braces, and missing required fields (`author`, `title`, `year`).
- Report any cited key missing from `.bib` or unused orphaned entries.
- Keep bibliography declaration centralized (entry/style config) rather than repeating it in every chapter.

## Phase 3: Verify
Compile the project and confirm all citations resolve without `[?]` or missing-key warnings.
