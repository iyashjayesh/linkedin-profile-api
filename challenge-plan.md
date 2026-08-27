# LinkedIn Profile API — Build Plan (Tross Hiring Challenge)

**Deadline:** 31 August (you have ~4 days from 27 Aug)
**Stack:** Go (recommended) + a small Docker deploy
**Goal:** A hosted HTTPS API that takes a LinkedIn profile URL and returns structured JSON — built by *directly hitting LinkedIn's internal endpoints, no browser* (per their clarification email).

---

## 0. What they're actually asking for (decoded)

The PDF + the follow-up email together mean:

- Input: a LinkedIn profile URL (e.g. `https://www.linkedin.com/in/some-person/`).
- Output: JSON with name, headline, location, about, experience, education, skills, certifications, languages, profile images — "when available."
- **Purely reverse-engineered.** No Selenium, no Playwright, no headless Chrome. You call LinkedIn's private HTTP API directly and parse the JSON it returns. This is the single most important constraint — it's what the email exists to enforce.
- Deployed publicly over HTTPS.
- Public GitHub repo + README (setup, API docs, your approach, known limitations).
- Secrets out of the repo.

The example they gave (PhantomBuster) is a browser-automation product — they're telling you the *outcome* they want, not the method. The method they want is the opposite of PhantomBuster.

---

## 1. How LinkedIn's private API actually works ("Voyager")

LinkedIn's web/mobile apps load all their data from an internal API called **Voyager**, at:

```
https://www.linkedin.com/voyager/api/...
```

It's undocumented and returns JSON. You authenticate as a logged-in user using cookies, and you send a specific set of headers to look like the real web client.

### Authentication — the exact recipe

You need three things from a logged-in session:

| Item | What it is | Where it goes |
|---|---|---|
| `li_at` cookie | The session token | `Cookie` header |
| `JSESSIONID` cookie | Looks like `ajax:1234567890` | `Cookie` header |
| `csrf-token` header | = the `JSESSIONID` value **with surrounding double-quotes stripped** | request header |

Plus these headers to look like the web client:

```
csrf-token: ajax:1234567890
x-restli-protocol-version: 2.0.0
accept: application/vnd.linkedin.normalized+json+2.1
x-li-lang: en_US
user-agent: <a normal recent Chrome UA string>
```

The `accept: application/vnd.linkedin.normalized+json+2.1` header is the pro move — it makes LinkedIn return a **normalized** JSON structure that's far easier to parse than the raw form.

### Auth strategy — pick cookie injection, not programmatic login

Two ways to get authenticated:

1. **POST username/password** to `linkedin.com/uas/authenticate`. Fragile — triggers CAPTCHA / "Challenge" flows constantly, especially from a datacenter IP. Avoid.
2. **Cookie injection (recommended).** Log into your throwaway account *once* in a browser, copy the `li_at` and `JSESSIONID` cookie values, and feed them to your Go service as **environment variables / secrets**. Your running service then makes pure HTTP calls — no browser involved. This fully satisfies "does not use a browser": the browser is only a one-time manual bootstrap by you, the developer, not part of the request path.

> This is the honest, defensible reading of the constraint, and you should say exactly this in your README.

### The response shape (important gotcha)

Voyager does **not** return a clean nested profile object. It returns a flat `included` array containing every entity (the profile, each position, each school, each skill) all at the same level, linked by URNs (`urn:li:fs_...`). Your job is to walk that array, group entities by type, and reassemble them into *your* clean schema. This normalization logic is the real engineering meat of the challenge — do it well.

### Key endpoints

- Legacy, still often works: `GET /voyager/api/identity/profiles/{publicId}/profileView`
- Newer "dash" + GraphQL: `GET /voyager/api/graphql?queryId=...&variables=...` (LinkedIn has been migrating here; query IDs rotate).
- Contact info: `GET /voyager/api/identity/profiles/{publicId}/profileContactInfo`
- Skills: `GET /voyager/api/identity/profiles/{publicId}/skills`

**Strategy:** target the legacy `profileView` endpoint first (simplest, returns most of what you need in one call), and add the GraphQL path as a fallback. Discover the *current* live endpoints yourself (next section) rather than trusting any single blog — they change.

### Profile images

Profile photo URLs point at LinkedIn's public CDN and are fetchable **without auth**. So your JSON can just include the image URLs directly; no special handling needed.

---

## 2. How to discover the live endpoints (do this first, Day 1)

Don't guess endpoints from blogs — verify what's live *today*:

1. Log into your throwaway account in Chrome.
2. Open DevTools → Network → filter **Fetch/XHR**.
3. Load a profile page.
4. Watch for requests to `/voyager/api/...`. Click one, copy as cURL.
5. In the copied cURL you'll see the exact URL, headers, and cookies the real client uses. That is your ground truth.
6. Replay that cURL in your terminal, then strip it down header-by-header until you find the *minimum* set that still returns 200. Those are the headers your Go client must send.

There's a maintained Go reference package (`github.com/masa-finance/linkedin-scraper`) that hits Voyager — read it for structure and header handling, but write your own so you understand every line (they may ask).

