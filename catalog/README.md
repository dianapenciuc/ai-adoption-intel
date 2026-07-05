# Solution Catalog

Living map of AI/data solutions for client shortlisting. Update monthly; tag confidence honestly.

## How to use

1. Filter `solution-catalog.csv` by `category`, `deployment`, `best_fit_context`
2. Cross-check with decision tree leaf (e.g. RAG + eval → rows tagged `rag`)
3. Score shortlisted rows against client assessment (see `assessments/`)
4. Set `last_reviewed` when you verify pricing, features, or positioning

## Column definitions

| Column | Description |
|--------|-------------|
| `id` | Stable slug |
| `name` | Product or OSS project |
| `category` | rag, agent, platform, governance, automation, model_api, vector_db |
| `type` | hyperscaler, data_platform, framework, saas, oss |
| `deployment` | saas, vpc, on_prem, hybrid |
| `best_fit_context` | When to recommend (short) |
| `weak_fit_context` | When to avoid |
| `data_prerequisites` | Governance/tech needs |
| `lock_in_risk` | L / M / H |
| `cost_driver` | What scales cost (seats, tokens, compute) |
| `confidence` | tested / researched / hearsay |
| `last_reviewed` | YYYY-MM-DD |
| `notes` | Free text |

## Shortlist rule

Present **at most two** options per decision leaf, with explicit trade-off narrative.
