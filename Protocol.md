<div align="center">
    <h1>R-Type UDP Protocol Specification (Informational)</h1>
</div>
<br>

## 1. INTRODUCTION
This document specifies the custom UDP-based protocol used by the R-Type\
multiplayer game. The protocol defines messages exchanged between clients\
and the game server, including player state updates, game object management,\
and score tracking.

The protocol runs over UDP [RFC768].

---

## 2. CONVENTIONS
The key words "MUST", "MUST NOT", "SHOULD", and "MAY" are interpreted as\
described in [RFC2119].

- All multi-byte integer fields are transmitted in **network byte order**\
  (big-endian).  
- Integer values are transmitted as the **IEEE-754 bit representation\
  stored in a 32-bit unsigned integer**.  
- Strings (`clientName`, `jsonData`) are **null-terminated**.  

---

## 3. PROTOCOL OVERVIEW
- **Transport:** UDP  
- **Server tick rate:** 60 Hz (~16 ms per tick)  
- **Server model:** authoritative; broadcasts state to all clients  
- **Client model:** send inputs; receive updates and render state  

---

## 4. MESSAGE TYPES
The `MessageType` field is a one-byte unsigned integer (`uint8_t`).  

| Name                   | Value | Direction       | Description                 |
|------------------------|-------|----------------|-----------------------------|
| ClientHello            | 0     | Client → Server | Join request; client name   |
| ServerAssignId         | 1     | Server → Client | Assigns a client ID         |
| GameStart              | 2     | Server → Client | Indicates game start        |
| ClientInput            | 3     | Client → Server | Contains input (X, Y)      |
| StateUpdate            | 4     | Server → Client | Player positions            |
| EnemySpawn             | 5     | Server → Client | Spawn enemy entity          |
| EnemyUpdate            | 6     | Server → Client | Update enemy state          |
| EnemyDespawn           | 7     | Server → Client | Remove enemy entity         |
| ObstacleSpawn          | 8     | Server → Client | Spawn obstacle              |
| ObstacleDespawn        | 9     | Server → Client | Remove obstacle             |
| ClientShoot            | 10    | Client → Server | Player shoot                |
| ProjectileSpawn        | 11    | Server → Client | Spawn projectile            |
| ProjectileUpdate       | 12    | Server → Client | Update projectile           |
| ProjectileDespawn      | 13    | Server → Client | Remove projectile           |
| EnemyProjectileSpawn   | 14    | Server → Client | Spawn enemy projectile      |
| EnemyProjectileUpdate  | 15    | Server → Client | Update enemy projectile     |
| EnemyProjectileDespawn | 16    | Server → Client | Remove enemy projectile     |
| EntityData             | 17    | Server → Client | ECS entity synchronization  |
| SceneState             | 18    | Client → Server | Client scene (menu/game)    |
| PlayerDeath            | 19    | Server → Client | Player death notification   |
| PlayerHealth           | 20    | Server → Client | Update player health        |
| GlobalScore            | 21    | Server → Client | Update global score         |
| IndividualScore        | 22    | Server → Client | Update player score         |

---

## 5. PROTOCOL OPERATION

### 5.1 Connection Phase
1. Client sends a `ClientHello`.  
2. Server responds with `ServerAssignId`.  

### 5.2 Game Start
- When all required clients are connected, server broadcasts `GameStart`.  

### 5.3 Game Loop
1. Clients send `ClientInput` and/or `ClientShoot`.  
2. Server integrates input and broadcasts `StateUpdate`, `EnemySpawn/Update/Despawn`,\
   `ProjectileSpawn/Update/Despawn`, etc.  
3. Server may also broadcast `ObstacleSpawn` and `ObstacleDespawn`.  

### 5.4 Tick Timing
- Server runs at a fixed 16 ms tick interval.  
- Clients **SHOULD tolerate packet loss**.  

---

## 6. RELIABILITY
- UDP does **not guarantee delivery, ordering, or duplication protection**.  
- Applications **MUST tolerate message loss, reordering, and duplication**.  

