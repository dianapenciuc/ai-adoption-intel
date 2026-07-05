# Weekly Intelligence Agent — Design

Agent automation for **Phase 1 (scan)** and **Phase 2 (synthesize)** of the [weekly intelligence ritual](weekly-intelligence.md).

Phases 3–4 (update map, client lens) stay **human** — judgment and client context.

---

## What we are building

| Phase | Agent | Human |
|-------|-------|-------|
| 1 Scan | ✅ Fetch/skim configured sources per checklist | Optional: add engagement notes |
| 2 Synthesize | ✅ Draft `weekly/YYYY-MM-DD.md` from template (incl. client lens) | Review, edit, approve |
| 3 Update map | ❌ | Edit catalog, trees, one-pagers |
| 4 Client lens | ✅ Drafted every run | Correct wording if needed |

---

## Implementation options

### Option A — Cursor Skill (recommended first step)

**What:** Markdown instructions in `.cursor/skills/weekly-intelligence-scan/SKILL.md` that teach the agent the ritual.

**How you run it:** Open `ai-adoption-intel` in Cursor → chat:

> Run weekly intelligence scan and synthesize for this week.

Or invoke the skill by name if your Cursor build supports `@weekly-intelligence-scan`.

**Pros**

- No API keys or new infrastructure
- Agent reads full project context (trees, catalog, templates)
- Uses built-in WebSearch / WebFetch for public sources
- You review before anything is committed

**Cons**

- Manual trigger (unless paired with Automation)
- Quality depends on web tools and source paywalls
- ~10–20 min agent run; you still review output

**Best for:** Proving the workflow and synthesis format before scheduling.

---

### Option B — Cursor Automation (scheduled)

**What:** Same instructions as the skill, triggered on a schedule (e.g. Monday 07:00).

**How:** Cursor Automations editor — git trigger or cron-like schedule on the repo.

**Pros**

- Runs without you remembering
- Can open a PR or commit draft weekly note

**Cons**

- Requires Automations access (Agents window)
- Scheduled run may need network; paywalled sources still fail
- You must review output — do not auto-merge catalog changes

**Best for:** After Option A works well for 2–3 manual runs.

---

### Option C — Script + RSS + LLM API

**What:** Python script fetches RSS/Atom from [sources-feeds.yaml](sources-feeds.yaml), dedupes headlines, calls OpenAI/Anthropic API with synthesis prompt, writes markdown.

**Pros**

- Deterministic fetch; cheap recurring runs
- Cron / GitHub Actions friendly

**Cons**

- You maintain feeds and API keys
- Synthesis lacks full repo context unless you embed catalog/trees in prompt
- No interactive clarification

**Best for:** High volume scanning; pair with human synthesis review.

---

### Option D — Cursor SDK (`Agent.prompt`)

**What:** Programmatic one-shot agent from CI or cron:

```python
from cursor_sdk import Agent

result = Agent.prompt(
    "Run weekly intelligence scan per .cursor/skills/...",
    api_key=os.environ["CURSOR_API_KEY"],
    local={"cwd": "/path/to/ai-adoption-intel"},
)
```

**Pros**

- Headless; integrates with your stack

**Cons**

- Beta SDK; `CURSOR_API_KEY` management
- Same web/paywall limits as IDE agent

**Best for:** You already use Cursor SDK elsewhere.

---

## Recommended path

```
Week 1–3:  Option A (skill, manual) → refine sources + template  ← IMPLEMENTED
Week 4+:   Option B (automation) if you want schedule
Later:     Option C for RSS collection only; agent still synthesizes
```

### Implementation status (2026-06-29)

| Component | Path | Status |
|-----------|------|--------|
| Cursor skill | `.cursor/skills/weekly-intelligence-scan/SKILL.md` | ✅ |
| Fetchable sources | `intelligence/sources-feeds.yaml` | ✅ |
| Engagement input | `intelligence/engagement-inbox.md` | ✅ |
| Scan buffer template | `intelligence/weekly/SCAN-TEMPLATE.md` | ✅ |
| Run instructions | `scripts/run-weekly-intelligence.md` | ✅ |
| Cursor Automation | — | Not yet |
| Python RSS + LLM script | — | Not yet |

---

## Scan architecture (Phase 1)

```mermaid
flowchart TD
    S[sources.md + sources-feeds.yaml] --> C{Scan checklist}
    C --> H[Hyperscaler blog / news]
    C --> P[Data platform blog]
    C --> G[Governance / regulation]
    C --> R[Practitioner / research]
    C --> E[User engagement input]
    H --> B[Raw signals buffer]
    P --> B
    G --> B
    R --> B
    E --> B
    B --> F[Filter: enterprise adoption relevance]
    F --> N[Max 3–5 signals for synthesis]
```

### Source tiers

| Tier | Access | Agent can scan? |
|------|--------|-----------------|
| Public blogs, release notes | WebFetch / WebSearch | ✅ |
| RSS feeds | Fetch URL | ✅ |
| Paywalled analyst (Gartner) | Login | ❌ — human paste summary |
| Own engagements | Not on web | ❌ — you provide bullets in prompt |

### Engagement input

When running the agent, optionally paste:

```markdown
## My engagement notes this week
- Bank pilot: ACL gap on vector retrieval
- Manufacturing client: chose Copilot over custom RAG
```

The skill merges this into scan checklist item 5.

---

## Synthesis architecture (Phase 2)

For each signal, the agent **must** output:

```
Signal → Enterprise implication → Client types affected → Repo action
```

**Repo action** enum (no edits in phase 2 — propose only):

- `none`
- `catalog` (which `id`)
- `tree` (which file)
- `pattern` (new card idea)
- `one-pager` (which file)

Output file: `intelligence/weekly/YYYY-MM-DD.md` from [TEMPLATE.md](weekly/TEMPLATE.md).

**Quality gates** (agent self-check before finishing):

1. ≤5 signals
2. Each signal has all four fields
3. "So what" section is client-facing, not news recap
4. Map updates section says "proposed" not "done"
5. No catalog/tree file edits in phase 2

---

## Limitations (honest)

| Limitation | Mitigation |
|------------|------------|
| Paywalled sources | Maintain free alternates; paste analyst notes |
| Hallucinated releases | Require URL per signal; agent must WebFetch |
| Generic "AI is hot" synthesis | Skill embeds good/bad examples from example weekly |
| Stale feeds | `sources-feeds.yaml` last_checked in weekly note |
| Missing EU/regulatory nuance | Tag client types explicitly in each signal |

---

## Files in this design

| File | Role |
|------|------|
| `.cursor/skills/weekly-intelligence-scan/SKILL.md` | Agent instructions |
| `intelligence/sources.md` | Human-curated source list |
| `intelligence/sources-feeds.yaml` | Fetchable URLs/RSS for agent |
| `intelligence/weekly/TEMPLATE.md` | Output schema |
| `intelligence/agent-design.md` | This document |

---

## Next decisions (with you)

| Decision | Choice |
|----------|--------|
| Schedule | Manual launch (`@weekly-intelligence-scan`) — no automation yet |
| Engagement input | `intelligence/engagement-inbox.md` |
| Client lens | Agent drafts every run; human corrects |
| Commit policy | Human reviews and commits; agent writes files only |
| RSS pre-scanner | Deferred — revisit if WebFetch on blogs is unreliable |
