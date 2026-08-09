# Tasks: Entropic Scar Scoring Guard

## Subtask Index

| ID | Description | Work Package | Parallel |
| --- | --- | --- | --- |
| T001 | Add regression tests for Scar eligibility and scoring deferral | WP01 | No |
| T002 | Implement canonical Entropic Scar eligibility service | WP01 | No |
| T003 | Reuse eligibility in prompt generation and guard status scoring | WP01 | No |
| T004 | Format, test, and inventory the clean upstream diff | WP01 | No |

## WP01 — Guard status scoring behind Entropic Scar

**Prompt**: `tasks/WP01-guard-entropic-scar-status-scoring.md`  
**Priority**: P1  
**Dependencies**: None  
**Estimated prompt size**: ~260 lines

**Summary**: Deliver the smallest behavior-preserving fix for premature public
objective auto-pass when a payable Entropic Scar technology choice can still
change eligibility.

**Independent test**: Focused tests demonstrate that a meaningful Scar choice
defers no-score, while no-payment, no-technology, and no-ship cases preserve the
existing path.

### Included subtasks

- [x] T001 Add regression tests for Scar eligibility and scoring deferral (WP01)
- [x] T002 Implement canonical Entropic Scar eligibility service (WP01)
- [x] T003 Reuse eligibility in prompt generation and guard status scoring (WP01)
- [x] T004 Format, test, and inventory the clean upstream diff (WP01)

### Implementation sketch

1. Express the reproduced scenarios through focused Java tests before changing
   production behavior.
2. Extract the existing Scar technology candidate and payment rules into one
   small service.
3. Reuse that service for button generation and for the narrow no-score guard.
4. Run the relevant/full checks and prepare only Java source/test changes for
   the eventual upstream PR.

### Parallel opportunities

None. The test seam, eligibility service, and `StatusHelper` guard are tightly
coupled and should be implemented in one lane to avoid competing interfaces.

### Risks

- Eligibility drift for Twilight's Fall, Aurelion, Scepter, excluded `vax` and
  `vay`, and already-owned technologies.
- Leaving forced scoring order blocked without actionable instructions.
- Accidentally including local planning scaffolding in the upstream PR.
