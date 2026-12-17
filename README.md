# stardew-valley-multiplayer
A Java-based multiplayer farming simulation featuring 2D graphics, real-time WebSocket networking, and client-server architecture.


# Multiplayer Stardew Valley–Inspired Game

A Java-based 2D multiplayer farming and life simulation
game developed collaboratively as part of the Advanced
Programming course at Sharif University of Technology
(Spring 2025).

The project combines object-oriented software engineering,
game simulation, graphical rendering, real-time network
communication, concurrent programming, authentication,
and database persistence.

## Project Overview

Inspired by Stardew Valley, the project recreates a
farming and life simulation environment in which players
can manage farms, cultivate crops, raise animals, trade
resources, interact with characters, and participate in
a shared multiplayer world.

The project evolved from a console-based game engine
into a graphical desktop application and subsequently
into a networked multiplayer system.

## Development Phases

| Phase | Focus |
| --- | --- |
| Phase 0 | UML and object-oriented software design |
| Phase 1 | Core game logic and console interface |
| Phase 2 | 2D graphics and graphical user interfaces |
| Phase 3 | Real-time multiplayer and networking |

## Key Features

### Core Game Simulation

- Farming, planting, watering, fertilizing, and harvesting
- Crop and tree growth simulation
- Seasonal changes and dynamic weather
- In-game time and calendar management
- Animal husbandry and product generation
- Inventory, resource, and energy management
- Skill progression and tool upgrades
- Crafting, cooking, and artisan production
- Shops, trading, and economic simulation
- Fishing mechanics and graphical fishing minigame
- NPC interactions, friendships, and quests
- Game-state persistence and save/load mechanisms

### Graphics and User Interface

- 2D graphical rendering using LibGDX
- Tile-based world and farm maps
- Character and animal animations
- Camera and player movement
- Graphical login and registration interfaces
- Interactive inventory and shop interfaces
- Avatar and farm selection
- Environmental lighting and weather effects
- Graphical crafting and cooking interfaces
- Audio playback and sound effects
- In-game chat and visual player reactions

### Multiplayer and Networking

- Client-server architecture
- Real-time bidirectional WebSocket communication
- Multiplayer lobbies supporting up to four players
- Public, private, and hidden lobby mechanisms
- Password-protected lobbies
- Online player discovery
- Game-state and time synchronization
- Player connection and reconnection handling
- Asynchronous request-response communication
- JSON-based network messages
- Multiplayer chat and player reactions
- Player-to-player trading
- Live leaderboard
- Multiplayer voting mechanisms
- Shared in-game radio functionality

### Authentication and Persistence

- User registration and login
- JWT-based authentication
- Password hashing using SHA-256
- Token generation and verification
- SQLite-based user persistence
- Database-backed game saves
- Game-state serialization and compression

The authentication implementation is educational
and is not intended for production use.

## Software Architecture

The codebase separates graphical client components,
shared domain models, and server-side functionality.

```mermaid
flowchart TD
    C1[Game Client 1]
    C2[Game Client 2]
    C3[Additional Clients]
    C1 <-->|WebSocket / JSON| S[Javalin Server]
    C2 <-->|WebSocket / JSON| S
    C3 <-->|WebSocket / JSON| S
    S --> A[Authentication]
    S --> L[Lobby Management]
    S --> G[Game State Management]
    S --> P[Player Connections]
    G --> D[(SQLite)]
    A --> D
```

### Engineering Concepts

- Object-oriented programming
- Inheritance, polymorphism, and encapsulation
- Model-View-Controller architecture
- Separation of concerns
- Client-server communication
- Event-driven programming
- Concurrent and asynchronous programming
- State synchronization
- Database persistence
- Serialization and deserialization
- Collaborative version control

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Java | Core implementation |
| LibGDX 1.13.1 | Game graphics and UI |
| LWJGL3 | Desktop runtime |
| Javalin 6.1.3 | Server framework |
| WebSocket | Real-time communication |
| Gson | JSON message processing |
| Jackson | Data serialization |
| SQLite / JDBC | Database persistence |
| Auth0 Java JWT | Token-based authentication |
| Gradle | Build and dependency management |
| Git / GitHub | Collaborative development |

## Source Code Structure

```text
core/
  src/main/java/io/github/stardew/mini/
    client/
    common/
    server/
lwjgl3/
assets/
gradle/
build.gradle
settings.gradle
gradle.properties
gradlew
gradlew.bat
```

- `client/` contains graphical views, controllers,
  asset management, and networking components.

- `common/` contains shared game entities, domain
  models, and game logic.

- `server/` contains server controllers, authentication,
  lobby management, player connections, and
  multiplayer coordination.

- `lwjgl3/` contains the desktop application launcher.

## Selected Implementation Components

| Component | Responsibility |
| --- | --- |
| NetworkClient | Client-side network communication |
| MainServer | Server initialization |
| AppSocket | WebSocket connections and messaging |
| GameServer | Multiplayer state coordination |
| LobbyManager | Lobby lifecycle management |
| PlayerConnection | Player connection management |
| GameView | Graphical gameplay rendering |
| AuthUtil | JWT generation and verification |
| GameDatabase | Game save persistence |
| UserDatabaseSQL | User data persistence |
| RadioService | Multiplayer radio functionality |

## Project Scale

- 163 Java source files
- Approximately 34,000 lines of Java source
- Over 3,000 PNG assets

These figures describe the shared team codebase,
not an individual contributor's code.

## Original Repository

The project was developed as a collaborative university
course project by Group 24.

[Original GitHub Repository](https://github.com/advanced-programming-sut-2025/advanced-programming-phase-1-group-24)

[Multiplayer Implementation Branch](https://github.com/advanced-programming-sut-2025/advanced-programming-phase-1-group-24/tree/Nikki-phase2)

This portfolio repository documents the project and
provides an overview of its technical architecture
and implemented features.

The original repository preserves the collaborative
development history.

## Current Status

Historical academic project.

Features are documented from the course specifications
and source-code inspection. A fresh end-to-end build
and runtime verification have not yet been performed.

## Acknowledgements

Developed collaboratively for the Advanced Programming
course at Sharif University of Technology.

Inspired by Stardew Valley, originally created by
ConcernedApe.

Third-party visual and audio assets remain subject
to their respective owners' rights and licenses.

This is an educational project and is not affiliated
with the original game's developers.
