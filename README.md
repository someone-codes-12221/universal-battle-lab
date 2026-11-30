# Universal Battle Lab

A modular, pixel-art battle simulator for creating short autonomous battles and exporting them as vertical videos.

**Tagline:** Simulate. Compete. Conquer.

## Project goals

- Create battles with manually selected or randomly generated matchups.
- Run autonomous top-down battles with understandable rules.
- Support interchangeable themes, units, arenas, and modifiers.
- Provide a browser-based battle creator and simulator.
- Record and render battles as vertical 9:16 videos, up to 3 minutes.
- Keep the simulation engine independent from visual themes.

## Planned technology

- **Desktop simulation and video tools:** Python 3.10+, Pygame
- **Browser experience:** HTML, CSS, JavaScript, Canvas
- **Video rendering:** FFmpeg
- **Hosting:** GitHub Pages

## Repository layout

```text
engine/       Python simulation engine
web/          Static website and browser simulator
video/        Recording and video rendering tools
docs/         Rules, architecture, and roadmap
assets/       Shared visual and audio assets
```

## Development status

The project is in its foundation stage. The existing standalone Pygame prototype is a reference implementation; it will be modularized and tested before being treated as the production engine.

See [ROADMAP.md](docs/ROADMAP.md), [ARCHITECTURE.md](docs/ARCHITECTURE.md), and [GAME_RULES.md](docs/GAME_RULES.md).

## Local setup

Python engine:

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
```

The browser app will run as a static site and can be previewed with a local static HTTP server.

## Project principles

1. A battle outcome must come from the simulation, never be preselected.
2. New themes should add content, not require rewriting combat logic.
3. Reproducible seeds should make battles replayable.
4. Every visible control must work.
5. Mobile browser support is a first-class requirement.
6. Features are complete only after testing.
