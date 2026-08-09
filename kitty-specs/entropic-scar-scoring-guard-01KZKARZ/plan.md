# Implementation Plan: Entropic Scar Scoring Guard

**Branch**: `codex/entropic-scar-status-scoring` | **Date**: 2026-08-09 | **Spec**: `spec.md`
**Input**: Feature specification from `kitty-specs/entropic-scar-scoring-guard-01KZKARZ/spec.md`

## Summary

Extract the existing Entropic Scar eligibility calculation into a small helper
and use it both for prompt generation and status-scoring auto-pass. When a
payable Scar technology choice can still change objective eligibility, keep the
player in the scoring queue and direct them to resolve the choice before using
the normal scoring controls. Preserve all existing behavior otherwise.

## Technical Context

**Language/Version**: Java 26  
**Primary Dependencies**: JDA, Lombok `@UtilityClass`, existing AsyncTI4 game and mapper models  
**Storage**: Existing in-memory/persisted `Game` stored values; no schema change  
**Testing**: JUnit 5 with AssertJ, focused unit tests plus Maven build and Spotless  
**Target Platform**: AsyncTI4 Discord bot JVM runtime  
**Project Type**: Single Maven Java application  
**Performance Goals**: One bounded scan of tiles and faction technologies at status start  
**Constraints**: No new framework; no live deploy; unchanged Scar costs and scoring rules  
**Scale/Scope**: Two production classes at most and one focused test class

## Charter Check

No project charter is present. Built-in locality, specification fidelity,
test-first, targeted staging, and PR-only directives apply. The design stays
local to status/Scar logic and adds behavior-focused regression tests.

## Project Structure

```text
src/main/java/ti4/helpers/StatusHelper.java
src/main/java/ti4/service/tech/EntropicScarService.java
src/test/java/ti4/service/tech/EntropicScarServiceTest.java
```

**Structure Decision**: Put the reusable eligibility query beside other
technology services, leaving status orchestration in `StatusHelper`. Tests use
the public/package-visible service seam rather than Discord message internals.

## Complexity Tracking

No charter violations or additional abstractions are required.

## Implementation Concern Map

### IC-01 — Canonical Scar eligibility

- **Purpose**: Represent whether a player has a payable unresolved Scar
  technology choice without duplicating rules.
- **Relevant requirements**: FR-002, FR-005
- **Affected surfaces**: `EntropicScarService`, focused service tests
- **Sequencing/depends-on**: none
- **Risks**: Twilight's Fall, Aurelion, Scepter, excluded `vax`/`vay`, and
  already-owned techs must match current prompt behavior.

### IC-02 — Status scoring guard and prompt order

- **Purpose**: Prevent premature no-score persistence while preserving the old
  path for every player without a meaningful Scar choice.
- **Relevant requirements**: FR-001, FR-003, FR-004
- **Affected surfaces**: `StatusHelper`
- **Sequencing/depends-on**: IC-01
- **Risks**: Forced scoring-order queues must remain blocked until an explicit
  score/no-score choice; prompt movement alone is not sufficient.

## Verification

1. Add failing tests for eligible, no-payment, no-tech, and no-ship cases.
2. Implement the canonical helper and reuse it in prompt construction.
3. Guard only the `scorables.isEmpty()` auto-no-score branch.
4. Run focused tests, Spotless, compile, and the relevant/full Maven test suite.
5. Build a clean PR commit against upstream `master` containing only Java and
   test changes.
