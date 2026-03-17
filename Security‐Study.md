# C7 - Security Study of Benchmarked Technologies

This page complements the **[Comparative Study](Comparative-Study)** by presenting a recent overview of known security vulnerabilities for each benchmarked technology, along with the mitigations applied in our R-Type project.

---

## 1. Graphics Libraries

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

## 2. Networking Libraries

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

## 3. C++ Package Managers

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

## 4. Final Stack — Security Summary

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

## Sources

- [NVD — National Vulnerability Database](https://nvd.nist.gov/)
- [CVE Details](https://www.cvedetails.com/)
- [GitHub Security Advisories](https://github.com/advisories)
- [Raylib GitHub Security Advisories](https://github.com/raysan5/raylib/security/advisories)
- [Asio CVE-2019-25219](https://nvd.nist.gov/vuln/detail/CVE-2019-25219)
- [vcpkg Telemetry Documentation](https://learn.microsoft.com/en-us/vcpkg/about/privacy)
- Microsoft / Boost / community security reports (2024–2026)