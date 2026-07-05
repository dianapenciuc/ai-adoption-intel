# Decision Tree: Agentic vs Automation

**Purpose:** Decide whether the solution needs an LLM **agent** (reasoning + tool use) or **workflow automation** (deterministic steps).

**Prerequisite:** [data-foundation-gate](data-foundation-gate.md); APIs or integrations identified.

**Entry question:** *What happens when the input varies — can fixed rules handle it?*

---

## Q1: Is the process fully specifiable as IF/THEN steps with stable inputs?

| Answer | Path |
|--------|------|
| **Yes** | → **Leaf: Workflow automation (no agent)** |
| **No** | → Q2 |
| **Mostly** | → **Leaf: Hybrid — automation core + LLM for exceptions** |

### Leaf: Workflow automation (no agent)

- **Fit:** Invoice routing, file transforms, scheduled ETL, approval chains
- **Stack:** Power Automate, n8n, Temporal, Camunda, iPaaS
- **Why not agent:** Cost, unpredictability, harder audit
- **Catalog tags:** `category=automation`

### Leaf: Hybrid

- **Fit:** 80% rule-based, 20% unstructured (email intent, document classification)
- **Stack:** Workflow engine + LLM node for classification/extraction only
- **Guardrail:** LLM output validated before side effects

---

## Q2: Does the task require multi-step reasoning with tool/API calls?

| Answer | Path |
|--------|------|
| **No** | → **Leaf: Single-shot LLM (prompt or RAG)** |
| **Yes** | → Q3 |

### Leaf: Single-shot LLM

- **Fit:** Summarize, extract fields, draft text, answer question
- **See:** [gen-ai-approach](gen-ai-approach.md)

---

## Q3: Can errors cause irreversible or high-cost actions? (payments, deletes, external comms)

| Answer | Path |
|--------|------|
| **Yes** | → Q4 (human-in-the-loop required) |
| **No** | → Q5 |

---

## Q4: Human-in-the-loop — Is approval latency acceptable?

| Answer | Path |
|--------|------|
| **Yes** | → **Leaf: Agent with HITL** |
| **No** | → **Leaf: Narrow automation + LLM assist only** |

### Leaf: Agent with HITL

- **Fit:** Research copilot, draft-then-approve publishing, suggested ERP entries
- **Stack:** LangGraph / Semantic Kernel / Copilot Studio with approval steps
- **Required:** Action logs, rollback, role-based approval

### Leaf: Narrow automation + LLM assist only

- **Fit:** Real-time workflows where autonomy is too risky
- **Action:** LLM suggests; deterministic service executes after approval

---

## Q5: Low-risk agent — Do you have observability (traces, evals, cost caps)?

| Answer | Path |
|--------|------|
| **No** | → **STOP — Build LLMOps first** |
| **Yes** | → Q6 |

### STOP — Build LLMOps first

- **Gap:** Agents fail silently, loop, or burn tokens
- **Minimum:** Trace each tool call; golden tasks; max steps/token budget

---

## Q6: Single agent or multi-agent?

| Answer | Path |
|--------|------|
| **Single domain, <5 tools** | → **Leaf: Single agent** |
| **Multiple specialties, parallel work** | → **Leaf: Multi-agent (caution)** |

### Leaf: Single agent

- **Fit:** Most enterprise pilots — one planner, defined toolset
- **Stack:** LangGraph, Semantic Kernel, OpenAI Assistants API, Bedrock Agents
- **Catalog tags:** `category=agent`

### Leaf: Multi-agent (caution)

- **Fit:** Research, software generation with review agent — rarely ops workflows
- **Risks:** Coordination cost, debugging, duplicated context
- **Rule:** Prove single-agent first; split roles only with clear interfaces

---

## Anti-patterns to call out in workshops

| Client says | Consultant response |
|-------------|---------------------|
| "We want agents everywhere" | Start with one workflow; measure task success rate |
| "Agent replaces our BPM" | BPM for compliance path; agent for unstructured slice |
| "Autonomous customer refunds" | HITL or rule caps until eval proves reliability |

**Last reviewed:** 2026-06-29
