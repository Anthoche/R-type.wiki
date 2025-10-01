<div align="center">
    <h1>R-Type UDP Protocol Specification (Informational)</h1>
</div>
<br>

## 1. INTRODUCTION
This document specifies the custom UDP-based protocol used by the
R-Type multiplayer game. The protocol defines the messages exchanged
between clients and the game server, including player state updates
and game object management.

The protocol runs over UDP [RFC768].


## 2. CONVENTIONS
The key words "MUST", "MUST NOT", "SHOULD", and "MAY" in this document
are to be interpreted as described in [RFC2119].

All multi-byte integer fields are transmitted in network byte order
(big-endian). Floating-point values are transmitted as the IEEE-754
bit representation stored in a 32-bit unsigned integer.


## 3. PROTOCOL OVERVIEW
- Transport: UDP
- Server tick rate: 60 Hz (~16 ms per tick)
- The server is authoritative and broadcasts state to all clients.
- Clients send inputs; the server integrates and broadcasts the
updated game state.


## 4. MESSAGE TYPES
The MessageType field is a one-byte unsigned integer (uint8_t).
The following values are defined:

| Name            | Value | Direction       | Description            |
|-----------------|-------|-----------------|------------------------|
| ClientHello     |   0   | Client ->Server | Join request, contains client name |
| ServerAssignId  |   1   | Server ->Client | Assigns a client ID    |
| GameStart       |   2   | Server ->Client | Indicates game start   |
| ClientInput     |   3   | Client ->Server | Contains input (X,Y)   |
| StateUpdate     |   4   | Server ->Client | Player positions       |
| EnemySpawn      |   5   | Server ->Client | Spawn enemy entity     |
| EnemyUpdate     |   6   | Server ->Client | Update enemy state     |
| EnemyDespawn    |   7   | Server ->Client | Remove enemy entity    |
| ObstacleSpawn   |   8   | Server ->Client | Spawn obstacle         |
| ObstacleDespawn |   9   | Server ->Client | Remove obstacle        |



## 5. MESSAGE FORMATS
All messages begin with a single MessageType field.

### 5.1 ClientHello (0)
```cpp
struct ClientHelloMessage {
    uint8_t  type;         // = 0
    uint32_t clientId;     // MUST be 0
    char     clientName[32]; // Null-terminated string
};
```

### 5.2 ServerAssignId (1)
```cpp
struct ServerAssignIdMessage {
    uint8_t  type;       // = 1
    uint32_t clientId;   // Assigned ID
};
```

### 5.3 GameStart (2)
```cpp
struct GameStartMessage {
    uint8_t  type;        // = 2
    uint32_t clientCount; // Number of clients
};
```

### 5.4 ClientInput (3)
```cpp
struct ClientInputMessage {
    uint8_t  type;        // = 3
    uint32_t clientId;
    uint32_t inputXBits;  // IEEE-754 float encoded as uint32
    uint32_t inputYBits;  // IEEE-754 float encoded as uint32
};
```

### 5.5 StateUpdate (4)
```cpp
struct StateUpdateMessage {
    uint8_t  type;        // = 4
    uint32_t clientId;
    uint32_t posXBits;    // IEEE-754 float encoded as uint32
    uint32_t posYBits;    // IEEE-754 float encoded as uint32
};
```

### 5.6 ObstacleSpawn (8)
```cpp
struct ObstacleSpawnMessage {
    uint8_t  type;        // = 8
    uint32_t obstacleId;
    uint32_t posXBits;
    uint32_t posYBits;
    uint32_t widthBits;
    uint32_t heightBits;
};
```

### 5.7 ObstacleDespawn (9)
```cpp
struct ObstacleDespawnMessage {
    uint8_t  type;        // = 9
    uint32_t obstacleId;
};
```
(Enemy messages 5,6,7 follow the same pattern and are reserved for
future use.)


## 6. PROTOCOL OPERATION
**1. Connection phase:**
- Client sends a ClientHello.
- Server responds with ServerAssignId.

**2. Game start:**
- When all required clients are connected, the server broadcasts a
GameStart.

**3. Game loop:**
- Clients send ClientInput messages.
- Server integrates input and broadcasts StateUpdate messages.
- Server MAY broadcast ObstacleSpawn, ObstacleDespawn, and enemy
messages.

**4. Tick timing:**
- Server runs at a fixed 16 ms tick interval.
- Clients SHOULD tolerate packet loss.


## 7. RELIABILITY
This protocol does not guarantee delivery, ordering, or duplication
protection. Applications using this protocol MUST tolerate message
loss, reordering, and duplication.


## 8. SECURITY CONSIDERATIONS
Since this protocol uses UDP, it is vulnerable to packet spoofing,
replay attacks, and amplification. Implementations SHOULD validate
client input and apply rate limiting.
