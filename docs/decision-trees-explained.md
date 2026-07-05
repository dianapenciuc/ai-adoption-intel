# Decision Trees for AI Consulting

## What they are (and what they are not)

A **decision tree** in this context is a structured sequence of questions that leads from a client situation to a **recommended approach**, with explicit **trade-offs** and **stop conditions**.

They are **not**:

- Vendor marketing flowcharts ("every problem → our platform")
- Generic architecture diagrams
- Static yes/no checklists without context

They **are**:

- Repeatable advisory logic you can use in workshops, proposals, and architecture reviews
- Explicit about *when not* to use a technique
- Linked to prerequisites (especially data governance)
- Living documents you update when the landscape shifts

## Why consultants need them

Clients ask: *"Should we use RAG, fine-tuning, or agents?"*  
Vendors answer: *"All of the above — starting with our product."*

A decision tree lets you:

1. **Neutralize vendor bias** — same questions for every option
2. **Move fast in workshops** — facilitators follow branches, not improvisation
3. **Document rationale** — "We chose X because Y at node 3"
4. **Train junior consultants** — shared logic, consistent quality
5. **Spot gaps** — if no branch fits, the use case may not be ready

## Anatomy of a consulting decision tree

Each tree in this project follows this structure:

```
1. Entry question     — What is the client trying to change?
2. Gate questions     — Hard stops (data, risk, regulation)
3. Branch questions   — Narrow the option space
4. Leaf nodes         — Recommendation + caveats + next steps
5. Links              — To catalog entries, patterns, assessments
```

### Example node format

```markdown
### Q: Is the knowledge base stable and owned?

- **Yes** → Continue to retrieval approach
- **No** → STOP: Fix data ownership and quality first
  - Recommend: data governance sprint (4–8 weeks)
  - Pilot scope: single domain, named steward
```

Every **STOP** node should name:

- What is missing
- Minimum fix before AI scale
- Safe narrow pilot (if any)

## How to use in client engagements

### Before the workshop

1. Run [AI readiness assessment](../assessments/ai-readiness-assessment.md) pre-read
2. Identify which tree(s) apply to the use case
3. Pre-fill known answers to save workshop time

### During the workshop (60–90 min)

1. State the **outcome** (decision automated, question answered, workflow shortened)
2. Walk the tree **out loud** — clients should see the logic, not just the answer
3. At each branch, capture **evidence** (not opinions)
4. End at a leaf: recommendation + 2 alternatives with trade-offs
5. Assign owners for STOP prerequisites

### After the workshop

1. Export path taken as part of the architecture decision record (ADR)
2. Map leaf recommendation to [solution catalog](../catalog/solution-catalog.csv) shortlist
3. If landscape changed since last review, note tree updates in `intelligence/weekly/`

## Trees in this project

| Tree | Entry question | File |
|------|----------------|------|
| Gen AI approach | How should the model get domain knowledge? | [gen-ai-approach.md](../decision-trees/gen-ai-approach.md) |
| Agentic vs automation | Does the task need reasoning or just steps? | [agentic-vs-automation.md](../decision-trees/agentic-vs-automation.md) |
| Build vs buy | Who builds and operates this? | [build-vs-buy.md](../decision-trees/build-vs-buy.md) |
| Data foundation gate | Is the org ready to scale AI? | [data-foundation-gate.md](../decision-trees/data-foundation-gate.md) |

## Designing your own trees

### Good branch questions

- Binary or small enum answers (yes/no, low/medium/high)
- Observable facts ("Do APIs exist?") not aspirations ("Are we innovative?")
- Risk-aware ("What happens if wrong?" before "Which model?")

### Bad branch questions

- "Do you want AI?" (always yes)
- "Cloud or on-prem?" before use case clarity
- Technique-first ("RAG or agents?") before outcome definition

### When to add a new tree

Add one when you have answered the same branching logic **three times** for different clients. That repetition signals a reusable pattern worth codifying.

### When to retire or rewrite a branch

- Vendor capability makes a former STOP obsolete (e.g. managed eval pipelines)
- Regulation changes default (EU AI Act high-risk classification)
- Cost structure shifts (small models good enough for a former GPT-4-only leaf)

## Relationship to other artifacts

```mermaid
flowchart LR
    A[Client context] --> B[Assessment scores]
    B --> C[Decision tree]
    C --> D[Pattern card]
    C --> E[Catalog shortlist]
    D --> F[Pilot design]
    E --> F
    F --> G[Weekly intelligence feedback]
    G --> C
```

- **Assessments** feed answers into trees
- **Patterns** explain the *why* behind leaf recommendations
- **Catalog** names specific products that fit the leaf
- **Intelligence** updates trees when the market moves

## Mermaid vs markdown trees

Use **markdown** for facilitation (readable in workshops, easy to diff in git).

Use **mermaid** for executive summaries (one diagram, three levels max).

Keep both in sync when you change logic — markdown is the source of truth.

Executive one-pagers live in [executive-one-pagers/](executive-one-pagers/README.md):

| Workshop (markdown) | Executive slide (mermaid) |
|---------------------|---------------------------|
| [data-foundation-gate.md](../decision-trees/data-foundation-gate.md) | [data-foundation-gate.md](executive-one-pagers/data-foundation-gate.md) |
| [gen-ai-approach.md](../decision-trees/gen-ai-approach.md) | [gen-ai-approach.md](executive-one-pagers/gen-ai-approach.md) |
| [agentic-vs-automation.md](../decision-trees/agentic-vs-automation.md) | [agentic-vs-automation.md](executive-one-pagers/agentic-vs-automation.md) |
| [build-vs-buy.md](../decision-trees/build-vs-buy.md) | [build-vs-buy.md](executive-one-pagers/build-vs-buy.md) |
| All trees (kickoff) | [adoption-method-overview.md](executive-one-pagers/adoption-method-overview.md) |
