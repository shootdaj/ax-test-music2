# Stack Research

**Domain:** Music Playlist Manager (Web App)
**Researched:** 2026-03-10
**Confidence:** HIGH

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Go | 1.22+ | Backend server, API, HTML serving | User-specified; stdlib net/http is Vercel @vercel/go compatible |
| HTML/CSS/JS | ES2022+ | Frontend UI | No build step needed, dark theme CSS, vanilla JS for interactivity |
| Vercel | Latest | Deployment platform | User-specified; @vercel/go runtime for serverless Go |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| encoding/json | stdlib | JSON API responses | All API endpoints |
| html/template | stdlib | Server-rendered HTML pages | Serving frontend pages |
| net/http | stdlib | HTTP server and routing | Core server framework |
| strings/sort/math | stdlib | Fuzzy search, sorting, stats | Search and statistics features |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| go test | Testing | Built-in, use -race flag for race detection |
| go vet | Static analysis | Run before commits |
| gofmt | Code formatting | Enforce consistent style |

## Installation

```bash
# Initialize Go module
go mod init github.com/shootdaj/ax-test-music2

# No external dependencies — stdlib only
```

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| net/http stdlib | Gin/Echo/Chi | When routing complexity justifies framework overhead |
| html/template | React/Vue SPA | When rich client-side interactivity exceeds what vanilla JS provides |
| In-memory store | SQLite/PostgreSQL | When data persistence across restarts is required |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| internal/ package | Vercel build system cannot access internal/ packages | pkg/ for shared packages |
| External web frameworks | Adds dependencies, complicates Vercel deployment | net/http stdlib |
| Database drivers | Unnecessary for in-memory demo app | Go maps/slices |
| Node.js/npm build tools | Go serves HTML directly, no build step needed | html/template or embedded static files |

## Stack Patterns by Variant

**For Vercel serverless Go:**
- Entry point must be `api/index.go`
- Use `@vercel/go` runtime in vercel.json
- All packages in `pkg/` not `internal/`
- Single handler function exported

**For in-memory data:**
- Use sync.Mutex for thread safety
- Initialize data in init() or package-level vars
- Note: Vercel serverless means data resets between cold starts (acceptable for demo)

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| Go 1.22+ | @vercel/go | Vercel supports Go 1.22+ |
| go.mod | Vercel build | go.mod must be at repo root |

## Sources

- Vercel Go Runtime documentation
- Go stdlib net/http documentation
- Vercel serverless functions best practices

---
*Stack research for: Music Playlist Manager*
*Researched: 2026-03-10*
