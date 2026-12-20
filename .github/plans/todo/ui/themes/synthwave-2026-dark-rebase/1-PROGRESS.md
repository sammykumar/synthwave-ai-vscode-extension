# Progress & Tasks

> Purpose: Combined task plan and chronological execution log. Tracks what needs to be done, what changed, and why.

> Usage: Instantiate `1-PROGRESS.md` from this template for every PDD plan. Fast Track may shorten content, but must preserve this file shape and section headings.

---

## Task Plan

**Date**: 2026-04-11  
**Agent**: vibe-flow  
**Status**: Draft  
**Based on Spec**: `3-SPEC.md`

### Goal

Rebuild SynthWave 84 as a focused override layer on top of VS Code's 2026 Dark baseline while preserving the neon brand identity.

### Approach

Start from the 2026 Dark include chain, keep its broader workbench coverage as the default surface, and then reapply SynthWave-specific overrides only where they materially improve branding, contrast, or syntax clarity.

### Pre-Implementation Checklist

- [ ] Spec reviewed and approved (`3-SPEC.md`)
- [ ] Research findings validated (`2-RESEARCH.md`)
- [ ] Dependencies identified and available

### Implementation Tasks

#### Task 1: Build The Migration Map

**Goal**: Convert the current theme comparison into an explicit override inventory.

**Files**:

- `themes/synthwave-color-theme.json` (modify)
- `README.md` (review)

**Steps**:

1. Use `2026-dark.json` as the parent baseline and keep its include relationship intact.
2. Classify the current SynthWave workbench keys into overlap, baseline-only coverage gains, and SynthWave-only legacy keys.
3. Mark each existing override as keep, remap, or drop before editing the theme file.

**Verification**:

- [ ] Confirm the migration map accounts for the measured overlap: 114 shared keys, 154 baseline-only keys, 13 SynthWave-only keys.
- [ ] Confirm every retained override has a reason tied to branding, readability, or interaction clarity.

**Status**: Not Started

---

#### Task 2: Rebuild Workbench Colors On The Baseline

**Goal**: Replace the standalone workbench palette with a 2026 Dark derivative.

**Files**:

- `themes/synthwave-color-theme.json` (modify)

**Steps**:

1. Add an `include` entry that points to the 2026 Dark theme or its effective baseline structure.
2. Remove redundant overrides that now match the baseline or no longer improve the SynthWave identity.
3. Reintroduce neon accents selectively for high-value surfaces such as activity, focus, selection, status, and Git feedback.

**Verification**:

- [ ] Theme loads with no invalid color IDs.
- [ ] Newer UI surfaces inherited from 2026 Dark render acceptably without requiring blanket overrides.

**Status**: Not Started

---

#### Task 3: Rebuild Syntax And Semantic Highlighting

**Goal**: Preserve the recognizably SynthWave editor language while reducing drift from the modern VS Code token model.

**Files**:

- `themes/synthwave-color-theme.json` (modify)

**Steps**:

1. Compare canonical token roles between 2026 Dark and SynthWave for comments, keywords, strings, variables, functions, headings, and markup.
2. Keep the SynthWave palette for the roles that define the theme, but normalize outlier mappings that reduce readability or feel accidental.
3. Review whether semantic token styling needs to be added or whether `semanticHighlighting: true` is sufficient for the first rebase.

**Verification**:

- [ ] Strings, keywords, variables, and functions remain visually distinct across the example files.
- [ ] Token rules are reduced to intentional overrides rather than a full standalone replacement of the baseline language palette.

**Dependencies**: Requires Task 2 complete

**Status**: Not Started

---

#### Task 4: Validate, Document, And Package The Rebase

**Goal**: Prove the rebased theme works and update the extension messaging if the visual direction shifts.

**Files**:

- `README.md` (modify)
- `package.json` (review)
- `examples/example-page.html` (review)
- `examples/example-react.jsx` (review)
- `examples/theme-showcase.ts` (review)

**Steps**:

1. Run the extension in an Extension Development Host and inspect representative UI surfaces and example files.
2. Capture before and after screenshots to confirm the new baseline improves coverage without losing the SynthWave feel.
3. Update README copy or screenshots if the theme positioning changes from standalone theme to modern baseline derivative.

**Verification**:

- [ ] Extension Development Host preview looks correct in editor, sidebar, panel, terminal, menus, and tabs.
- [ ] README and marketplace-facing copy remain accurate.

**Dependencies**: Requires Task 3 complete

**Status**: Not Started

---

### Task Summary

| Status       | Count | Tasks     |
| ------------ | ----- | --------- |
| Complete     | 0     | -         |
| In Progress  | 0     | -         |
| Not Started  | 4     | Tasks 1-4 |
| **Total**    | **4** | -         |

---

## Execution Log

## Quick Index

| Date       | Work Item        | Status | Key outputs                                      |
| ---------- | ---------------- | ------ | ------------------------------------------------ |
| 2026-04-11 | Vibe Flow Plan   | PASS   | Theme comparison, migration strategy, task plan  |

---

## 2026-04-11 — Vibe Flow

### Summary

| Field   | Value                                                                                  |
| ------- | -------------------------------------------------------------------------------------- |
| Goal    | Create a plan to rebuild SynthWave 84 on top of the 2026 Dark baseline                 |
| Scope   | Theme JSON, manifest touchpoints, validation surfaces, and migration sequencing         |
| Status  | PASS                                                                                   |
| Owner   | vibe-flow                                                                              |
| Related | Plan: `.github/plans/todo/ui/themes/synthwave-2026-dark-rebase/`                       |

### Research Findings

| Area              | Details                                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------------ |
| Key discoveries   | - `2026-dark.json` is an override theme that includes `dark_modern.json`<br>- 114 workbench keys overlap<br>- 154 keys would be gained from the baseline<br>- 13 SynthWave-only keys need explicit decisions |
| Alternatives      | Evaluated three migration paths and selected a 2026 Dark rebase with selective SynthWave overrides          |
| External sources  | - VS Code Color Theme guide: recommended to start from an existing theme and customize it                   |
| Notes / decisions | - Keep the plan in `todo/` because the user asked for planning only<br>- Preserve the existing theme label unless branding changes are intentional |

**Files reviewed**

- `/Applications/Visual Studio Code.app/Contents/Resources/app/extensions/theme-defaults/themes/2026-dark.json`
- `themes/synthwave-color-theme.json`
- `package.json`
- `README.md`

### Outputs

| File          | Status   |
| ------------- | -------- |
| 1-PROGRESS.md | Complete |
| 2-RESEARCH.md | Complete |
| 3-SPEC.md     | Complete |

### Risks

| Risk                                 | Impact | Likelihood | Mitigation                                                  | Owner | Link |
| ------------------------------------ | ------ | ---------- | ----------------------------------------------------------- | ----- | ---- |
| Neon accents become too muted        | Medium | Medium     | Reserve overrides for the identity-defining surfaces first  | Team  | -    |
| Legacy overrides hide baseline gains | High   | Medium     | Remove or justify every override during Task 1             | Team  | -    |
| New VS Code UI surfaces go untested  | Medium | Medium     | Validate in Extension Development Host before publishing    | Team  | -    |

### Follow-ups

| Item                                         | Priority | Owner | Due        | Link |
| -------------------------------------------- | -------- | ----- | ---------- | ---- |
| Capture before and after screenshots         | P1       | Dev   | 2026-04-12 | -    |
| Decide whether to document the baseline swap | P2       | Dev   | 2026-04-12 | -    |

---