---
work_package_id: WP01
title: Guard status scoring behind Entropic Scar
dependencies: []
requirement_refs:
- FR-001
- FR-002
- FR-003
- FR-004
- FR-005
tracker_refs: []
planning_base_branch: codex/entropic-scar-status-scoring
merge_target_branch: codex/entropic-scar-status-scoring
branch_strategy: Planning artifacts for this mission were generated on codex/entropic-scar-status-scoring. During /spec-kitty.implement this WP may branch from a dependency-specific base, but completed changes must merge back into codex/entropic-scar-status-scoring unless the human explicitly redirects the landing branch.
subtasks:
- T001
- T002
- T003
- T004
agent: "codex"
assignee: "codex"
history:
- timestamp: '2026-08-09T15:01:55Z'
  event: planned
  actor: codex
agent_profile: java-jenny
authoritative_surface: src/main/java/ti4/
create_intent:
- src/main/java/ti4/service/tech/EntropicScarService.java
- src/test/java/ti4/service/tech/EntropicScarServiceTest.java
- src/test/java/ti4/helpers/StatusHelperTest.java
execution_mode: code_change
owned_files:
- src/main/java/ti4/service/tech/EntropicScarService.java
- src/main/java/ti4/helpers/StatusHelper.java
- src/test/java/ti4/service/tech/EntropicScarServiceTest.java
- src/test/java/ti4/helpers/StatusHelperTest.java
role: implementer
tags: []
---

## ⚡ Do This First: Load Agent Profile

Before reading implementation details or editing files, load the assigned
`java-jenny` profile through `/ad-hoc-profile-load`. Apply that profile for
this work package, then continue below.

## Objective

Prevent status scoring from persisting `None` and removing a player from public
objective scoring while a payable, unresolved Entropic Scar faction-technology
choice can still make an objective legal. Preserve the existing automatic
no-score behavior for every player without a meaningful Scar choice.

The final upstream change must be narrow, boring, and reviewable. It must not
introduce a generic start-of-status framework, change Entropic Scar rules, or
perform a live deployment.

## Context

The reproduced game flow is:

1. A Saar player enters status phase with Carrier II, a cruiser in tile 114,
   one strategy token, and Floating Factory II still unowned.
2. `StatusHelper.beginScoring` computes public objective eligibility before
   `sendEntropicScarButtons` runs.
3. Develop Weaponry is not yet legal, so the current code persists `None` and
   removes the player from scoring queues/blockers.
4. Entropic Scar then grants Floating Factory II, making Develop Weaponry legal.
5. The global scoring summary can still recover the score, proving objective
   validation itself is correct; the early automatic no-score is the defect.

Relevant current code:

- `StatusHelper.beginScoring` builds `scorables` and performs automatic
  no-score around the `scorables.isEmpty()` branch.
- `StatusHelper.sendEntropicScarButtons` scans Scar/Aurelion systems, derives
  faction technology choices, handles Twilight's Fall additions and exclusions,
  and displays buttons.
- `ListTechService.gainTechFromScar` validates payment, spends the strategy
  token or Scepter, and grants the selected technology.

## Branch Strategy

Planning and implementation use `codex/entropic-scar-status-scoring`. Spec Kitty
allocates execution worktrees from `lanes.json`; do not create or switch a
different implementation branch manually inside the lane.

The official upstream pull request will target `AsyncTI4/TI4_map_generator_bot`
`master`, but local Spec Kitty artifacts are not part of that PR. After this WP
is verified, the parent session will construct a clean PR commit from
`upstream/master` containing only the owned Java source and test files.

## T001 — Add regression tests first

### Purpose

Define the behavior boundary before production edits and prove that tests fail
for the current premature no-score behavior rather than for unrelated Discord
message wiring.

### Required scenarios

Create focused tests that cover at least:

1. `hasPendingTechnologyChoice` is true when:
   - the player has ships in Entropic Scar or the supported Aurelion equivalent;
   - at least one eligible unowned faction technology remains;
   - the player has a strategy token or a ready Scepter of Emelpar.
2. It is false when the player has no legal payment source.
3. It is false when no eligible faction technology remains.
4. It is false when no player ship occupies a qualifying system.
5. The status auto-no-score predicate is false when current `scorables` is empty
   but the meaningful Scar choice is pending.
6. The predicate remains true for the corresponding no-payment/no-tech/no-ship
   cases, assuming the player is otherwise allowed to score public objectives.

### Test construction guidance

- Follow existing JUnit 5 and AssertJ conventions.
- Prefer real `Game`, `Player`, `Tile`, mapper models, and unit holders over JDA
  mocks.
- Use the smallest fixture that demonstrates tile and player-ship ownership.
- Do not require Discord channels or message dispatch to test the decision
  predicate.
- Keep the tests behavior-focused: avoid assertions on private collection order
  unless button order is an existing contract.

### Expected pre-implementation evidence

Run the focused test command after adding the tests and before implementing the
production fix. Record that the new positive/guard scenario fails for the
expected reason. Existing unrelated compilation failures do not count as the
red phase.

## T002 — Implement canonical Scar eligibility

### Purpose

Remove rule duplication by putting the technology candidate and payment query
behind one small service that both prompt generation and scoring can consume.

