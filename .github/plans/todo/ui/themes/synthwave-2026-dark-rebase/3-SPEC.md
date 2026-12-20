# Specification: SynthWave 84 Rebase Onto 2026 Dark

> Usage: Instantiate `3-SPEC.md` from this template for every PDD plan. Fast Track may shorten content, but must preserve this file shape and section headings.

**Date**: 2026-04-11  
**Agent**: vibe-flow  
**Status**: Draft  
**Related Plan**: `.github/plans/todo/ui/themes/synthwave-2026-dark-rebase/`  
**Based on Research**: `2-RESEARCH.md`

---

## 0. Business Context

### Problem Statement

The current SynthWave theme owns too much of the workbench surface directly, which makes it harder to benefit from newer VS Code dark-theme refinements and increases the chance of missing newer color IDs.

### User Impact

Users keep the recognizable SynthWave editor experience but gain more complete and up-to-date UI coverage through the 2026 Dark baseline.

### Success Criteria

- [ ] The theme inherits from 2026 Dark.
- [ ] The rebased theme still reads as SynthWave rather than as a recolored stock dark theme.
- [ ] Validation across representative UI and language fixtures finds no major regressions.

### Scope

**In Scope:**

- Rework `themes/synthwave-color-theme.json` around a 2026 Dark baseline.
- Re-evaluate workbench overrides and token rules for necessity.
- Update theme-facing documentation if the visual story changes.

**Out of Scope:**

- Changes to glow-effect runtime behavior.
- New commands, settings, or packaging workflows unrelated to the theme rebase.

---

## 1. Executive Summary

### What are we building?

A rebased version of SynthWave 84 that extends VS Code's 2026 Dark theme instead of acting as a standalone dark theme, with a smaller and more deliberate override set.

### Why?

This reduces maintenance drift, improves compatibility with modern VS Code surfaces, and matches the user's stated goal of rebuilding SynthWave on top of the newer built-in baseline.

### Success Metrics

- Workbench override count is meaningfully lower than the current standalone definition.
- Visual review shows acceptable coverage for editor, activity bar, sidebar, tabs, quick input, panel, terminal, and notifications.
- Core SynthWave token signatures remain intact for comments, keywords, variables, functions, and headings.

---

## 2. Architecture Design

### System Overview

```mermaid
flowchart TD
    A[dark_modern.json] --> B[2026-dark.json]
    B --> C[Rebased SynthWave theme]
    C --> D[Workbench colors]
    C --> E[TextMate token rules]
    C --> F[Semantic highlighting]
```

### Component Diagram

```mermaid
classDiagram
    class BaselineTheme {
        include dark_modern.json
        colors
        tokenColors
    }
    class SynthWaveTheme {
        include 2026-dark.json
        colors overrides
        tokenColors overrides
    }
    class ExtensionManifest {
        contributes.themes
    }
    ExtensionManifest --> SynthWaveTheme
    BaselineTheme --> SynthWaveTheme
```

### Data Flow

```mermaid
sequenceDiagram
    participant Dev as Theme Author
    participant Base as 2026 Dark
    participant Theme as SynthWave Rebase
    participant VSCode as Extension Host

    Dev->>Base: Inspect inherited colors and token rules
    Dev->>Theme: Apply selective SynthWave overrides
    Theme->>VSCode: Load contributed theme JSON
    VSCode-->>Dev: Live preview in Extension Development Host
```

### Key Architectural Decisions

**Decision 1**: Use 2026 Dark as the parent theme

- **Rationale**: It is the requested target and already models a modern built-in dark theme layered over `dark_modern.json`.
- **Alternatives Considered**: Keep the theme standalone; rebase directly on `dark_modern.json`.
- **Trade-offs**: Some current SynthWave overrides must be pruned or re-tuned rather than copied wholesale.

**Decision 2**: Treat overrides as exceptions, not defaults

- **Rationale**: This maximizes the benefit of the baseline and prevents drift from reappearing immediately.
- **Alternatives Considered**: Copy the current full theme over the baseline with only path-level changes.
- **Trade-offs**: Requires more up-front editorial review of each retained override.

---

## 3. API / Interface Changes

### New Interfaces

```json
{
  "include": "path-to-2026-dark.json",
  "colors": {
    "activityBar.activeBorder": "#F92672"
  }
}
```

### Modified Interfaces

```json
// BEFORE
{
  "type": "dark",
  "semanticHighlighting": true,
  "colors": {
    "activityBar.background": "#0A0A0A"
  }
}

// AFTER
{
  "include": "path-to-2026-dark.json",
  "type": "dark",
  "semanticHighlighting": true,
  "colors": {
    "activityBar.activeBorder": "#F92672"
  }
}
```

### API Endpoints

#### New Endpoints

None.

---

#### Modified Endpoints

None. This work changes theme data only.

---

## 4. Data Model Changes

### New Tables/Collections

None.

---

### Modified Tables/Collections

None. The effective data model change is the theme JSON structure itself: parent-theme inheritance plus a smaller override set.

---

## 5. Implementation Plan

### Phase 1: Inventory And Categorize

1. Snapshot the current SynthWave workbench and token-color definitions.
2. Mark all workbench keys as overlapping, baseline-only gain, or SynthWave-only legacy.
3. Establish a keep, remap, or drop decision for each current override.

### Phase 2: Rebuild Workbench Layer

1. Introduce the baseline include.
2. Keep only the UI overrides that define SynthWave's brand or fix contrast.
3. Validate newer surfaces that become inherited from 2026 Dark.

### Phase 3: Rebuild Token Layer

1. Compare canonical token roles with the current SynthWave palette.
2. Retain the high-value SynthWave syntax cues.
3. Drop token rules that no longer provide meaningful differentiation.

### Phase 4: Validate And Document

1. Preview in an Extension Development Host.
2. Review the example files and representative workbench surfaces.
3. Update README screenshots or messaging if needed.

---

## 6. Risks & Mitigations

| Risk | Impact | Likelihood | Mitigation |
| ---- | ------ | ---------- | ---------- |
| Theme identity weakens after baseline adoption | Medium | Medium | Keep a shortlist of must-preserve SynthWave accents and token roles before pruning |
| Baseline include path behaves differently in packaged extension | High | Medium | Validate include behavior early in the Extension Development Host and package flow |
| Token simplification causes readability regressions in some languages | Medium | Medium | Review JavaScript, TypeScript, Markdown, HTML, CSS, and JSON examples before finalizing |

---

## 7. Verification Strategy

### Automated / Static Checks

- Validate the theme file for unsupported or stale color IDs.
- Confirm the extension still contributes the same theme entry in `package.json` unless intentionally changed.

### Manual Checks

- Preview the theme in an Extension Development Host.
- Review sidebar, activity bar, tabs, status bar, quick input, notifications, terminal, and editor widgets.
- Open the repo's example files to inspect token-color behavior across different syntaxes.

### Exit Criteria

- The rebased theme feels recognizably SynthWave.
- Inherited modern UI surfaces look consistent without excessive local overrides.
- Documentation remains accurate for end users.
