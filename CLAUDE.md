# Project rules — LinkedIn Profile API

Spec lives in `challenge-plan.md`. Read it before making design decisions.
These rules are non-negotiable and override any default behavior.

## Hard rules

1. **Language: Go.** Idiomatic Go, standard library first. `net/http`, `encoding/json`,
   `log/slog`, `context`. Add a third-party dependency only when the stdlib genuinely
   can't do the job, and say why in the commit.
2. **NEVER commit secrets.** `.env` is gitignored and stays that way. Credentials
   (`LI_AT`, `JSESSIONID`, ...) are read from environment variables only — never
   hardcoded, never in fixtures, never in tests, never in comments or examples.
   `.env.example` documents variable *names* with placeholder values only.
3. **No browser automation.** No `chromedp`, `rod`, `playwright`, `selenium`, headless
   Chrome, or any browser dependency in `go.mod`. The request path is direct HTTP to
   LinkedIn's Voyager API. Cookies are obtained once, manually, by a human and injected
   as env vars — the browser is never part of the running service.
4. **All LinkedIn parsing must be unit-tested against `testdata/` fixtures, offline.**
   No test may make a network call. Parser tests are table-driven and read saved
   Voyager JSON from `testdata/`. `go test ./...` must pass with no network.
5. **Every LinkedIn failure maps to a typed error → clean HTTP status.** Typed errors
   live in `internal/linkedin/errors.go`; the HTTP layer translates them and nothing
   else. No raw upstream error text or `500` leaking through for a known condition.

## Error taxonomy (authoritative)

| Situation | Status | Code |
|---|---|---|
| Bad/missing `url` param | 400 | `INVALID_INPUT` |
| Profile not found / private | 404 | `PROFILE_UNAVAILABLE` |
| LinkedIn rate limited (`429`/`999`) | 429 | `UPSTREAM_RATE_LIMITED` |
| `li_at` expired / challenge redirect | 502 | `SESSION_EXPIRED` |
| Anything else | 500 | `INTERNAL` |

Error body shape:
```json
{ "error": { "code": "SESSION_EXPIRED", "message": "Upstream session needs refresh" } }
```

## Additional standards

- **Graceful degradation:** missing profile data → `null` or `[]`. A private or partial
  profile returns partial JSON, never a panic and never a `500`.
- **Response schema:** snake_case, stable field names, a `meta` block describing how and
  when the data was fetched. Documented in the README.
- **Fixtures:** keep `testdata/` JSON small and redacted — no real third-party personal
  data. Use a throwaway profile as the source.
- **Layout:** follow the tree in `challenge-plan.md` §3 (`cmd/server`, `internal/config`,
  `internal/linkedin`, `internal/httpapi`, `internal/model`).
- **Timeouts and retries:** every outbound call takes a `context.Context` with a deadline
  (~20s end to end); 1–2 retries with backoff on transient failures only.
- **Logging:** `log/slog`, structured, with a request ID. Never log cookie values,
  `Authorization`/`Cookie` headers, or full upstream response bodies.

## Workflow

- Work in vertical slices; run `go test ./...` and `go vet ./...` before declaring done.
- Don't add application code beyond what was asked for in the current slice.
