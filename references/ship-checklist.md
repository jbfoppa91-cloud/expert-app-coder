# Ship checklist

Use this after the UI looks finished and before the user-facing summary.

## Product

- [ ] The job sentence is true in the running preview, not just in copy.
- [ ] Sample or fused data is labeled. Nothing claims to be a live Waze,
      Google, or authority feed unless that call succeeded.
- [ ] If a public feed is polled, the interval is visible, a failed pull keeps
      the last good bulletin, and a modeled incident is never labeled live.
- [ ] Empty, error, and loading states exist and were seen.
- [ ] The three planned interactions were clicked with `agent-browser`.

## Correctness

- [ ] Pure rules have `node:test` coverage for the branch that would embarrass
      you (ties, blocked-only path, bad storage, same start and end).
- [ ] Stored JSON is validated. A corrupt blob does not white-screen.
- [ ] Effects clean up listeners, timers, and map instances.
- [ ] Server and first client render match (no `window` / `localStorage` /
      `Date.now()` in the initial render path).

## Workspace bar (AGENTS.md)

- [ ] `npm run typecheck` and `npm run build` both pass.
- [ ] Dev smoke and built-output smoke are clean, both viewports eyeballed.
- [ ] `startup.sh` still starts `npm run dev` on `0.0.0.0:8080`.
- [ ] Auth and database were not added unless the ask required them.
- [ ] Brand pass was dispatched for a brand-forward app and not waited on.

## Cut

- [ ] No second visual system, no unused dependencies added "for later".
- [ ] No secret in the repo. No `.env`.
