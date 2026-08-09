# Feature Specification: Entropic Scar Scoring Guard

## Problem

During status-phase scoring, `StatusHelper.beginScoring` computes scoreable
public objectives before the Entropic Scar faction-technology choice is
resolved. A player who has no objective at that instant can be recorded as
having scored no public objective even though the Scar technology immediately
makes an objective, such as Develop Weaponry, legal.

## User Scenarios

### US-001: Scar technology unlocks a public objective

Given a player has a ship in Entropic Scar, can pay the Scar cost, and has a
remaining eligible faction technology, when status scoring begins and no public
objective is currently scoreable, then the bot must keep the player's public
scoring decision pending until the Scar choice is resolved.

### US-002: No meaningful Scar choice exists

Given a player cannot resolve an Entropic Scar technology choice, when no public
objective is scoreable, then the existing automatic no-public-objective behavior
must remain unchanged.

### US-003: Player declines or completes the Scar choice

After the Scar choice is declined or completed, the player must be able to use
the normal scoring controls to score a newly legal objective or explicitly
choose no public objective.

## Functional Requirements

| ID | Requirement |
| --- | --- |
| FR-001 | The status scoring bootstrap MUST NOT store `None` for a player's public objective while that player has a payable, unresolved Entropic Scar faction-technology choice. |
| FR-002 | The guard MUST require player ships in Entropic Scar or its supported equivalent, at least one remaining eligible faction technology, and a legal payment method. |
| FR-003 | Players without a payable unresolved Scar choice MUST retain the existing automatic no-public-objective path. |
| FR-004 | The Entropic Scar prompt MUST appear before or with the scoring decision so the required next action is understandable. |
| FR-005 | Regression tests MUST cover the guarded and unguarded paths, including inability to pay and exhaustion of eligible faction technologies. |

## Invariants

- Objective eligibility is evaluated against the state after start-of-status
  technology choices that can change that eligibility.
- The guard does not grant technology, spend tokens, score objectives, or alter
  any live game state by itself.
- Forced scoring order must remain blocked until the affected player makes an
  explicit scoring decision.
- No unrelated status-phase, technology, or scoring behavior changes.

## Acceptance Criteria

- A Saar player in Entropic Scar with a strategy token and an unowned faction
  unit upgrade is not auto-marked as unable to score before choosing the tech.
- After gaining the upgrade, the existing scoring controls can score Develop
  Weaponry.
- A player with no strategy token and no ready Scepter follows the old auto-pass
  behavior.
- A player with no remaining eligible faction technology follows the old
  auto-pass behavior.
- Focused tests and formatting pass on the supported Java/Maven toolchain.
- The upstream PR contains only the narrow production-code and test changes;
  local Spec Kitty and Beads artifacts are excluded.

## Out of Scope

- Reordering all start-of-status abilities behind a new generic framework.
- Changing Entropic Scar costs, eligible technologies, or objective rules.
- Deploying or restarting the live AsyncTI4 bot.
- Repairing historical game records.
