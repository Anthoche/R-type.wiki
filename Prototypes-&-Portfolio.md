# Prototypes & Portfolio

This document presents the two main prototypes developed for the R-Type project, along with a trade-off analysis for each iteration. The goal is to demonstrate C8 competency coverage: delivering a project under defined constraints, arguing the advantages and disadvantages of each prototype.

---

## Table of Contents

1. [Prototype 1 - Technical Playable Release (v0.1.0)](#prototype-1---technical-playable-release-v010)
2. [Prototype 2 - Game Dossier / Gameplay Prototype](#prototype-2---game-dossier--gameplay-prototype)
3. [Cross-Prototype Summary (C8)](#cross-prototype-summary-c8)

---

## Prototype 1 - Technical Playable Release (v0.1.0)

### Objective
Validate the technical feasibility of a real-time multiplayer baseline (networking, rendering, authoritative game loop) before scaling gameplay depth.

### Targeted Constraints
- Non-blocking UDP communication.
- Stable server simulation loop at 60 Hz.
- Support for up to 4 concurrent players.
- Modular separation between `Client/`, `Server/`, `Engine/`, `Game/`, `Shared/`.
- Initial quality baseline through unit tests.

### Highlights
- UDP client/server communication with handshake and ID assignment.
- Up to 4 players connected with synchronized game start.
- Basic Raylib scene rendering.
- Server-side tick loop (~60 Hz), input integration, and position clamping.
- First test coverage on `Engine/`.
- First gameplay physics validated (death and obstacle interactions).

### Project Structure
```text
r-type/
|-- engine/               # Generic engine (ECS, rendering, physics, utils)
|-- game/                 # Game-specific logic on top of engine
|-- server/               # Authoritative simulation + network handling
|-- client/               # Rendering/input + network client
|-- shared/               # Shared protocol and common structures
`-- tests/                # Unit tests
```

### Advantages
- Fast validation of architecture and protocol viability.
- Early risk reduction for multiplayer/server-authoritative design.
- Tangible milestone (release + demo) for portfolio evidence.
- Strong baseline for later gameplay and content iterations.

### Disadvantages
- Basic synchronization only (no client interpolation/extrapolation).
- Limited advanced network resilience (timeouts/reconnects/loss strategy).
- Limited functional content at this stage.
- Partial automated test scope.

### Compatibility
- Tested on Linux x64.
- Windows support in progress.

### Known Issues
- No advanced network error handling.
- Basic synchronization quality.
- No integrated level pipeline yet.

### Roadmap (From This Prototype)
- Client-side interpolation/extrapolation.
- Stronger network robustness.
- JSON-based level pipeline.
- Menus, audio, and richer presentation.

### Visual Evidence
- Demo video: <https://github.com/user-attachments/assets/ec58c728-5d81-43da-b36f-792f258e2bf3>
- Architecture diagram (to be placed after project structure).
- Screenshot/log illustrating a known issue (before roadmap).

---

## Prototype 2 - Game Dossier / Gameplay Prototype

### Objective
Validate functional feasibility of the `Game/` layer: mechanics, collisions, death handling, obstacles, and loop behavior.

### Targeted Constraints
- Clean integration with engine systems (physics, collisions, timing loop).
- Gameplay coherence under server authority.
- Maintainable separation of gameplay logic from transport/network concerns.
- Extensibility for entities, systems, scenes, and content growth.

### Highlights
- First gameplay mechanics implemented: death and obstacle interactions.
- Collision/physics integration validated in live tick execution.
- Coherent behavior between game rules and authoritative server updates.
- Structuring of gameplay domains (entities, systems, scenes, assets).

### Scope and Validation Method
- Tested in real executable context (server + client), not only isolated code checks.
- Observed behavior under repeated loop execution to confirm deterministic baseline.
- Confirmed that gameplay updates can evolve without breaking network core architecture.

### Game Structure
```text
game/
|-- entities/             # Prefabs / actor definitions
|-- systems/              # Gameplay systems (movement/combat/etc.)
|-- scenes/               # Scene and level-side organization
`-- assets/               # Game resources (sprites/sounds)
```

### Advantages
- Validates actual playability path, not only transport feasibility.
- Reveals gameplay/physics/network coupling early in development.
- Improves maintainability with clearer domain boundaries.
- Creates a concrete base for balancing and content expansion.

### Disadvantages
- Gameplay depth and variety remain limited at prototype stage.
- Presentation/polish still incomplete (menus/audio/progression).
- Balancing work is still preliminary.
- End-to-end automated gameplay validation remains partial.

### Known Issues
- Limited gameplay variety in this iteration.
- Level pipeline not fully integrated yet.
- Player feedback loop (UI/audio cues) still basic.

### Roadmap (From This Prototype)
- Extend mechanics beyond the initial death/obstacle baseline.
- Integrate JSON-driven levels and progressive pacing.
- Improve player feedback (UI states, audio, visual cues).
- Expand automated tests for gameplay + networking interaction paths.

### Visual Evidence
- Gameplay screenshot (obstacle/death moment) after highlights.
- Diagram: Entities -> Systems -> Physics/Collision (after structure).
- Roadmap table/image at end of section.

---

## Cross-Prototype Summary

- Prototype 1 (v0.1.0) validates technical feasibility under architecture/network constraints.
- Prototype 2 (`Game/`) validates functional feasibility for gameplay integration.
- Together, they demonstrate progressive prototyping with explicit advantages, limitations, and iteration decisions, directly supporting C8 competency.
