# UX and interaction guidance
## Information hierarchy
1. Finding title and financial impact with unit/time period and estimate status.
2. Why it matters, key driver, recommended next step.
3. Scope, freshness, limitations and critical assumptions.
4. Supporting chart/table and claim-level evidence on demand.
5. Action, owner, decision history and monitoring where relevant.
## Patterns
Finding card: title, category, amount or nonmonetary impact, period, status, relevance, action. Avoid false precision and ranking by dollars alone. Prioritize materiality, urgency, evidence strength and user relevance; explain ranking.
Evidence drawer: source ID, date, vendor, amount, relevant fields, link or simulated record, inclusion/exclusion. Keep investigation context on close.
Scenario editor: editable assumptions with units, baseline, recalculated outputs, reset, explicit dependencies. Never silently overwrite baseline.
Shared finding: permission-aware recipients, role-relevant summary, owner, status, comments/decision log. No real notifications in prototype.
Monitoring: baseline, target, actual, period, data freshness, gaps. Distinguish estimated annual potential from cumulative actual.
## Visual system
Use restrained enterprise SaaS styling, consistent spacing, sentence case, accessible contrast, clear hierarchy, tabular numbers, semantic status text plus icon. Use tables for comparable records, charts for patterns, text for conclusions. Avoid excessive cards, badges, decorative AI gradients and generic confidence scores. No official Stampli tokens assumed. Responsive layouts; keyboard focus, labeled controls, error text, no color-only meaning. Aim WCAG 2.2 AA; do not claim compliance without testing.
## States
Loading, partial data, empty, error/retry, stale, insufficient permissions, no meaningful findings, dismissed, saved, shared, deferred, resolved. Avoid inventing results during loading.
