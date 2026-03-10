# Pitfalls Research

**Domain:** Music Playlist Manager (Go + Vercel)
**Researched:** 2026-03-10
**Confidence:** HIGH

## Critical Pitfalls

### Pitfall 1: Using internal/ Package on Vercel

**What goes wrong:**
Vercel's Go build system cannot access `internal/` packages. Build fails with import errors.

**Why it happens:**
Go's `internal/` convention is idiomatic for Go projects, so developers default to it.

**How to avoid:**
Use `pkg/` for all shared packages. Vercel can import from `pkg/` without issues.

**Warning signs:**
Build fails on Vercel but works locally.

**Phase to address:**
Phase 1 (project setup) — establish package layout from the start.

---

### Pitfall 2: Vercel Cold Start Data Loss

**What goes wrong:**
In-memory data store resets on every Vercel cold start. Users lose all modifications.

**Why it happens:**
Vercel serverless functions are stateless — each invocation may be a fresh instance.

**How to avoid:**
Accept this limitation for demo purposes. Seed data in init() so the app always starts with a good baseline. Document that changes are ephemeral.

**Warning signs:**
User-created playlists disappear after a few minutes of inactivity.

**Phase to address:**
Phase 1 — design seed data to be comprehensive enough that cold starts feel natural.

---

### Pitfall 3: Missing CORS / Content-Type Headers

**What goes wrong:**
Frontend fetch() calls fail or return HTML instead of JSON. Browser console shows CORS errors.

**Why it happens:**
Go's net/http doesn't set CORS headers by default. Handlers forget to set Content-Type.

**How to avoid:**
Add CORS middleware. Set `Content-Type: application/json` on all API responses.

**Warning signs:**
Blank pages, console errors, "unexpected token <" JSON parse errors.

**Phase to address:**
Phase 1 — set up middleware from the start.

---

### Pitfall 4: Broken Routing on Vercel

**What goes wrong:**
Routes like /api/albums/123 return 404 because Vercel doesn't know about dynamic Go routes.

**Why it happens:**
Vercel routing needs explicit configuration in vercel.json to forward all paths to the Go handler.

**How to avoid:**
Configure vercel.json with catch-all routes that forward everything to api/index.go. Handle path parsing in Go.

**Warning signs:**
Direct URL access returns 404, but navigation within the app works.

**Phase to address:**
Phase 1 — correct vercel.json from the start.

---

### Pitfall 5: Static Files Not Serving on Vercel

**What goes wrong:**
CSS, JS, images return 404 in production but work locally.

**Why it happens:**
Vercel serverless doesn't have filesystem access to the static/ directory. Files need to be embedded or served differently.

**How to avoid:**
Use `go:embed` to embed static files into the binary, or configure Vercel to serve static files separately.

**Warning signs:**
Unstyled page in production, broken images, JS errors.

**Phase to address:**
Phase 1 — choose embedding strategy early.

---

### Pitfall 6: Player State Not Persisting Across Page Navigation

**What goes wrong:**
Navigating to a new page resets the player bar — current track stops, progress resets.

**Why it happens:**
Full page reloads destroy JavaScript state including playback state.

**How to avoid:**
Use SPA-like navigation with fetch() and DOM manipulation. The player bar lives in a persistent layout that never reloads.

**Warning signs:**
Music stops when clicking any link.

**Phase to address:**
Phase 3/4 (Frontend) — design navigation as DOM updates, not page reloads.

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| In-memory store | No DB setup, fast dev | Data loss on restart | Demo apps, MVPs |
| No authentication | Simpler code | Can't support multi-user | Single-user demo |
| Simulated playback | No audio file management | Not a real music player | Demo/portfolio |
| Inline CSS | Quick styling | Hard to maintain | Never — use separate CSS file |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Linear search over all tracks | Slow search response | Index by first letter or use a simple trie | 1000+ tracks |
| Re-rendering entire page on each navigation | Flickering, slow transitions | SPA-style DOM updates | Any scale — UX issue |
| Large embedded static files | Slow cold starts | Minimize CSS/JS, compress images | When binary > 50MB |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| No input validation on API | Potential injection via track names | Sanitize all string inputs |
| No rate limiting | DoS via rapid API calls | Not critical for demo, but good practice |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| No loading states | UI feels broken during API calls | Show skeleton/spinner during fetch |
| Player bar overlapping content | Bottom content hidden | Add padding-bottom equal to player height |
| Tiny click targets on mobile | Can't tap tracks/buttons | Min 44px touch targets |
| No empty states | Blank screens confuse users | Show helpful messages ("No tracks liked yet") |
| Search with no debounce | Laggy, too many API calls | Debounce 300ms before fetching |

## "Looks Done But Isn't" Checklist

- [ ] **Player bar:** Often missing volume persistence — verify volume survives navigation
- [ ] **Search:** Often missing "no results" state — verify empty results show message
- [ ] **Playlists:** Often missing empty playlist state — verify new playlist shows helpful UI
- [ ] **Album view:** Often missing track number display — verify tracks show # column
- [ ] **Responsive:** Often missing sidebar collapse — verify sidebar becomes hamburger on mobile
- [ ] **Dark theme:** Often missing scrollbar styling — verify scrollbars match dark theme

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| internal/ → pkg/ | LOW | Rename directory, update all imports |
| Missing CORS | LOW | Add middleware function, apply to all routes |
| Full page reloads | HIGH | Refactor to SPA-style navigation, significant JS changes |
| Broken Vercel routing | LOW | Fix vercel.json, redeploy |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| internal/ package | Phase 1 | Verify all packages under pkg/ |
| Cold start data loss | Phase 1 | Verify seed data loads on init() |
| Missing CORS | Phase 1 | Test API calls from browser |
| Broken Vercel routing | Phase 1 | Deploy and test all routes |
| Static files not serving | Phase 2 | Verify CSS/JS load in production |
| Player state lost | Phase 3-4 | Navigate between pages, verify player persists |

## Sources

- Vercel Go deployment troubleshooting
- Go web application best practices
- Spotify Web Player UX patterns

---
*Pitfalls research for: Music Playlist Manager*
*Researched: 2026-03-10*
