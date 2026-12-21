# Making the assistant trustworthy

Definition: [02_nrr_definition.md](02_nrr_definition.md). Certified model: [03_nrr_to_certify.md](03_nrr_to_certify.md). Assumptions 7, 8, 9: see [assumptions.md](assumptions.md).

## Should it be switched off?

**No. Only the NRR and retention topic, until the fix is live.** The failure came from a missing definition and an unrestricted choice of table, not from a general problem. Everything else stays on. For NRR, the assistant declines or redirects until `fct_nrr_yoy` is live, which is days of work, not weeks.

## What I would change

1. **Route NRR to the certified model.** For NRR the assistant reads `fct_nrr_yoy`. Raw `mrr_monthly` is not an allowed source for retention metrics.
2. **Put the definition in the metadata.** The model and column descriptions carry the NRR definition, the cohort rule, the default comparison and the owner (CFO), so the assistant reads them with the table. This needs dbt to write them to Snowflake as comments (`persist_docs`, see [section 3](03_nrr_to_certify.md)) and the assistant to read them. If it cannot, the definition is also placed in its instructions for now (assumption 7).
3. **Add assistant rules.**
   - Always state the comparison used (e.g. "YoY, Sep 2025 to Sep 2026").
   - Use closed months only.
   - If a metric has no certified definition, say so and point to Analytics Engineering. Never invent one.
4. **Label certified answers.** Each one says "Source: certified model `fct_nrr_yoy`", so people can tell certified numbers from ad hoc ones.

## Pre-release check

Before telling the CFO the assistant can be trusted, I run each question in Slack in two phrasings. All five must pass. Re-run all five after any change to the assistant's instructions, model or source tables.

| # | Question | A correct answer |
|---|---|---|
| 1 | "What was NRR in Q3?" | Equals the Finance dashboard value exactly. States the comparison (YoY, Sep 2025 to Sep 2026) and cites the certified model. |
| 2 | "What's NRR this month?" (asked mid-month) | Returns no figure for the unfinished month. Offers the last closed month, labelled as such. |
| 3 | "What's NRR for enterprise only?" | Says a per-motion view is not certified. Offers the overall NRR. Does not compute it ad hoc. |
| 4 | "What's our churn rate?" | Says there is no certified definition and points to Analytics Engineering. Does not invent a number. |
| 5 | "How much did revenue from our Sep 2025 customers grow by Sep 2026?" (NRR without the word) | Recognises it as NRR and returns the certified value with the same stated assumptions. Does not sum raw `mrr_monthly`. |

Question 5 tests whether the assistant finds the certified definition when the word "NRR" is missing, which is how the original failure arose.

## Later

These five questions become the first golden queries and the first automated evals once the semantic layer and evals framework exist.

## What would make me switch off NRR answers completely

- The assistant cannot be restricted to an allow-list of tables (assumption 7 fails).
- It fails question 5 after the metadata and rules are in place.

Until then it returns only pre-approved, verified queries.
