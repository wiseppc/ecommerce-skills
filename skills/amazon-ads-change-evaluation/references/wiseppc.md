# WisePPC input mapping

Use `examples/input.json` for one verified seller, Ads profile, marketplace, currency and reporting timezone. Keep seller bundles outside the package. `as_of` is the open local day.

## Applied edits

Read `ads_change_history` from before the baseline through review. Include relevant campaign, ad group, target, ad, negative, rule and portfolio changes. Resolve shared portfolio entries missing under a campaign filter. Keep applied changes, check propagated scope and drop first sightings and verified duplicate echoes. Pad UTC coverage for local dates. Resolve ambiguous applied times or sync timestamps against timestamped Ads records.

Map `changed_at` to `edits.at` in report-local time with seconds and UTC offset. Map `entity_type` and `entity_id` to a unique `entity`, `field_name` to `field`, and `old_value` and `new_value` to string `before` and `after`. Use the corresponding timestamp and offset for `selected_edit`. Identical timestamps for different entity-field pairs form one edit group. Distinct changes to the same pair require verified distinct timestamps. Resolve collisions before analysis. A later edit on the same day leaves no post days.

Set `history_verified` from applied-history coverage. Check `ads_campaigns` or `ads_structure` to set `settings_match_selected`. A real target's zero `target_bid` inherits `ad_group_default_bid`. Verify the resolved setting. Identify ads or targets that entered or left and check unchanged ads separately if the mix shifted.

## Daily metrics and matching context

Reconcile `ads_performance` to campaign totals using one source per fact. Roll up to campaign × placement × local day. Map `Top of Search on-Amazon` to `top_of_search`, `Other on-Amazon` to `rest_of_search` and `Detail Page on-Amazon` to `product_pages`. Resolve unmapped placements and retain extra keys. Map `cost`, `click_orders` and `click_sales` to `spend`, `orders` and `sales`. Set both conversion values to null when unpublished or provisional. Enter zeros only where reconciled coverage establishes them. Omit missing days or flag partial days.

Join dated seller-marketplace offer and stock on verified `ads_ads.ad_creative_sku`. Reconcile sellable `fba_inventory_ledger` balances with buyability. Rebuild the applicable native-currency price from `listing_price_history` with a verified opening value. Match `amazon_promotion_products` records by item and derive SKU promotion windows from UTC start/end times in report time. Use `none` only for verified absence. Leave uncertain or mixed stock, price and promotion fields null. Compare a narrower scope if one daily product context cannot represent the campaign.

## Read the comparison

Use operator limits. `max_impression_loss` is a fraction and `max_acos_increase` of 0.08 means eight percentage points. Maturity requires age greater than `maturity_days` and conversion values for every placement. Within each matched weekday, price and promotion, pair the nearest baseline dates with the earliest eligible post dates. A supported delivery breach can warrant rollback review before attribution matures. Investigate unresolved changes in eligibility, negatives, serving hours or experiments before advising rollback. The comparison measures observed changes under the matched conditions.
