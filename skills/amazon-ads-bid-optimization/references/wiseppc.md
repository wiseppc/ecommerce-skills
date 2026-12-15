# WisePPC input mapping

Use the shape in `examples/input.json` for one verified seller, Ads profile, marketplace, currency and reporting timezone. Keep seller bundles outside the package.

## Verify the bid scope

Deduplicate `ads_structure` settings by entity. For a real target, resolve `target_bid` of zero to `ad_group_default_bid` for `settings.base_bid`. Map `campaign_placement_adjustments` to `settings.modifiers`. Check enabled targets and products sharing each modifier. Check `ads_campaigns` for audience and Amazon Business adjustments, site restrictions and rules. Hold if dynamic bidding, stacked adjustments, multiple active targets, mixed products, an altered traffic mix or an experiment prevents isolation. Review discovery search terms independently because their traffic overlaps placement results.

Use `ads_change_history.changed_at` converted from UTC to report time. Pad the UTC query to cover local dates. Keep applied changes, inspect propagated edits for scope, and drop first sightings and verified duplicate echoes. Preserve distinct before/after moves in the same minute. Resolve ambiguous ordering or sync timestamps with a timestamped Ads export. Check related ad group, target, ad, negative, rule and portfolio changes, including portfolio entries missing under a campaign filter. A gap leaves `history_verified` false. Use the last relevant local edit day as `last_edit_date` and leave it out of both samples.

## Normalize placement history

Check ad and advertised SKU mix before rolling up `ads_performance` to target × placement × local day. Reconcile against target totals using one source per fact. Map `Top of Search on-Amazon` to `top_of_search`, `Other on-Amazon` to `rest_of_search` and `Detail Page on-Amazon` to `product_pages`. Keep additional placements distinct and resolve unmapped cells. Map `cost` to `spend`, `click_orders` to `orders` and `click_sales` to `sales`. Set both conversion values to null if provisional or unavailable. Supply zeros only where reconciled coverage establishes them. Use the same placement keys in each day and the modifiers.

Use dated offer, price, promotion and stock records matched to the advertised SKU and seller-marketplace. Reconcile sellable `fba_inventory_ledger` balances with offer buyability. Use false for unverified `in_stock`. Map dated evidence to `delivery` values `clear`, `budget_limited`, `blocked` or `unknown`. Current budget settings alone cannot establish exhaustion. Exclude noncomparable history. Earlier bids can supply settled conversion evidence when context holds.

## Limits and holds

Use operator limits and the verified marketplace grid. `target_acos` and `max_cut` are fractions. `bid_tick` and `min_bid` use native currency. Modifier limits use integer percentage points. `as_of` is the open local day. Maturity requires age strictly greater than `maturity_days`. Missing or partial recent days block proposals. Samples use complete, in-stock, clear-delivery days.

The grid uses the observed CPC-to-effective-bid ratio to size scenarios. Effective bid is base × (1 + modifier / 100). Verified zero-impression placements in the eligible recent sample can move within the cut bound. If protection makes the grid infeasible, keep the existing settings. Use the date exclusions and placement samples to identify the next evidence to collect.
