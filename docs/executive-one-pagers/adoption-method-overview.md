# Executive One-Pager: AI Adoption Method (Overview)

**Audience:** Steering committee, CIO, sponsor kickoff  
**Source tree:** All trees — [decision-trees/](../../decision-trees/)

```mermaid
flowchart TD
    A[Business outcome defined] --> B{Data foundation<br/>ready?}
    B -->|No| S[STOP: governance sprint<br/>narrow pilot only]
    B -->|Yes| C{Need beyond<br/>base model?}
    C -->|No| P[Prompt engineering]
    C -->|Yes| D{Fixed rules<br/>enough?}
    D -->|Yes| W[Workflow automation]
    D -->|No| E{RAG vs fine-tune}
    E --> F[Retrieval + eval<br/>or adapter]
    F --> G{High-risk<br/>actions?}
    G -->|Yes| H[Agent + human approval]
    G -->|No| I[Light agent or<br/>single-shot LLM]
    P --> J[Build vs buy<br/>shortlist 2 options]
    W --> J
    F --> J
    H --> J
    I --> J
```

## Key messages for leadership

1. **Data before scale** — We do not roll out enterprise AI without owners, classification, and access control on sources.
2. **Technique before vendor** — Most clients need RAG or workflow automation, not agents on day one.
3. **Two options max** — Every recommendation comes with one alternative and explicit trade-offs.
4. **Pilot with evidence** — Scale only after measurable pilot success and governance gates cleared.

## Typical timeline

| Phase | Duration | Output |
|-------|----------|--------|
| Discover + assess | 1–2 weeks | Prioritized use cases, readiness scores |
| Decide (workshop) | 1 day | Path through trees, ADR, prerequisites |
| Pilot | 6–12 weeks | Go/no-go with eval data |
| Scale | Ongoing | Expanded scope with same gates |

**Last reviewed:** 2026-06-29
