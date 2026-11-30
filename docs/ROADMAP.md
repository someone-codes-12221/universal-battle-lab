# Universal Battle Lab — Roadmap

## Product vision

A browser-accessible battle lab and a Python-powered video factory. Users can build manual matchups or generate random ones, watch autonomous top-down pixel-art battles, inspect results, and browse recorded battles. The video pipeline produces vertical 9:16 episodes no longer than 180 seconds.

## Phase 1 — Foundation
- [x] Create repository
- [x] Establish project overview and documentation
- [ ] Add the current Pygame prototype as a reference snapshot
- [ ] Establish Python package structure
- [ ] Define shared battle data format
- [ ] Add deterministic random-seed handling
- [ ] Add baseline automated tests

**Exit criteria:** project installs cleanly; a seeded test battle can be created and stepped without rendering.

## Phase 2 — Production battle engine
- [ ] Separate simulation from Pygame rendering
- [ ] Unit model: health, damage, armour, speed, range, cooldown
- [ ] Autonomous targeting and movement
- [ ] Obstacle-aware navigation
- [ ] Team logic and configurable team sizes
- [ ] Combat, damage, elimination, victory and draw rules
- [ ] Simulation time cap of 180 seconds
- [ ] Event stream and battle summary
- [ ] Balance tests and repeatability tests

**Exit criteria:** headless battles run to completion, produce structured results, and are reproducible from a seed.

## Phase 3 — Content and theme system
- [ ] Data-driven unit definitions
- [ ] Theme manifests and asset mapping
- [ ] Fantasy, robots, monsters, animals starter themes
- [ ] Theme-specific unit abilities
- [ ] Sprite animation states
- [ ] Unit validation and schema checks

**Exit criteria:** adding a theme or unit does not require changing core combat code.

## Phase 4 — Arenas and matchup generator
- [ ] Arena definitions and procedural layouts
- [ ] Forest, desert, snow, lava and stone environments
- [ ] Spawn zones and obstacle validation
- [ ] Manual matchup presets
- [ ] Random matchup generation
- [ ] Modifiers and environmental rules
- [ ] Seeded generation

**Exit criteria:** manual and random matchups both create valid, playable battles.

## Phase 5 — Browser simulation
- [ ] JavaScript Canvas renderer
- [ ] Browser-side simulation matching documented rules
- [ ] Unit/team selection
- [ ] Quantity controls
- [ ] Arena and modifier selection
- [ ] Start, pause, restart and speed controls
- [ ] Live health and survivor counters
- [ ] Responsive vertical battlefield
- [ ] Browser tests for key flows

**Exit criteria:** a visitor can configure and finish a battle on mobile and desktop without installing software.

## Phase 6 — Website experience
- [ ] Home page and featured battles
- [ ] Battle Lab page
- [ ] Battle Library page
- [ ] Unit database
- [ ] Arena gallery
- [ ] Statistics and results pages
- [ ] About and documentation
- [ ] Pixel-art design system
- [ ] Accessible controls and responsive layouts

**Exit criteria:** all navigation and visible controls work; pages are usable on a phone.

## Phase 7 — Battle records and statistics
- [ ] Versioned battle-result format
- [ ] Store matchup, seed, arena, duration and winner
- [ ] Track starting and surviving units
- [ ] Track casualties and damage
- [ ] Search and filter battle library
- [ ] Replay from seed and configuration
- [ ] Import/export battle records

**Exit criteria:** completed battles can be inspected and reproduced.

## Phase 8 — Video factory
- [ ] Capture simulation frames or replay events
- [ ] Vertical 1080x1920 render preset
- [ ] Title and matchup intro
- [ ] Team counters and battle HUD
- [ ] Highlight/event detection
- [ ] Camera framing and movement
- [ ] Audio and sound-effect tracks
- [ ] Winner reveal and results card
- [ ] MP4 export and quality checks

**Exit criteria:** one command can produce a complete vertical battle video, maximum 180 seconds.

## Phase 9 — Visual polish
- [ ] Custom pixel-art sprites
- [ ] Smooth movement and animation
- [ ] Projectiles and hit effects
- [ ] Camera shake and controlled slow motion
- [ ] Better arena tiles and props
- [ ] Theme-specific visual effects
- [ ] Performance profiling

**Exit criteria:** battles remain readable and smooth at target device sizes and recording settings.

## Phase 10 — Publishing and expansion
- [ ] GitHub Pages deployment
- [ ] Automated deployment workflow
- [ ] Documentation and contribution guide
- [ ] Release/version process
- [ ] New themes, units, arenas and modifiers
- [ ] Optional cloud persistence/community features (only if needed)

**Exit criteria:** public site deploys reliably and new content can be added without destabilizing existing features.

## Non-negotiable project rules
- Do not fake winners or pre-script outcomes.
- Keep simulation rules independent from themes and rendering.
- Preserve reproducibility with seeds and versioned configs.
- Do not claim a feature is complete until it is tested.
- Prefer small, reversible changes over rewrites.
- Keep the browser experience mobile-first.
