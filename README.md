# AI Adoption Intelligence

Personal knowledge base for data & AI strategy consulting: staying current, mapping solutions, and advising clients on technique and vendor choices.

## What this project is

A **living consulting system** — not a slide deck archive. It connects three layers:

| Layer | Purpose | Location |
|-------|---------|----------|
| **Intelligence** | Weekly signal on news, methods, vendor moves | `intelligence/` |
| **Landscape** | Catalog of solutions with fit criteria | `catalog/` |
| **Decision support** | Trees and patterns for technique/vendor choice | `decision-trees/`, `patterns/` |
| **Client delivery** | Assessment templates and engagement playbooks | `assessments/`, `playbooks/` |
| **Executive views** | One-slide Mermaid summaries for leadership | `docs/executive-one-pagers/` |

## Quick start

1. Read [Decision trees explained](docs/decision-trees-explained.md) — how to use branching logic in client advisory.
2. Present [executive one-pagers](docs/executive-one-pagers/) in steering kickoffs (full trees as appendix).
3. Run a client workshop using [AI readiness assessment](assessments/ai-readiness-assessment.md).
4. Shortlist vendors with [solution catalog](catalog/solution-catalog.csv) and fit criteria in [catalog README](catalog/README.md).
5. Choose a technique with the relevant tree in `decision-trees/`.
6. Run the [weekly intelligence agent](scripts/run-weekly-intelligence.md) (`@weekly-intelligence-scan`); review and complete Phases 3–4 yourself.

## Folder structure

```
ai-adoption-intel/
├── README.md
├── docs/
│   ├── decision-trees-explained.md    # Concept + how to use in consulting
│   └── executive-one-pagers/          # Mermaid one-slide views for execs
├── decision-trees/
│   ├── README.md
│   ├── gen-ai-approach.md              # RAG vs fine-tune vs prompt-only
│   ├── agentic-vs-automation.md        # When agents vs workflow automation
│   ├── build-vs-buy.md                 # Custom vs platform vs managed
│   └── data-foundation-gate.md         # Go/no-go before scaling AI
├── catalog/
│   ├── README.md
│   └── solution-catalog.csv            # Living vendor/solution map
├── patterns/
│   └── README.md                       # One-page "when to use X" cards
├── assessments/
│   └── ai-readiness-assessment.md      # Client discovery questionnaire
├── scripts/
│   └── run-weekly-intelligence.md      # How to invoke the scan agent
├── .cursor/skills/
│   └── weekly-intelligence-scan/     # Agent skill (Phase 1–2)
│   └── engagement-playbook.md          # Assess → prioritize → pilot → scale
└── intelligence/
    ├── sources.md
    ├── sources-feeds.yaml              # URLs for agent scan
    ├── agent-design.md                 # Agent architecture
    ├── engagement-inbox.md             # Your pilot notes for the agent
    ├── weekly-intelligence.md
    └── weekly/
```

## Maintenance cadence

| Activity | Frequency | Time |
|----------|-----------|------|
| Scan sources, write weekly note | Weekly | ~2 h |
| Update solution catalog entries | Monthly | ~1 h |
| Review decision trees for landscape shifts | Quarterly | ~2 h |
| Refresh client archetypes & playbooks | Semi-annual | ~2 h |

## Core principle

**Data foundation gates AI scale.** If data maturity is insufficient, decision trees should route to governance and narrow pilots — not enterprise agent rollouts.
