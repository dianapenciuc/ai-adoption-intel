# Orientation — AI & data adoption (initial state)

> **Status:** Outline — fill sections over time; not a course. Re-read when returning after a break.
> **Audience:** You, before weekly scans and client work. Consulting-grade map, not ML textbook.

## How to use this doc

1. Read **§1–3** once for the mental model.
2. Skim **§4** trends when a weekly note feels opaque.
3. Use [GLOSSARY.md](GLOSSARY.md) for term lookups; [references.md](references.md) for deep dives by topic.
4. Local analyst PDFs live in `intelligence/mckinsey/` — summarize into [references.md](references.md); do not paste proprietary text into repo.

---

## 1. The stack (one picture)

*Goal: know where vendor news, regulation, and your decision trees sit on the same map.*

```text
Business use case / workflow
    ↓
Interaction pattern: workflow automation | copilot (chat) | agent (delegated, multi-step)
    ↓
Model or suite: API (OpenAI, Bedrock, Vertex) | embedded (M365 Copilot, Copilot Studio)
    ↓
Data platform: warehouse / lakehouse + governance (Snowflake, Databricks, BigQuery, Fabric)
    ↓
Source systems: CRM, CLM, SharePoint, ERP, tickets, …
    ↓
Risk & compliance: classification, ACL, EU AI Act, eval/traces, retention
```

**Write here:** *(optional diagram or client-specific example)*

**Connects to repo:**

| Layer | Repo artifact |
|-------|----------------|
| Interaction pattern | `decision-trees/agentic-vs-automation.md`, `gen-ai-approach.md` |
| Data readiness | `decision-trees/data-foundation-gate.md` |
| Build vs buy | `decision-trees/build-vs-buy.md` |
| Vendor/suite choice | `catalog/solution-catalog.csv` |

---

## 2. How this repository works

*Goal: know what the weekly ritual produces and what stays human-owned.*

| Phase | Who | Output |
|-------|-----|--------|
| Scan | Agent or you | `weekly/YYYY-MM-DD-scan.md` — raw candidates + URLs |
| Synthesize | Agent or you | `weekly/YYYY-MM-DD.md` — 3–5 signals, so what, client lens |
| Update map | **You** | catalog, trees, patterns, one-pagers |
| Client lens polish | **You** | refine after real conversations |

**Anti-pattern:** bookmarking scans without synthesis. **Anti-pattern:** updating catalog from vendor marketing alone.

---

## 3. What you need to know (minimum viable)

*Goal: enough to read weekly notes and McKinsey-style reports without stopping every paragraph.*

### 3.1 Interaction patterns

- [ ] **Workflow automation** — fixed IF/THEN; no LLM required for the core path
- [ ] **Copilot / chat** — human-in-the-loop Q&A or drafting per turn
- [ ] **Agent** — delegated task, tools, multiple steps, minutes–hours of runtime
- [ ] **RAG** — retrieve governed docs, then generate answer (not “the model knows your data”)

### 3.2 Data & platform

- [ ] **Warehouse / lakehouse** — where curated enterprise data lives for analytics and AI
- [ ] **Governance** — classification, lineage, stewards, who may see what
- [ ] **Platform-level ACL** — access enforced in the data platform query layer (see glossary)
- [ ] **Control plane** — layer that sets policy before apps/agents act (see glossary + references)

### 3.3 Models & economics

- [ ] **Model API vs suite** — bring-your-own orchestration vs bundled seats/workflows
- [ ] **Tiers** — flagship vs mid vs cheap volume (affects pilot cost models)
- [ ] **Tokens / runtime** — agent workloads often cost by usage, not seats alone

### 3.4 Risk & regulation (EU-aware)

- [ ] **High-risk AI** (EU) — specific use cases with heavy obligations
- [ ] **Transparency (Article 50)** — chatbots, synthetic content, agents talking to people
- [ ] **GPAI** — general-purpose model providers (OpenAI, Anthropic, etc.)
- [ ] **Eval / golden sets / traces** — how you know the system is safe enough to scale

---

## 4. Major trends to track (2025–2026)

*Goal: recurring themes weekly intelligence should map to. Refresh quarterly.*

| Trend | One-line | Where it shows up |
|-------|----------|-------------------|
| Chat → agents | Unit of work shifts from single turn to delegated tasks | OpenAI Codex, vendor agent builders |
| Suite + platform bundling | Agents sold on data/identity you already have | M365, Snowflake, Databricks |
| Governance as gate | Compliance and eval before scale, not after | EU AI Act, enterprise procurement |
| Data platform as control plane | Policy at query time, not per-app connectors | Snowflake/Databricks agent posts |
| Model tiering & inference economics | Flagship vs volume tiers; custom chips | GPT-5.x families, Jalapeño-style silicon |
| Adoption vs experimentation gap | Pilots abound; production needs data + ownership | McKinsey, MIT Sloan, own engagements |

**From McKinsey 2025 survey** ([summary](mckinsey/the-state-of-ai-in-2025-vf-summary.md)):

- Adoption is broad (88% use AI in ≥1 function) but **scale and enterprise EBIT lag** (~⅓ scaling; 39% any EBIT impact).
- **Agents:** high experimentation, low scaled deployment per function; workflow **redesign** separates high performers.
- Efficiency goals are universal; **growth + innovation + leadership ownership** correlate with reported value.

---

## 5. Reading order (suggested)

1. This doc §1–3
2. [GLOSSARY.md](GLOSSARY.md) — at least control plane, ACL, agent, RAG
3. Skim the four trees in `decision-trees/` — entry questions only
4. One weekly note: `weekly/2026-06-29.md`
5. [references.md](references.md) — pick one topic you care about (e.g. control plane)
6. McKinsey PDF in `intelligence/mckinsey/` → add 3 bullets to §4 and one row in references

---

## 6. Open gaps (your learning backlog)

*Add topics you want explained or sourced next.*

- [ ] Data platform as control plane — see [references.md#data-platform-as-control-plane](references.md#data-platform-as-control-plane)
- [ ] 
- [ ] 
