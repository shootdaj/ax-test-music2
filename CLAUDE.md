# Music Playlist Manager

Go web app with Spotify-inspired dark theme, deployed on Vercel.

## Stack
- Go 1.22+ stdlib (net/http)
- Vercel @vercel/go runtime
- Vanilla HTML/CSS/JS frontend
- In-memory data store

## Key Conventions
- Use `pkg/` for all shared packages (NOT `internal/`)
- Entry point: `api/index.go`
- Static files embedded via `go:embed`
- No external Go dependencies — stdlib only

# Testing Requirements (AX)

Every feature implementation MUST include tests at all three tiers:

## Test Tiers
1. **Unit tests** — Test individual functions/methods in isolation. Mock external dependencies.
2. **Integration tests** — Test component interactions with real services via docker-compose.test.yml.
3. **Scenario tests** — Test full user workflows end-to-end.

## Test Naming
Use semantic names: `Test<Component>_<Behavior>[_<Condition>]`
- Good: `TestAuthService_LoginWithValidCredentials`, `TestFullCheckoutFlow`
- Bad: `TestShouldWork`, `Test1`, `TestGivenUserWhenLoginThenSuccess`

## Reference
- See `TEST_GUIDE.md` for requirement-to-test mapping
- See `.claude/ax/references/testing-pyramid.md` for full methodology
- Every requirement in ROADMAP.md must map to at least one scenario test
