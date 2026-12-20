# Research: SynthWave 84 Rebase Onto 2026 Dark

> Usage: Instantiate `2-RESEARCH.md` from this template for every PDD plan. Fast Track may shorten content, but must preserve this file shape and section headings.

**Date**: 2026-04-11  
**Agent**: vibe-flow  
**Status**: Complete  
**Related Plan**: `.github/plans/todo/ui/themes/synthwave-2026-dark-rebase/`

---

## 1. Context & Goals

### Business Objective

Modernize the SynthWave theme so it inherits VS Code's current dark-theme surface coverage while keeping the brand's neon identity and editor character.

### Technical Goals

- Rebuild the theme as a derivative of `2026-dark.json` instead of maintaining a fully standalone workbench palette.
- Preserve the SynthWave editor identity for the token roles that matter most to recognition and readability.
- Reduce maintenance drift by inheriting newly added VS Code UI color IDs from the baseline wherever possible.

### Success Criteria

- [ ] The theme file uses the 2026 Dark baseline as its starting point.
- [ ] Overrides are reduced to intentional SynthWave differences rather than blanket replacements.
- [ ] The resulting theme covers modern VS Code UI surfaces better than the current standalone file.

### Constraints

- Keep the extension's overall dark SynthWave character intact.
- Avoid unnecessary manifest or runtime-code changes; this is primarily a theme-data migration.
- Validate the result against real example files and editor surfaces, not just against the JSON definition.

---

## 2. Codebase Analysis

### Existing Patterns

**Architecture**:  
The extension contributes a single dark theme through `package.json`, and nearly all visual behavior is centralized in `themes/synthwave-color-theme.json`. The current theme is effectively standalone. The 2026 Dark baseline is not standalone; it includes `dark_modern.json` and then layers a narrower override set on top.

**Key Components**:

- `themes/synthwave-color-theme.json`: Current workbench colors and TextMate token rules.
- `package.json`: Registers the theme contribution and user-facing label.
- `README.md`: Describes the theme's visual positioning and screenshots.
- `/Applications/Visual Studio Code.app/Contents/Resources/app/extensions/theme-defaults/themes/2026-dark.json`: Proposed upstream baseline for the rebase.

**Data Flow**:

```mermaid
flowchart LR
    A[dark_modern.json] --> B[2026-dark.json]
    B --> C[Rebased SynthWave theme]
    C --> D[VS Code workbench surfaces]
    C --> E[Editor token and semantic coloring]
```

### Affected Files

| File               | Current Role                                   | Impact Level | Change Type |
| ------------------ | ---------------------------------------------- | ------------ | ----------- |
| `themes/synthwave-color-theme.json` | Current standalone theme definition         | High         | Modify      |
| `package.json`     | Theme contribution path and label              | Low          | Review      |
| `README.md`        | Theme description, screenshots, positioning    | Medium       | Review      |
| `examples/theme-showcase.ts` | Visual verification sample                | Low          | Review      |
| `examples/example-react.jsx` | Syntax verification sample                | Low          | Review      |

### Technical Debt

- The current theme duplicates many defaults instead of inheriting from the current VS Code baseline.
- The theme explicitly owns only 127 workbench color keys, while 2026 Dark contributes 268 overrides on top of a deeper default chain.
- Several overrides look legacy or over-specific, including 13 keys that do not exist in the 2026 Dark override set and must be revalidated.

### Conventions Discovered

**Code Style**:

- Theme files in this repo are JSONC and include explanatory comments at the top.
- `semanticHighlighting` is enabled in both the existing SynthWave theme and 2026 Dark.

**Testing Patterns**:

- The repo has example source files under `examples/` that can be used as visual syntax fixtures.
- The extension can be previewed in an Extension Development Host, which aligns with VS Code's own theme-development guidance.

**Documentation Standards**:

- The README is used as the public visual description of the theme and should stay accurate if the theme's visual balance changes.
- Theme registration is declared only once in `package.json`, so the implementation surface is narrow.

---

## 3. Alternative Analysis

### Alternative Matrix

| Approach                                | Principles Alignment | Pros                                                                 | Cons                                                                   | Risks   | Est. Effort | Recommendation |
| --------------------------------------- | -------------------- | -------------------------------------------------------------------- | ---------------------------------------------------------------------- | ------- | ----------- | -------------- |
| **A. Keep SynthWave standalone**        | Medium               | - Minimal structural change<br>- Full palette control<br>- Low setup | - Continues drift<br>- Misses baseline coverage gains<br>- Higher maintenance | Medium | 1-2 days    | Consider       |
| **B. Rebase on 2026 Dark**              | High                 | - Gains current VS Code coverage<br>- Matches user goal<br>- Lower future maintenance | - Requires disciplined override pruning<br>- Visual balance must be re-tuned | Medium | 2-3 days    | RECOMMENDED    |
| **C. Rebase directly on dark_modern**   | Medium               | - Simpler include chain<br>- More control than 2026 Dark            | - Skips the curated 2026 layer<br>- Moves away from the requested target | Medium | 2-3 days    | Reject         |

### Detailed Analysis

#### Approach A: Keep SynthWave standalone

