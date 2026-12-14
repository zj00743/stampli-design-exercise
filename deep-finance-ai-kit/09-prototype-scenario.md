# Canonical prototype: early-payment discount optimization
## Story
Controller discovers an estimated $32.9K annual gross discount opportunity. CFO evaluates liquidity and feasibility. AP/procurement coordinate a proposed change. Controller monitors verified discounts. No real actions occur.
## Demo-derived context (prior discussion; verify original screenshots)
Median payment time 19 days; proposed 10-day discount window; $32.9K annualized potential at 2% discount; roughly $1.6M annualized eligible spend. The estimate implies $1,645,000 at 2%; rounded $1.6M should not be used as exact input. Vendor agreement is not confirmed. Demo counts have differing denominators; do not combine them without verification.
## Synthetic scenario fixture (explicitly illustrative)
Eligible annual spend $1,645,000; discount 2%; adoption 100%; acceleration 9 days; annual funding rate 8%; no implementation cost by default. Gross = eligible spend × adoption × discount. Illustrative incremental average cash tied up = eligible spend × adoption × acceleration / 365. Funding cost = cash tied up × funding rate. Net annual benefit = gross − funding cost − annual implementation cost. Baseline gross $32,900; cash tied up ~$40,562; funding cost ~$3,245; net ~$29,655. Simplified steady-state model, not cash forecast; actual invoice timing and liquidity vary. Allow adoption 0–100%, discount 0–5%, acceleration 0–30 days, funding 0–30%, nonnegative implementation cost. Validate inputs and show negative net when applicable.
## Screen flow
S1 Intelligence hub: finding prioritized, scope, estimate label, guided questions, dismiss/save.
S2 Finding overview: conclusion, 19 vs 10 days, conditions, evidence summary, investigate CTA.
S3 Investigation: payment timing chart, eligible vendor table, methodology, source drawer, validate/reject/defer. Synthetic records clearly labeled; do not pretend aggregate demo numbers reconcile to sample rows.
S4 Scenario: compare baseline/no change with proposed terms; editable inputs and net benefit; liquidity caveat; record decision.
S5 Shared opportunity: simulated owner assignment, vendor negotiation and approval improvement tasks, permission-aware share, status. No automatic changes.
S6 Monitoring: show baseline/target, actual captured discounts only if synthetic outcome data explicitly enabled; otherwise awaiting data. Separate annual estimate and cumulative actual. Reopen if conditions change.
## End states
Validated → decision approved/deferred/rejected → handoff accepted → monitoring → verified/resolved or reopened. Reset restores fixture. Demonstrate at least one insufficient-data path and one rejected/deferred path.
