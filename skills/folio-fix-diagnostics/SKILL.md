---
name: folio-fix-diagnostics
description: Diagnose and repair active compiler, LSP, sandbox root, and broken asset-path errors while preserving Folio's centralized design and directory purity.
---

# Folio Fix Diagnostics

Use this skill when Folio's preview compiler, LSP, or analyzer reports errors or warnings.

## Phase 1: Triage Diagnostics
1. Read every active diagnostic (file path, line/column, severity, source, and exact message).
2. Group root causes before editing (e.g., one missing import or bad `assets/` path often causes cascading errors).

## Phase 2: Common Failure Patterns
Consult `references/engines.md` for engine-specific fixes, especially:
- **Sandbox / root-escape errors**: Fix relative paths so assets resolve inside the workspace root (`assets/images/...`) rather than `../../` outside the project sandbox.
- **Missing imports or undefined symbols**: Check the centralized style/preamble file first before duplicating definitions into chapters.
- **Syntax / unclosed delimiters**: Repair minimally at the reported span without altering unrelated prose or design rules.

## Phase 3: Guardrails & Verification
- Never silence errors by deleting user content or moving design setup back into chapters.
- Keep engine files strictly in their native syntax (light HTML/CSS is only allowed in `.md` files).
- Re-run the engine's compiler/check and verify zero errors remain.