**Description**: Continue maintaining the current theme as a full workbench and token definition, adding missing keys only when they are noticed.

**Technical Considerations**:

- Keeps all current color choices exactly where they are.
- Preserves the maintenance burden of tracking new VS Code theme IDs manually.

**Implementation Path**:

1. Add newer missing color IDs by hand.
2. Keep existing token rules largely unchanged.
3. Patch regressions incrementally.

**Example**:

```json
{
  "type": "dark",
  "colors": {
    "activityBar.background": "#0A0A0A"
  }
}
```

**Alignment with Project Principles**:

- Yes: minimal disruption to the current extension structure.
- Partial: does not reduce maintenance drift.
- No: does not use the requested 2026 Dark baseline.

---

#### Approach B: Rebase on 2026 Dark  RECOMMENDED

**Description**: Make the new SynthWave theme inherit from 2026 Dark and then add only the overrides required to retain the SynthWave identity.

**Technical Considerations**:

- 114 existing workbench keys already map directly to keys present in 2026 Dark.
- 154 baseline-only keys can likely be inherited instead of being recreated.
- Canonical token roles differ sharply today, especially for keywords, variables, functions, headings, and JSON property names.

**Implementation Path**:

1. Add the baseline include relationship.
2. Rebuild workbench overrides from a keep-or-drop migration map.
3. Reintroduce token rules only where the SynthWave identity genuinely depends on them.

**Example**:

```json
{
  "include": "../../../../Applications/.../2026-dark.json",
  "colors": {
    "activityBar.activeBorder": "#F92672"
  }
}
```

**Alignment with Project Principles**:

- Yes: directly satisfies the requested baseline strategy.
- Yes: lowers future theme-maintenance overhead.
- Partial: requires a careful review of branding-sensitive editor token choices.

**Why Recommended**:

It gives the theme a modern default surface model while keeping the SynthWave identity where it is most visible. It also matches VS Code's documented guidance to start from an existing theme and customize it.

---

#### Approach C: Rebase directly on dark_modern

**Description**: Skip the 2026 Dark layer and inherit from `dark_modern.json` instead.

**Technical Considerations**:

- Likely reduces one layer of indirection.
- Ignores whatever refinements 2026 Dark adds over `dark_modern.json`.

**Implementation Path**:

1. Point the theme include at `dark_modern.json`.
2. Rebuild both the 2026 Dark and SynthWave adjustments locally.

**Why Rejected**:

The user's stated target is 2026 Dark, not a lower-level parent. This path gives up the curated 2026 layer without a compensating benefit.

---

## 4. External Discovery

### Library/Framework Research

#### VS Code Color Theme Guide

**Source**: [Documentation](https://code.visualstudio.com/api/extension-guides/color-theme)  
**Last Updated**: 2026-04-08  
**License**: Microsoft documentation terms  
**Community**: Canonical VS Code extension guidance

**Key Features**:

- Recommends starting from an existing theme and customizing it.
- Separates workbench colors from syntax token theming.
- Documents live preview in an Extension Development Host for iterative validation.

**Relevant to This Task**:

- Confirms the rebase approach is aligned with the intended VS Code theming workflow.
- Supports using example files and the Extension Development Host as the primary validation loop.

**Concerns**:

- The guide is high level and does not prescribe which specific overrides a brand-heavy theme should keep.

---

#### Additional Libraries

**Source**: None required  
**Last Updated**: 2026-04-11  
**License**: N/A  
**Community**: N/A

**Key Features**:

- No third-party libraries are needed for the migration.

**Why Not Selected**:

- The work is entirely within existing VS Code theme JSON data and extension packaging.

---

### Best Practices Research

**Source**: [VS Code Color Theme Guide](https://code.visualstudio.com/api/extension-guides/color-theme)

**Key Findings**:

- Starting from an existing theme is the simplest supported path for new theme creation.
- Workbench colors and syntax colors should be evaluated independently.
- Theme changes can be previewed live in an Extension Development Host.

**Applicability**: These points directly support a baseline-first rebase rather than continuing to own a standalone full theme definition.

---

### Similar Implementations

**Project**: VS Code built-in 2026 Dark theme

**Approach**: Uses theme inheritance by including `dark_modern.json` and layering a smaller override set on top.

**Lessons Learned**:

- The baseline can own broad UI coverage while a derived theme stays relatively focused.
- The include chain is a practical way to keep up with VS Code surface-area growth.

---

## 5. Proof of Concept

### POC Files (Temporary)

> No temporary files were created during planning.

### POC Goal

Quantify whether the current SynthWave theme is close enough to 2026 Dark to justify a rebase.

### POC Steps

1. Parsed both theme files as JSONC.
2. Counted overlapping and non-overlapping workbench color IDs.
3. Sampled canonical token roles across both themes.

### POC Outcome

- Workbench overlap exists for 114 keys, which makes a rebase tractable.
- 154 additional 2026 Dark keys would be inherited rather than recreated.
- The largest editorial decisions are in token-color personality, not in workbench structure.

### POC Risks / Follow-up

- The exact include path strategy needs implementation-time validation inside the extension.
- Token-color pruning should be done while viewing the example fixtures, not by static JSON comparison alone.
