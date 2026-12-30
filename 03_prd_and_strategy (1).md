# 03 \- PRD and Strategy: VerityOps

## The decision

Build a **refund review desk**: it shows a support lead what is proven, says whether the case needs checking, and holds the money until a person decides. Do not build an autonomous support agent.

The assignment scenario says 68% of beta customers stop using the copilot by Week 3, for three reasons. Each sprint feature targets one:

| Reason for drop-off | Our answer |
| :---- | :---- |
| Value comes too slowly | Feature 1: quick start |
| Nobody knows when to check | Feature 2: decision receipt |
| One confident mistake collapses trust | Feature 3: approval gate and audit log |

**Evidence status:** The segment below is a hypothesis. Our three interviews were with students and student organisers, not support leads. They support the trust problems, not demand from this buyer.

## 1\. Target segment and Job-to-Be-Done

**Segment:** Customer Support Team Leads in mid-sized B2B operations teams who handle refund and escalation tickets and personally approve high-value refunds.

**Not for now:** Finance teams reviewing invoices, teams with no approval step, and non-refund support.

**Core JTBD:**

> When a refund or escalation reaches me with an incomplete or disputed story, help me see what is actually proven and what policy allows, so I can decide quickly without paying out wrongly or having to defend an unexplained decision later.

| What the research showed | Source | Design consequence |
| :---- | :---- | :---- |
| AI omitted or confused data across files, sometimes noticed only after publishing | P2 | Check for missing records before action |
| The wrong context produced a plausible, irrelevant answer | P1 | Show which source was used |
| Trust depends on consistency, reasons and transparency | P3 | Explain the basis, not a score |
| AI output is not the final verdict | P1 | A person approves consequential actions |

**Our wedge (to validate):** Approval controls alone are not a differentiator, since Richpanel already documents them. Our bet is that leads need a better *decision view* at the moment of approval.

## 2\. Sprint scope: 1 AI Engineer \+ 1 Full-Stack Engineer, 4 weeks

Capacity is 8 engineer-weeks. We plan 7 and keep 1 as buffer.

**Boundary:** One company, imported or pasted data, simulated refund execution. No live money moves.

| \# | Feature | What ships | Done when | Effort |
| :---- | :---- | :---- | :---- | :---- |
| 1 | **Quick start** | Paste a refund policy, load a sample or CSV of tickets, confirm the approval limit | A new lead sees a first useful result in under 2 minutes | 1.5 eng-weeks |
| 2 | **Decision receipt** | Claim, verified facts, gaps or conflicts, cited policy text, proposed action, a **check only these items** list with matched records folded away, and a copyable chargeback record | Every verified fact links to a ticket, order or policy record | 3 eng-weeks |
| 3 | **Approval gate and audit log** | Fixed rules for the approval limit and escalations; approve, edit, reject with reason; action states and history | No over-limit refund executes without approval, and any decision can be reconstructed | 2.5 eng-weeks |

The language model extracts claims and drafts replies. **Code, not the model, enforces money rules.** The approval limit is set by each team; our test scenario uses ₹3,000.

| Week | AI Engineer | Full-Stack Engineer | Exit check |
| :---- | :---- | :---- | :---- |
| 1 | Policy and claim extraction | Import, data model, quick start | First ticket loads with its policy |
| 2 | Source links and citations | Receipt interface | Receipt works end to end |
| 3 | Unclear-input and conflict detection | Gate, override, audit log | All four matrix cases behave |
| 4 | Labelled test set and fixes | Usability fixes | Sessions with support leads |

Alongside week 1, the product owner interviews 3 support leads. If fewer than 2 describe wrong, delayed or hard-to-justify refund decisions, stop and revisit the segment before week 2 ends.

## 3\. Anti-roadmap

| Cut feature | Why it is attractive | Why we cut it | Revisit when |
| :---- | :---- | :---- | :---- |
| **Automatic refunds for "safe" cases** | Largest visible time saving | **Risk:** a wrong payout is costly and hard to reverse. We have no accuracy data, and no participant wanted to give up final judgement | A labelled pilot shows a very low error rate for a narrow case type |
| **AI confidence percentage** | Cheap and looks reassuring | **User evidence:** participants checked sources, consistency and reasons. A score could encourage careless approval | Scores are calibrated and shown to improve decisions |
| **Live integrations with many helpdesks and stores** | Makes the product easier to adopt and reduces manual import | **Effort:** authentication, data mapping and failure handling could consume the sprint | Leads commit to a pilot and name one shared platform |
| **Automatic learning from overrides** | Promises fewer repeat corrections | **Risk:** one mistaken or one-off override could silently become policy | There is a reviewed rule-change workflow |

## 4\. AI failure matrix

Common rule: when unsure, hold the case. Never guess in the direction of paying.

| Situation | UX pattern | Exact microcopy | Fallback | Feedback signal |
| :---- | :---- | :---- | :---- | :---- |
| **Low confidence or unclear input:** the claimed photo is missing or unreadable | Amber banner, claim beside ticket evidence, approval disabled | "Photo not found in this ticket. We can't verify the customer's claim. Refund is on hold." | Request the photo, or lead attaches it from an earlier message | Retrieval misses, re-requests, time to resolve |
| **Sources conflict:** policy v1 gives 30 days, v2 gives 14 | Both versions cited side by side; lead must choose | "Two policy versions disagree: 30 days or 14 days. Choose which applies." | Hold and ask the policy owner | Version chosen, repeat conflicts, time to fix policy |
| **User overrides the AI:** lead rejects the suggested escalation | Reject button with a required reason; ticket stays with the agent | "Escalation removed. Your reason is saved for review. It does not change any rule automatically." | Lead can still escalate later; money rules still apply | Override rate and reason code, later reopen or chargeback |
| **High-stakes, irreversible action:** issuing a refund | Separate confirmation showing amount, customer and destination | "Send ₹4,800 to Maya Rao's original payment method? This can't be undone." | Cancel; if execution fails or times out, show "Refund not confirmed. Check payment status before retrying." | Cancellations, edits before approval, failures, duplicates blocked |

A chargeback mention triggers a suggested team-lead escalation. If detection is uncertain, flag it.

## 5\. How we will know it works

These are proposed targets. The pilot runs for 4 weeks after the build, with a labelled set of 30 tickets tested before it starts.

| Measure | Baseline | Target and window |
| :---- | :---- | :---- |
| Teams that stop using the product by Week 3 | 68% (assignment scenario) | Under 40% by Week 3 of the pilot |
| Time to first useful result | Not yet measured | Under 2 minutes on Day 1 |
| Over-limit refunds executed without approval | Not yet measured | 0 across the pilot |
| Conflict and unclear cases correctly held | Not yet measured | At least 90% on the test set |
| Median review time | Measured with leads in week 1 | 30% lower by pilot week 3 |

**Stop or change course if** leads still open the source systems for most clean cases. That would mean the receipt adds a step instead of saving one.