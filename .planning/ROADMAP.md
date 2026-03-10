# Roadmap: Music Playlist Manager

**Created:** 2026-03-10
**Phases:** 4
**Requirements covered:** 48/48

## Phase Overview

| # | Phase | Goal | Requirements | Success Criteria |
|---|-------|------|--------------|------------------|
| 1 | Foundation & API | Go project structure, data model, REST API, Vercel deployment | DATA-01..05, API-01..10 | 5 |
| 2 | Core Frontend & Theme | Dark Spotify theme, layout, browse UI, responsive design | BROW-01..05, UI-01..05, UI-08 | 4 |
| 3 | Playback, Playlists & Library | Player bar, queue, playlists, liked songs, recently played | PLST-01..05, LIBR-01..03, PLAY-01..06, QUEU-01..03 | 4 |
| 4 | Search, Stats & Polish | Search UI, artist pages, listening stats, animations | SRCH-01..04, STAT-01..03, UI-06, UI-07, UI-09 | 4 |

---

## Phase 1: Foundation & API

**Goal:** Establish Go project structure with pkg/ layout, implement complete REST API with in-memory store seeded with sample data, deploy to Vercel.

**Requirements:**
- DATA-01, DATA-02, DATA-03, DATA-04, DATA-05
- API-01, API-02, API-03, API-04, API-05, API-06, API-07, API-08, API-09, API-10

**Success Criteria:**
1. Go project builds and runs locally with `go run` — all API endpoints return valid JSON
2. In-memory store contains 10 artists, 20 albums, 80 tracks, 3 playlists on startup
3. All CRUD operations work: create, read, update, delete for artists, albums, tracks, playlists
4. Search endpoint returns fuzzy-matched results across all entity types
5. App deploys to Vercel and all API endpoints are accessible at the production URL

**Key deliverables:**
- `go.mod`, `api/index.go`, `vercel.json`
- `pkg/models/`, `pkg/store/`, `pkg/handlers/`, `pkg/router/`
- Seed data with realistic music catalog
- Working Vercel deployment

---

## Phase 2: Core Frontend & Theme

**Goal:** Build the dark Spotify-inspired frontend with sidebar navigation, album grid, track lists, and responsive layout — all served from Go.

**Requirements:**
- BROW-01, BROW-02, BROW-03, BROW-04, BROW-05
- UI-01, UI-02, UI-03, UI-04, UI-05, UI-08

**Success Criteria:**
1. Dark theme renders correctly — black/dark gray background, green accent, white text
2. Sidebar navigation shows Home, Search, Library sections and persists across pages
3. Album grid displays covers in responsive layout (adapts from 2 to 5+ columns)
4. Track lists display with columns: #, title, artist, album, duration

**Key deliverables:**
- `static/css/style.css` — Complete dark Spotify theme
- `static/js/app.js` — SPA-like navigation
- `templates/` — HTML templates for all pages
- Responsive breakpoints for mobile/tablet/desktop

---

## Phase 3: Playback, Playlists & Library

**Goal:** Implement the bottom player bar with simulated playback, queue management, playlist CRUD UI, liked songs, and recently played — with SPA navigation to keep player persistent.

**Requirements:**
- PLST-01, PLST-02, PLST-03, PLST-04, PLST-05
- LIBR-01, LIBR-02, LIBR-03
- PLAY-01, PLAY-02, PLAY-03, PLAY-04, PLAY-05, PLAY-06
- QUEU-01, QUEU-02, QUEU-03

**Success Criteria:**
1. Bottom player bar shows current track info, play/pause, skip, progress bar, and volume — persists across navigation
2. Clicking play on any track/album/playlist populates queue and starts simulated playback
3. User can create playlists, add/remove tracks, and reorder tracks via the UI
4. Liked songs and recently played views display correctly with interactive controls

**Key deliverables:**
- Player bar component with all controls
- Playlist management UI
- Queue view
- Library views (liked songs, recently played)
- SPA-like navigation for player persistence

---

## Phase 4: Search, Stats & Polish

**Goal:** Add search with instant results, artist detail pages, listening statistics, now-playing animations, and smooth transitions to complete the experience.

**Requirements:**
- SRCH-01, SRCH-02, SRCH-03, SRCH-04
- STAT-01, STAT-02, STAT-03
- UI-06, UI-07, UI-09

**Success Criteria:**
1. Search input with debounced fuzzy matching shows grouped results (artists, albums, tracks) as user types
2. Artist page displays bio, album grid, and top tracks
3. Listening statistics page shows play counts, top artists, and top tracks
4. Now-playing track shows animated indicator, page transitions are smooth

**Key deliverables:**
- Search UI with instant results overlay
- Artist detail page
- Statistics dashboard
- CSS animations (now-playing bars, page transitions)
- Final polish and cross-browser testing

---

## Dependency Chain

```
Phase 1 (API) → Phase 2 (Frontend) → Phase 3 (Playback/Playlists) → Phase 4 (Search/Stats/Polish)
```

All phases are sequential — each builds on the previous:
- Phase 2 needs Phase 1's API endpoints to display data
- Phase 3 needs Phase 2's layout/theme for player bar integration
- Phase 4 needs Phase 3's playback system for animations and stats

---
*Roadmap created: 2026-03-10*
*Last updated: 2026-03-10*