### Interface

Create `src/main/java/ti4/service/tech/EntropicScarService.java` with a minimal
static/utility surface equivalent to:

```java
List<String> getAvailableTechnologies(Game game, Player player)
boolean hasPendingTechnologyChoice(Game game, Player player)
```

Package visibility or public visibility should follow actual caller/test needs;
do not broaden it gratuitously.

### Eligibility rules to preserve

- A qualifying location is a tile where `Tile.isScar()` is true or the space
  unit holder contains an `Aurelion` unit.
- The player must have ships in that tile through the existing
  `Tile.tileHasPlayerShips(player)` predicate.
- Candidate technology starts from `player.getFactionTechs()`.
- Twilight's Fall adds `antimatter` and `wavelength` exactly as current code.
- `vax` and `vay` remain excluded.
- Already-owned technologies are removed.
- A pending choice requires at least one candidate and either strategic CC > 0
  or a ready `emelpar`/`absol_emelpar` relic.

### Scope boundary

Do not move technology granting, token spending, commander resolution, messages,
or button handlers into this service. Those remain owned by current callers.

## T003 — Reuse eligibility and guard status scoring

### Prompt reuse

Replace the duplicated candidate-list construction in
`StatusHelper.sendEntropicScarButtons` with the canonical service result. Keep
the current per-Scar loop, Twilight's Fall compensation behavior, labels, and
messages unless a small wording correction is required for the guard.

### Scoring guard

At the automatic no-score decision in `StatusHelper.beginScoring`:

- preserve the current path when the player cannot score because the home
  system rule blocks them;
- preserve the current path when `scorables` is empty and no pending Scar choice
  exists;
- when `scorables` is empty and a pending Scar choice exists:
  - do not persist `<faction>round<round>PO = None`;
  - do not remove the faction from `queueToScorePOs` or
    `potentialScorePOBlockers`;
  - send concise actionable text explaining that Entropic Scar may change
    scoring eligibility and the player must resolve it, then use normal scoring
    controls to score or choose no public objective.

Moving `sendEntropicScarButtons(game)` earlier is permitted for understandable
message order, but it is not sufficient by itself because message interaction
is asynchronous.

### Test seam

If direct testing of `beginScoring` would require brittle JDA mocks, extract only
the small decision predicate needed to test guarded versus unguarded behavior.
Do not extract the entire scoring loop or create a new framework.

## T004 — Verify and prepare the clean diff

### Formatting and focused tests

Use Java 26 and the repository-supported Maven version. Run:

1. focused Entropic Scar and status helper tests;
2. `mvn spotless:apply`;
3. focused tests again after formatting;
4. the broadest relevant Maven test/build gate practical in the environment;
5. `git diff --check`.

If the local machine lacks Java/Maven, install or extract task-local toolchains
outside the repository and invoke them by absolute path. Do not modify global
system configuration.

### Diff hygiene

Inventory `git diff --name-only upstream/master` and separate:

- production/test files from this WP;
- local Spec Kitty/OpenSpec/Beads scaffolding;
- pre-existing or unrelated files.

Only the first group may enter the upstream PR commit. Do not reset, clean, or
delete unrelated user work to achieve this.

## Definition of Done

- The reproduced pending-Scar scenario no longer auto-records no public
  objective.
- No-payment, no-tech, and no-ship scenarios retain the old automatic no-score.
- Prompt generation and scoring guard share the canonical eligibility rules.
- Focused regression tests pass and fail for the right reasons when the guard is
  removed.
- Spotless and relevant Maven gates pass, or any environment-only limitation is
  evidenced precisely without claiming full success.
- The parent can construct a clean upstream PR diff containing only the intended
  Java source and tests.

## Risks and Mitigations

- **Risk: false deferral when the player cannot pay.** Require token or ready
  Scepter in `hasPendingTechnologyChoice` and test both paths.
- **Risk: prompt/guard rule drift.** Use the same service methods in both call
  sites.
- **Risk: forced scoring order never advances.** Keep explicit score/no-score
  controls and send actionable guidance.
- **Risk: broad refactor rejection upstream.** Keep implementation local and
  avoid unrelated cleanup.
- **Risk: planning files leak into PR.** Build the final delivery commit from a
  clean `upstream/master` base with an explicit file allowlist.

## Reviewer Guidance

Reviewers should verify:

1. The guard only changes the empty-scorables automatic path.
2. Home-system scoring restrictions still win over Scar deferral.
3. Eligibility matches current `sendEntropicScarButtons` behavior, including
   Twilight's Fall, Aurelion, Scepter, excluded techs, and owned techs.
4. Tests exercise behavior through stable seams and do not pass because the
   relevant logic was mocked away.
5. No local governance artifacts or unrelated formatting changes appear in the
   upstream diff.

## Implementation Command

```text
spec-kitty agent action implement WP01 --agent codex
```

## Activity Log

- 2026-08-09T15:54:47Z – codex – Implementation committed in clean upstream PR branch; CI approval pending
- 2026-08-09T16:28:31Z – codex – Full upstream checkout passes mvn test; clean PR #5515 is ready; maintainer workflow approval remains external.
