# Run Weekly Intelligence Agent

Manual trigger for Phase 1 (scan) + Phase 2 (synthesize).

## Before you run

1. Add any client/pilot notes to [intelligence/engagement-inbox.md](../intelligence/engagement-inbox.md)
2. Open this repo root in Cursor: `ai-adoption-intel`

## In Cursor chat

```
@weekly-intelligence-scan Run weekly intelligence scan and synthesize for this week.
```

Or without skill mention (if description auto-matches):

```
Run weekly intelligence scan and synthesize for this week.
```

Optional:

```
Run weekly intelligence for week 2026-07-07. Focus EU regulatory clients.
```

## Outputs

| File | Phase |
|------|-------|
| `intelligence/weekly/YYYY-MM-DD-scan.md` | 1 — raw scan |
| `intelligence/weekly/YYYY-MM-DD.md` | 2 — synthesis draft |

## Your review (Phases 3–4)

1. Verify URLs and facts in the scan buffer
2. Edit synthesis wording — especially **client lens** (agent drafts; you correct)
3. Apply PROPOSED map updates manually if you agree
4. **You** review and commit when ready (agent never commits)

## Scheduled run (later)

See [intelligence/agent-design.md](../intelligence/agent-design.md) Option B — Cursor Automation on a weekly schedule after 2–3 successful manual runs.

## Headless (later)

Cursor SDK one-shot — requires `CURSOR_API_KEY`. See agent-design.md Option D.
