# What's going on

Assumptions 1, 4, 5, 9, 12: see [assumptions.md](assumptions.md).

## Why the two numbers differ

Both come from `mrr_monthly`, but they answer different questions:

- **Months:** Finance compares Sep 2025 with Sep 2026 (Q3 close). The assistant compared Oct with Oct, and Oct 2026 was not closed when it ran (Oct 14).
- **Churn:** Finance keeps churned customers in the base. The assistant drops them (inner join), which inflates NRR.
- **Product switch:** Finance matches customer and product, so a customer who moves from self-service to enterprise (C-3) counts as lost. This understates NRR.

No written definition existed, so both queries were reasonable guesses.

## What matters for the board number

1. Whether `mrr_monthly` is sound, since both numbers depend on it. This is the first check.
2. Finance's product-level matching (C-3).
3. How a lapsed contract with a renewal in negotiation (C-4) is treated. This is a decision for the CFO.
4. No owner and no shared definition.

**What does not change the board number, but still matters:** the assistant's date and join errors. The board number comes from Finance's dashboard, so they do not affect it. They do affect trust in the assistant and what people have already shared, so I handle them in parallel ([section 4](04_trustworthy_assistant.md)). The later layers (semantic layer, context, evals) do not affect the board number either, and they wait.

## What I would check first

Three queries on `mrr_monthly`, under an hour: is the grain unique, does MRR by product at Sep 30 reconcile to ARR/12 (about $6.2M self-service, $9.0M enterprise), and how many customers have both products in the same month.

```mermaid
flowchart TD
  A["Day 1: three checks on mrr_monthly"] --> B{Result}
  B -->|Pass| C["Build fct_nrr_yoy as planned"]
  B -->|Fixable fast| D["Fix mrr_monthly, then build"]
  B -->|Needs time| E["Keep logic, ship definition and metadata,<br/>caveat the board number as provisional"]
```

## The two weeks before the board pack (after the checks pass)

- **Day 1:** send the Slack message to the CFO and Head of RevOps ([section 5](05_slack_message.md)).
- **Days 1-2:** spend half a day on the assistant's answers about board-relevant metrics (see below). Hold the call with the CFO and Head of RevOps for the two owner decisions.
- **Days 3-5:** build `fct_nrr_yoy`, the tests and the metadata ([section 3](03_nrr_to_certify.md)).
- **Week 2:** point Finance's dashboard and the assistant at it, run the five-question check ([section 4](04_trustworthy_assistant.md)), and give the CFO a bridge from 104% to the new number. **The board number may move**, and the CFO should hear why before the pack locks.

## The assistant

I would keep it on, with NRR answers paused. Switching it off completely means weeks or months without a tool people already use, and they would probably go back to ad hoc SQL or unchecked spreadsheets. Any board-relevant metric with an ambiguous definition gets the same treatment as NRR: paused until certified.

To find them, I spend half a day on the assistant's answers about board-relevant metrics (ARR, MRR, churn, and so on): search Slack, read the latest 20-30 answers, and compare them with Finance. I pause the ones that are wrong or ambiguous, as with NRR. If several are wrong, I switch the assistant off ([06](06_what_would_change_my_mind.md)). A full review comes later, with the question log.

## Deliberately later

A consolidated customer-month model with renewal data, a Snowflake semantic layer, evals and free-text context. See [later_semantic_context_evals.md](later_semantic_context_evals.md).
