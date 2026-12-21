# Later: model consolidation, semantic layer, context layer, evals

Not for the two weeks before the board pack. This is the long-term fix behind the quick fixes. It assumes Snowflake and dbt. Assumptions 6, 8, 12: see [assumptions.md](assumptions.md).

## 0. Model consolidation
`fct_nrr_yoy` ([section 3](03_nrr_to_certify.md)) is the quick fix. Longer term, fix or replace `mrr_monthly` with one documented and tested customer-month model that also carries:
- `mrr_usd_12m_ago` for each customer-month.
- Renewal columns from the CRM (status, expected close date), so a lapsed contract in negotiation is visible and not just a zero. Once these exist, a grace period for pending renewals becomes a rule on these columns, replacing the manual seed list.

NRR then becomes a plain metric: sum of `mrr_usd` divided by sum of `mrr_usd_12m_ago`, where `mrr_usd_12m_ago > 0`. NRR itself is not stored in the model, because it is a period-level ratio and the model's grain is customer and month. `fct_nrr_yoy` can then be retired or become a thin view.

## 1. Semantic layer
Snowflake semantic views on top of the consolidated model, read by Cortex Analyst.
- **Metrics defined once:** NRR, with synonyms ("net revenue retention", "revenue retention") and the definition in the metric comment.
- **Rules for the assistant:** closed months only, state the comparison, no per-motion split unless certified.
- **Verified queries:** question-and-SQL pairs, starting with the five questions from [section 4](04_trustworthy_assistant.md).

## 2. Evals
An automated job that asks the assistant each verified question and compares the answer to the expected one. It runs on any change to the assistant's instructions, model or source tables. It starts with the five questions and grows from every wrong answer reported in Slack.

**Prerequisite: a question log.** If none exists, create `assistant_question_log` with: timestamp, user, question, generated SQL, tables used, answer text, certified source (yes/no), reported wrong (yes/no), reviewer verdict, and correct SQL. It is built from Slack events (question and answer) joined with Snowflake query history (the SQL). A wrong-answer report becomes a reviewed case, and each confirmed case becomes a verified query and an eval case.

## 3. Context layer (free text)
Knowledge about the business that is not about how to compute a number, such as CRM notes and finance commentary. The `dbt-context-engineering` package can chunk, embed and classify it. The assistant retrieves passages next to the SQL result and cites them. Numbers come only from the semantic layer, explanations only from cited text.

## Build order
Question log (cheap, start early, since evals need its history), then consolidated model, then semantic layer, then evals, then free-text context. Each step is useful on its own. Evals come before free-text context because they protect everything built before it.
