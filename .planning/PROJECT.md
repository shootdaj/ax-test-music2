# Music Playlist Manager

## What This Is

A web-based music playlist manager with a dark Spotify-inspired UI built with Go (stdlib net/http) and deployed on Vercel. Users can browse artists, albums, and tracks, create and manage playlists, control playback with a bottom player bar, search the library, and view listening stats — all with smooth transitions and responsive design.

## Core Value

Users can browse, search, and organize music into playlists with an intuitive, visually rich Spotify-like experience that feels fast and polished.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Artists, albums, tracks CRUD API
- [ ] Playlists: create, add/remove/reorder tracks
- [ ] Library: liked songs, recently played
- [ ] Search: fuzzy matching across artists, albums, tracks
- [ ] Browse: by genre, new releases, top tracks
- [ ] Queue: next/previous track navigation
- [ ] Listening stats (play counts, top artists/tracks)
- [ ] Dark Spotify-inspired theme
- [ ] Bottom player bar with playback controls
- [ ] Sidebar navigation
- [ ] Album grid with cover art
- [ ] Track list views
- [ ] Playlist view with drag-to-reorder
- [ ] Now-playing animation
- [ ] Smooth page transitions
- [ ] Volume slider
- [ ] Search UI with instant results
- [ ] Artist detail page
- [ ] Responsive design (mobile/tablet/desktop)
- [ ] In-memory data store seeded with 10 artists, 20 albums, 80 tracks, 3 playlists

### Out of Scope

- Real audio playback — simulated playback only
- User authentication — single-user experience
- Persistent database — in-memory store is sufficient
- Mobile native app — web only
- Social features — no sharing, following, or collaborative playlists

## Context

- **Stack:** Go (stdlib net/http), vanilla HTML/CSS/JS frontend
- **Deployment:** Vercel using `@vercel/go` runtime
- **Entry point:** `api/index.go` with Go module at root
- **Package layout:** `pkg/` for shared Go packages (NOT `internal/`)
- **Data:** Pre-seeded in-memory store with sample music data
- **Frontend:** Server-rendered HTML or SPA served from Go handler, dark theme

## Constraints

- **Tech stack**: Go stdlib only (no web frameworks) — simplicity and Vercel compatibility
- **Package layout**: Must use `pkg/` not `internal/` — Vercel build compatibility
- **Deployment**: Vercel with `@vercel/go` runtime — serverless Go
- **Data persistence**: In-memory only — no database required
- **Frontend**: Must achieve Spotify-like dark theme polish — visual quality matters

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Go stdlib net/http | Vercel @vercel/go compatibility, no framework overhead | — Pending |
| In-memory data store | Simplicity, no DB setup, Vercel serverless friendly | — Pending |
| pkg/ over internal/ | Vercel build system cannot access internal/ packages | — Pending |
| Dark Spotify theme | User requirement for polished music player aesthetic | — Pending |
| Simulated playback | Real audio adds complexity without demo value | — Pending |

---
*Last updated: 2026-03-10 after initialization*
