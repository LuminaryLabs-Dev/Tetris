# Dependencies and requirements

The HTML loads dependencies directly from third-party hosts at runtime:

| Dependency | How it is loaded | Version |
| --- | --- | --- |
| Tailwind CSS | `https://cdn.tailwindcss.com` | Unpinned CDN runtime |
| PeerJS | `https://unpkg.com/peerjs@1.5.2/dist/peerjs.min.js` | 1.5.2 |
| VT323 font | `https://fonts.googleapis.com/css2?family=VT323&display=swap` | Browser-served, no fixed local version |
| Browser APIs | Canvas 2D, Web Audio, DOM events, animation frames | Depends on target browser |

There is no `package.json`, lockfile, native dependency, framework project, or build command in the inspected source tree.

**Network:** Solo gameplay is implemented locally, but the current page references CDN assets and initializes PeerJS, which ordinarily needs signaling services. Peer-to-peer operation may depend on connectivity, browser permissions, and network topology.

**Distribution:** Review CDN usage and external assets before claiming offline operation or production suitability.
