# Executive One-Pager: Agentic vs Automation

**Audience:** COO, process owners, IT leadership  
**Source tree:** [agentic-vs-automation.md](../../decision-trees/agentic-vs-automation.md)

```mermaid
flowchart TD
    A[Process to improve] --> B{Fully specifiable<br/>as rules?}
    B -->|Yes| L1[Workflow automation<br/>n8n / Power Automate / BPM]
    B -->|Mostly| L2[Hybrid: rules + LLM<br/>for exceptions only]
    B -->|No| C{Multi-step reasoning<br/>+ tools?}
    C -->|No| L3[Single-shot LLM<br/>prompt or RAG]
    C -->|Yes| D{Irreversible<br/>actions?}
    D -->|Yes| E{Approval delay<br/>OK?}
    E -->|Yes| L4[Agent + human<br/>in the loop]
    E -->|No| L5[LLM suggests only<br/>rules execute]
    D -->|No| F{Observability<br/>in place?}
    F -->|No| S[STOP: LLMOps first<br/>traces + eval + caps]
    F -->|Yes| L6[Single agent<br/>prove before multi-agent]
```

## Key messages for leadership

1. **Agents are not default** — Fixed workflows should stay deterministic; cheaper and auditable.
2. **High risk = human approval** — Payments, deletes, external comms need HITL or rule caps.
3. **Single agent first** — Multi-agent adds cost and debugging; rare for initial ops pilots.
4. **LLMOps is mandatory** — No autonomous loops without traces, evals, and token/step limits.

## When clients say "we want agents everywhere"

Redirect to: one workflow, measurable task success rate, 6–12 week pilot, data foundation cleared.

**Last reviewed:** 2026-06-29
