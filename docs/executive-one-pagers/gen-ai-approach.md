# Executive One-Pager: Gen AI Approach

**Audience:** Product owner, data lead, steering committee  
**Source tree:** [gen-ai-approach.md](../../decision-trees/gen-ai-approach.md)

```mermaid
flowchart TD
    A[Domain knowledge needed?] -->|No| L1[Prompt engineering<br/>general tasks]
    A -->|Yes| B{Knowledge changes<br/>often?}
    B -->|Yes| R[RAG path]
    B -->|No| C{Style/format<br/>task?}
    C -->|Yes| FT[Fine-tuning path]
    C -->|No| R
    R --> D{High stakes<br/>accuracy?}
    D -->|Yes| L2[RAG + eval pipeline<br/>+ citations]
    D -->|No| L3[RAG lightweight<br/>POC / single team]
    FT --> E{Enough labeled<br/>examples?}
    E -->|No| L4[RAG first<br/>build training set]
    E -->|Yes| L5[Adapter for behavior<br/>RAG for facts]
```

## Key messages for leadership

1. **Default is RAG** — For internal knowledge, retrieval beats fine-tuning for freshness and auditability.
2. **Fine-tune for form, not facts** — Adapters help tone and structure; facts belong in governed retrieval.
3. **Eval before scale** — Golden Q&A set and wrong-answer rate matter more than model brand.
4. **Prerequisite** — Data foundation gate must pass at pilot level before production RAG.

## Common client mistakes

| Mistake | Our response |
|---------|--------------|
| "Fine-tune on all our PDFs" | RAG + citations; fine-tune only if format/task-specific |
| "GPT-4 for everything" | Right-size model; measure quality per use case |
| "Deploy without eval" | Pilot blocked until golden set exists |

**Last reviewed:** 2026-06-29
