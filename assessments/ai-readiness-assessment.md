# AI Readiness Assessment

Use before workshops. Score each section 1–5 (1 = ad hoc, 5 = mature). Trees use these scores as pre-filled answers.

**How to score:** See [Criteria explanations](#criteria-explanations) for what each question means, examples, and score anchors.

## Client profile

- Organization:
- Industry:
- Primary cloud:
- Engagement date:
- Use case (one sentence):

---

## 1. Data governance

| # | Question | Score 1–5 | Notes |
|---|----------|-----------|-------|
| 1.1 | Named data stewards per domain? | | |
| 1.2 | Data classification policy enforced? | | |
| 1.3 | Enterprise catalog (Collibra, Purview, Alation, etc.)? | | |
| 1.4 | Lineage available for critical datasets? | | |

**Section average:** ___

**Tree link:** [data-foundation-gate](../decision-trees/data-foundation-gate.md) — any item ≤2 → expect STOP nodes

---

## 2. Data quality & access

| # | Question | Score 1–5 | Notes |
|---|----------|-----------|-------|
| 2.1 | Quality rules on systems AI will read? | | |
| 2.2 | Retrieval ACL matches source systems? | | |
| 2.3 | Freshness SLAs for knowledge sources? | | |
| 2.4 | Vector/embeddings lifecycle documented? | | |

**Section average:** ___

**Tree link:** [data-foundation-gate](../decision-trees/data-foundation-gate.md) — Q3 (quality), Q4 (ACL); any item ≤2 → expect STOP or narrow pilot

---

## 3. Use case clarity

| # | Question | Score 1–5 | Notes |
|---|----------|-----------|-------|
| 3.1 | Success metric defined (time saved, accuracy, revenue)? | | |
| 3.2 | Failure impact understood (what if wrong)? | | |
| 3.3 | Scope bounded to one workflow/domain? | | |
| 3.4 | Executive sponsor named? | | |

**Section average:** ___

---

## 4. Engineering & operations

| # | Question | Score 1–5 | Notes |
|---|----------|-----------|-------|
| 4.1 | ML/platform engineering capacity? | | |
| 4.2 | LLMOps (eval, logging, cost monitoring)? | | |
| 4.3 | API/integration maturity for agents? | | |
| 4.4 | Security review process for AI features? | | |

**Section average:** ___

**Tree links:** [build-vs-buy](../decision-trees/build-vs-buy.md), [agentic-vs-automation](../decision-trees/agentic-vs-automation.md)

---

## 5. Risk & compliance

| # | Question | Score 1–5 | Notes |
|---|----------|-----------|-------|
| 5.1 | Regulatory constraints mapped (GDPR, AI Act, sector)? | | |
| 5.2 | Human oversight defined for high-impact decisions? | | |
| 5.3 | Vendor DPAs and no-training terms reviewed? | | |
| 5.4 | Incident response for AI failures? | | |

**Section average:** ___

---

## Criteria explanations

### 1. Data governance

#### 1.1 Named data stewards per domain?

**What we mean:** Each data domain the AI will use (finance, HR, product, customer, etc.) has a **named person** accountable for quality, access decisions, and approving what enters AI scope — not a shared mailbox or “the data team” in general.

**Examples:**
- **Good:** “Maria (Finance data steward) signs off on GL and billing tables used in the copilot.”
- **Weak:** “IT owns all data” with no domain owner for the pilot corpus.

**Scoring:** **1** = no stewards identified · **3** = stewards for pilot domains only · **5** = stewards documented in catalog/governance forum for all domains in scope

---

#### 1.2 Data classification policy enforced?

**What we mean:** Data is labeled by sensitivity (e.g. public / internal / confidential / regulated) and **rules are applied** — especially for what may enter LLM prompts, embeddings, logs, and training.

**Examples:**
- **Good:** Confidential HR data blocked from external APIs; internal-only tag enforced in Purview before indexing.
- **Weak:** Policy PDF exists but teams upload everything to the pilot SharePoint folder.

**Scoring:** **1** = no policy or purely advisory · **3** = policy + partial enforcement on pilot sources · **5** = classification enforced with technical controls and audit

---

#### 1.3 Enterprise catalog (Collibra, Purview, Alation, etc.)?

**What we mean:** A **central inventory** of datasets and assets — owners, definitions, sensitivity, and often quality/lineage links — so AI teams know what they are allowed to use.

**Examples:** Microsoft Purview scanning key lakes; Collibra business glossary for customer metrics; Alation on the warehouse.

**Scoring:** **1** = no catalog; shadow spreadsheets · **3** = catalog for some systems; AI corpus not fully registered · **5** = pilot sources registered with owners, classification, and consumers documented

---

#### 1.4 Lineage available for critical datasets?

**What we mean:** You can trace **where data came from and how it was transformed** (source system → pipeline → table → report/AI index). Needed for debugging wrong answers, audits, and impact analysis when upstream changes.

**Examples:**
- **Good:** “This RAG chunk traces to SharePoint doc v3 → ETL job X → embedding run 2026-06-28.”
- **Weak:** Nobody knows which nightly job feeds the chatbot’s product table.

**Scoring:** **1** = unknown lineage · **3** = lineage for main pilot tables/docs · **5** = end-to-end lineage for all AI-critical assets, used in incidents

---

### 2. Data quality & access

#### 2.1 Quality rules on systems AI will read?

**What we mean:** Automated or documented checks that data is **fit for the AI use case** on the **specific sources** the pilot uses — not enterprise-wide perfection.

**Checks often include:** required fields populated; valid formats; duplicates; referential consistency; acceptable null rates.

**Examples:** dbt tests on warehouse tables; Great Expectations in pipelines; steward checklist before a folder enters RAG.

**Scoring:** **1** = no rules; known bad data · **3** = rules on some sources; manual triage · **5** = scheduled rules; critical failures block indexing or flag “not AI-ready”

---

#### 2.2 Retrieval ACL matches source systems?

**ACL (access control list):** rules for **who may see which data** (by user, group, role, or attribute).

**What we mean:** AI search/RAG/copilot must return **only** documents and rows the user could access in the source (SharePoint, Snowflake, CRM, etc.). Enforcement happens **at retrieval/query time**, not only in the original app.

**Why it matters:** A flat vector index without per-document filtering lets any user retrieve any indexed content — a common pilot security failure.

**Examples:**
- **Match:** Analyst sees only SharePoint libraries they already have access to.
- **Mismatch:** HR user’s answer cites Executive Compensation docs they cannot open in the browser.
- **Mismatch:** Agent joins contracts + billing; user sees rows outside their region.

**Scoring:** **1** = broad index / unknown · **3** = ACL on some sources; gaps documented · **5** = all retrieval paths enforce source-aligned ACL; role-tested

**See also:** [ACL](../intelligence/GLOSSARY.md#acl-access-control-list), [platform-level ACL](../intelligence/GLOSSARY.md#platform-level-acl)

---

#### 2.3 Freshness SLAs for knowledge sources?

**SLA (service level agreement):** here, the **maximum acceptable age** of data before it is stale for the use case — measurable, with owners.

**What we mean:** For each source, you know **how often it must update** and whether the **index/embeddings** rebuild within that window.

**Examples:**
- Product catalog: source daily; index ≤24h lag.
- Policy handbook: ≤30 days from HR publish to index.
- Support KB: critical articles ≤4 hours after resolution.
- **No SLA:** “We uploaded PDFs once at pilot start.”

**Scoring:** **1** = no freshness targets · **3** = SLAs for main sources; manual refresh · **5** = SLAs monitored; automated sync/re-index

---

#### 2.4 Vector/embeddings lifecycle documented?

**Embeddings:** numeric representations of text for semantic search. **Vector store:** database of embeddings + pointers to source chunks.

**What we mean:** Written process for **create → update → version → delete**: re-embed on doc change; remove vectors when source deletes; legal hold; audit retention.

**Examples:**
- **Good:** Nightly sync drops deleted files; edits re-embed within 24h; full re-index on template change.
- **Bad:** Manual re-uploads; deleted source docs still retrievable months later.

**Scoring:** **1** = ad hoc · **3** = informal runbook · **5** = documented lifecycle with owners, triggers, deletion/hold behavior

---

### 3. Use case clarity

#### 3.1 Success metric defined (time saved, accuracy, revenue)?

**What we mean:** Before building, the team agrees **how success is measured** with a number or threshold — not “make people more productive.”

**Examples:**
- “Reduce L1 ticket handle time by 20% within 6 months.”
- “Policy Q&A accuracy ≥90% on golden set of 200 questions.”
- “Cut contract review first-pass time from 4h to 2h for standard NDAs.”

**Scoring:** **1** = no metric · **3** = qualitative goals only · **5** = quantitative metric, baseline captured, review date set

---

#### 3.2 Failure impact understood (what if wrong)?

**What we mean:** Stakeholders have thought through **harm if the AI is wrong** — customer impact, financial loss, compliance, reputation — and that drives guardrails (HITL, scope limits, no auto-send).

**Examples:**
- **Understood:** “Wrong medical coding suggestion → claim denial; human must approve every code.”
- **Not understood:** “It’s just internal chat” while answers influence pricing emails to customers.

**Scoring:** **1** = not discussed · **3** = informal awareness · **5** = documented failure modes; drives design (citations, approval gates, blocked actions)

---

#### 3.3 Scope bounded to one workflow/domain?

**What we mean:** The pilot targets **one clear workflow or domain** (e.g. IT service desk, NDA review, sales FAQ) — not “AI for the whole company.”

**Examples:**
- **Bounded:** “Copilot for Tier-1 IT reset-password and VPN FAQs only.”
- **Unbounded:** “Enterprise knowledge assistant for all departments and all document types.”

**Scoring:** **1** = vague omnibus scope · **3** = primary workflow named; some creep · **5** = written scope boundary; out-of-scope list agreed with sponsor

---

#### 3.4 Executive sponsor named?

**What we mean:** A **specific senior leader** is accountable for the initiative — typically C-level, SVP/VP, or a director with **budget and cross-functional authority** — not only a technical champion.

The sponsor **owns prioritization**: removes blockers between IT, legal, data, and business; secures funding; communicates why the org is doing this; stays engaged past the demo.

**Not a sponsor:** enthusiastic product manager with no budget; external consultant; “AI task force” with no single decision-maker.

**Examples:**
- **Good:** “CIO sponsors internal copilot; monthly steering with data, security, and HR leads; committed headcount for Q3 scale decision.”
- **Good:** “CFO sponsors finance close assistant; owns dispute when audit objects to data scope.”
- **Weak:** “Digital team is excited” — no exec on hook when legal or security says no.
- **Weak:** Sponsor named on slide deck but absent from governance meetings.

**Why it matters:** Pilots stall without ownership of decisions and measurement (common in enterprise agent surveys). Sponsors who role-model use and fund scale correlate with reported value.

**Scoring:** **1** = no named sponsor · **3** = sponsor named but passive or delegate without authority · **5** = active sponsor in governance cadence with budget and escalation path documented

---

### 4. Engineering & operations

#### 4.1 ML/platform engineering capacity?

**What we mean:** People who can **build and operate** AI solutions — integrations, pipelines, eval, deployment — not only consume SaaS. Includes data engineers, ML engineers, or strong platform devs with AI project time allocated.

**Examples:** Dedicated 0.5–2 FTE for pilot; existing platform team with LangChain/Bedrock experience; partner SI filling gap with knowledge transfer plan.

**Scoring:** **1** = no capacity; wishful no-code only · **3** = part-time individuals; hero dependency · **5** = named team/capacity plan through scale; backup coverage

---

#### 4.2 LLMOps (eval, logging, cost monitoring)?

**LLMOps:** practices to run LLM systems in production — **evaluation** (golden sets, regression), **logging/traces** (prompts, retrieval, tool calls), **cost and latency** monitoring, versioning.

**Examples:**
- Golden Q&A set run before each prompt/model change.
- Logs show which documents were retrieved for audit.
- Dashboard for token spend by app/team.

**Scoring:** **1** = none · **3** = manual spot checks; basic logs · **5** = automated eval gate; retained traces; cost alerts

---

#### 4.3 API/integration maturity for agents?

**What we mean:** Systems the AI must call (ticketing, CRM, warehouse, email) expose **stable APIs or integration patterns** with auth, rate limits, and sandbox — agents need reliable tool access.

**Examples:**
- **Mature:** ServiceNow API with OAuth; documented schemas; non-prod environment for agent testing.
- **Immature:** Only UI automation; no API for write-back; “we’ll RPA it later.”

**Scoring:** **1** = no APIs for core workflow · **3** = read APIs; writes manual · **5** = documented APIs + auth + test env for all agent tools in scope

---

#### 4.4 Security review process for AI features?

**What we mean:** A defined path for **security/architecture review** before AI features reach users — data flows, model provider, prompt injection, egress, secrets, third-party terms.

**Examples:** AI added to security review checklist; threat model for RAG data leakage; pen test or red-team for customer-facing bot.

**Scoring:** **1** = no process · **3** = informal review for some launches · **5** = mandatory AI review gate with templates and sign-off before production

---

### 5. Risk & compliance

#### 5.1 Regulatory constraints mapped (GDPR, AI Act, sector)?

**What we mean:** Known **legal and sector rules** that apply to the use case (GDPR, EU AI Act, HIPAA, financial conduct, etc.) — documented with gaps and owners, not discovered at audit.

**Examples:** EU customer chatbot → Article 50 transparency; hiring tool → high-risk AI obligations; health data → HIPAA BAA and minimum necessary.

**Scoring:** **1** = not considered · **3** = high-level list; legal not engaged · **5** = mapped constraints with legal/compliance sign-off on pilot design

---

#### 5.2 Human oversight defined for high-impact decisions?

**HITL (human in the loop):** a person must review or approve before consequences occur.

**What we mean:** For decisions that matter (money, legal, safety, external comms), rules define **when a human must approve** — not optional “user discretion.”

**Examples:** Agent drafts email but cannot send without human click; loan denial always human-reviewed; low-risk internal summary auto-allowed.

**Scoring:** **1** = fully automatic on high-impact paths · **3** = informal “people should check” · **5** = documented HITL matrix by action type and risk level

---

#### 5.3 Vendor DPAs and no-training terms reviewed?

**DPA (data processing agreement):** contract governing how a vendor processes your data under privacy law.

**What we mean:** Model/API vendors reviewed for **data use, retention, subprocessors, training opt-out**, and region — especially before confidential data in prompts.

**Examples:** Azure OpenAI enterprise terms with no training; reviewed subprocessor list; blocked consumer ChatGPT for company IP.

**Scoring:** **1** = consumer tools / unknown terms · **3** = enterprise contract; not all apps reviewed · **5** = DPAs and no-training confirmed for every AI vendor in scope; procurement checklist

---

#### 5.4 Incident response for AI failures?

**What we mean:** Plan for when AI **causes harm or near-miss** — wrong customer message, data leak, outage, policy violation: who declares incident, disables feature, notifies legal/comms, preserves logs.

**Examples:** Runbook to disable copilot plugin; retention of retrieval logs for 90 days; post-incident review template.

**Scoring:** **1** = no plan · **3** = generic IT incident process only · **5** = AI-specific playbooks; owners; tested drill or tabletop

---

## Interpretation

| Overall pattern | Recommendation |
|-----------------|----------------|
| Governance ≤2 | Data foundation program before scale; pilot only |
| Quality & access ≤2 | Quality sprint or ACL fix before RAG/agents; curated corpus only |
| Use case clarity ≤2 | Narrow scope; name sponsor; define metrics before build |
| Governance ≥3, Engineering ≤2 | Buy/managed path; SaaS or platform-native |
| Governance ≥3, Engineering ≥3 | Custom build viable; run full decision trees |
| Risk ≤2 | No autonomous external actions; HITL mandatory |

## Next steps

1. Run applicable decision trees in `decision-trees/`
2. Shortlist from `catalog/solution-catalog.csv`
3. Document path in engagement ADR
