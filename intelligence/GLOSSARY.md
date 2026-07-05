# Glossary — terms used in this repo

> Plain-language definitions for consulting and weekly intelligence. **Not exhaustive** — grows from weekly notes and your questions.
>
> **Format:** `Term` → definition → *where you'll see it* → optional link in [references.md](references.md)

---

## How entries are added

1. **You** add terms when something confuses you.
2. **Weekly agent** defines jargon inline in `## Terms this week` and proposes `PROPOSED: GLOSSARY — term` in map updates.
3. **You** merge proposals here during Phase 3 review.

---

## A–C

### Agent

Software that pursues a **goal over multiple steps** — calling tools/APIs, iterating — often with little human input per step. Contrast with a **copilot** (human drives each turn) or **workflow automation** (fixed rules).

*Where you'll see it:* `decision-trees/agentic-vs-automation.md`, vendor “agent builder” marketing, weekly signals on Codex-style work.

### ACL (access control list)

Rules for **who can access which data or actions**. In enterprise AI, the critical question is *where* ACL is enforced (app vs platform).

*Where you'll see it:* data-foundation-gate tree, RAG pilots, “platform-level ACL” below.

### Control plane

The layer that sets **policy, identity, and guardrails** before work runs — as opposed to the **data plane** (where data actually moves) or individual apps.

*Data platform as control plane:* governance (row/column access, classification) lives in Snowflake/Databricks/etc., so every agent query inherits the same rules. See [references.md#data-platform-as-control-plane](references.md#data-platform-as-control-plane).

*Where you'll see it:* Snowflake agentic-enterprise posts, architecture reviews, weekly note signal 4 (2026-06-29).

### Copilot

AI **assisting a human per interaction** — draft, summarize, answer — usually chat or inline in an app. Typically shorter horizon than an **agent**.

*Where you'll see it:* `m365-copilot`, `copilot-studio` in catalog, build-vs-buy tree.

---

## D–G

### Eval (evaluation)

Structured testing of AI outputs against **golden examples** or scenarios before production — often with **traces** (logs of prompts, tool calls, retrieved docs).

*Where you'll see it:* regulated clients, agentic tree STOP/LIMIT nodes, vendor “LLMOps” features.

### GPAI (general-purpose AI)

EU AI Act term for **foundation models** usable for many tasks (GPT, Claude, etc.). Providers face specific obligations separate from deployers.

*Where you'll see it:* EU AI Act sources, governance checklist.

---

## L–P

### Latent Space

**Two meanings — check context:**

1. **Publication** (most common in weekly scans): [Latent Space](https://www.latent.space/) newsletter/podcast on AI engineering, agents, and infra. Listed in `sources-feeds.yaml` under practitioner.
2. **ML concept:** internal representation space of a model; related to **embeddings** and vector search. Rare in adoption notes unless discussing RAG technical depth.

*Where you'll see it:* scan checklist “Practitioner / research”; do not confuse with a vendor product.

### Platform-level ACL

Access rules enforced **in the data platform** (row/column policies on Snowflake, Unity Catalog on Databricks, etc.) at **query time**, so downstream tools and agents cannot retrieve unauthorized rows even if connectors exist.

Contrast: **app-level** permissions in each source system — they often **do not survive** when text is copied into an LLM context window.

*Where you'll see it:* Snowflake legal-AI architecture post, data-foundation-gate, pattern ideas for RAG with ACL.

---

## R–Z

### RAG (retrieval-augmented generation)

Pattern: **retrieve** relevant documents from a governed index, **inject** into the prompt, **generate** answer. Enterprise quality depends on ACL, freshness, and eval — not just “upload PDFs.”

*Where you'll see it:* `llamaindex`, `glean` in catalog, gen-ai-approach tree.

### Workflow automation

Deterministic **IF/THEN** steps (routing, ETL, approvals) without open-ended LLM reasoning in the core path.

*Where you'll see it:* `agentic-vs-automation.md`, `n8n` in catalog.

---

## Proposed (from weekly notes — merge or delete)

<!-- Agent prefixes proposals as PROPOSED: GLOSSARY — term — definition -->
