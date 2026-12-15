---
name: amazon-ads-change-evaluation
description: Assess delivery and mature performance after an applied Amazon Sponsored Products edit.
---

# Change evaluation

Stop each window at the adjacent applied edit. Drop edit days. Match the nearest eligible pre-edit day to the earliest post-edit day with the same weekday, price and promotion. Rebuild the pairs for settled conversions separately from delivery.

Prepare `input.json` from the [report mapping](references/wiseppc.md). Run `python3 scripts/analyze.py input.json` read-only. Report both pair counts and breached limits. Consider rollback only for a supported breach with verified history and unchanged settings. A later edit gets its own comparison.
