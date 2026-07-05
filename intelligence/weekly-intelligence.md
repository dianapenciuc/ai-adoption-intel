# Weekly Intelligence Ritual

How to stay current without drowning in noise — and feed the catalog, trees, and executive one-pagers.

## Onboarding (first time or after a break)

Read [ORIENTATION.md](ORIENTATION.md) for the field mental model, [GLOSSARY.md](GLOSSARY.md) for terms, and [references.md](references.md) for topic-indexed deep dives. Weekly notes include `## Terms this week` when jargon appears.

## Purpose

Turn raw market signal into **actionable consulting knowledge**:

| Output | Feeds |
|--------|-------|
| "So what for enterprise adoption" | Client conversations, proposals |
| Catalog deltas | `catalog/solution-catalog.csv` |
| Tree / one-pager deltas | `decision-trees/`, `docs/executive-one-pagers/` |
| Pattern ideas | `patterns/` |

**Time budget:** ~2 hours per week (see phases below).

---

## The four phases

### Phase 1 — Scan (30 min)

**Goal:** Notice what changed, not read everything.

Use [sources.md](sources.md). Per source, ask only:

- Did a **vendor** change pricing, features, or positioning?
- Did a **technique** become production-ready or obsolete?
- Did **regulation** or **enterprise adoption data** shift?
- Did a **client pilot** teach something new?

**Rules:**

- Skim headlines and release notes; deep-read max **2–3** items
- Skip opinion threads unless they cite primary sources
- Bookmark items for Phase 2; do not write the weekly note yet

**Scan checklist** (tick what you touched):

- [ ] One hyperscaler / model provider (OpenAI, Anthropic, Google, Microsoft, AWS)
- [ ] One data/AI platform (Databricks, Snowflake, etc.)
- [ ] One governance or standards source (NIST, EU AI Act, analyst if available)
- [ ] One practitioner channel (engineering blog, Latent Space, etc.)
- [ ] Own engagements / internal notes

---

### Phase 2 — Synthesize (45 min)

**Goal:** Answer "so what?" for **enterprise AI adoption** — not "what happened."

Create `weekly/YYYY-MM-DD.md` from [template](weekly/TEMPLATE.md).

For each signal, force this structure:

```
Signal → Enterprise implication → Client type affected → Action for this repo
```

**Good synthesis:**

> OpenAI shipped structured outputs on cheaper tier → **Eval pipelines cheaper for classification pilots** → Mid-market with small ML team → **Update gen-ai-approach leaf: fine-tune vs prompt for extraction**

**Bad synthesis:**

> OpenAI had an event. Interesting models.

**Cap at 3–5 signals** per week. If more mattered, you are scanning too wide.

---

### Phase 3 — Update map (30 min)

**Goal:** Change the system only when confidence or fit shifted.

| If… | Then… |
|-----|--------|
| Vendor feature changes fit/weak-fit | Edit `catalog/solution-catalog.csv` row; set `last_reviewed` |
| You tested something in a pilot | Set `confidence=tested`; add `notes` |
| A tree branch answer changed | Edit markdown tree first, then matching executive one-pager |
| Repeatable lesson | Draft or update a pattern card in `patterns/` |

**Do not** update catalog/trees every week. Many weeks = **no map changes** (note "no updates" explicitly).

---

### Phase 4 — Client lens (15 min)

**Goal:** Rehearse explaining one insight to two audiences.

Pick the strongest signal from Phase 2 and write:

1. **CIO version** (risk, cost, timeline, governance) — 2 sentences
2. **Data lead version** (architecture, data prerequisites, ops) — 2 sentences

Add these under `## Client lens` in the weekly note. This is what makes intelligence billable.

---

## Weekly note file

- Path: `intelligence/weekly/YYYY-MM-DD.md` (Monday of that week)
- Template: [weekly/TEMPLATE.md](weekly/TEMPLATE.md)
- Example: [weekly/2026-06-29-example.md](weekly/2026-06-29-example.md) (illustrative — delete when you have real notes)

---

## Monthly rollup (optional, 30 min)

Last week of each month, skim the month's weekly files:

- Which signals appeared **more than once**? → Catalog or tree update candidate
- Which sources were **low signal**? → Remove from `sources.md`
- Any STOP node challenged by reality? → Quarterly tree review early

---

## Anti-patterns

| Anti-pattern | Fix |
|--------------|-----|
| Saving articles without synthesis | Phase 2 is mandatory; no bookmark-only weeks |
| Updating catalog from vendor marketing | Require "weak fit" as well as "best fit" |
| Newsjack every LLM release | Ask: does any client decision change this quarter? |
| Skipping client lens | Intelligence unused in engagements |

---

## Connection to executive one-pagers

When a tree branch changes due to intelligence:

1. Edit `decision-trees/<tree>.md`
2. Edit `docs/executive-one-pagers/<tree>.md` diagram if exec-visible logic changed
3. Note both in weekly file under `## Tree updates needed` → mark done when merged

---

## Automation

**Agent for Phase 1–2:** [agent-design.md](agent-design.md) — architecture and options.

**Run manually:** [scripts/run-weekly-intelligence.md](../scripts/run-weekly-intelligence.md) — invoke `@weekly-intelligence-scan` in Cursor.

Phases 3–4 remain human (map updates, final client lens).

### Legacy note

Start manual for 4–6 weeks to learn what synthesis format works for you — then schedule via Cursor Automation if desired.
