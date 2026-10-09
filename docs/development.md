# Development

## Local preview

1. Check out `LuminaryLabs-Dev/Tetris` on its default branch (`master` at documentation time).
2. Serve the repository root using any static HTTP server, for example `python3 -m http.server 8000`.
3. Open `http://localhost:8000` in a modern browser with internet access.
4. Select **Start** and test the controls. For multiplayer, use two independent browser sessions and connect one to the other's displayed peer ID.

No compilation step is required for the single committed HTML entry point.

## Source editing

The UI, CSS, audio, gameplay, peer events, and controls are all inside `index.html`. Keep changes small and test them in a browser because there is no existing automated regression suite. Confirm both keyboard and on-screen control paths for input changes.

## Suggested checks after code changes

- HTML loads without uncaught console errors.
- Solo start, movement, rotation, hold, hard/soft drop, score, replay, and mute function.
- Two browser sessions connect by ID; remote board/score updates and start synchronization work.
- Disconnect/error handling, mobile layout, and external asset failures are observed and recorded.

Do not claim these checks were run solely because this list exists.
