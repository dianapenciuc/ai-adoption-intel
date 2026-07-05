# McKinsey & analyst PDFs (local)

Drop PDFs here. The **weekly intelligence agent** (or you) produces a companion summary file for each PDF.

## Naming convention

| File | Purpose |
|------|---------|
| `report-name.pdf` | Original (you add; may be gitignored if large) |
| `report-name-summary.md` | Agent-written: one paragraph + takeaway list |

If `report-name-summary.md` is missing or older than the PDF, the agent regenerates it on the next weekly run (or when you ask to summarize McKinsey).

## Summary rules (agent)

1. Extract text with `pypdf` (`pip install pypdf` if needed).
2. Write **one paragraph** (≤150 words) + **5–10 bullet takeaways**.
3. **Do not** paste long excerpts or exhibit text from the PDF.
4. Include: source title, survey date/sample if visible, `Summarized: YYYY-MM-DD`.
5. Add a row under **Enterprise adoption & benchmarks** in [references.md](../references.md) pointing to the summary file.
6. Optionally add 2–3 bullets to [ORIENTATION.md](../ORIENTATION.md) §4 when trends are durable.

## Invoke manually

> Summarize the McKinsey PDF in `intelligence/mckinsey/`

Or run `@weekly-intelligence-scan` — it checks this folder automatically.
