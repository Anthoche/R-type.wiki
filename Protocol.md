<div align="center">
  <h1>R-Type UDP Protocol Specification (v2025)</h1>
  <p><i>Updated protocol reference for the multiplayer R-Type project</i></p>
</div>

---

## 1 Introduction

This document defines the **custom UDP-based protocol** used by the R-Type game.  
It covers all message types, data structures,<br> and synchronization mechanisms exchanged between the **client** and **server**.

The protocol ensures **fast, lightweight communication**<br> optimized for **real-time gameplay** and **multiplayer synchronization**.

Transport layer: **UDP** ([RFC768])

---

## 2 Conventions

The key words **"MUST"**, **"MUST NOT"**, **"SHOULD"**,<br> and **"MAY"** are interpreted as described in [RFC2119].

### General Rules

- Multi-byte integers are transmitted in **network byte order** (big-endian).  
- int are transmitted as **IEEE-754 32-bit binary patterns** stored in unsigned integers.  
- Strings (`clientName`, `jsonData`, etc.) are **null-terminated UTF-8**.  
- Every packet begins with a **MessageType (stored as an unsigned 8 bits integer)** field.  
- Clients and servers **MUST tolerate packet loss** due to UDP’s unreliability.

---

## 3 Protocol Overview

| Property | Description |
|-----------|-------------|
| **Transport Layer** | UDP |
| **Server Model** | Authoritative |
| **Client Model** | Sends inputs, receives updates |
| **Synchronization** | Position, velocity, entities, chat |

---

## 4 Message Types

The `MessageType` field (stored as an unsigned 8 bits integer) identifies the purpose of each packet.  
Below is the updated list from the `protocol.hpp` source file.

| Name                     | Value | Direction       | Description |
|--------------------------|-------|----------------|-------------|
| `ClientHello`            | 0     | Client → Server | Initial greeting with player name |
| `ClientRoomIdAsk`        | 1     | Client → Server | Request to join a specific room |
| `ClientRoomCreate`       | 2     | Client → Server | Create a new room |
| `ServerRoomAssignId`     | 3     | Server → Client | Confirms assigned room ID |
| `ClientConfirmStart`     | 4     | Client → Server | Client confirms readiness |
| `ClientFetchRooms`       | 5     | Client → Server | Request list of available rooms |
| `ServerSendRooms`        | 6     | Server → Client | Sends list of rooms as JSON |
| `ServerSetClientConfirmed` | 7   | Server → Client | Marks client as ready |
| `ServerSetRoomReady`     | 8     | Server → Client | Indicates room is ready to start |
| `ServerAssignId`         | 9     | Server → Client | Assigns unique client ID |
| `ClientLeaveRoom`        | 10    | Client → Server | Client leaves a room |
| `GameStart`              | 11    | Server → Client | Start of gameplay session |
| `ClientInput`            | 12    | Client → Server | Player input (directional / action) |
| `StateUpdate`            | 13    | Server → Client | Update player position/state |
| `EnemySpawn`             | 14    | Server → Client | Spawn a new enemy entity |
| `EnemyUpdate`            | 15    | Server → Client | Update enemy position/state |
| `EnemyDespawn`           | 16    | Server → Client | Remove enemy entity |
| `ObstacleSpawn`          | 17    | Server → Client | Spawn obstacle (with size, velocity) |
| `ObstacleUpdate`         | 18    | Server → Client | Update obstacle state |
| `ObstacleDespawn`        | 19    | Server → Client | Remove obstacle |
| `ClientShoot`            | 20    | Client → Server | Shoot projectile |
| `ProjectileSpawn`        | 21    | Server → Client | Spawn player projectile |
| `ProjectileUpdate`       | 22    | Server → Client | Update projectile position |
| `ProjectileDespawn`      | 23    | Server → Client | Remove projectile |
| `EnemyProjectileSpawn`   | 24    | Server → Client | Spawn enemy projectile |
| `EnemyProjectileUpdate`  | 25    | Server → Client | Update enemy projectile |
| `EnemyProjectileDespawn` | 26    | Server → Client | Remove enemy projectile |
| `BossDeath`              | 27    | Server → Client | Notify defeat of a boss |
| `ElementSpawn`           | 28    | Server → Client | Spawn pattern element |
| `ElementUpdate`          | 29    | Server → Client | Update pattern element |
| `ElementDespawn`         | 30    | Server → Client | Remove pattern element |
| `EndlessMode`            | 31    | Both           | Synchronize endless mode setting |
| `EntityData`             | 32    | Server → Client | Send full ECS entity data as JSON |
| `PlayerWeaponUpdate`     | 33    | Both           | Update/sync weapon selection |
| `PlayerSkinUpdate`       | 34    | Both           | Update/sync skin selection |
| `SceneState`             | 35    | Client → Server | Notify current scene (menu/game) |
| `PlayerDeath`            | 36    | Server → Client | Notify player death |
| `PlayerHealth`           | 37    | Server → Client | Update player health |
| `InitialHealth`          | 38    | Client → Server | Send initial health to server |
| `GlobalScore`            | 39    | Server → Client | Update global team score |
| `IndividualScore`        | 40    | Server → Client | Update player score |
| `ChatMessage`            | 41    | Both           | Chat message exchange |


