# Assumptions

Single list for the whole submission, extended section by section.

1. The CFO owns the NRR definition and the owner decisions, because NRR is a board metric. RevOps is consulted.
2. `mrr_usd` is already converted at a consistent FX rate. Not verified.
3. A `customer_id` identifies the same entity across billing and CRM (C-3 moving from self-service to enterprise suggests this).
4. Only closed month-ends are final. The current month is provisional.
5. `mrr_monthly` passes the day-1 checks (see the fail branch in [section 1](01_whats_going_on.md)). If so, I add tests and documentation to it but do not change its logic.
6. No separate customer dimension is available, so `fct_nrr_yoy` is built directly on the `mrr_monthly` source.
7. We can control which tables the assistant sees and give it instructions. The assistant can read Snowflake table and column comments; if it cannot, the NRR definition is also placed in its instructions for now.
8. The Slack assistant queries Snowflake through Cortex Analyst, so it reads semantic views.
9. The assistant gives acceptable answers on metrics other than NRR. Not verified; it is checked in week 1 by a half-day review of its answers on board-relevant metrics.
10. The model implements the CFO's decisions on C-4 and the customer-level rule once they are made (expected on days 1-2). The defaults (C-4 counts as churn, customer-level matching) apply only if no decision arrives before the build. If a grace period is chosen, a seed list of renewal-pending customers from Sales is the quick workaround.
11. `dbt_utils` is available in the dbt project.
12. The assistant's questions and answers can be retrieved from Slack history and Snowflake query history. A proper log table does not exist yet.
