---
name: folio-design-system
description: Centralize document styling, typography, and layout rules into the workspace's single engine design file while keeping content chapters clean and preserving Folio theme markers.
---

# Folio Design System

Use this skill when creating, refactoring, or auditing visual styling in a Folio workspace.

## Phase 1: Inspect Active Engine (Read-Only)
1. Read `.folio/config.toml`, `.folio/pdf.toml`, or root project manifests to identify the active engine.
2. Locate the workspace's **single** design/style file (see `references/engines.md` for engine-specific paths and conventions).
3. Scan chapter/content files for leaked or duplicated layout rules.

## Phase 2: Rules & Guardrails
- **Single source of truth for design**: All page geometry, margins, typography, color palettes, headings, headers/footers, and reusable components must live in the centralized style file.
- **Pure content chapters**: Strip duplicated page/font/layout setup from individual chapters and replace them with calls/imports from the centralized style file.
- **Strict engine directory vs. Markdown**: Files inside the engine directory must contain pure native engine syntax only. Markdown files (`.md`) may retain light HTML/CSS for web/preview when appropriate, without polluting the engine's directory.
- **Never** break relative `assets/` paths or overwrite user prose.

## Phase 3: Verify
Run the active engine's build/check command and confirm zero errors or visual regressions.
