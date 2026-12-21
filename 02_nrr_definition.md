# NRR definition

Assumptions 1, 2, 3, 4, 10: see [assumptions.md](assumptions.md).

**Net Revenue Retention (NRR)** is the share of recurring revenue kept from a fixed group of customers after a period of time, including upgrades, downgrades and cancellations, and excluding new customers.

## Formula

Period end `P`, base month `P-1`:

```
NRR = Sum of MRR at P for customers in the cohort
      / Sum of MRR at P-1 for the same cohort

Cohort = every customer with MRR > 0 at P-1
```

## Rules

1. **Cohort:** customers paying at P-1. Customers who join later, including returning ones, are excluded.
2. **Churn:** churned cohort customers stay in the denominator and add $0 to the numerator.
3. **Customer level:** MRR is summed per customer across all motions. A switch from self-service to enterprise counts as expansion, not churn.
4. **Month-ends:** only closed month-ends count. The current month is provisional and must be labelled as such.
5. **Default comparison:** "Q3 NRR" means the Q3 quarter-end against the same quarter-end one year earlier (YoY). Any other comparison (QoQ, MoM) must be stated explicitly. The assistant states the comparison it used.
6. **Currency:** USD, as stored in `mrr_monthly`.

## Decided by data (me)

Rules 1-6 above, plus: a downgrade to the free plan is contraction, not churn.

## Owner decisions

Owner: CFO (assumption 1).

| Decision | Default until decided |
|---|---|
| Does a lapsed contract with a renewal in negotiation (e.g. C-4) count as churn, or get a grace period? | Counts as churn |
| Does the customer-level rule (rule 3) override motion-level reporting for the board number? | Customer-level rule applies |
