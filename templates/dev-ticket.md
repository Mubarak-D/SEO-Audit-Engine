# [P0/P1/P2] [Component] — [One-line problem]

**Scope:** single page / template / site-wide (say which — it decides the fix)
**Owner:** team implementing
**Approvals needed:** teams that must sign off

## Problem
What is wrong, with evidence: URL(s), observed value, expected value, and how
many URLs are affected.

## Why it matters
Business impact in the terms this team cares about. Link the baseline metric.

## Change
Concrete steps. Include the exact code, schema, config, or redirect map.

```
[code / JSON-LD / robots directive / redirect rules]
```

## Acceptance criteria
- [ ] Observable condition 1
- [ ] Observable condition 2
- [ ] No regression in [related area]

## Validation
How to confirm it worked, and when to re-check:
- Live crawl / `view-source:` / URL Inspection
- Rich Results Test or Schema Markup Validator
- PageSpeed Insights (lab) + GSC Core Web Vitals (field, ~28-day lag)
- GSC Coverage or Performance, re-checked after [N] days

## Rollback
How to revert if it breaks something.
