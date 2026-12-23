---
name: shopify-ads-conversion-values
description: 'Checks whether Google Ads and Meta Ads receive the right sale values from a Shopify store: wrong actions counted, a fixed value per order, tax and refunds in the value, and targets that sit below break-even. Use when asked "is my conversion tracking right", "what target ROAS should I set", "why does Google show more revenue than Shopify" or "should I bid on profit".'
---

# Shopify ads conversion values

You learn if the ad platforms receive correct sale values, what to fix first, and which target ROAS breaks even. ROAS means sales divided by ad spend. Automatic bidding learns from these values.

## Before you start

- Ask for the contribution margin: the share of a sale left after product cost, shipping, payment fees and other costs per order, before ads. The server does not return costs. Never assume a margin. Without it, do checks 1 to 4 only.
- Ask for the current target ROAS of each campaign.
- Ask for a screenshot of the value setting of the purchase action in Google Ads (Goals, Conversions).
- Default dates: the last 28 complete days. State the exact dates.
- This skill only reads. The user or a developer makes the changes.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces` first and ask which one. For a missing platform, offer a link from `ryze_create_connection_link`, or files. If a tool asks for a plan, say so once and use files.
2. Call `shopify_get_shop`, then `shopify_get_orders_summary` for orders, revenue and average order value. If `truncated` is true, use shorter date ranges, add up, and divide again.
3. Call `google_ads_list_accounts`, `google_ads_list_conversion_actions`, `google_ads_list_campaigns` and `google_ads_get_performance` with `level` "campaign".
4. Call `meta_ads_list_ad_accounts`, `meta_ads_list_pixels` and `meta_ads_get_performance` by campaign.
5. If Google Analytics is connected, call `ga4_list_properties` and `ga4_get_traffic_by_channel`, and add up its revenue.

**From files.** Google Ads conversion actions (name, category, primary or secondary, count, value setting, conversions, value), campaign reports with conversions, value and target, and a Shopify order export with tax, shipping, discounts and refunds. Ask the user to remove customer details.

## Checks

1. **Which actions steer the bidding?** In Google Ads, look at every action that is active and counts toward bidding. For a store, this should be the purchase. Flag sign-ups, add to cart and page views. Flag two purchase actions, because one order may count twice. For the value each one adds, ask for a Google Ads report split by conversion action.
2. **Does Meta still receive events?** `meta_ads_list_pixels` shows when each pixel last received any event. An old date is a problem. A fresh date does not prove that purchases arrive, so check that Meta reports purchases.
3. **Claims against the store.** For each platform on its own, divide its purchases by store orders. Never add platforms together, because two can claim the same order. Above 100% usually means double counting or other actions in the count. If Google Analytics revenue is far below store revenue, purchases may be missing on the site.
4. **Value per purchase.** Divide platform value by its conversions and compare with the store average order value. Rule of thumb: look closer above a 10% gap.

| What you see | Possible cause |
|---|---|
| The same round value everywhere | a fixed value per order |
| Well above the store | value before discounts or refunds, a second value added, wrong currency |
| About the same as the store | the full order total, so probably with tax and shipping |
| Well below the store | small actions counted as sales, or orders without a value |

Ads can also bring bigger or smaller baskets. Call a cause possible until a screenshot or export proves it.
5. **Break-even target on today's values.** Net sales per order (without tax and shipping) times margin is what one order earns. Divide the platform value per purchase by that amount. Example: Google records 120 per order, net sales are 100, the margin is 40%. One order earns 40, so the break-even target is 120 / 40 = 3.0, or 300%. A target of 250% allows 48 of ad spend per order and loses 8. Call it an estimate, because it uses store averages.
6. **What to send instead.** Suggest one rule per purchase: order value after discounts, without tax and shipping. Send profit per order only if costs are kept up to date. When the value changes, the target must change with it.

## Output

1. Two or three sentences: "ready", "fix first" or "not enough data", with the biggest problem.
2. Table of actions: name, category, status, counts toward bidding, problem.
3. Table by platform: purchases, share of store orders, value per purchase, store average, gap.
4. Table by campaign: bidding strategy, current target, break-even target, meaning.
5. Up to three fixes: what, where, and who does it.

## Limits

- The server does not return value settings, target ROAS, attribution settings, numbers per conversion action, or the values inside Meta events.
- Store revenue is the order total after edits and refunds. Ask for tax and shipping; the server does not show them apart.
- With fewer than 20 purchases on a platform (rule of thumb), one large order can move the average. Do not judge the gap.
- This check finds a wrong value. It does not repair tracking.
