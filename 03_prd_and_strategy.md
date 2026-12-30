# 03 — PRD and Strategy: TrustFlow AI

## The decision

Build a **pre-refund review desk**: it shows a support lead what is claimed, what is verified and what is missing, then holds the money until a person decides. Do not build an autonomous support agent.

**Evidence status:** The segment below is a hypothesis. Our three interviews were with students and student organisers, not support leads. They support the trust problems, not demand from this buyer. The competitor behaviour comes from vendor documentation; we have not tested either product.

## 1. Target segment and Job-to-Be-Done

**Segment:** Customer Support Team Leads at small e-commerce brands (assumed 3–15 agents) who personally approve refunds above a set limit and handle escalations.

**Not for now:** Enterprise contact centres, solo founders with no approval step, and non-refund support.

**Core JTBD:**
> When a refund or escalation reaches me with an incomplete or disputed story, help me see what is actually proven and what policy allows, so I can decide quickly without paying out wrongly or having to defend an unexplained decision later.

| What the research showed | Source | Design consequence |
|---|---|---|
| AI omitted or confused data across files, sometimes noticed only after publishing | P2 | Check for missing records before action |
| The wrong context produced a plausible, irrelevant answer | P1 | Show which source was used |
| Trust depends on consistency, reasons and transparency | P3 | Explain the basis, not a score |
| AI output is not the final verdict | P1 | A person approves consequential actions |

**Our wedge (to validate):** Approval controls alone are not a differentiator, since Richpanel already documents them. Our bet is that leads need a better *decision view* at the moment of approval.

## 2. Sprint scope: 2 engineers, 4 weeks

Capacity is 8 engineer-weeks. We plan 7 and keep 1 as buffer.

**Boundary:** One store, one policy, imported or seeded tickets, simulated refund execution. No live money moves.

| # | Feature | What ships | Done when | Effort |
|---|---|---|---|---|
| 1 | **Decision receipt** | Customer claim, verified facts, missing or conflicting evidence, policy rule with source text, proposed action | Every fact links to a ticket, order or policy record; an unlinked statement is never labelled verified | 3 eng-weeks |
| 2 | **Hold and approval gate** | Fixed rules for the ₹3,000 limit, required photo and chargeback escalation; states for Drafted, Awaiting approval, Approved, Executed, Failed | A refund above ₹3,000 cannot execute without lead approval; "refunded" appears only after success | 2.5 eng-weeks |
| 3 | **Override and audit log** | Approve, edit, reject or request evidence, with a reason code; record of suggestion, evidence, person, time and outcome | Any decision can be reconstructed from the log | 1.5 eng-weeks |

The language model extracts claims and drafts replies. **Code, not the model, enforces money rules.**

| Week | Engineer A | Engineer B | Exit check |
|---|---|---|---|
| 1 | Data model, ticket and order import | Rules and action states | Test case loads and is held |
| 2 | Claim extraction and source links | Receipt interface | Receipt works end to end |
| 3 | Missing and conflict detection | Approval, override, audit log | All four failure cases behave |
| 4 | Test set and fixes | Usability fixes | Sessions with support leads |

Alongside week 1, the product owner interviews 3 support leads. If fewer than 2 describe wrong, delayed or hard-to-justify refund decisions, stop and revisit the segment before week 2 ends.

## 3. Anti-roadmap

| Cut feature | Why it is attractive | Why we cut it | Revisit when |
|---|---|---|---|
| **Automatic refunds for "safe" cases** | Largest visible time saving | **Risk:** a wrong payout is costly and hard to reverse. We have no accuracy data, and no participant wanted to give up final judgement | A labelled pilot shows a very low error rate for a narrow case type |
| **AI confidence percentage** | Cheap and looks reassuring | **User evidence:** participants checked sources, consistency and reasons. A score could encourage careless approval | Scores are calibrated and shown to improve decisions |
| **Live integrations with many helpdesks and stores** | Makes the product easier to adopt | **Effort:** authentication, data mapping and failure handling could consume the sprint | Leads commit to a pilot and name one shared platform |
| **Automatic learning from overrides** | Promises fewer repeat corrections | **Risk:** one mistaken or one-off override could silently become policy | There is a reviewed rule-change workflow |

## 4. AI failure matrix

Common rule: when unsure, hold the case. Never guess in the direction of paying.

| Situation | UX pattern | Exact microcopy | Fallback | Feedback signal |
|---|---|---|---|---|
| **1. Claimed evidence is missing:** customer says a photo was uploaded, none is in the ticket | Claim and ticket record side by side; amber blocking banner; refund button disabled | **"Photo not found in this ticket."** "The customer says they uploaded one. We can't verify that here. Refund is on hold." Buttons: **Request photo** · **Attach existing photo** | Lead searches earlier messages, or sends: "I can't find the photo in this request. Could you attach it again? No refund has been processed yet." | Photo found elsewhere (retrieval miss), re-requested, or hold disputed; time to resolve |
| **2. Policy does not cover the case:** damage during installation | "Policy gap" card quoting the nearest rule; no recommended outcome | **"Our policy doesn't cover installation damage."** "This is not an approval or a rejection. A team lead needs to decide." Buttons: **Decide this case** · **Flag policy gap** | Manual decision with a required reason; customer is told it is under review | Decision, reason code, repeat count for the same gap, whether the lead says the rule existed |
| **3. Sources conflict:** order record shows one amount or status, the ticket says another | Conflict view showing both values, sources and timestamps; lead selects or marks unresolved | **"These records don't match."** "Order record: [value]. Ticket: [value]. Check the source before approving." Buttons: **Open sources** · **Mark unresolved** | Action stays blocked; lead checks the store or payment system | Which source was correct, false-conflict marks, unresolved rate |
| **4. Refund action fails or times out** after approval | Persistent red state; no success message; retry only after a status check | **"Refund not confirmed."** "We couldn't verify that ₹4,800 was sent. Check payment status before retrying." Buttons: **Check status** · **Handle manually** | Lead verifies in the payment system; a unique request ID prevents duplicate refunds | Failure type, verified final status, retries, duplicate attempts blocked |

**Chargeback threats** trigger a separate priority flag in any of these states: **"Chargeback mentioned. Team lead review required."** If detection is uncertain, flag it.

## 5. How we will know it works

These are starting targets, not benchmarks. Test with 30 labelled tickets and at least 3 support leads.

| Measure | Target |
|---|---|
| Over-limit refunds executed without approval | 0 |
| "Refunded" shown without confirmed success | 0 |
| Missing-evidence and conflict cases correctly held | At least 90% |
| Clean cases wrongly held | Under 15% |
| Leads who can state why a case is held | At least 80% of sessions |
| Median review time | 30% lower than the lead's current process |

**Stop or change course if** leads still open the source systems for most clean cases. That would mean the receipt adds a step instead of saving one.
