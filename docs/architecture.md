# Architecture

## Entry point and structure

The inspected baseline has exactly one committed file: `index.html`. It contains HTML markup, CSS styles, and the complete inline JavaScript application.

```text
index.html
  ├── UI: local board, opponent board, controls, status displays
  ├── CSS: Game Boy-inspired theme
  ├── AudioEngine: Web Audio music and SFX
  └── window.onload
       ├── game state: 10-column × 20-row arena
       ├── piece creation and collision/rotation/drop/hold
       ├── requestAnimationFrame update/draw loop
       ├── DOM and touch/keyboard input handlers
       └── PeerJS signaling and data connection
```

## Runtime flow

1. The browser loads `index.html`, Tailwind's CDN script, PeerJS from unpkg, and the VT323 font from Google Fonts.
2. `window.onload` creates canvas contexts, the arena/player state, and a `new Peer()` instance.
3. **Start** resets the board and launches `update()`, using `requestAnimationFrame` for falling pieces and rendering.
4. `collide`, `merge`, `arenaSweep`, `playerReset`, and related handlers implement local gameplay.
5. `syncState` sends `STATE_UPDATE` packets containing `arena`, `player`, and `nextPieceType` when a connection is open.
6. Incoming `STATE_UPDATE` renders the opponent board. `GAME_START` starts a new local game.

The peer connection is an optional browser transport, not an authoritative game server. Remote payloads are rendered directly and are not independently verified. No persistence or backend is visible in the source.
