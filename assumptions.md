# Assumptions

Single list for the whole submission, extended section by section.

1. The CFO owns the NRR definition and the owner decisions, because NRR is a board metric. RevOps is consulted.
2. `mrr_usd` is already converted at a consistent FX rate. Not verified.
3. A `customer_id` identifies the same entity across billing and CRM (C-3 moving from self-service to enterprise suggests this).
4. Only closed month-ends are final. The current month is provisional.
5. The data in `mrr_monthly` is correct. This simplifies the case. I add tests and documentation to it but do not change its logic.
6. No separate customer dimension is available, so `fct_nrr_yoy` is built directly on the `mrr_monthly` source.
7. We can control which tables the assistant sees and give it instructions.
8. The Slack assistant queries Snowflake through Cortex Analyst, so it reads semantic views.