---

## 3. Architecture

Keep it small and clean. One binary, one endpoint.

```
        HTTPS
client  ─────►  Go API  ─────►  LinkedIn Voyager
                  │  (li_at + JSESSIONID from env)
                  │
                  ├─ resolve URL → publicId / vanity name
                  ├─ call Voyager (with retries + timeout)
                  ├─ normalize `included[]` → clean structs
                  └─ return your JSON schema
```

### Your API surface

```
GET  /health                      → 200 {"status":"ok"}
GET  /api/v1/profile?url=<url>     → 200 profile JSON | 4xx/5xx error JSON
```

(A `GET` with a query param is fine and easy to demo. A `POST /api/v1/profile` with a JSON body `{"url": "..."}` is slightly cleaner — pick one, document it.)

### Suggested Go project layout

```
linkedin-profile-api/
├── cmd/server/main.go            # wiring, config, http server
├── internal/
│   ├── config/config.go          # env loading, validation
│   ├── linkedin/
│   │   ├── client.go             # HTTP client, headers, auth
│   │   ├── endpoints.go          # URL builders
│   │   ├── parse.go              # included[] → domain structs (the hard part)
│   │   └── errors.go             # typed errors: expired session, rate limited, not found
│   ├── httpapi/
│   │   ├── handler.go            # /api/v1/profile, /health
│   │   ├── middleware.go         # logging, request id, simple rate limit
│   │   └── response.go           # JSON envelope + error mapping
│   └── model/profile.go          # your public response schema
├── Dockerfile
├── .env.example                  # documents required vars, NO real values
├── .gitignore                    # MUST include .env
├── README.md
└── go.mod
```

Libraries: standard `net/http` is enough. Add `chi` or `gin` only if you want cleaner routing. Use `log/slog` for structured logs.

---

## 4. Your response schema (design it well — this is graded)

They said "the response schema is yours to design," so a thoughtful, consistent schema is easy points. Suggested shape:

```json
{
  "meta": {
    "profile_url": "https://www.linkedin.com/in/janedoe/",
    "public_id": "janedoe",
    "fetched_at": "2026-08-30T12:00:00Z",
    "source": "voyager-profileView"
  },
  "profile": {
    "first_name": "Jane",
    "last_name": "Doe",
    "headline": "Senior Engineer at Acme",
    "location": "San Francisco Bay Area",
    "about": "…",
    "images": {
      "avatar": "https://media.licdn.com/…",
      "banner": "https://media.licdn.com/…"
    },
    "experience": [
      { "title": "Senior Engineer", "company": "Acme", "location": "…",
        "start": "2022-01", "end": null, "description": "…" }
    ],
    "education": [
      { "school": "…", "degree": "…", "field": "…", "start": "2014", "end": "2018" }
    ],
    "skills": ["Go", "Distributed Systems"],
    "certifications": [ { "name": "…", "authority": "…", "issued": "2023-05" } ],
    "languages": [ { "name": "English", "proficiency": "Native" } ]
  }
}
```

Design principles that read as "senior":
- Every field degrades gracefully: missing data → `null` or `[]`, never a crash.
- `meta` block tells the caller how/when the data was obtained.
- Dates normalized to a consistent format.
- Stable field names (snake_case), documented in the README.

---

## 5. Error handling (a top differentiator)

LinkedIn will throw you: expired sessions, `999`/`429` rate limits, "Challenge" redirects, and profiles that are private or don't exist. Map each to a clean HTTP status + JSON error. This is where most candidates are sloppy and you can shine.

```json
{ "error": { "code": "SESSION_EXPIRED", "message": "Upstream session needs refresh" } }
```

| Situation | Your status | Error code |
|---|---|---|
| Bad/missing `url` param | 400 | `INVALID_INPUT` |
| Profile not found / private | 404 | `PROFILE_UNAVAILABLE` |
| LinkedIn rate limited you | 429 | `UPSTREAM_RATE_LIMITED` |
| `li_at` expired / challenge | 502 | `SESSION_EXPIRED` |
| Anything else | 500 | `INTERNAL` |

Add: request timeout (~20s), 1–2 retries with backoff on transient errors, and a tiny per-IP rate limiter so a demo reviewer can't accidentally hammer LinkedIn through your box.

---

## 6. Deployment (public HTTPS)

Fastest paths to a public HTTPS URL with secret env vars:

- **Fly.io** — `fly launch`, set secrets with `fly secrets set LI_AT=... JSESSIONID=...`, HTTPS is automatic. Great fit for a single Go binary.
- **Render** — connect the GitHub repo, add env vars in dashboard, HTTPS automatic.
- **Railway** — similar, very fast.

All three give you TLS for free and keep secrets off the repo. Ship a multi-stage `Dockerfile` (build static binary → `scratch`/`distroless` final image) — a ~15MB image also reads as competent.

