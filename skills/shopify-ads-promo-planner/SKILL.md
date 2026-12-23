---
name: shopify-ads-promo-planner
description: 'Shopify sale and discount planner with Ryze AI: see what each product earns at the sale price, the break-even ROAS for your ads, the deepest discount that pays and whether stock is enough. Use when asked "can I afford 25% off", "plan my Black Friday ads", "what ROAS do I need during the sale" or "how deep can I discount". For profit in past weeks use shopify-ads-roas.'
---

# Shopify ads promo planner

You learn which products can still pay for their ads at the sale price, and which discount would work for the others. ROAS means sales divided by ad spend.

## Before you start

- Ask for the sale plan: products, discount, dates, and if it is a page price or a checkout code. Can codes be combined?
- Ask for costs per unit: product cost, shipping and packing, payment fee in percent, other costs. The server does not return them. Never assume costs. Without them, stop after check 1.
- Ask for the target ROAS of each campaign. The server does not return it.
- Default dates for sales now: the last 28 complete days. State the exact dates.
- This skill only plans. It changes nothing.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces` first and ask which one. For a missing platform, offer a link from `ryze_create_connection_link`, or files. If a tool asks for a plan, say so once and use files.
2. Call `shopify_get_shop` for the store and currency.
3. Find each product with `shopify_list_products` and `search`, then call `shopify_get_product` for price and stock by variant.
4. Call `shopify_get_orders_summary` with `top_products` 50 for units sold now. If `truncated` is true, use shorter date ranges and add them up.
5. Call `google_ads_list_accounts`, `google_ads_list_campaigns` (budget, bidding strategy) and `google_ads_get_performance` with `level` "campaign".
6. Call `meta_ads_list_ad_accounts`, then `meta_ads_get_performance` by campaign.

**From files.** A sale list, a cost file by SKU, and campaign reports with spend, purchases, purchase value and target ROAS. A Shopping report by Item ID shows which Google campaign sells which product; the server does not.

## Checks

Use P for the full price, S for the sale price, V for all costs per unit except the payment fee, and f for the fee as a decimal (3% is 0.03). Leave tax out of P and S.

1. **Is the starting price right?** Compare the planned full price with Shopify. The server does not return the compare-at price, so ask if the product is already on sale.
2. **What does one unit earn?** Full price: P - V - f x P. Sale price: S - V - f x S. If the sale result is zero or less, the product earns nothing before ads, and no ROAS can fix that.
3. **Break-even ROAS in the sale.** S divided by what one unit earns at S. That amount is also the most you can pay in ads per unit sold.
4. **Does the campaign target cover it?** If the sale break-even is above the target ROAS, the campaign can hit its target and still lose money here. The lowest price a target T covers is V / (1 - f - 1/T), with T as a number (350% is 3.5). If the part in brackets is zero or less, no price works at this target.
5. **How many more units?** The unit profit at full price divided by the unit profit at the sale price, minus 1. This extra volume is needed to earn the same before ads. It is not a forecast.
6. **Is there enough stock?** Units per day now, times (1 + extra volume), times the days of the sale. If stock is lower, suggest fewer days, a smaller discount, or no ads for that product.
7. **Campaign view.** Only for a campaign that advertises one product: its current ROAS times (S / P) is the ROAS it would have with the same number of purchases. Compare with check 3. For mixed campaigns, write "not judged by product".

**Example (invented numbers).** Price 100, costs 50, fee 3%. A unit earns 47. At 20% off it sells for 80 and earns 27.60: break-even ROAS is 2.90, and 70% more units are needed. At 30% off it sells for 70 and earns 17.90: break-even is 3.91. With a target of 3.5, 20% off works and 30% off loses money.

## Output

1. Two or three sentences: which products can run as planned, which cannot, and the deepest discount that works.
2. Product table: full price, sale price, earned per unit before and in the sale, break-even ROAS, target, extra units needed, stock, verdict.
3. For each product that fails, three options with numbers: a smaller discount, a higher target for the sale days, or leaving it out of the ads.
4. A list for the day before: price on the page, `sale_price` in the feed, checkout code, stock, budgets. The user makes these changes.

## Limits

- Results are before returns, so real profit can be lower.
- If an ad platform counts tax as sales, the real break-even is higher. Check with `shopify-ads-conversion-values`.
- The top product list can miss slow sellers. Missing does not mean zero sales.
- Extra demand is unknown in advance. If the user expects a number, label it as theirs.