---

## 7. SECURITY CONSIDERATIONS
- Protocol is vulnerable to **packet spoofing, replay attacks, amplification**.  
- Implementations **SHOULD validate client input** and **apply rate limiting**.  

---

## 8. ENCODING AND DECODING
- All integers transmitted in IEEE-754 bits stored as `uint32_t`.  
- All multi-byte integers are big-endian.  
- Strings are null-terminated; unused buffer space ignored.  
- Every message starts with a `MessageType` (`uint8_t`).    

---

## 9. MESSAGE FLOW DIAGRAM

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    %% Connection phase
    C->>S: ClientHello(clientName)
    S-->>C: ServerAssignId(clientId)
    S-->>C: GameStart(clientCount)

    loop Game Loop (tick 16ms)
        %% Client inputs
        C->>S: ClientInput(clientId, inputX, inputY)
        C->>S: ClientShoot(clientId)

        %% Server updates clients
        S-->>C: StateUpdate(clientId, posX, posY)
        
        %% Enemy lifecycle
        S-->>C: EnemySpawn(enemyId, posX, posY, velX, velY)
        S-->>C: EnemyUpdate(enemyId, posX, posY)
        S-->>C: EnemyDespawn(enemyId)

        %% Player projectiles
        S-->>C: ProjectileSpawn(projectileId, ownerId, posX, posY, velX, velY)
        S-->>C: ProjectileUpdate(projectileId, posX, posY)
        S-->>C: ProjectileDespawn(projectileId)

        %% Enemy projectiles
        S-->>C: EnemyProjectileSpawn(projectileId, ownerId, posX, posY, velX, velY)
        S-->>C: EnemyProjectileUpdate(projectileId, posX, posY)
        S-->>C: EnemyProjectileDespawn(projectileId)

        %% Obstacles
        S-->>C: ObstacleSpawn(obstacleId, posX, posY, width, height)
        S-->>C: ObstacleDespawn(obstacleId)

        %% Player stats
        S-->>C: PlayerHealth(clientId, currentHealth, maxHealth)
        S-->>C: GlobalScore(totalScore)
        S-->>C: IndividualScore(clientId, score)
    end

    %% Player death
    S-->>C: PlayerDeath(clientId)

    %% Entity synchronization
    S-->>C: EntityData(dataLength, jsonData)

    %% Scene updates (from client)
    C->>S: SceneState(clientId, scene)

```

--- 

## 10. REFERENCES
[RFC768] User Datagram Protocol (UDP).

[RFC2119] Key words for use in RFCs to indicate requirement levels.

---

## 11. Global Architecture (UML)

Here is the overall structure of the R-Type project :

```mermaid
graph TD

    subgraph Client
        R1[Input Handler]
        R2[Renderer]
        R3[Network Client]
        R4[Game State Cache]
    end

    subgraph Server
        S1[Network Handler]
        S2[Game Logic]
        S3[ECS Engine]
        S4[Physics & Collisions]
    end

    subgraph Shared
        SH1[Protocol Definitions]
        SH2[Common Structures]
    end

    R3 <--> |UDP Packets| S1

    R3 --> SH1
    R3 --> SH2
    S1 --> SH1
    S1 --> SH2

    S2 --> S3
    S3 --> S4
    S4 --> S3

    R1 --> R4
    R4 --> R2
    R4 --> R3

    S2 --> |World updates| S1
    S1 --> |Entity states| R3
    R3 --> |Display data| R2

    classDef client fill:#B3E5FC,stroke:#0288D1,stroke-width:1px,color:#000;
    classDef server fill:#FFCDD2,stroke:#C62828,stroke-width:1px,color:#000;
    classDef shared fill:#C8E6C9,stroke:#2E7D32,stroke-width:1px,color:#000;

    class R1,R2,R3,R4 client;
    class S1,S2,S3,S4 server;
    class SH1,SH2 shared;
```
