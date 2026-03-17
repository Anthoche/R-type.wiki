<div align="center">
    <h1>R-Type Project Comparative Study</h1>
</div>
<br>

---

## 1. Graphics Libraries

| Library  | API Style | Platforms | 2D / 3D | Documentation | Ease | Performance | Accessibility |
|----------|-----------|-----------|---------|---------------|------|-------------|---------------|
| Raylib   | Very simple, C | All | 2D & 3D | Great + examples | High | Good | Easy to control focus, text, colors and gamepad navigation manually |
| SFML     | OO C++ | All | 2D | Good, big community | Medium | OK in 2D | Good text and input handling, but fewer built-in UI helpers |
| SDL2/3   | C, verbose | All | 2D | Complete, low-level | Medium/Low | Very good | Strong portability and input coverage, but accessibility must be built almost entirely by the team |
| Allegro5 | Old-school C | All | 2D | Decent | Low | OK | Possible, but ecosystem and examples are more limited |
| GLFW     | Window + OpenGL/Vulkan bootstrap | All | Mostly 3D | Technical | Low | Depends on rendering stack | Too low-level for accessible menu and HUD work without extra layers |

**Qualitative notes:**  
- Raylib and SFML are the most suitable for a school project where the team must deliver gameplay, menus and feedback quickly.  
- SDL is robust and performant, but its lower-level API increases development time for UI polish and accessibility.  
- GLFW is excellent for engine bootstrapping, not for a complete game UI stack.

### Accessibility focus

**Accessibility was a real selection criterion for this project, not an afterthought.**  
For R-Type, accessibility mainly concerns:  
- keyboard and gamepad navigation in menus,  
- readable text and contrasted interfaces,  
- clear visual feedback on selection and interaction,  
- cross-platform input consistency,  
- the ability to build simple and understandable interfaces without excessive UI complexity.

**Comparative conclusion on accessibility:**  
- `Raylib` was retained because it gives direct control over text rendering, colors, focus states and controller input.  
- `SFML` was a credible alternative, especially for text and event handling, but less aligned with our rendering/prototyping approach.  
- `SDL2/3` was technically solid, but more costly to use for the same level of UI readability and polish in the time available.  
- `GLFW` was discarded for this need because it is too low-level for accessible menus and HUD work without adding extra layers.

From that angle, Raylib was the best compromise between accessibility, implementation speed and technical simplicity. That matches our implementation, where menu navigation, hover states and selection feedback are coded explicitly in scenes.

**Chosen: Raylib**

Raylib was selected for its simplicity, cross-platform support, and fast prototyping capabilities.  
It provides a clean API and everything needed for rendering, text, input and audio without heavy boilerplate.  
It is also well aligned with our need to build custom menus, readable HUD elements and explicit keyboard/gamepad navigation.  
In other words, accessibility constraints reinforced the choice instead of only following the rendering constraints.

**Main drawback of the choice:**  
Raylib is intentionally lightweight, so accessibility patterns are not built in. The team must implement focus management, input alternatives, text sizing and contrast discipline itself.

---

## 2. Package Managers

| Manager | Setup Ease | Package Catalog | Versioning | Cross-platform | CMake Integration | Reliability | Complexity | Security posture |
|---------|------------|-----------------|------------|----------------|-------------------|-------------|------------|------------------|
| Conan   | pip + local config | Large, flexible | Fine-grained | Yes | Very good | High | High | Good control, but more configuration surface and maintenance overhead |
| vcpkg   | Git clone, bootstrap | Large, centralized | Reproducible manifests | Yes | Excellent | High | Medium | Good traceability through manifest + known ports + lockstep ecosystem usage |
| CPM     | Direct CMake | Depends on Git repositories | Branch/tag based | Yes | Native | Medium | Very low | Fast for prototyping, but weaker reproducibility and more supply-chain risk if versions drift |

**Chosen: vcpkg**

We chose vcpkg for its stability, large catalog, and seamless CMake integration.  
It is widely used in modern C++ projects and fits a client/server codebase that must build on several environments.  
Its manifest-based approach improves reproducibility, which is also a security benefit: the team controls dependencies explicitly instead of pulling arbitrary versions at build time.

### Security focus

For our project, dependency security is mostly about:  
- using well-known maintained libraries,  
- limiting the number of dependencies,  
- keeping a reproducible build chain,  
- avoiding ad hoc third-party downloads in the build.

vcpkg answers those points better than CPM for our use case. CPM is excellent for quick prototypes, but it can encourage direct Git dependencies and looser version control. For an RNCP jury, vcpkg is easier to defend because it gives a clearer dependency inventory in `vcpkg.json` and integrates cleanly with CMake.

