<div align="center">
  <h1>🛸 R-Type — User Guide</h1>
  <p><i>Remake of the classic arcade shooter using a custom UDP multiplayer protocol.</i></p>
</div>

---

## 1️⃣ Introduction

Welcome to the **R-Type User Guide**.  
This document explains how to **install**, **configure**, and **run** the R-Type game, as well as how to **connect to multiplayer sessions** and **understand gameplay controls**.

R-Type is a **multiplayer shoot’em up** built in C++ using a **client-server architecture**.  
The game communicates through a **custom UDP protocol**, described in the technical documentation.

---

## 2️⃣ System Requirements

**✅ Supported Platforms**<br>
- Windows 10 / 11  
- Linux (Ubuntu 22.04+, Arch, etc.)  

**🧩 Software Requirements**<br>
| Component | Minimum Version | Notes |
|------------|----------------|--------|
| C++ Standard | C++17 | Required for compilation |
| CMake | 3.20+ | Build system |
| Raylib | 4.5+ | Graphics & input handling |
| ASIO | 1.28+ | Networking (UDP) |

---
## 3️⃣ Installation

**📦 Clone the repository**  
```bash
git clone git@github.com:Anthoche/R-type.git
cd R-type
```

**🛠️ Build the project (Linux)**  
```bash
mkdir build
cd build
cmake ..
make
```

**🪟 Build the project (Windows)**  
```bash
mkdir build
cd build
cmake .. -G "Visual Studio 17 2022"
cmake --build . --config Debug
cd Debug
```

**📁 Binary output**  
After compilation, you will find the executables here:
```
rtype_server
rtype_client
```

**🧹 (Optional) Clean build**  
Inside the `build` folder:
```bash
rm -rf * && cmake .. && make
```
---
## 4️⃣ Launch Instructions

**🖥️ Start the Server (Linux / macOS)**  
Run the server first:
```bash
./r-type_server <server_port>
```
The server listens on UDP port **4242** by default.  
You can specify another port as an argument.

---

**🎮 Start the Client (Linux / macOS)**  
Then, connect from one or more clients:
```bash
./r-type_client <server_ip> <server_port> <name>
```

Example:
```bash
./r-type_server 4242
./r-type_client 127.0.0.1 4242 Paco
```

---

**🪟 Windows Execution**  
If you compiled with Visual Studio (see build section), navigate to the `Debug/` folder:

```bash
cd build/Debug
```

Then run the executables:

```bash
./r-type_server.exe <server_port>
./r-type_client.exe <server_ip> <server_port> <name>
```

Example:
```bash
./r-type_server.exe 4242
./r-type_client.exe 127.0.0.1 4242 Paco
```
---

## 5️⃣ Gameplay Overview

R-Type is a cooperative or competitive **space shooter**.  
Each player controls a spaceship and fights waves of enemies while avoiding collisions and enemy fire.

**🎮 Controls**<br>

| Action | Key |
|---------|----|
| Move Up | ↑ / Z |
| Move Down | ↓ / S |
| Move Left | ← / Q |
| Move Right | → / D |
| Shoot | Space |

**🧠 Game Objective**<br>
Destroy as many enemies as possible while avoiding obstacles and enemy projectiles.  
Scores are tracked per player and globally by the server.

---

## 6️⃣ Multiplayer Details

**Network Model**<br>
- The server is **authoritative**: it manages all game logic.  
- Clients send **input events** (movement, shoot).  
- The server sends **state updates** (positions, entities, scores).  
- Communication uses **UDP packets** as defined in the custom protocol.

**Typical Flow**<br>
1. Server starts and listens on a UDP port.  
2. Clients send a `ClientHello` to join.  
3. Server assigns IDs (`ServerAssignId`).  
4. Game starts once all clients are ready.  
5. Continuous exchange of updates every 16ms.

---

## 7️⃣ Troubleshooting

| Issue | Possible Cause | Solution |
|--------|----------------|-----------|
| `Connection refused` | Wrong IP or closed UDP port | Check firewall and port number |
| Client stuck on “Connecting” | Server not running | Start the server first |
| Black screen | Missing or invalid assets | Verify `assets/` folder exists |
| Lag / desync | Network delay or packet loss | Try local server (127.0.0.1) |
| Build error | Missing Raylib or ASIO | Reinstall dependencies and rebuild |

---

## 8️⃣ Advanced Usage

**Local Testing**<br>
You can test multiple clients locally by running:
```bash
./r-type_server 4242 &
./r-type_client 127.0.0.1 4242 &
./r-type_client 127.0.0.1 4242 &
```

**Headless Mode**<br>
The server runs without graphics — perfect for deployment or CI testing.

---

## 🔐 License

GNU GENERAL PUBLIC LICENSE  
Version 3, 29 June 2007

Copyright (C) 2025 The R-Type Team

This program is free software: you can redistribute it and/or modify  it under the terms of the GNU General Public License as published by  
the Free Software Foundation, either version 3 of the License, or  (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of  
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program. If not, see <https://www.gnu.org/licenses/>.


---

## 🙌 Credits

**Developers**: R-Type Team  
**Graphics Library**: [Raylib](https://www.raylib.com/)  
**Networking**: [ASIO](https://think-async.com/Asio/)  
**Build System**: [CMake](https://cmake.org/)  

Special thanks to contributors and testers who helped shape this project.

---

<div align="center">
  <b>🛰️ Enjoy the game, pilot — and good luck out there.</b>
</div>