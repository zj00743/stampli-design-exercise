# Use case library
Priorities are proposed, not measured. Data requirements must be validated.
| ID | Job | Primary persona | Required data | Output / action | Priority |
|---|---|---|---|---|---|
| UC1 | Explain spend variance | Controller | Invoice dates, amounts, vendor, coding, comparable periods; line items for price/quantity | Driver breakdown, evidence, share briefing | P0 |
| UC2 | Detect cost leakage | Controller/AP | Invoices, credits, duplicate candidates; contracts for agreed pricing | Candidate discrepancy, review/recovery handoff | P0 |
| UC3 | Optimize payment terms | CFO/Controller/AP | Invoice/payment dates, terms, amounts; liquidity assumptions | Discount scenario, vendor shortlist, approved handoff | P0 prototype |
| UC4 | Optimize vendor spend | Procurement | Normalized items, units, vendor/location; contracts where available | Comparable price/volume analysis, negotiation | P1 |
| UC5 | Identify financial risk | CFO/Controller | Vendor concentration, policies, contracts as applicable | Risk finding, review owner | P1 |
| UC6 | Improve financial operations | AP manager | Approval timestamps, exceptions, payment dates | Bottleneck analysis and workflow handoff | P1 |
## Common acceptance
Show scope and time window, materiality, evidence, caveats, alternatives, next step and status. Do not label a candidate discrepancy as fraud. Do not infer unit-price variance from totals alone. Do not call negotiated discounts available until confirmed. Do not claim contract compliance without contract data. If required data missing, explain what can still be concluded and how to obtain missing evidence.
## Prioritization rationale
UC1 creates recurring relevance; UC2 tangible recovery; UC3 demonstrates AP-to-financial decision linkage. UC4–6 extend breadth after relevance and accuracy validated. Use UC3 for the end-to-end prototype, not as proof it is the highest-demand use case.
