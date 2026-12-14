---
name: dev-app
description: Start, restart, or stop the Homepage development preview, or show its URL.
---

# Homepage development preview

Run these commands from the Homepage checkout or worktree open in this session.

- **Start** — Run `make setup` on first use or when dependencies change, then
  `make dev-start`. Reuse the running server if one is already up.
- **Show the preview** — Run `make dev-status`, check that `/` responds, and
  share the URL it reports. The server stays running after the turn ends.
- **Stop** — Run `make dev-stop`.
- **Restart** — Run `make dev-stop` followed by `make dev-start`.

Homepage serves `frontend/`. Static edits appear on refresh. If startup fails,
check `.dev/server.log`. See `docs/local-development.md` for troubleshooting.
