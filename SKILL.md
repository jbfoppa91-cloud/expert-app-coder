---
name: expert-app-coder
description: >
  Ship a polished, bug-resistant app in this workspace the way a careful senior
  product engineer would. Use for any new app, a non-trivial feature, a
  "make it perfect / no bugs / production" ask, or when another skill only
  covers visuals or a genre and the remaining risk is correctness, states, and
  verification. Triggers on "expert", "no bugs", "bug-free", "perfect app",
  "production quality", "senior", "ship it properly", "skill-creator".
metadata:
  short-description: "Senior ship bar: one job, real states, pure logic tests, browser QA before done"
user-invocable: false
---

# Expert app coder

Build one coherent product and prove it. "No bugs" is a procedure, not a mood.
This skill is the ship bar. Domain skills still win on their subject:
`design-ui` for any surface, `building-games` plus `controls` for games,
`auth` / `neon` / `app-data` only when AGENTS.md §0.5 says so, `og` for the
share card.

Read `references/ship-checklist.md` before calling the app done.

## 1. Pin the product before code

Write a six-line brief, in the code's head or a scratch note:

- **Job:** one sentence the user can verify by tapping.
- **Non-goals:** what this build will not pretend to do.
- **Data:** real, derived, or clearly labeled sample. Never a silent fake of a
  live third-party feed.
- **Auth / DB:** off unless AGENTS.md §0.5 matches. Default `localStorage`.
- **Done when:** the three interactions that must work, plus empty / error.

If an external service cannot be called without secrets (Waze, Google Maps,
private APIs), ship the decision the product exists to make on data you
actually have, and say so in the UI in one quiet line. Do not invent live
incidents, do not scrape behind a login, and do not badge guessed data as live.

Official public feeds are the exception: poll them on a fixed cadence (every
2 minutes when the publisher refreshes faster than that; otherwise match the
publisher). Cache on the server, show the bulletin time, and on failure keep
the last good result and say it is stale. A modeled incident is never labeled
live.

## 2. Shape

- Scaffold only from `.grok/references/scaffold.md`. Keep the root contracts
  (router `getRouter`, `AuthProvider`, `PreviewHostBridge`, no og tags).
- Put **pure rules** (routing, scoring, parsing, validation) in `src/lib` with
  no DOM, no `Date.now()` inside the function (pass time in). Cover the rules
  with `node:test` before polishing UI. A bug in a formula will not show up in
  a screenshot.
- UI state is one explicit set: idle, loading, ready, empty, error. First
  client render must match the server render. Read `localStorage` and
  `window` only in effects or event handlers.
- Client-only libraries (maps, canvas) load inside `useEffect`. If they throw,
  the rest of the product still renders.
- Every network call: timeout, abort on unmount, and a fallback that keeps the
  last good result or an honest error. No unhandled rejection.
- Validate anything read back from `localStorage` before using it.
- Touch targets ≥ 44px. No horizontal overflow at 390px. Labels on inputs.
  Loading and empty are designed, not blank.

## 3. UI

Follow `design-ui` (tokens, concentric radius, no emoji, no purple-gold slop).
One primary idea per view. Icons from `lucide-react`. Copy is short and
specific — the product name, the number, the consequence — not a tour of
features.

## 4. Prove it, in order

1. `node --experimental-strip-types --test` on the pure rules. Fix logic here.
2. `sh /workspace/startup.sh` so preview is on `0.0.0.0:8080` via `npm run dev`.
3. Background `npm run build` and `npm run typecheck` together.
4. `node scripts/browser-smoke.mjs` — read **both** screenshots. Console must
   be clean. Then `agent-browser` the three interactions from the brief
   (`.grok/references/browser-qa.md`).
5. After the build finishes, `npm run preview:restart` and smoke the built
   output with `--baseline`. Re-run the build first if source changed.
6. Leave the dev server up.

Do not say it works because the typechecker passed. Do not say it works
because curl returned 200.

## 5. When something fails

Reproduce the smallest case (a unit test or one click). Fix the cause. Re-run
the check that failed. Do not paper over a crash with an empty `catch` that
leaves the UI stale.
