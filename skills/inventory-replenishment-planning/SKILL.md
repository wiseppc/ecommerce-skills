---
name: inventory-replenishment-planning
description: Use for dated FBA shortages, AWD expedites and supplier order sizing.
---

# Plan replenishment

Match AWD dispatch and FBA inbound as one movement. An expedited transfer can prevent a local stockout without increasing network stock.

Separate shortages before supplier arrival from the largest cumulative deficit during the safety window. Size the order against that deficit. Only for a positive deficit, apply the supplier minimum, then round up to whole cases.

Prepare `input.json` from the [report mapping](references/wiseppc.md). Run `python3 scripts/analyze.py input.json` read-only. Return dated transfers, uncovered units and supplier cases.
