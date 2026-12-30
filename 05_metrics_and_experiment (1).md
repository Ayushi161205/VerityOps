# 05 \- Metrics and Experiment: VerityOps

The 68% Week-3 drop-off comes from the assignment scenario. All targets are proposals, and nothing here has been measured yet.

## Metrics

| Type | Metric and definition | Baseline | Target and window |
| :---- | :---- | :---- | :---- |
| **North Star** | **Trusted decisions per active team per week:** refund or escalation tickets decided in VerityOps, with cited evidence, and not reopened or reversed within 7 days | Measure in pilot week 1 | Up 25% by pilot week 4 |
| **Activation** | Share of new teams that review their first ticket within 2 minutes on Day 1 | Measure with first users | At least 70% of teams on Day 1 |
| **Retention** | Share of activated teams that record at least 5 decisions in Week 3 | 32% still using (100% minus 68%) | At least 60% in Week 3 |
| **Guardrail 1: silent error rate** | Tickets marked ready for approval that an independent reviewer finds wrong, divided by all ready tickets audited | Measure in Shadow Mode | At most 2% each week |
| **Guardrail 2: override rate** | Suggestions a lead edits or rejects, divided by suggestions decided | Measure in Shadow Mode | At most 20% each week; review reason codes if higher |

A low override rate is not proof of accuracy, because leads may approve without checking. That is why silent errors are audited separately.

## Ship-or-kill rule: Shadow Mode to Assisted Review

In **Shadow Mode**, the AI makes a suggestion that the lead cannot see. The lead decides as usual, and we compare the two. In **Assisted Review**, the lead sees the suggestion and evidence but still approves every action.

- **Metric:** silent error rate on tickets the AI marks ready, including wrong amount, eligibility or action.  
- **Window:** 14 days and at least 200 ready tickets across pilot teams.  
- **Ship:** error rate is 2% or lower, with no wrong refund amount.  
- **Extend:** if there are fewer than 200 tickets, or the rate is above 2% but no higher than 5%, fix the causes and run 14 more days once.  
- **Kill this version:** the rate is above 5%, or it misses the ship threshold after the extension.

Any wrong refund amount blocks shipping until it is fixed and a fresh window passes.

**Limit of this test:** 200 tickets is a starting sample, not proof of safety. Even with zero errors, the true error rate could be about 1.5% (95% confidence). Ticket volume across pilot teams is an assumption to check before starting.