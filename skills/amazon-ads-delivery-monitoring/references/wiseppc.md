# WisePPC input mapping

Follow the structure of `examples/input.json` for one verified seller, Ads profile, marketplace, currency and reporting timezone. Keep seller bundles outside the package.

## Roster and daily rows

From `ads_ads`, map `ad_id` to `ad` and `ad_campaign_id` to `campaign`. Resolve `variant` with the declared `ad_creative_sku` and `ad_creative_asin`. Several SKUs can share an ASIN, so resolve discrepancies with catalog-matched `ad_product_sku` and `ad_product_asin` before joining. Check `ad_product_parent_asin` against listing records for `family`. Include sibling ads across campaigns, including archived or paused ads found in dated exports.

Sum `ads_performance` over targets and placements for each ad and local date. Map `cost` to `spend` in native currency. Reconcile all pages against the roster and campaign totals. Stream-filled or unfinished reports can revise. Omit missing rows and mark incomplete rows `partial`. Enter numeric zero only when reconciled coverage establishes zero for that ad and date. Use a closed `monitor_date` and comparable baseline dates from inclusive `baseline_start` through exclusive `baseline_end`. Set the baseline minimum, daily impression-loss threshold and sibling offset fraction for the review.

## Dated signals and family checks

- **Status**. Convert `ads_change_history.changed_at` from UTC to report time and resolve ambiguous edits against a dated Ads export. Check whether the effective campaign, ad group, ad or all relevant targets were blocked for a material part of the monitored day.
- **Availability**. Join the creative SKU to dated offer buyability, fulfillment and stock for the same seller-marketplace. Current `ads_product_ad_eligibility` and `listing_item.is_buyable` guide follow-up only.
- **Budget**. Verify timed exhaustion or budget-limited delivery against hourly delivery where available. Spend near the current daily limit is insufficient.

Enter supported observations in `day_signals`. Preserve every applicable signal and leave unresolved ones unknown. The analyzer reports observed blockers first. A sibling-shift result requires serving, available and clear budget, plus complete family coverage on every comparison date. Both the net gain from sibling variants and the net gain across all other family ads must reach `sibling_offset_fraction` of the ad deficit. Check comparable targeting and placements before interpreting the offset. Compute the overall family change by subtracting the focal ad's loss from the sum of peer deltas.

Incomplete monitor coverage or too few complete baseline dates excludes the campaign from ranking. Missing family coverage leaves the sibling interpretation unknown when no dated blocker is available.
