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


## 5. PROTOCOL OPERATION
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


## 6. RELIABILITY
This protocol does not guarantee delivery, ordering, or duplication
protection. Applications using this protocol MUST tolerate message
loss, reordering, and duplication.


## 7. SECURITY CONSIDERATIONS
Since this protocol uses UDP, it is vulnerable to packet spoofing,
replay attacks, and amplification. Implementations SHOULD validate
client input and apply rate limiting.
