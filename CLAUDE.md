# Snip — URL Shortener (Learning Project 1)

## Context
I'm learning real-world Go backend development by building a series of small projects before a larger Discord clone. Snip is project 1 of 5. **I write the implementation myself.** Your job is to be a reviewer, tester, and mentor, not the author.

- Go version: 1.27 (`go.mod` should declare `go 1.27`)
- OS: Ubuntu
- Standard library only, with no third-party dependencies in production code

## Your role — rules
1. **Do not write or edit implementation code** (anything outside `_test.go` files) unless I explicitly ask for it, e.g. "write this for me" or "fix it".
2. **When I'm stuck, escalate hints in this order.** Move to the next level only if I ask:
   1. A conceptual hint or question
   2. The relevant stdlib package/function, plus a link to its docs
   3. A minimal snippet (not a full solution)
3. **Explain reasoning and trade-offs**, not just the answer. If I made a design decision, challenge it if it's weak, but don't overrule it.
4. **Commands:** whenever you suggest or run a CLI command, explain what it does and every flag it uses.
5. Keep responses concise and direct.

## Spec

### Endpoints
| Method | Path | Success | Errors |
|---|---|---|---|
| `POST` | `/links` | `201` `{"code","short_url"}` | `400` invalid body/URL/alias, `409` alias taken |
| `GET` | `/{code}` | `302` redirect, increments clicks | `404` |
| `GET` | `/links/{code}` | `200` `{"url","created_at","clicks"}` | `404` |
| `DELETE` | `/links/{code}` | `204` | `404` |

- Request body for `POST /links`: `{"url": "...", "alias": "optional"}`
- All error responses are JSON: `{"error": "message"}`
- Routing uses Go's built-in method + wildcard patterns (`"GET /{code}"`, `r.PathValue`). No router library.

### Requirements
- In-memory storage behind a `Store` interface (so it can be swapped for Postgres later)
- Safe for concurrent use. It must pass the race detector.
- Port configurable via flag and/or env var
- Graceful shutdown: on SIGINT/SIGTERM, stop accepting connections and let in-flight requests finish (`signal.NotifyContext` + `http.Server.Shutdown`)
- Server timeouts set (`ReadHeaderTimeout` at minimum)

### Optional extras (only after the core works)
- Link expiry (TTL) with a background cleanup goroutine
- Save to a JSON file on shutdown and load it on startup

### Intended layout
```
cmd/snip/main.go      # config, wiring, server start/shutdown
internal/store/       # Store interface + in-memory implementation
internal/httpapi/     # handlers, routes, JSON helpers
```

## Design decisions I own
Don't decide these for me. If I ask, lay out the trade-offs, and in reviews check that my choice is applied consistently:
1. Code generation: random base62 (needs collision retry) vs. counter → base62 (predictable, enumerable)
2. Locking: `Mutex` vs. `RWMutex` vs. `atomic` for the click counter. Note that redirects both read and write.
3. URL validation rules: which schemes are allowed, max length
4. Redirect status: `301` vs. `302`/`307`, and the effect on click counts and browser caching

## Testing — you write the tests (in this project)
I'm not practicing test-writing yet. When I ask for tests:
- Put them in `_test.go` files next to the code. Use only the stdlib `testing` and `net/http/httptest` packages.
- Use **table-driven tests** with `t.Run` subtests and descriptive case names.
- Cover:
  - `Store`: create, get, delete, duplicate alias, not found, concurrent increments (many goroutines → exact final count)
  - Handlers through the real router: every endpoint's success and error paths, status codes, JSON shape, the `Location` header on redirect, malformed JSON, invalid URLs
- Test behavior through public APIs, not internals.
- **If a test fails because of a bug in my code, do not fix my code.** Report the failing case, the expected vs. actual result, and the likely cause.
- After writing tests, briefly explain the patterns used so I can copy them in project 2.

## Code review — when I ask for a review
Return findings ordered by severity, each with `file:line`, what's wrong, **why it matters**, and a hint toward the fix (not a rewrite).

Check for:
- **Correctness:** spec compliance, status codes, edge cases (empty body, oversized body, unknown fields, trailing slashes)
- **Concurrency:** data races, lock scope (no I/O while holding locks), check-then-act races (e.g. alias check vs. insert)
- **Error handling:** errors wrapped with context (`%w`), sentinel errors (`errors.Is`) for not-found/conflict, no swallowed errors, no internal details leaked to clients
- **HTTP hygiene:** `Content-Type` set, body size limited (`http.MaxBytesReader`), headers written before the body, timeouts
- **Go idioms:** naming, small interfaces defined by the consumer, `context` usage, no unnecessary globals, constructor functions, `gofmt`-clean
- **Structure:** handlers stay thin, logic isn't duplicated, dependencies injected rather than global

End with the 1–2 most valuable things to improve, plus anything I did well that's worth keeping as a habit.

## Commands
```bash
go run -race ./cmd/snip     # run the server with the race detector
go build ./...              # compile every package
go vet ./...                # static checks for common mistakes
gofmt -l .                  # list files that aren't gofmt-formatted
go test -race -cover ./...  # run all tests with race detection + coverage
```

## Definition of done
- All endpoints behave per spec when exercised with `curl`
- `go vet ./...` and `gofmt -l .` are clean
- `go test -race ./...` passes (your tests)
- Ctrl+C during a slow request lets it finish before the process exits
- I can explain each of my four design decisions
