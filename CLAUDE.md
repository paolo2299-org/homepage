# pdlawson.com — Claude Code Context

## What this is
Personal website for `pdlawson.com`. A single static frontend served by Nginx. GitHub Actions publishes images, and the VPS pulls them independently.

## Projects
- **London Cinema Tracker** (`https://london-cinema-tracker.com`) — external site tracking movies showing in central London cinemas, with an MCP server
- **How LLMs Work** (`https://llm.pdlawson.com`) — explanation and demonstration of how LLMs work (separate site, linked from the homepage)

## Architecture & tech decisions

### Frontend
- Plain HTML + vanilla JS — no framework, no npm
- ES modules (`<script type="module">`) for splitting JS across files where needed
- Deployed as a static site from an Nginx container on a VPS using host-side image polling
- Images pushed to GitHub Container Registry (`ghcr.io`)

**Rationale:** the site is purely static — no backend, no build step. A single Nginx container keeps things simple and cheap to host.

### File structure

- `frontend/` — static site assets plus Nginx/Docker deployment files
- `Makefile` — root entrypoints for local dev and prod management
- `.github/workflows/deploy.yml` — image build and publication pipeline

## Development workflow
- Primary branch: `main`
- No frontend build step — edit static files directly
- Follow `AGENTS.md` and `docs/local-development.md` for native development,
  managed worktrees, persistent servers and guarded cleanup.
