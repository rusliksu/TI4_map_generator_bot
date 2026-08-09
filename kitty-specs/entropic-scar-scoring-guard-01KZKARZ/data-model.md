# Data Model

No persistent model or schema changes are required.

## Derived value: Pending Entropic Scar technology choice

Inputs:

- game tile map;
- player ships;
- player faction technologies and owned technologies;
- Twilight's Fall mode;
- strategy command-token count;
- ready Scepter of Emelpar variants.

The value is true only when at least one Scar/Aurelion presence can offer an
eligible unowned technology and the player can legally pay. It is derived on
demand and is never persisted independently.

## State transition

`status scoring begins` → `Scar choice pending` → (`technology gained` or
`declined`) → `public scoring decision`.

The guard prevents the invalid transition directly from `Scar choice pending`
to persisted `No Public Objective`.
