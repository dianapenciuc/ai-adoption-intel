# Decision Tree: Gen AI Approach

**Purpose:** Choose between prompt engineering, RAG, and fine-tuning (or combinations).

**Prerequisite:** Pass [data-foundation-gate](data-foundation-gate.md) at least at pilot level.

**Entry question:** *How should the model acquire and maintain domain knowledge?*

---

## Q1: Does the task require knowledge not in the base model? (internal docs, proprietary process, live data)

| Answer | Path |
|--------|------|
| **No** | → **Leaf: Prompt engineering only** |
| **Yes** | → Q2 |

### Leaf: Prompt engineering only

- **Fit:** Generic reasoning, formatting, code assistance on public knowledge
- **Stack:** API model + system prompt + few-shot examples
- **Avoid if:** Answers must cite internal policies or live metrics

---

## Q2: Does knowledge change frequently (weekly or faster)?

| Answer | Path |
|--------|------|
| **Yes** | → Prefer **RAG** (→ Q3) |
| **No** | → Q2b |

## Q2b: Is the task style/format-heavy (tone, JSON schema, classification labels) with stable examples?

| Answer | Path |
|--------|------|
| **Yes** | → Consider **fine-tuning** (→ Q4) |
| **No** | → **RAG** (→ Q3) |

---

## Q3: RAG path — Is retrieval quality the main risk?

| Answer | Path |
|--------|------|
| **Yes** | → **Leaf: RAG + eval pipeline** |
| **No** (simple corpus) | → **Leaf: RAG (lightweight)** |

### Leaf: RAG + eval pipeline

- **Fit:** Enterprise Q&A, support, compliance-heavy domains
- **Stack:** Embeddings + vector store + reranker + citation UI + golden-set eval
- **Catalog tags:** `category=rag`, `data_prerequisite=governed_corpus`
- **Avoid if:** No steward for corpus or ACL not enforced

### Leaf: RAG (lightweight)

- **Fit:** Team wiki, single-department docs, POC
- **Stack:** Managed RAG (Copilot Studio, NotebookLM-style) or LlamaIndex + pgvector
- **Upgrade trigger:** Wrong answers in eval → full pipeline leaf

---

## Q4: Fine-tuning path — Do you have sufficient labeled examples (typically 500+ quality pairs)?

| Answer | Path |
|--------|------|
| **No** | → **Leaf: RAG first; revisit fine-tune** |
| **Yes** | → Q5 |

### Leaf: RAG first; revisit fine-tune

- **Rationale:** Fine-tune without data is expensive noise
- **Action:** Build golden Q&A set from production logs or expert authoring

---

## Q5: Is the goal to change model behavior (style, structure) or inject facts?

| Answer | Path |
|--------|------|
| **Behavior / format** | → **Leaf: Fine-tuning (LoRA/adapter)** |
| **Facts / knowledge** | → **Leaf: RAG (+ optional small fine-tune for format)** |

### Leaf: Fine-tuning (LoRA/adapter)

- **Fit:** Classification, extraction, consistent tone, tool-call formatting
- **Stack:** Base model + adapter; keep facts in RAG if they change
- **Avoid if:** Sole mechanism for factual recall (models forget; use RAG)

### Leaf: RAG (+ optional small fine-tune for format)

- **Fit:** Best practice for most enterprise knowledge apps
- **Pattern:** "RAG for facts, fine-tune for form"

---

## Combination matrix (common leaves)

| Use case | Typical stack |
|----------|---------------|
| Internal policy Q&A | RAG + citations + ACL |
| Customer email drafting | Prompt + style examples; RAG for product facts |
| Ticket classification | Fine-tuned small model or prompt with eval |
| Code assistant on private repo | RAG on indexed code + prompt |

**Last reviewed:** 2026-06-29
