# Architecture

## High-level components

1. **Python engine** — authoritative rules for the desktop simulator and video production.
2. **Browser simulator** — JavaScript implementation of the documented rules for interactive use on GitHub Pages.
3. **Video pipeline** — consumes battle configuration and deterministic replay/event data to render vertical videos.
4. **Static website** — presents Battle Lab, library, unit/arena reference pages and results.

GitHub Pages is static hosting. It cannot execute the Python engine on the server. The browser simulator must therefore run in JavaScript, while Python remains available for desktop simulation and offline video generation.

## Design boundaries

- Simulation state must not depend on Pygame surfaces or browser Canvas objects.
- Rendering reads simulation state; it does not decide outcomes.
- Theme assets map to generic unit identifiers and animation states.
- Unit statistics and arena layouts should be data-driven.
- Randomness must be seeded and injectable.
- Battle results and replay inputs should use versioned JSON.

## Suggested Python package

```text
engine/
  battlelab/
    __init__.py
    models.py
    simulation.py
    combat.py
    ai.py
    arenas.py
    generator.py
    serialization.py
  tests/
```

## Suggested browser package

```text
web/
  index.html
  assets/
  css/
  js/
    core/
    render/
    ui/
    data/
```

## Initial battle data contract

A battle configuration should contain:
- schema_version
- seed
- theme_id
- arena_id
- teams: each with team_id and unit entries
- modifiers
- max_duration_seconds

A result should contain:
- schema_version
- config reference or embedded config
- winner_team_id (nullable for draw)
- duration_seconds
- starting and surviving unit counts
- casualty counts
- event log
- optional replay/event data

Keep the contract language-neutral so Python and JavaScript can consume it.
