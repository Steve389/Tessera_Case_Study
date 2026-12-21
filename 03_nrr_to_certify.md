# The NRR I would certify

Definition: see [02_nrr_definition.md](02_nrr_definition.md). Assumptions 2, 3, 4, 5, 6, 10, 11: see [assumptions.md](assumptions.md).

## Decision: a new model on top of `mrr_monthly`

I add one dbt model, `fct_nrr_yoy`. `mrr_monthly` itself is not changed.

Why a new model and not just a verified query or a change to `mrr_monthly`:

- **One definition, two consumers.** Finance's dashboard and the assistant must read the same logic. A model gives both one governed table to read. A golden query would still leave two copies of the SQL that can drift apart.
- **The definition does not fit the raw table.** The agreed rules (customer-level matching, cohort, closed month-ends only) are not properties of `mrr_monthly`. Its grain is customer, month and motion, and it must stay that way for other uses.
- **Smaller blast radius.** `mrr_monthly` has other consumers. A new model changes none of them, which matters two weeks before the board pack.
- **Testable and documented in one place.** The tests and the definition live next to the logic that implements them.

I assume `mrr_monthly` passes the day-1 checks in [section 1](01_whats_going_on.md) (assumption 5), so I add tests and documentation to it but do not change its logic. If it fails, see the fail branch in section 1.

## SQL (Snowflake / dbt)

```sql
-- models/marts/fct_nrr_yoy.sql
with customer_month as (            -- rule 3: customer level, all motions (default, owner decision pending)
    select customer_id, month_end, sum(mrr_usd) as mrr_usd
    from {{ source('analytics', 'mrr_monthly') }}
    group by 1, 2
),
last_closed as (                    -- rule 4: closed month-ends only
    select last_day(dateadd(month, -1, current_date)) as month_end
),
cohort as (                         -- rule 1: customers with MRR > 0 at P-1
    select customer_id, month_end as base_month_end, mrr_usd as base_mrr
    from customer_month
    where mrr_usd > 0
)
select
    last_day(dateadd(year, 1, c.base_month_end))                as period_end,
    sum(c.base_mrr)                                             as base_mrr_usd,
    sum(coalesce(p.mrr_usd, 0))                                 as retained_mrr_usd,  -- rule 2: churn = 0. Default: lapsed contracts (e.g. C-4) count as churn; owner decision pending, see 02
    sum(coalesce(p.mrr_usd, 0)) / nullif(sum(c.base_mrr), 0)    as nrr,
    count(*)                                                    as cohort_customers,
    count_if(p.customer_id is null)                              as churned_customers,            -- no row at P
    count_if(p.mrr_usd = 0)                                      as downgraded_to_free_customers  -- row at P with 0 MRR
from cohort c
left join customer_month p
  on  p.customer_id = c.customer_id
  and p.month_end   = last_day(dateadd(year, 1, c.base_month_end))
where last_day(dateadd(year, 1, c.base_month_end)) <= (select month_end from last_closed)
group by 1
```

Quarter-end values (Q3 = Sep 30) are read from this table. A per-motion split is out of scope for now.

## What changes if the CFO decides differently

The model implements the defaults, because the decisions are not made at submission time. If the decisions arrive before the build, as planned, the model implements them instead.

| If the CFO decides | What changes in `fct_nrr_yoy` |
|---|---|
| A pending renewal is not churn and is **excluded** from the cohort | Anti-join the cohort against a seed list of renewal-pending customers (from Sales) |
| A pending renewal is **retained at its last MRR** | Same list, but add their last MRR to the numerator |
| NRR is reported **by product** for the board | Match on customer and product instead of customer only (a bigger change: it alters the join) |

## How each sample customer is treated (Sep 2025 to Sep 2026)

| Customer | Base | Now | Treatment |
|---|---|---|---|
| C-1 | 300 | 500 | Expansion |
| C-2 | 200 | 0 | Churn |
| C-3 | 400 | 2,400 | Expansion (the motion switch is ignored) |
| C-4 | 3,000 | 0 | Churn by default (owner decision, see definition) |
| C-5 | 10,000 | 12,500 | Expansion |
| C-6 | 150 | 0 | Contraction (free plan), not a lost customer |
| C-7 | not in cohort | 250 | Excluded as new or returning |