---

## 5 Core Structures

### Utility Enums

| Enum | Values |
|------|---------|
| `InputCode` | `Up`, `Down`, `Left`, `Right`, `J`, `K`, `Unknown` |
| `SceneState` | `MENU`, `GAME`, `UNKNOWN` |

---

## 6 Communication Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: ClientHello(clientName)
    S-->>C: ServerAssignId(clientId)
    C->>S: ClientRoomCreate / ClientRoomIdAsk
    S-->>C: ServerRoomAssignId(roomId)
    C->>S: ClientConfirmStart(roomId)
    S-->>C: ServerSetClientConfirmed / ServerSetRoomReady

    S-->>C: GameStart(clientCount, roomId)

    loop Game Loop (60Hz)
        C->>S: ClientInput(clientId, InputCode, isPressed)
        C->>S: ClientShoot(clientId, shootPos)
        C->>S: PlayerWeaponUpdate / PlayerSkinUpdate

        S-->>C: StateUpdate(clientId, pos)
        S-->>C: EnemySpawn / EnemyUpdate / EnemyDespawn
        S-->>C: ElementSpawn / ElementUpdate / ElementDespawn
        S-->>C: ObstacleSpawn / ObstacleUpdate / ObstacleDespawn

        S-->>C: ProjectileSpawn / ProjectileUpdate / ProjectileDespawn
        S-->>C: EnemyProjectileSpawn / EnemyProjectileUpdate / EnemyProjectileDespawn

        S-->>C: PlayerHealth / PlayerDeath / GlobalScore / IndividualScore
        S-->>C: EntityData(json)
        C->>S: SceneState(clientId, scene)
    end

    S-->>C: BossDeath(bossId)
    C->>S: ChatMessage(senderId, message)
    S-->>C: ChatMessage(relay)
```

---

## 7 Security Considerations

Because the protocol operates over UDP:

- **No authentication or encryption** by default.  
- Clients and servers **MUST validate all incoming data**.  
- **Rate limiting** should be applied to prevent spam or DoS.  
- Chat messages should be **sanitized** before broadcast.

---

## 8 Encoding Rules

| Type | Encoding |
|-------|----------|
| `int` | IEEE-754 binary as an unsigned 32 bits integer |
| `int16`, `int32`, `uint32` | Big-endian order |
| `string` | Null-terminated UTF-8 |
| `bool` | 0 or 1 (stored as an unsigned 8 bits integer) |
| `enum` | Sent as its underlying numeric type |

For exemple in c++, every packet begins with:

```cpp
struct PacketHeader {
    MessageType type; // unsigned 8 bits integer (uint8_t)
};
```

Followed by the corresponding message structure.

---

## 9 Global Architecture (UML)

```mermaid
graph TD
    %% Client
    subgraph Client["Client"]
        C1[Input Handler]
        C2[Renderer]
        C3[UDP Client]
        C4[State Cache]
        C5[Chat UI]
    end

    %% Server
    subgraph Server["Server"]
        S1[UDP Server]
        S2[Room Manager]
        S3[Game Logic]
        S4[ECS Engine]
        S5[Physics & Collisions]
    end

    %% Shared
    subgraph Shared["Shared Library"]
        SH1[Protocol Definitions]
        SH2[Entity Components]
        SH3[Serialization Helpers]
    end

    %% Client <> Server UDP communication
    C3 <--> |"UDP Packets / Messages"| S1

    %% Client uses shared library
    C1 --> C4
    C4 --> C2
    C4 <--> C3
    C3 --> SH1
    C5 --> C3
    C5 --> SH1

    %% Server uses shared library
    S1 --> SH1
    S2 <--> S3
    S3 <--> S4
    S4 --> S5
    S5 --> S4
    S2 --> S1
    S1 --> |"EntityData / Updates"| C3

    %% Shared internal
    SH1 --> SH2
    SH1 --> SH3
    SH2 --> SH3

    %% Classes
    classDef client fill:#B3E5FC,stroke:#0288D1,stroke-width:1px,color:#000000;
    classDef server fill:#FFCDD2,stroke:#C62828,stroke-width:1px,color:#000000;
    classDef shared fill:#C8E6C9,stroke:#2E7D32,stroke-width:1px,color:#000000;

    class C1,C2,C3,C4,C5 client;
    class S1,S2,S3,S4,S5,S6 server;
    class SH1,SH2,SH3 shared;
```

---

## 10 References

- [RFC768] – *User Datagram Protocol (UDP)*  
- [RFC2119] – *Key words for use in RFCs to Indicate Requirement Levels*  
- [ASIO C++ Library](https://think-async.com/)  
- [Raylib](https://www.raylib.com/)  
- R-Type Team, *Epitech 2025 Project*

---

<div align="center">
  <sub>© 2025 R-Type Project — Multiplayer UDP Protocol Specification</sub>
</div>