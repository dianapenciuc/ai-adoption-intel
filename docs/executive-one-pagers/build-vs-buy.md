# Executive One-Pager: Build vs Buy

**Audience:** CIO, CFO, procurement  
**Source tree:** [build-vs-buy.md](../../decision-trees/build-vs-buy.md)

```mermaid
flowchart TD
    A[AI capability needed] --> B{Core business<br/>differentiator?}
    B -->|Yes| C{ML/platform<br/>2+ FTE?}
    B -->|No| D{Need value<br/>in under 3 months?}
    C -->|No| L1[Buy platform +<br/>light customization]
    C -->|Yes| E{Need deep control<br/>eval routing agents?}
    E -->|Yes| L2[Custom build<br/>framework + LLMOps]
    E -->|No| L3[Platform-native<br/>Databricks / Snowflake / cloud AI]
    D -->|Yes| F{Data residency /<br/>VPC required?}
    D -->|No| C
    F -->|Yes| L4[Enterprise managed<br/>private endpoints]
    F -->|No| L5[SaaS copilot /<br/>vertical AI]
```

## Key messages for leadership

1. **Not core → buy first** — Internal productivity rarely justifies custom agent platforms.
2. **Regulated → VPC** — SaaS terms and data residency drive managed private deployment.
3. **Build needs people** — Custom agents require sustained engineering and LLMOps, not a one-off project.
4. **Total cost** — Include inference, seats, integration, and change management — not license alone.

## Shortlist discipline

Always present **two options** with lock-in risk, cost driver, and who operates it in 18 months.

**Last reviewed:** 2026-06-29
