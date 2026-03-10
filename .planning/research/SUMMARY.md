# Project Research Summary

**Project:** Music Playlist Manager
**Domain:** Music Playlist Manager (Web App)
**Researched:** 2026-03-10
**Confidence:** HIGH

## Executive Summary

The Music Playlist Manager is a web-based music library and playlist management application with a dark Spotify-inspired UI. It uses Go stdlib (net/http) for the backend, serves HTML/CSS/JS for the frontend, and deploys to Vercel using the @vercel/go runtime. The data store is in-memory with pre-seeded sample data.

The recommended approach is a layered Go architecture (handlers → services → in-memory store) with all shared packages under `pkg/` (not `internal/`, due to Vercel build constraints). The frontend uses vanilla HTML/CSS/JS with SPA-like navigation via fetch() to keep the player bar persistent. The entry point at `api/index.go` routes all requests through a single Go handler.

Key risks include Vercel-specific gotchas (cold start data loss, static file embedding, routing configuration) and UX challenges (persistent player state across navigation, responsive dark theme). All are mitigable with proper setup in the foundation phase.

## Key Findings

### Recommended Stack

Go 1.22+ with stdlib only — no external dependencies. The entire backend uses net/http for routing, html/template for page rendering, encoding/json for API responses, and embed for static file bundling. Frontend is vanilla HTML/CSS/JS with no build step.

**Core technologies:**
- Go 1.22+ stdlib (net/http): Backend server, API, page serving — Vercel @vercel/go compatible
- HTML/CSS/JS: Frontend UI — dark Spotify theme, interactive player, no build step
- Vercel: Deployment — @vercel/go runtime for serverless Go

### Expected Features

**Must have (table stakes):**
- Browse music library (album grid, track lists)
- Search with fuzzy matching
- Playlist management (create, add/remove/reorder)
- Playback controls (play/pause, skip, queue)
- Dark Spotify-inspired theme
- Responsive design

**Should have (competitive):**
- Listening statistics
- Liked songs / recently played
- Artist detail pages
- Now-playing animations
- Smooth page transitions

**Defer (v2+):**
- Real audio playback
- User authentication
- Social features

### Architecture Approach

Three-layer Go backend (Router → Handlers → Store) with all packages under `pkg/`. Frontend is served by Go using embedded static files and templates. SPA-like navigation via fetch() ensures the player bar persists across page changes. The in-memory store is initialized with seed data in init().

**Major components:**
1. Router (pkg/router) — URL path matching and middleware
2. Handlers (pkg/handlers) — HTTP request/response per resource
3. Store (pkg/store) — In-memory data with sync.Mutex
4. Frontend (static/ + templates/) — Dark theme UI with JS interactivity

### Critical Pitfalls

1. **internal/ package on Vercel** — Use pkg/ instead; Vercel build cannot access internal/
2. **Cold start data loss** — Accept for demo; comprehensive seed data mitigates UX impact
3. **Static files not serving** — Use go:embed to bundle into binary
4. **Player state lost on navigation** — SPA-like navigation with DOM updates, not page reloads
5. **Broken Vercel routing** — Configure vercel.json catch-all routes to api/index.go

## Implications for Roadmap

Based on research, suggested phase structure:

### Phase 1: Foundation & API
**Rationale:** Data model and API are prerequisites for everything else
**Delivers:** Go project structure, models, in-memory store with seed data, REST API, Vercel deployment
**Addresses:** Data model, CRUD API, browse endpoints, search
**Avoids:** internal/ package pitfall, Vercel routing issues

### Phase 2: Core Frontend
**Rationale:** Visual foundation needed before interactive features
**Delivers:** Dark theme layout, sidebar nav, album grid, track lists, basic page templates
**Addresses:** Spotify theme, responsive design, browse UI
**Avoids:** Static file serving issues

### Phase 3: Playback & Playlists
**Rationale:** Core interactive features that depend on foundation
**Delivers:** Player bar, queue management, playlist CRUD UI, liked songs, recently played
**Addresses:** Playback controls, playlists, library features
**Avoids:** Player state persistence issues

### Phase 4: Search, Stats & Polish
**Rationale:** Enhancement features that build on core
**Delivers:** Search UI, artist pages, listening stats, animations, transitions
**Addresses:** Search, stats, now-playing animation, smooth transitions
**Avoids:** Debounce/performance issues

### Phase Ordering Rationale

- Backend API first — all frontend features depend on working endpoints
- Frontend foundation second — layout and theme before interactive features
- Player/playlist third — the most complex interactive component, needs stable foundation
- Polish last — animations, stats, and search UI enhance an already-functional app

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 2:** Dark Spotify theme CSS patterns, responsive sidebar behavior
- **Phase 3:** SPA-like navigation for persistent player bar

Phases with standard patterns (skip research-phase):
- **Phase 1:** Standard Go REST API, well-documented
- **Phase 4:** Standard search UI, CSS animations

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Go stdlib + Vercel is well-documented |
| Features | HIGH | Music player features are well-established |
| Architecture | HIGH | Standard Go web app patterns |
| Pitfalls | HIGH | Vercel-specific issues are well-known |

**Overall confidence:** HIGH

### Gaps to Address

- Vercel @vercel/go cold start time: Test during Phase 1 deployment to confirm acceptable
- go:embed behavior on Vercel: Verify embedded files are accessible at runtime

## Sources

### Primary (HIGH confidence)
- Vercel Go Runtime documentation
- Go stdlib net/http documentation

### Secondary (MEDIUM confidence)
- Spotify Web Player UI patterns (visual reference)
- Go web application best practices

---
*Research completed: 2026-03-10*
*Ready for roadmap: yes*
