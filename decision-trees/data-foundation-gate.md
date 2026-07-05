# Decision Tree: Data Foundation Gate

**Purpose:** Determine if the organization can safely scale Gen AI / agents beyond a narrow pilot.

**Entry question:** *What data will AI systems read, write, or act upon?*

---

## Q1: Is there a named data owner (steward) for each source the AI will use?

| Answer | Path |
|--------|------|
| **No** | → **STOP — Pilot only** |
| **Yes** | → Q2 |

### STOP — Pilot only

- **Gap:** No accountability for data quality, access, or lifecycle
- **Minimum fix:** Assign stewards per domain; document in data catalog
- **Safe pilot:** Single domain, steward sign-off on source corpus, no write-back to systems of record

---

## Q2: Can you classify data (public / internal / confidential / regulated) for AI use?

| Answer | Path |
|--------|------|
| **No** | → **STOP — Governance first** |
| **Partial** | → Q3 (restricted scope) |
| **Yes** | → Q3 |

### STOP — Governance first

- **Gap:** Risk of PII, IP, or regulated data in prompts/logs/embeddings
- **Minimum fix:** Classification policy + blocklist for model inputs + retention rules for vector stores
- **Safe pilot:** Synthetic or fully public data only

---

## Q3: Is data quality sufficient for the use case? (fresh, complete, deduplicated)

| Answer | Path |
|--------|------|
| **No** | → **STOP — Quality sprint** |
| **Unknown** | → Measure first (profiling + sample eval) |
| **Yes** | → Q4 |

### STOP — Quality sprint

- **Gap:** RAG returns wrong context; agents take wrong actions
- **Minimum fix:** Quality rules on pilot sources; freshness SLA; dedup for embeddings
- **Safe pilot:** Curated "golden" document set (<500 docs), human-reviewed

---

## Q4: Does access control match source systems? (same user sees same data in AI)

| Answer | Path |
|--------|------|
| **No** | → **STOP — Security architecture** |
| **Yes** | → Q5 |

### STOP — Security architecture

- **Gap:** Data leakage across roles/tenants in chat or search
- **Minimum fix:** Document-level ACL in retrieval layer; no broad index without filtering
- **Safe pilot:** Single team, uniform access level

---

## Q5: Can you trace an AI output back to source documents/actions?

| Answer | Path |
|--------|------|
| **No** | → **LIMIT — Citations required before scale** |
| **Yes** | → **GO — Eligible for scaled rollout** |

### LIMIT — Citations required

- **Gap:** Cannot audit, debug, or comply with explainability requests
- **Minimum fix:** Citation in UI; log retrieval set; lineage to catalog

### GO — Eligible for scaled rollout

- **Recommendation:** Proceed to technique trees ([gen-ai-approach](gen-ai-approach.md), [agentic-vs-automation](agentic-vs-automation.md))
- **Still required:** LLMOps (eval, cost, guardrails) before customer-facing or autonomous actions

---

## Leaf summary

| Leaf | Meaning for client |
|------|-------------------|
| STOP (any) | Fix foundation; narrow pilot with explicit bounds |
| LIMIT | Scale with mandatory observability and citations |
| GO | Foundation adequate; choose technique and vendor next |

**Last reviewed:** 2026-06-29
