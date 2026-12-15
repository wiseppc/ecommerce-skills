---
name: amazon-ads-bid-optimization
description: Evaluate a proposed bid cut for a fixed-bid Amazon Sponsored Products campaign.
---

# Bid optimization

For one isolated target, compare each placement’s CPC since the last edit with its CPC goal (target ACOS × settled sales ÷ settled clicks).

Search allowed base bids and modifier steps together. Preserve the exact effective bid wherever ACOS meets target or impressions exist but the sample is insufficient. Hold if no permitted cut protects those placements.

Prepare `input.json` from the [report mapping](references/wiseppc.md). Run `python3 scripts/analyze.py input.json` read-only. Show each placement’s CPC gap and effective bid before and after.
