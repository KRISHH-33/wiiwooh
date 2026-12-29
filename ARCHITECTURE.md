# Architecture

wiiwooh is a browser-based motion arcade. A computer (the **host**) runs the games. Phones join by QR code or room code and act as motion controllers. No native app is needed.

```mermaid
flowchart LR
    phone["📱 Phone /play<br/>motion sensors"] -- "pointer + actions" --> server["🔀 Node server<br/>rooms, identity, relay"]
    server -- "inputs, slot-tagged" --> host["🖥 Host /host<br/>React + Phaser games"]
    host -- "start, results, kick" --> server
    server -- "room:state" --> phone
```

## Stack

| Area | Choice |
|---|---|
| Frontend | React + Vite + TypeScript, Tailwind |
| Games | Phaser (one instance, one scene per game) |
| Backend | Node.js, Express, Socket.IO |
| Validation | Zod on inbound events |
| Shared code | `packages/shared` (types, schemas, constants) |
| Persistence | None. Rooms live in memory. Local high scores are planned |

## Repository layout

```
apps/web            React app: /host and /play
apps/server         Express + Socket.IO
packages/shared     Types, Zod schemas, constants
packages/motion-engine   Calibrated pointer core (swing and smoothing planned)
```

## Who owns what

- **Host browser:** rendering, gameplay state, physics, collisions, scoring.
- **Phone:** reads sensors, processes them locally, sends game-ready input only (no raw sensor streams).
- **Server:** rooms, player identity, motion-ready status, relaying. Only the host connection may start or end games, kick players or submit results.
- **Trust model:** LAN party. The host is trusted to report results.

## Room states

`lobby → countdown → playing → results`. The server rejects events that do not fit the current state.

## Input model

| Input | Type | Handling |
|---|---|---|
| `pointer` (x, y in -1..1) | Continuous | Latest-state-wins; stale values are dropped |
| `swing` (angle, strength, seq) | Discrete | Sequence number per player; duplicates ignored |
| `fire` (x, y, seq) | Discrete | Hit test uses the x, y sent with the event |

Angle convention: screen space, 0 = right, positive = clockwise, range -π to π.

## Motion engine (phone side)

**Built** (`packages/motion-engine`): a calibrated relative-orientation pointer core. It takes `deviceorientation` angles, measures where the back of the phone points relative to the calibration pose, applies sensitivity and clamps to ±1.

**Not connected yet:** `/play` does not use the package. It uses a temporary tilt mapping (`apps/web/src/controller/tempTilt.ts`) and sends `pointer` and `fire` only.

**Planned:**

- Dead zone and smoothing for the pointer.
- Swing: `devicemotion` rotation rate → noise filter → threshold peak → one event → cooldown.

Motion sensors need **HTTPS**.

## Players and reconnects

- The server issues a player ID and a reconnect token. `/play` keeps the token in `localStorage`, one per room code.
- `/play` rejoins by itself after a dropped connection. After a page reload, the player joins the same room code again and the stored token reclaims the slot.
- Disconnect during a round: the player is removed from that round and the slot is reserved. The token can reclaim the slot at any time, but the player does not re-enter the running round.
- Host refresh: the host token is kept in `sessionStorage`. If the host reclaims the room within 15 s, any round or results state returns to the lobby.
- The server allows a start when at least one player is connected and every connected player is `motionReady`. It also accepts kicks from the host.

**Not on the host page yet:** selecting a game, showing results and a kick button. **Start Game** currently opens a placeholder test scene, and **End test** submits empty results and returns to the lobby. Keeping a disconnected player's score and marking it on a results screen is planned.

## Game structure

One Phaser instance with a scene per game (`FruitSlashScene`, `TargetRushScene`). React handles the lobby and controller UI; the host results view is planned. The `InputAdapter` is the **only** bridge from app state into scenes. Scenes never import Socket.IO and clean up listeners and timers on shutdown.

## Constants (`packages/shared/constants.ts`)

`MAX_PLAYERS = 4`, `HOST_GRACE_MS = 15000`, `SLOT_HOLD_LOBBY_MS = 60000`, `POINTER_HZ = 30`, `ROOM_CODE_LEN = 4`.

### Room Lifecycle

- A room remains alive as long as its host is connected, regardless of player count.
- When the host disconnects, a 15-second grace period begins.
- If the host reconnects within that period, the existing room is preserved.
- If the host does not reconnect, the room is destroyed and `/play` returns to the join screen.
- Disconnected player slots are held for 60 seconds while the room is in the lobby. A player who dropped during a round gets the 60 seconds once the room returns to the lobby.
- All players may disconnect without destroying a room whose host remains connected.
