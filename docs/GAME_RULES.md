# Initial Game Rules

These are the baseline rules for the first production engine. Exact numeric balance is provisional and should be tuned through simulation tests.

## Battle setup
- Two or more teams may participate.
- Each team receives a roster and a spawn zone.
- Units are created from data-driven definitions.
- A battle has a configurable maximum duration, capped at 180 seconds for video episodes.
- The random seed controls procedural choices.

## Unit attributes
- health
- damage
- armour
- movement_speed
- attack_range
- attack_cooldown
- optional abilities

## Autonomous behaviour
Each living unit:
1. Finds a valid opposing target.
2. Moves toward that target when outside attack range.
3. Attacks when in range and its cooldown is ready.
4. Re-evaluates targets when the current target is defeated or invalid.
5. Uses obstacle-aware movement and simple separation to reduce clumping.

## Combat
- Attacks apply damage reduced by armour, with a minimum damage floor.
- Cooldowns prevent continuous attacks.
- A unit is eliminated when health reaches zero.
- Damage and random variation must be bounded and seed-controlled.

## End conditions
- A team wins when it is the only team with living units.
- If the time limit is reached, compare surviving unit counts.
- If tied, the result is a draw unless a later explicit tiebreak rule is added.

## Fairness and readability
- Team order must not grant a persistent first-mover advantage.
- Units must remain inside the arena.
- Spawn positions must not overlap obstacles.
- Battle UI must clearly communicate teams, remaining units and time.
- Special abilities must have visible and documented effects.
