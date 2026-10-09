# Maintainer and agent instructions

Read `README.md`, `docs/architecture.md`, `docs/known-issues.md`, and `docs/validation.md` before edits.

- Preserve the working single-file static-page structure unless a restructuring task is explicitly authorized.
- Keep multiplayer compatibility in mind: `STATE_UPDATE` and `GAME_START` are the message types currently consumed.
- Browser and PeerJS-dependent behavior must not be described as tested until verified with a real browser and, for multiplayer, two connected sessions.
- Avoid introducing build tools or package dependencies for documentation-only maintenance.
- Review external CDN, rights, and data-handling implications before production publication.
- Record confirmed checks and unverified risks separately; do not infer test passes from source review.
- Update `CHANGELOG.md` for verified changes, `docs/validation.md` for evidence, and `.agent/change-log.md` for maintenance updates.

The `.agent/` documents provide navigation and context; they are not a substitute for reading source code.
