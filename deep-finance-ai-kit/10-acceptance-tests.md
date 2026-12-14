# Prototype acceptance tests
| Test | Expected result |
|---|---|
| Open finding from hub | Correct finding, scope and estimate persist |
| Open/close evidence | Source context visible; return preserves state |
| Change adoption to 50% | Gross $16,450; funding cost and net update proportionally |
| Set adoption to 0% | Gross and funding cost zero; implementation cost still applies if entered |
| Set discount to 0% | Gross zero; net may be negative |
| Enter invalid input | Clear error; no NaN or silent coercion |
| Reject finding | Reason recorded; no approved action created |
| Defer decision | Status and revisit context visible |
| Simulate restricted recipient | Restricted evidence not exposed |
| Save/share/assign | State updates; clearly simulated; no external action |
| Monitor without actual data | Awaiting data, not $0 verified savings |
| Reset | Original fixture and statuses restored |
| Keyboard navigation | Focus visible; controls operable; drawer dismissible |
| Narrow viewport | No inaccessible clipped controls; tables scroll appropriately |
## Completion criteria
All critical path tests pass; report actual results (pass/fail/not run). No unsupported financial claim, broken primary interaction, or misleading real-action confirmation. Note browser/device coverage and limitations.
