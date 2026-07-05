# Engagement Playbook

Standard flow for AI adoption advisory engagements.

## Phase 1 — Discover (1–2 weeks)

- Stakeholder interviews (IT, data, legal, business)
- Complete [AI readiness assessment](../assessments/ai-readiness-assessment.md)
- Inventory use cases; kill or defer vague "AI everywhere" items
- Output: prioritized use case backlog (max 5)

## Phase 2 — Decide (workshop 1 day)

1. [Data foundation gate](../decision-trees/data-foundation-gate.md)
2. Technique tree per use case ([gen-ai](../decision-trees/gen-ai-approach.md) or [agentic](../decision-trees/agentic-vs-automation.md))
3. [Build vs buy](../decision-trees/build-vs-buy.md)
4. Catalog shortlist (2 options max)
5. Output: ADR per pilot + prerequisites list

## Phase 3 — Pilot (6–12 weeks)

- Single domain, named steward, measurable KPI
- Golden eval set before launch
- Weekly cost and quality review
- Output: go/no-go for scale with evidence

## Phase 4 — Scale (if pilot succeeds)

- Expand corpus with governance gates
- LLMOps production standards
- Training and change management
- Update this repo: catalog, trees, patterns from lessons learned

## Deliverables checklist

- [ ] Assessment scores
- [ ] Decision tree paths (marked)
- [ ] Architecture decision record
- [ ] Vendor shortlist with trade-offs
- [ ] Data prerequisites backlog
- [ ] Pilot success criteria
