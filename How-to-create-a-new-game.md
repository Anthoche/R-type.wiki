# User Guide — Create your own `Game/` folder for a new game

This guide explains how to structure your own `Game/` folder, connect your scenes and game logic to the existing Engine, and run the client/server. The goal is to provide a clear template you can quickly adapt.

<br>

## Prerequisites
- Build tools: `cmake`, a C++20 (or newer) compiler.
- Dependencies are managed via `vcpkg` (already configured by the project).
- Repository layout: `Engine/` (engine), `Client/`, `Server/`, `Game/` and example `Game_SmashBros/`.

## Architecture Overview
- `Engine/` provides: rendering scenes, entity management, serialization utilities, etc.
- A “game” is a set of scenes + logic:
  - `Game/Scene/` holds your scenes (menu, gameplay, waiting room, settings…).
  - `Game/Game_logic/` holds your gameplay logic (entities, behaviors…).
  - `Game/Assets/` holds your resources (sprites, audio, maps…).

## Create a new game folder (minimum viable)
Goal: create just what’s needed so the engine compiles and launches your variant, without relying on an existing `Game/` folder in the repo.

Essential steps:
1) Minimal directory tree to create
   - At repo root, create `Game_MyGame/` with this structure:
```
Game_MyGame/
  Assets/
    sprites/
  Game_logic/
    Rungame.hpp
    Rungame.cpp
  Scene/
    Include/
      SceneHandler.hpp
      MenuScene.hpp
      GameScene.hpp
    SceneHandler.cpp
    MenuScene.cpp
    GameScene.cpp
```

2) Engine expectations (contracts)
   - Keep these class names: `SceneHandler`, `MenuScene`, `GameScene`.
   - Each scene must at least provide: constructor, `update()`, `render()`.
   - `SceneHandler` must create the first scene (menu) and allow transition to `GameScene`.

3) Asset paths
   - In `MenuScene.cpp` and `GameScene.cpp`, reference your files via `Game_MyGame/Assets/...` (or other valid runtime paths).

4) Minimal game logic
   - Implement `Rungame.hpp/.cpp` to handle the basic game state (e.g., create the player and update a few entities each frame).

5) CMake integration
   - If your build selects a game variant, include `Game_MyGame/` in the `CMakeLists.txt` as a new sources block.
   - Simple alternative: reuse the same target/file names expected by the default game, but make them point to `Game_MyGame/`.


## Hook your scenes into the Engine
- Entry points: `Engine/Rendering/scene/ASceneHandler.cpp` and your dedicated `SceneHandler` in `Game_MyGame/Scene/SceneHandler.cpp`.
- Your `SceneHandler` manages the lifecycle: create, switch, and render scenes (menu → waiting → game…).
- Each scene typically exposes:
  - a constructor (load resources/state)
  - `update()` for per-frame logic
  - `render()` for drawing


## Game logic (`Game_logic`)
- `Rungame.hpp/.cpp` often orchestrates the gameplay.
- Use `Engine/Core` and `Engine/Utils` to manipulate entities, components, and serialization.

Best practices:
- Centralize configuration (sizes, speeds, damage) in constants or data files.
- Avoid direct rendering coupling in logic; prefer components/systems.
- Add unit tests for pure logic when possible.

## CMake Integration
- The root project already includes `Game/` and can include other variants.
- If you create `Game_MyGame/`, ensure the relevant `CMakeLists.txt` include your new files.
- Common strategies:
  - Keep the same target names as `Game/` if you replace the default game.
  - Or add a `-DGAME_VARIANT=MyGame` option and conditionally include `Game_MyGame/`.

## Resources (`Assets`)
- Put your sprites under `Game_MyGame/Assets/sprites/...` and update paths in your scene code.
- You can define entities using JSON files (per scene or level) to describe types, components, and parameters (position, speed, HP, sprite, etc.). These JSON files are then loaded/parsed via the entity/serialization utilities (see `Engine/Utils`).
- Use clear file names and formats supported by the rendering engine (Raylib in `Engine/Rendering`).
- Only version the necessary assets; avoid very large files.

## Networking (client/server)
- Shared definitions live under `Shared/` (messages, common structures, protocol constants).
- Two connection types are used: TCP and UDP.
  - TCP: reliable exchanges (connection, critical state, metadata).
  - UDP: frequent, real-time updates (positions, inputs) with reduced latency.
- Waiting scenes (`WaitingScene`, `ServerWaitScene`) handle the connection phase and transition when ready.
- The protocol can be extended: add new message types and structures under `Shared/`, then update both `Client/` and `Server/` accordingly.

## Architecture Tips
- Keep scenes (navigation/presentation) separate from gameplay (systems/entities).
- Factor utilities into `Engine/Utils` instead of duplicating code.
- Stay consistent with existing conventions (naming, headers under `Scene/Include`, etc.).
- Evolve gradually: start with one scene and a playable entity, then add enemies/obstacles/projectiles.

## Quick Troubleshooting
- Crash at load: check asset paths and file existence.
- Nothing renders: ensure `SceneHandler` creates the first scene (Menu) and calls `render()`.
- Input issues: verify Raylib input mapping (see `Engine/Rendering`).
- Network desync: log send/receive paths and compare serialized states.

<br>

## Compile
### Dependencies (Linux)
- Install tools: C++ compiler, `cmake`, `ninja-build` (optional), `pkg-config`, `git`.
- Install graphics/X11 libs if needed: `libxinerama-dev libxcursor-dev libxrandr-dev libxi-dev mesa-common-dev libgl1-mesa-dev`.
- Initialize submodules: `git submodule update --init --recursive`.

### Build (Linux)
```bash
mkdir build
cd build
cmake ..
make
```

Build unit tests:
```bash
make tu
```

### Build (Windows – Visual Studio 2022)
```bash
mkdir build
cd build
cmake .. -G "Visual Studio 17 2022"
cmake --build . --config Debug
cd Debug
```

### Run (Linux)
- Server: `./rtype_server [PORT]`
- Client: `./rtype_client [IP] [PORT] [NAME]`

Example:
```bash
./rtype_server 4242
./rtype_client 127.0.0.1 4242 Paco
```

