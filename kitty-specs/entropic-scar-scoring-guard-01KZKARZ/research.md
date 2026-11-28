# Research: Entropic Scar Scoring Guard

## Decision: Guard the auto-pass rather than recompute all scoring later

**Rationale**: `beginScoring` currently persists `None` and removes queue
blockers before `sendEntropicScarButtons`. The normal scoring summary already
validates objectives when clicked, so retaining the player as pending is the
smallest change that lets post-Scar state score correctly.

**Alternatives considered**:

- Moving the Scar prompt earlier only: rejected because Discord interaction is
  asynchronous and scoring bootstrap would still continue immediately.
- Automatically recomputing/scoring after a Scar choice: rejected because it
  would couple technology acquisition to objective selection and could choose
  on the player's behalf.
- A generic start-of-status barrier: deferred as broader than the reproduced
  defect.

## Decision: Use one canonical eligibility query

**Rationale**: The current prompt code already encodes Scar/Aurelion presence,
remaining faction technologies, Twilight's Fall additions, exclusions, and
payment methods. A shared service prevents the status guard from drifting from
the actual prompt.

**Alternatives considered**: Inline a second boolean in `StatusHelper`; rejected
because it would duplicate the exact rules whose drift caused this timing bug.

## Decision: Preserve explicit player choice

**Rationale**: If the player gains a tech, normal public-objective buttons can
score the now-legal objective. If they decline, the existing No Public Objective
control records the decision. Forced scoring order therefore stays correct.
