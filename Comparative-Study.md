<div align="center">
    <h1>R-Type Project Comparative Study</h1>
</div>
<br>

---

## 1️⃣ Graphics Libraries

| Library  | API Style            | Platforms | 2D / 3D | Documentation       | Ease      | Performance |
|----------|--------------------|-----------|----------|------------------|-----------|------------|
| Raylib   | Very simple, C      | ✅ All    | 2D & 3D | Great + examples | ⭐⭐⭐⭐      | Good       |
| SFML     | OO C++              | ✅ All    | 2D       | Good, big community | ⭐⭐⭐      | OK 2D      |
| SDL2/3   | C, verbose          | ✅ All    | 2D       | Complete, C oriented | ⭐⭐       | Very good  |
| Allegro5 | Old-school C        | ✅ All    | 2D       | Decent, small community | ⭐⭐      | OK         |
| GLFW     | Low-level, window+GL| ✅ All    | 3D only  | Technical, low-level | ⭐         | Depends on GL/Vulkan |

**Notes:**  
- Raylib & SFML are “game-dev friendly.”  
- SDL2 is robust but verbose.  
- GLFW is minimal, needs OpenGL/Vulkan for rendering.

**Chosen: Raylib**

Raylib was selected for its simplicity, cross-platform support, and fast prototyping capabilities.
It provides a clean API and comes with everything needed for 2D/3D game rendering, without extra dependencies or boilerplate code.
Its educational orientation and active community also make it ideal for an academic project like R-Type.

---

## 2️⃣ Package Managers

| Manager | Setup Ease         | Package Catalog     | Versioning | Cross-platform | CMake Integration | Reliability | Complexity |
|---------|------------------|------------------|------------|----------------|-----------------|------------|-----------|
| Conan 🐍| pip + local config | Large, flexible   | Fine-grained | ✅              | Very good       | High       | High      |
| vcpkg 📦| Git clone, bootstrap | Large, centralized | Fixed, reproducible | ✅ | Excellent      | High       | Medium    |
| CPM ⚡  | Direct CMake      | Depends on Git    | Branch/tag | ✅ (if lib supports) | Native         | Medium     | Very low |

**Chosen: vcpkg**

We chose vcpkg for its stability, large catalog, and seamless CMake integration.
It’s officially supported by Microsoft and widely used in C++ ecosystems, making dependency management and reproducible builds straightforward across platforms.
Its centralized registry and active maintenance ensure reliable builds for both client and server components.

---

## 3️⃣ Networking Libraries (C++)

| Library         | API Style        | Async | TCP | UDP | Cross-platform | Ease | Performance | Notes |
|-----------------|----------------|-------|-----|-----|----------------|------|------------|-------|
| ASIO            | Modern C++, OO  | ✅    | ✅  | ✅  | ✅ Windows/Linux/macOS | ⭐⭐⭐ | High | Standalone or Boost, async UDP ideal |
| Boost.Asio      | Modern C++, OO  | ✅    | ✅  | ✅  | ✅ Windows/Linux/macOS | ⭐⭐  | High | Part of Boost, heavier than standalone |
| ENet            | C-style OO      | ✅    | ❌  | ✅  | ✅ Windows/Linux/macOS | ⭐⭐⭐ | Very high | Reliable UDP, packet ordering/loss handled |
| RakNet          | OO              | ✅    | ✅  | ✅  | ✅ Windows/Linux/macOS | ⭐⭐  | High | Game-focused, built-in replication |
| WebSocket++     | Modern C++      | ✅    | ✅  | ❌  | ✅ Windows/Linux/macOS | ⭐⭐⭐ | Medium | WebSocket only, for browser clients |
| SFML Network    | Simple C++ OO   | ❌    | ✅  | ✅  | ✅ Windows/Linux/macOS | ⭐⭐⭐⭐ | Good | Easy for 2D prototypes, limited performance |

**Chosen: ASIO**

We selected ASIO for its high performance, modern C++ API, and native async UDP support — crucial for a fast-paced multiplayer game.
It is lightweight, header-only, and avoids the heavy Boost dependency, making it easier to integrate and maintain.
In addition is cross-platform.
Its proven reliability in real-world network systems aligns perfectly with R-Type’s client-server design.

---

## 4️⃣ References

- **[Raylib](https://www.raylib.com/)**  
- **[SFML](https://www.sfml-dev.org/)**  
- **[SDL](https://www.libsdl.org/)**  
- **[Allegro](https://liballeg.org/)**  
- **[GLFW](https://www.glfw.org/)**  
- **[Conan](https://conan.io/)**  
- **[vcpkg](https://github.com/microsoft/vcpkg)**  
- **[CPM](https://github.com/cpm-cmake/CPM.cmake)**  
- **[ASIO](https://think-async.com/Asio/)**  
- **[Boost.Asio](https://www.boost.org/doc/libs/release/doc/html/boost_asio.html)**  
- **[ENet](http://enet.bespin.org/)**  
- **[RakNet](https://github.com/OculusVR/RakNet)**  
- **[WebSocket++](https://www.zaphoyd.com/websocketpp/)**  
- **[SFML Network](https://www.sfml-dev.org/)**  

