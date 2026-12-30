# 06 \- Extra Failure Cases: VerityOps

Stretch item. These extend the matrix in [the PRD](http://03_prd_and_strategy.md). They are design proposals and are not built into the demo.

| Situation | UX pattern | Exact microcopy | Fallback | Feedback signal |
| :---- | :---- | :---- | :---- | :---- |
| **Slow response:** analysis takes more than 8 seconds | Show loaded order and policy records, a progress line and a manual option; approval stays disabled | "This is taking longer than usual. No refund has been sent. You can wait or review the records yourself." | Manual review; stop retrying after one attempt | Response time, manual switches, abandoned tickets |
| **Missing data:** the order record or delivery date cannot be loaded | Mark the field "Not available", never guess it; approval disabled | "Delivery date is missing. We can't check the refund window. Refund is on hold." | Retry once, or lead enters the date with its source | Missing field, source system, retry success, manual entries |