Illustration on the sample only: 15,400 / 14,050 is about 109.6%.

## Changes to `mrr_monthly`

No logic changes. I add tests and documentation only.

## Tests

On `mrr_monthly` (source):
- Unique on `customer_id` + `month_end` + `motion`.
- Not null on the key columns and `mrr_usd`.
- `motion` is `self_service` or `enterprise`.
- `mrr_usd` is 0 or more.
- Freshness: the latest `month_end` is the current month.
- Reconciliation: MRR by motion at the latest closed month is within tolerance of ARR/12 (about $6.2M self-service, $9.0M enterprise).
- Warn only: customers with gaps in their month series (legitimate for lapses and returns, e.g. C-4 and C-7), and customers with more than one motion in the same month (expected only around a switch).

On `fct_nrr_yoy`:
- `period_end` is unique.
- `nrr` is between 0 and a sanity ceiling.
- `cohort_customers` is above 0.
- No `period_end` after the last closed month.

## Metadata and tests (dbt yml)

Prototype of the documentation and tests that ship with the model. The unique-combination, range and recency tests come from `dbt_utils` (assumption 11). The descriptions only reach the assistant if dbt writes them to Snowflake as table and column comments, so the project enables `+persist_docs: {relation: true, columns: true}` (assumption 7).

```yaml
# models/sources.yml
sources:
  - name: analytics
    tables:
      - name: mrr_monthly
        description: >
          Monthly recurring revenue in USD. One row per customer, month-end and motion.
          A customer has a row only for months with a subscription or contract, including
          the free plan (mrr_usd = 0). The current month is included, refreshed nightly,
          and provisional until the month closes.
        data_tests:
          - dbt_utils.unique_combination_of_columns:
              combination_of_columns: [customer_id, month_end, motion]
          - dbt_utils.recency:
              datepart: month
              field: month_end
              interval: 1
        # singular tests in tests/: assert_mrr_reconciles_to_arr.sql,
        # assert_no_customer_month_gaps.sql (warn), assert_single_motion_per_customer_month.sql (warn)
        columns:
          - name: customer_id
            description: Customer identifier, shared across billing and CRM.
            data_tests: [not_null]
          - name: month_end
            description: Last day of the month the row describes.
            data_tests: [not_null]
          - name: motion
            description: Sales motion, self_service (billing system) or enterprise (CRM contract).
            data_tests:
              - accepted_values: {values: [self_service, enterprise]}
          - name: mrr_usd
            description: Monthly recurring revenue converted to USD. 0 on the free plan.
            data_tests:
              - not_null
              - dbt_utils.accepted_range: {min_value: 0}

# models/marts/fct_nrr_yoy.yml
models:
  - name: fct_nrr_yoy
    description: >
      Certified year-over-year Net Revenue Retention, one row per closed month-end.
      NRR = MRR at period_end of customers who paid one year earlier, divided by their
      MRR one year earlier. Churned customers count as 0, new and returning customers are
      excluded, and MRR is summed per customer across motions. Owner: CFO.
      Full definition in 02_nrr_definition.md.
    data_tests:
      - dbt_utils.expression_is_true:
          expression: "period_end <= last_day(dateadd(month, -1, current_date))"
    columns:
      - name: period_end
        description: Month-end NRR is measured at. The base month is one year earlier. Quarter-end rows give quarterly NRR.
        data_tests: [unique, not_null]
      - name: base_mrr_usd
        description: MRR of the cohort one year earlier. The denominator.
        data_tests: [not_null]
      - name: retained_mrr_usd
        description: MRR at period_end of the cohort customers only. Churned customers add 0. The numerator.
        data_tests: [not_null]
      - name: nrr
        description: retained_mrr_usd / base_mrr_usd as a ratio (1.04 = 104%). Includes expansion, so it can exceed 1.
        data_tests:
          - dbt_utils.accepted_range: {min_value: 0, max_value: 3}
      - name: cohort_customers
        description: Customers with MRR > 0 one year earlier.
        data_tests:
          - dbt_utils.accepted_range: {min_value: 1}
      - name: churned_customers
        description: Cohort customers with no row at period_end.
      - name: downgraded_to_free_customers
        description: Cohort customers with a row at period_end and 0 MRR. Contraction, not churn.
```
