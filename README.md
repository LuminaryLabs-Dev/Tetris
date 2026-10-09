# Retro Tetris Face-Off

A single-page, browser-based falling-block puzzle game with a Game Boy-inspired presentation. The source provides solo play and an optional peer-to-peer opponent board using PeerJS.

## Run

Open `index.html` in a modern browser with internet access for the three external resources. A simple local static server is an alternative, for example `python3 -m http.server 8000`, then visit `http://localhost:8000`. No package install or build step is defined in this repository.

Select **Start** to play. To attempt multiplayer, share the displayed **Your ID** with a second player; the second player enters that ID and selects **Connect**. Internet connectivity and PeerJS signaling are required for peer discovery.

## Controls

| Action | Keyboard | Touch controls |
| --- | --- | --- |
| Move | Left / Right arrows | Left / Right |
| Rotate | Up arrow | A |
| Soft drop | Down arrow | Soft |
| Hard drop | Space | Hard |
| Hold | C | H |

The source also includes a mute toggle, next-piece preview, score/level counters, ghost-piece preview, and Web Audio-generated music/effects.

## Project state

Only `index.html` existed at the source baseline inspected for this documentation (`ce1f975`, March 16, 2026). The game logic, interface, and networking are embedded in that file. There is no committed automated test suite, build configuration, dependency lockfile, or license file. Source inspection is **not** equivalent to browser, mobile, or two-client runtime validation.

See [development](docs/development.md), [architecture](docs/architecture.md), [known issues](docs/known-issues.md), and [validation](docs/validation.md).
