---
name: inventory-replenishment-planning
description: Project FBA stockouts, time AWD-to-FBA transfers without double-counting in-flight inventory, and size supplier reorders to real case packs and minimums.
license: MIT
---

# Inventory Replenishment Planning

Project when FBA stock will run short, distinguish delivery-speed risk from true stockouts, reconcile AWD and FBA shipments as single physical movements, and calculate dated transfer and supplier order quantities rounded to whole cases and minimums. Leave inventory, shipments and replenishment orders unchanged.

## Set the scope

Use the [WisePPC mapping](references/wiseppc.md) for stock snapshots, inbound reconciliation and demand windows. Confirm the seller, marketplace, physical FBA pool, SKU and ASIN (resolving alias SKUs by FNSKU), snapshot date, planning timezone, transfer and supplier lead times, safety days, case packs and supplier minimums.

Because Amazon reports never include third-party warehouse stock or open factory purchase orders, **ask the seller for any off-network stock and open supplier POs** before calling a SKU out of supply or finalizing a supplier order quantity.

Post brief stage updates as you work — at **scope & aliases**, **stock & shipment reconciliation**, **demand & projection**, and **final replenishment plan** — naming exact dates, excluded or stuck shipments, in-stock demand windows and any missing commitments.

## Core decision rules

1. **Separate three cover horizons so decisions stay clear.**
   - **Sellable-only cover** (`fba_fulfillable` divided by daily in-stock demand): warns when the shopper delivery promise will slow down. As FBA cover thins (often below roughly 35 days, and acutely below 20 days sellable), slow-delivery share rises and conversion rate can drop sharply.
   - **FBA pipeline cover** (sellable plus verified inbound and FC transfers minus stuck inbound): drives AWD-to-FBA top-ups and your ads scaling gate (watch closely under 30 days of FBA cover).
   - **Total network cover** (FBA pipeline plus available AWD, AWD inbound and verified off-network supply): determines when you run out for good and when a supplier reorder is due.
2. **Never double-count in-flight transfers or trust stuck shipments.** FBA inbound totals already include units shipped from AWD (`awd_replenishment`), so never add AWD replenishment on top of FBA inbound. Exclude stuck inbound shipments (open over 45 days or flagged stuck) and unverified dates from confirmed supply so overdue shipments never hide an upcoming shortfall.
3. **Measure demand on verified in-stock days, never calendar days.** A stockout cuts calendar-day averages and understates real demand. Use gross units ordered divided by verified in-stock days (window minus zero-fulfillable days), taking the higher qualifying short-window (30-day) or long-window (90-day) rate so recovering SKUs are not under-ordered.
4. **Separate transfer gaps from supplier order sizing.** Separate shortages before supplier arrival from the largest cumulative deficit during the safety window. Size the order against that deficit. Only for a positive deficit, apply the supplier minimum, then round up to whole cases. Account for realistic end-to-end AWD-to-FBA timing (dock transit plus FBA receiving and regional distribution typically spans two to three weeks before units become sellable).
5. **Flag cross-variation ad draw on low-cover SKUs.** When a size or color drops below roughly 30 days of FBA cover, check whether ads on stocked sibling variations also sell units of the short SKU (via purchased-ASIN conversion reports), because sibling ads can accelerate runout even if the short SKU’s own ads are trimmed.

Match AWD dispatch and FBA inbound as one movement. An expedited transfer can prevent a local stockout without increasing network stock.

## Report to the seller

Prepare `input.json` matching [examples/input.json](examples/input.json) and run `python3 scripts/analyze.py input.json` read-only with Python 3.10 or later.

Show the full SKU, ASIN and FNSKU, the three cover horizons, in-stock daily demand across both windows, confirmed dated receipts, excluded or stuck shipments with shipment IDs and reasons, dated AWD expedite needs (noting feasible versus unmet units), and supplier order cases and units. Clearly list any unverified off-network stock, lead times or pack sizes needed before placing an order. When your assistant supports interactive HTML artifacts, present a clean timeline and summary view alongside your concise written plan.
