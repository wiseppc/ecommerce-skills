---
name: amazon-ads-delivery-monitoring
description: Diagnose a Sponsored Products impression drop across campaigns and product variations.
---

# Delivery monitoring

Rank campaign losses using baseline dates complete for every ad in that campaign. Set aside campaigns with partial monitoring days.

For a serving, available ad with budget left, test two offsets on identical dates. Both the gain across other variations and the net gain across all other ads in the family must meet the offset threshold. A second ad for the losing variation can erase an apparent shift.

Prepare `input.json` from the [report mapping](references/wiseppc.md). Run `python3 scripts/analyze.py input.json` read-only. Return campaign losses, family deltas and coverage exceptions.
