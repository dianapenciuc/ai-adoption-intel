# Decision Tree: Build vs Buy

**Purpose:** Choose custom engineering, enterprise platform, or managed SaaS.

**Prerequisite:** Technique chosen via [gen-ai-approach](gen-ai-approach.md) or [agentic-vs-automation](agentic-vs-automation.md).

**Entry question:** *Who will build, operate, and evolve this in 12–24 months?*

---

## Q1: Is this a differentiator for the business (core product/IP)?

| Answer | Path |
|--------|------|
| **Yes** | → Lean **build** (→ Q3) |
| **No** | → Q2 |

---

## Q2: Is time-to-value under 3 months a hard constraint?

| Answer | Path |
|--------|------|
| **Yes** | → Lean **buy / managed** (→ Q4) |
| **No** | → Q3 |

---

## Q3: Build path — Do you have sustained ML/platform engineering capacity (2+ FTE)?

| Answer | Path |
|--------|------|
| **No** | → **Leaf: Buy platform + light customization** |
| **Yes** | → Q5 |

### Leaf: Buy platform + light customization

- **Fit:** Internal copilots on M365/Google, CRM AI features, data platform native AI (Databricks, Snowflake)
- **Trade-off:** Faster; less control over model routing and eval

---

## Q4: Buy path — Is data residency / VPC / no-training contract required?

| Answer | Path |
|--------|------|
| **Yes** | → **Leaf: Enterprise managed (VPC/private)** |
| **No** | → **Leaf: SaaS copilot / vertical AI** |

### Leaf: Enterprise managed (VPC/private)

- **Fit:** Regulated, bank, health, defense
- **Stack:** Azure OpenAI in VNet, Bedrock VPC, self-hosted vLLM + gateway
- **Catalog tags:** `deployment=vpc`

### Leaf: SaaS copilot / vertical AI

- **Fit:** Knowledge worker productivity, non-core workflows
- **Examples:** Microsoft 365 Copilot, Glean, industry SaaS with AI layer
- **Watch:** Per-seat cost at scale; data processing terms

---

## Q5: Build path — Do you need deep control (custom eval, model routing, agent graphs)?

| Answer | Path |
|--------|------|
| **Yes** | → **Leaf: Custom build on framework** |
| **No** | → **Leaf: Platform-native (PaaS AI services)** |

### Leaf: Custom build on framework

- **Fit:** Product features, complex agents, multi-model strategy
- **Stack:** LangGraph/LlamaIndex + API gateway + vector DB + observability (Langfuse, Arize)
- **Cost:** Engineering + LLMOps; budget inference separately
- **Catalog tags:** `category=framework`, `build=high`

### Leaf: Platform-native (PaaS AI services)

- **Fit:** Strong data platform team, analytics-first AI
- **Stack:** Databricks AI Functions, Snowflake Cortex, BigQuery ML + Vertex
- **Trade-off:** Less agent flexibility; excellent governance integration

---

## Decision summary table

| Leaf | Build | Buy | Operate |
|------|-------|-----|---------|
| SaaS copilot | Low | High | Vendor |
| Enterprise VPC | Medium | High | Shared |
| Platform-native | Medium | Medium | Shared |
| Custom framework | High | Low | Client |

**Last reviewed:** 2026-06-29
