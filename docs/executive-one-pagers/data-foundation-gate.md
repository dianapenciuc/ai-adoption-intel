# Executive One-Pager: Data Foundation Gate

**Audience:** CIO, CDO, risk/compliance  
**Source tree:** [data-foundation-gate.md](../../decision-trees/data-foundation-gate.md)

```mermaid
flowchart TD
    A[AI will use org data] --> B{Named data<br/>owners?}
    B -->|No| S1[STOP: assign stewards<br/>pilot one domain only]
    B -->|Yes| C{Classification<br/>for AI use?}
    C -->|No| S2[STOP: policy + blocklist<br/>public/synthetic pilot only]
    C -->|Yes| D{Quality fit<br/>for use case?}
    D -->|No| S3[STOP: quality sprint<br/>curated golden corpus]
    D -->|Yes| E{Access control<br/>matches sources?}
    E -->|No| S4[STOP: security design<br/>single-team pilot]
    E -->|Yes| F{Trace outputs<br/>to sources?}
    F -->|No| L1[LIMIT: citations required<br/>before wide rollout]
    F -->|Yes| L2[GO: proceed to<br/>technique selection]
```

## Key messages for leadership

1. **Copilot ≠ ready** — Productivity tools do not replace data ownership and classification policy.
2. **STOP is normal** — Most enterprises need a 4–8 week foundation sprint before scale.
3. **Safe pilot** — One domain, named steward, bounded corpus, no write-back to systems of record.
4. **GO means eligible** — Not automatic rollout; still requires eval, cost control, and guardrails.

## What we need from you

| Role | Decision |
|------|----------|
| Business | Named steward per pilot domain |
| Legal / risk | Classification rules for model inputs |
| IT / security | ACL model for retrieval |
| Sponsor | Accept narrow pilot scope if gates not met |

**Last reviewed:** 2026-06-29