**Main drawback of the choice:**  
vcpkg is heavier than CPM and less flexible than Conan for advanced packaging scenarios, but that tradeoff is acceptable for a controlled academic delivery.

---

## 3. Networking Libraries (C++)

| Library | API Style | Async | TCP | UDP | Cross-platform | Ease | Performance | Security and maintenance notes |
|---------|-----------|-------|-----|-----|----------------|------|-------------|-------------------------------|
| ASIO | Modern C++, OO | Yes | Yes | Yes | Yes | Medium | High | Mature API, broad adoption, minimal dependency surface |
| Boost.Asio | Modern C++, OO | Yes | Yes | Yes | Yes | Medium/Low | High | Very solid, but heavier dependency footprint through Boost |
| ENet | C-style | Yes | No | Yes | Yes | Medium | Very high | Good for reliable UDP, but adds a more specialized protocol layer |
| RakNet | OO | Yes | Yes | Yes | Yes | Medium/Low | High | Game-oriented, but older ecosystem and less aligned with a lean dependency strategy |
| WebSocket++ | Modern C++ | Yes | Yes | No | Yes | Medium | Medium | Relevant for browser clients, not for a native UDP arcade game |
| SFML Network | Simple C++ OO | No | Yes | Yes | Yes | High | Good | Easy for prototypes, but less adapted to an authoritative real-time multiplayer design |

**Chosen: ASIO**

We selected ASIO for its high performance, modern C++ API, and native support for UDP and TCP.  
It is lightweight, integrates well with our CMake/vcpkg stack, and avoids the much larger Boost dependency tree.  
Its async-oriented design is a strong fit for a fast-paced multiplayer game with an authoritative server.

### Security focus

From a security perspective, ASIO was relevant because:  
- it is a mature and widely reviewed networking library,  
- it keeps the dependency surface small,  
- it lets us implement our own protocol rules explicitly instead of hiding them in a larger framework,  
- it fits an authoritative server model where game state validation stays server-side.

This last point matters more than the library alone: the project limits cheating and invalid game-state injections by centralizing validation on the server instead of trusting the client.

**Main drawback of the choice:**  
ASIO gives control, but that also means more responsibility. Timeouts, packet validation, rate limiting and protocol hardening remain application work and are not solved automatically by the library.

---

## 4. Security Study of Benchmarked Technologies

## Graphics Libraries

| Technology | Known Vulnerabilities | Severity | Source |
|---|---|---|---|
| **Raylib** | Heap-based buffer overflow in font loading (`LoadFontData`, `GenImageFontAtlas`) — memory corruption via crafted font files | High | NVD / GitHub SA |
| **SFML** | Out-of-bounds read in image parsers (historical CVEs in image/audio decoders) | Medium | CVE Details |
| **SDL2/SDL3** | Multiple CVEs in image/audio parsing (SDL_image, SDL_mixer) — out-of-bounds reads | Medium | NVD |
| **GLFW** | No major public CVEs; low attack surface (windowing only) | Low | NVD |
| **Allegro5** | Historical issues in image/audio decoders when loading untrusted files | Medium | CVE Details |

**Mitigations applied (Raylib — selected)**
- ✓ Only trusted, bundled assets loaded (no user-uploaded fonts or textures)
- ✓ Recent Raylib version tracked via vcpkg; GitHub Security Advisories monitored
- ✓ No dynamic asset loading from network or player-controlled paths

---

## Networking Libraries

| Technology | Known Vulnerabilities | Severity | Source |
|---|---|---|---|
| **Asio (standalone)** | CVE-2019-25219 (updated in NVD 2024) — missing SSL error handling fallback, impacts TLS error reporting robustness | Medium | NVD |
| **Boost.Asio** | Same core as standalone Asio — shares CVE-2019-25219 surface | Medium | NVD |
| **ENet** | No major public CVEs; limited protocol complexity | Low | CVE Details |
| **RakNet** | Unmaintained since 2014 — no active security patches; protocol logic vulnerabilities possible | High | GitHub SA |
| **WebSocket++** | Potential issues with malformed WebSocket frames; limited recent CVEs | Low–Medium | NVD |
| **SFML Network** | Minimal CVE history; basic TCP/UDP only | Low | CVE Details |

**Mitigations applied (Asio — selected)**
- ✓ Using Asio >= 1.13.0 (CVE-2019-25219 resolved in modern versions)
- ✓ Strict message framing: length-prefix, type check, bounds validation on all incoming packets
- ✓ Network layer isolated from game logic — malformed packets cannot affect game state directly
- ✓ TLS not exposed to players in current architecture; certificate validation best practices planned if added

---

## C++ Package Managers

