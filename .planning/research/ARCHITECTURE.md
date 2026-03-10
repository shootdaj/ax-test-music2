# Architecture Research

**Domain:** Music Playlist Manager (Go + Vercel)
**Researched:** 2026-03-10
**Confidence:** HIGH

## Standard Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     Browser (Client)                         │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐        │
│  │ Sidebar │  │ Content │  │ Player  │  │ Search  │        │
│  │  Nav    │  │  Area   │  │  Bar    │  │  Modal  │        │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘        │
│       │            │            │            │              │
│       └────────────┴────────────┴────────────┘              │
│                         │ fetch() API calls                  │
├─────────────────────────┼───────────────────────────────────┤
│                     Vercel Edge                              │
├─────────────────────────┼───────────────────────────────────┤
│                  api/index.go                                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                   │
│  │  Router  │→ │ Handlers │→ │ Services │                   │
│  └──────────┘  └──────────┘  └────┬─────┘                   │
│                                    │                         │
│  ┌─────────────────────────────────┴──────────────────────┐  │
│  │                   In-Memory Store                       │  │
│  │  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐       │  │
│  │  │Artists │  │Albums  │  │Tracks  │  │Playlists│       │  │
│  │  └────────┘  └────────┘  └────────┘  └────────┘       │  │
│  └────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|------------------------|
| Router | URL path matching, method dispatch | http.ServeMux or manual path parsing |
| Handlers | HTTP request/response, input validation | Handler functions per resource |
| Services | Business logic, data operations | Service structs with store reference |
| Store | Data persistence, CRUD operations | In-memory maps with sync.Mutex |
| Frontend | UI rendering, user interaction | HTML/CSS/JS served by Go handler |

## Recommended Project Structure

```
ax-test-music2/
├── api/
│   └── index.go           # Vercel entry point — routes to pkg/
├── pkg/
│   ├── models/
│   │   └── models.go       # Data types: Artist, Album, Track, Playlist
│   ├── store/
│   │   ├── store.go        # In-memory store with CRUD operations
│   │   └── seed.go         # Sample data: 10 artists, 20 albums, 80 tracks, 3 playlists
│   ├── handlers/
│   │   ├── artists.go      # Artist endpoints
│   │   ├── albums.go       # Album endpoints
│   │   ├── tracks.go       # Track endpoints
│   │   ├── playlists.go    # Playlist endpoints
│   │   ├── library.go      # Liked songs, recently played
│   │   ├── search.go       # Fuzzy search endpoint
│   │   ├── browse.go       # Genre, new releases, top tracks
│   │   ├── queue.go        # Queue/playback state
│   │   ├── stats.go        # Listening statistics
│   │   └── pages.go        # HTML page serving
│   └── router/
│       └── router.go       # URL routing and middleware
├── static/
│   ├── css/
│   │   └── style.css       # Dark Spotify theme
│   ├── js/
│   │   └── app.js          # Client-side interactivity
│   └── images/             # Cover art placeholders
├── templates/
│   ├── layout.html         # Base layout (sidebar, player bar)
│   ├── home.html           # Browse/discover page
│   ├── album.html          # Album detail view
│   ├── artist.html         # Artist detail page
│   ├── playlist.html       # Playlist view
│   ├── search.html         # Search results
│   ├── library.html        # Liked songs / recently played
│   └── stats.html          # Listening statistics
├── go.mod                  # Go module definition
├── go.sum                  # (empty — no external deps)
├── vercel.json             # Vercel deployment config
└── test/
    ├── integration/        # Integration tests
    └── scenarios/          # Scenario tests
```

### Structure Rationale

- **api/index.go:** Vercel entry point — must be at api/ for @vercel/go runtime
- **pkg/:** Shared packages accessible to Vercel build (NOT internal/)
- **pkg/models/:** Separate data types from logic — clean imports
- **pkg/store/:** Centralized data access — all state in one place
- **pkg/handlers/:** One file per resource — easy to find, manageable size
- **pkg/router/:** Centralized routing — single place to see all endpoints
- **static/:** Embedded via go:embed or served as Vercel static files
- **templates/:** Go html/template files for server-rendered pages