**Watch out:** datacenter IPs get challenged/blocked by LinkedIn faster than residential ones. If your deployed box keeps getting `999`s, note it as a known limitation (and mention that production systems route through residential proxies — showing you understand the real-world constraint even if you don't implement it for a challenge).

---

## 7. Day-by-day plan (27 → 31 Aug)

**Day 1 (27th) — Recon + spike.** Make a throwaway LinkedIn account. Do the DevTools discovery (§2). Get a single successful `curl` against `profileView` returning JSON. Save a couple of raw JSON samples to a `testdata/` folder — you'll parse against these offline so you're not hammering LinkedIn while coding.

**Day 2 (28th) — Core client + parser.** Build `internal/linkedin` client with the header/auth recipe. Write the `included[]` normalizer against your saved `testdata/` samples (unit-test it — this is your strongest test surface and needs no network). Get clean structs out.

**Day 3 (29th) — HTTP API + errors.** Wrap it in the HTTP handler, add the error taxonomy (§5), URL→publicId parsing, timeouts, retries, health check, basic rate limit. End-to-end works locally.

**Day 4 (30th) — Deploy + README.** Dockerize, deploy to Fly/Render, set secrets, verify the public HTTPS URL end-to-end. Write the README (§9). Record a 30-sec demo cURL in the README.

**Day 5 (31st) — Buffer + submit.** Re-test the live URL (sessions expire — refresh the cookie if needed), polish, submit the repo + URL via the Tally form. Don't leave the cookie-refresh for the last hour.

---

## 8. Building it with Claude Code

You have Claude Code — this project is a great fit for it. Workflow that works well:

1. **Start in an empty repo.** Open Claude Code in the project dir.
2. **Give it this plan as context.** Drop this file in the repo (e.g. `docs/PLAN.md`) and tell Claude Code to read it first. It'll use it as the spec.
3. **Create a `CLAUDE.md`** at the repo root with the non-negotiables so every session respects them:
   ```
   # Project rules
   - Language: Go. Idiomatic, standard library first.
   - NEVER commit secrets. .env is gitignored. Secrets come from env vars only.
   - No browser automation (no chromedp/rod/playwright). Direct HTTP to Voyager only.
   - All LinkedIn parsing must be unit-tested against testdata/ fixtures (offline).
   - Every LinkedIn failure maps to a typed error → clean HTTP status.
   ```
4. **Work in vertical slices, not one giant prompt.** Good task order:
   - "Scaffold the layout in §3 with a /health endpoint and config loading from env."
   - "Here's a real Voyager JSON sample in testdata/profile.json. Write the parser that turns its `included` array into the model in §4, with table-driven tests."
   - "Add the LinkedIn client with the exact auth headers from docs/PLAN.md §1."
   - "Wire the /api/v1/profile handler with the error taxonomy in §5."
   - "Write the Dockerfile (multi-stage, distroless) and a Fly.io config."
   - "Draft the README per §9."
5. **Let it run the tests.** Claude Code can `go test ./...` and fix its own failures — lean on that loop for the parser especially.
6. **You handle the two things it can't:** the manual DevTools cookie/endpoint discovery, and pasting real cookies into the deploy platform's secret store. Never paste real `li_at` values into files Claude commits.

Tip: keep the raw JSON fixtures small and redact any real personal data before committing them (or use your own throwaway profile as the fixture).

---

## 9. README structure (they grade this directly)

The PDF explicitly asks for setup, API docs, approach, and known limitations. Structure:

1. **What it does** — one paragraph + a sample request/response.
2. **Quickstart** — `docker run` / local run, required env vars (point at `.env.example`).
3. **API reference** — endpoint, params, full response schema, every error code from §5.
4. **Approach** — how Voyager works, why cookie injection over browser automation, how you normalize the `included[]` array. This section is where you prove you understood the problem.
5. **Known limitations** — session expiry, rate limits / `999`s from datacenter IPs, private/incomplete profiles, endpoint drift, and the ToS reality. Being upfront here is a strength, not a weakness.
6. **Security** — secrets never in repo, throwaway account used, `.gitignore` includes `.env`.

---

## 10. What will actually make you stand out

- **Nailing the constraint:** pure HTTP, zero browser. Say it explicitly and show it in the code (no browser deps in `go.mod`).
- **The `normalized+json` accept header** + clean `included[]` reassembly — shows you reverse-engineered deeply, not just copied a blog.
- **Graceful degradation:** private/partial profiles return partial JSON, never a 500.
- **A real error taxonomy** mapped to correct HTTP codes.
- **Honest, specific "known limitations"** — engineering maturity.
- **Small, clean, tested Go** with a tiny Docker image and a working public URL on submission day.
- **Secrets hygiene** visibly correct.

## 11. Traps to avoid

- Using your real LinkedIn account. Don't. Ban risk is real (3–7 days).
- Committing a `.env` with a real `li_at`. Add `.gitignore` *first commit*.
- Building the parser against live calls — you'll get rate-limited mid-dev. Use saved fixtures.
- Leaving cookie refresh to submission hour — sessions expire; budget for it.
- Adding a browser dependency "just to be safe" — it directly violates the stated requirement.