| Technology | Known Vulnerabilities / Risks | Severity | Source |
|---|---|---|---|
| **vcpkg** | Anonymous telemetry collected by default (commands, durations, anonymized IDs); no unified CVE view for all ports | Low–Medium | Microsoft Docs / GitHub SA |
| **Conan** | Supply-chain risk if using untrusted remote registries; lockfile bypass possible on misconfigured setups | Low–Medium | GitHub SA |
| **CPM.cmake** | Fetches deps from remote Git at configure time — trust shifted entirely to remote Git tags/repos | Medium | — |

**Mitigations applied (vcpkg — selected)**
- ✓ Telemetry disabled via environment variable (`VCPKG_DISABLE_METRICS=1`) when required
- ✓ Dependencies pinned to specific versions; changelogs and upstream security advisories reviewed on update
- ✓ Dependency set kept minimal to reduce the trusted computing base

---

## Final Stack — Security Summary

Selected stack: **Raylib + GLFW** | **Asio** | **nlohmann-json** | **GoogleTest** | **vcpkg**

### Threat Model

- **Adversary**: remote players sending arbitrary network packets to the server, and potentially manipulating local client files
- **Assets**: server process integrity and stability, client stability, player data

### Cross-Cutting Security Measures

**Network**
- ✓ Strict message framing (length, type, bounds) and defensive parsing on all incoming data
- ✓ Strong separation between network I/O and game logic
- ✓ Asio CVEs monitored; library kept up to date via vcpkg

**Graphics / Assets**
- ✓ Only internal, trusted assets (textures, fonts, sounds) — no runtime loading from network
- ✓ Avoids Raylib CVEs related to font parsing (no untrusted font files at runtime)

**Dependencies / Supply Chain**
- ✓ Centralized via vcpkg with version pinning and regular updates
- ✓ Minimal dependency set to reduce attack surface
- ✓ Upstream security advisories monitored (GitHub Security, NVD)

---

## 5. Prototype Work and Tradeoffs

The repository shows an actual prototyping path with `Game_smash/` and the final `Game/` implementation. This is important to justify iterative design choices.

### Prototype 1: rapid gameplay and scene validation (`Game_smash`)

**Advantages:**  
- fast to build and test,  
- useful to validate menus, rooms and scene flow,  
- good support for trying UI interactions and game feel.

**Disadvantages:**  
- visual consistency is lower,  
- naming and structure are more prototype-oriented,  
- less polished theming and weaker long-term maintainability.

### Prototype 2: consolidated production version (`Game`)

**Advantages:**  
- cleaner presentation layer,  
- shared visual theme,  
- more maintainable scene code for the delivered version.

**Disadvantages:**  
- more structure means slower iteration than the initial prototype,  
- polish work increases implementation time,  
- each UX improvement requires more consistency checks across scenes.

This progression is coherent with the project constraints: prototype fast, validate the core flow, then consolidate into a more maintainable production branch.

---

## 6. Persistence Choice: Why JSON

The project stores level descriptions, entity parameters and part of the serialized game state in JSON files.

### Why JSON was chosen

- Human-readable format, which is important for level design and debugging during development.
- Very fast to modify for gameplay iteration without recompiling every asset definition.
- Natural fit with `nlohmann-json`, already integrated cleanly in the C++ stack.
- Easy to version in Git, review in diffs and share across team members.
- Sufficient for our needs because the project does not require complex relational queries or transactional storage.

### Why not a database or a binary proprietary format

- A database would add infrastructure and operational complexity that is unnecessary for static level data and simple serialized state.
- A binary format could improve compactness, but would reduce readability and slow down iteration during development and jury preparation.
- JSON is a good tradeoff between maintainability, flexibility and technical simplicity.

### Main drawbacks of JSON

- More verbose than binary formats.
- Requires validation to avoid malformed or incomplete data.
- Less efficient than specialized formats for very large or highly frequent data exchange.

For R-Type, these drawbacks are acceptable because JSON is mainly used for configuration and controlled serialization, not as a high-frequency network transport format for every frame.

---

## 7. References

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
- **[NVD — National Vulnerability Database](https://nvd.nist.gov/)**
- **[CVE Details](https://www.cvedetails.com/)**
- **[GitHub Security Advisories](https://github.com/advisories)**
- **[Raylib GitHub Security Advisories](https://github.com/raysan5/raylib/security/advisories)**
- **[Asio CVE-2019-25219](https://nvd.nist.gov/vuln/detail/CVE-2019-25219)**
- **[vcpkg Telemetry Documentation](https://learn.microsoft.com/en-us/vcpkg/about/privacy)**
- **Microsoft / Boost / community security reports (2024–2026)"**

