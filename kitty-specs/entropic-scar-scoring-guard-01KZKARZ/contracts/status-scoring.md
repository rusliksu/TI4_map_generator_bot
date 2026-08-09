# Status Scoring Contract

## Precondition query

`hasPendingEntropicScarTechnologyChoice(game, player)` returns true only if the
player has Scar/Aurelion ship presence, an eligible unowned technology, and a
legal payment source.

## Scoring bootstrap behavior

- If current public objectives are empty and the query is false, preserve the
  existing automatic `None` persistence and queue removal.
- If current public objectives are empty and the query is true, do not persist
  `None` and do not remove public-scoring queue/blocker entries.
- Emit actionable text directing the player to resolve Entropic Scar, then use
  normal score/no-score controls.

## Non-goals

The contract does not change technology legality, spend resources, grant a
technology, or score an objective.
