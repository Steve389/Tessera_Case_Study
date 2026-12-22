# What would make me change my mind

Whatever I recommend, these are the facts that would change it. Assumptions 5, 7, 9, 10: see [assumptions.md](assumptions.md).

| My recommendation | What would change my mind | What I would do instead |
|---|---|---|
| Trust `mrr_monthly` and build `fct_nrr_yoy` on it | The day-1 checks fail (grain not unique, MRR does not reconcile to ARR/12, or unexplained overlapping products) | Follow the fail branch in [section 1](01_whats_going_on.md): fix it if quick, otherwise ship the definition and metadata and caveat the board number as provisional |
| Customer-level matching for the board number | The CFO decides the board reports NRR by product | Match on customer and product, accepting that product switches count as churn ([section 3](03_nrr_to_certify.md)) |
| Lapsed contracts in renewal (C-4) count as churn | The CFO decides on a grace period | Apply a seed list of renewal-pending customers, excluded or retained at last MRR |
| A new dbt model for NRR | dbt cannot be deployed before the pack locks | Ship the same SQL as a plain Snowflake view first. Move it to dbt, with tests and docs, after the board pack |
| Keep the assistant on, with NRR answers paused | The week-1 Slack review finds wrong answers on several metrics, or the assistant cannot be restricted to an allow-list of tables | Switch the assistant off until the semantic layer exists |
| Tell the CFO the assistant can be trusted on NRR | The five-question check ([section 4](04_trustworthy_assistant.md)) fails after metadata and rules are in place (especially question 5, the paraphrase), or its NRR answer differs from the dashboard | Keep NRR answers paused, fix the cause, and re-run all five questions before telling the CFO |

**What would not change my mind:** pressure to quote a number before the owner decisions are made. The number can be shared as provisional, with the decisions it depends on listed.