## Architectural Patterns

### Pattern 1: Handler-Service-Store

**What:** Three-layer architecture separating HTTP concerns, business logic, and data access
**When to use:** Any Go web app with structured data
**Trade-offs:** Clean separation but can feel over-engineered for small apps

**Example:**
```go
// Handler: HTTP concern
func (h *Handler) GetAlbum(w http.ResponseWriter, r *http.Request) {
    id := extractID(r)
    album, err := h.store.GetAlbum(id)
    if err != nil {
        http.Error(w, "Not found", 404)
        return
    }
    json.NewEncoder(w).Encode(album)
}
```

### Pattern 2: Embedded Static Files

**What:** Using go:embed to bundle static assets into the Go binary
**When to use:** When deploying to Vercel serverless (no filesystem access at runtime)
**Trade-offs:** Binary size increases but deployment is simpler

**Example:**
```go
//go:embed static/*
var staticFiles embed.FS

//go:embed templates/*
var templateFiles embed.FS
```

### Pattern 3: SPA-like Navigation with Fetch

**What:** Client-side JS fetches JSON APIs and updates DOM without full page reloads
**When to use:** When smooth transitions and interactive UI are required
**Trade-offs:** More JS complexity but better UX, no page flash

## Data Flow

### Request Flow

```
[User Click/Search]
    ↓
[JavaScript fetch()] → [api/index.go] → [Router] → [Handler] → [Store]
    ↓                                                               ↓
[DOM Update] ← [JSON Response] ← [Handler] ← [Data]
```

### Playback State Flow

```
[User clicks Play]
    ↓
[JS: POST /api/queue/play] → [Queue Handler] → [Store: set now_playing]
    ↓
[JS: Update player bar UI]
    ↓
[JS: Start progress timer (simulated)]
    ↓
[JS: On track end → POST /api/queue/next] → [Queue Handler] → [Store: advance queue]
```

### Key Data Flows

1. **Browse → Play flow:** User browses albums → clicks track → track added to queue → player bar updates → progress simulated
2. **Search flow:** User types query → JS debounces → GET /api/search?q=... → results update DOM
3. **Playlist management:** User creates playlist → adds tracks via drag/button → reorders via drag → changes persisted in store

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|--------------------------|
| Demo/small | In-memory store, Vercel serverless — current design |
| Production | Add database (PostgreSQL), persistent sessions |
| Multi-user | Add authentication, per-user data isolation |

### Scaling Priorities

1. **First bottleneck:** Vercel cold starts reset in-memory data — add database if persistence needed
2. **Second bottleneck:** Single serverless function — add API route splitting if needed

## Anti-Patterns

### Anti-Pattern 1: internal/ Package on Vercel

**What people do:** Use Go `internal/` package convention
**Why it's wrong:** Vercel's build system cannot import from internal/ packages
**Do this instead:** Use `pkg/` for all shared packages

### Anti-Pattern 2: Separate Frontend Build Step

**What people do:** Set up webpack/vite for frontend
**Why it's wrong:** Unnecessary complexity for server-rendered Go app
**Do this instead:** Serve static CSS/JS directly, use go:embed

### Anti-Pattern 3: Global Mutable State Without Locks

**What people do:** Use package-level maps without sync.Mutex
**Why it's wrong:** Race conditions under concurrent requests
**Do this instead:** Wrap store operations with sync.RWMutex

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| Vercel | @vercel/go runtime | api/index.go is entry point, vercel.json configures routing |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| Frontend ↔ Backend | JSON REST API | fetch() calls from JS to /api/* endpoints |
| Handler ↔ Store | Direct Go function calls | In-process, no network hop |
| Router ↔ Handlers | http.Handler interface | Standard Go pattern |

## Sources

- Vercel @vercel/go runtime documentation
- Go stdlib net/http best practices
- Go project layout conventions

---
*Architecture research for: Music Playlist Manager*
*Researched: 2026-03-10*
