---
name: amazon-ads-search-term-harvesting
description: Use for Sponsored Products exact keyword trials and negative keyword review.
---

# Harvest search terms

Estimate missed orders from settled clicks and the advertised variation’s conversion rate per placement. A missing rate for any clicked placement leaves the gap unknown.

Before excluding a relevant query, require one unblocked exact target in another ad group with recent clicks for that query and variation in every weak placement. If healthy placements meet the protected spend share, review placements first.

Prepare `input.json` from the [report mapping](references/wiseppc.md). Run `python3 scripts/analyze.py input.json` read-only. Return trials, exclusions and coverage gaps by source.
