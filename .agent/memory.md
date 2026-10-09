# Durable project context

- All baseline application code resides in `index.html`; maintainers should avoid assuming a `src/` directory or package manager.
- Keyboard and touch both call local falling-block game handlers.
- The page initializes `Peer()` and uses `STATE_UPDATE` / `GAME_START` messages for a remote-board view.
- External dependencies load from CDNs; internet access and a working peer signaling path may be needed.
- The single source baseline is `ce1f975` on default branch `master`.
- Do not claim a tested game, reliable multiplayer, or redistribution rights without independent evidence.
- Documentation files are an onboarding aid and must be rechecked against code after changes.

Decisions/ownership outside the source and visible Git history are not known.
