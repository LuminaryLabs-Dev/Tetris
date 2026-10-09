# Known issues and limits

## Source-confirmed limitations

- **No automated tests:** Only `index.html` was committed at the audited baseline; no test runner or fixture suite exists.
- **External runtime resources:** Tailwind, PeerJS, and the font are loaded from third-party networks; offline appearance and peer setup are not guaranteed.
- **No saved game:** The gameplay state is held in memory; no local or server persistence is implemented.
- **No multiplayer authority/recovery layer:** `STATE_UPDATE` and `GAME_START` packets travel over the peer connection; reconnection, protocol versioning, and independent remote-state validation are not implemented.
- **Restart gravity reset gap:** `dropInterval` is initialized to 1000 ms outside `startGame`, but `startGame` does not reset it; restarting after reaching higher levels can preserve the previous fall interval. This is identified from source, not a reproduced browser test.

## Unverified

- Browser interoperability, mobile controls, audio/autoplay policy handling, multiplayer NAT traversal, and accessibility.
- Production readiness, hosting configuration, third-party rights, and security/privacy posture.

Issues not reproduced in a browser should not be labeled runtime-confirmed bugs.
