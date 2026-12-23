---
name: shopify-ads-roas
description: 'Puts real Shopify orders next to Google Ads and Meta Ads spend: what is left after ads, how many sales each platform claims compared with the store, and which products cannot pay for their ads. Use when asked "are my ads profitable", "what is my real ROAS", "why do Meta and Shopify show different sales" or "which products lose money on ads". For a planned discount use shopify-ads-promo-planner.'
---

# Shopify ads ROAS

You learn if the store made or lost money after product costs and ads, and if an ad platform claims more sales than the store can confirm. ROAS means sales divided by ad spend.

## Before you start

- Ask for the **contribution margin**: the share of a sale left after product cost, shipping, payment fees and other costs per order, before ads. A cost file by SKU is better. The server does not return costs. Never assume a margin. Without one, do checks 1 to 3 and write "profit: not checked".
- Ask for ad spend on other platforms and add it.
- Default dates: the last 28 complete days and the 28 days before. Shopify normally shows only 60 days of orders. State the exact dates.
- This skill only reads; it changes nothing.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces` first and ask which one. For a missing platform, offer a link from `ryze_create_connection_link`, or files. If a tool asks for a plan, say so once and use files.
2. Call `shopify_get_shop`. Confirm the store, currency and time zone.
3. Call `shopify_get_orders_summary` for each period with `top_products` 50. If `truncated` is true, only 500 orders were read: use shorter date ranges and add up the results.
4. Call `google_ads_list_accounts` (ask which one if there are several; under a manager account use `google_ads_list_manager_clients`), then `google_ads_get_performance` with `level` "campaign" for both periods, and `google_ads_list_conversion_actions`.
5. Call `meta_ads_list_ad_accounts`, then `meta_ads_get_performance` by campaign. Use purchases, not all conversions.

**From files.**

- Shopify order export: order number, payment status, SKU, quantity, price, discount, tax, shipping. Ask the user to remove names, emails and addresses.
- Campaign reports from Google Ads and Meta: spend, purchases, purchase value.
- For check 6: a cost file by SKU and a Google Shopping report by Item ID. The server has no ad spend by product.

## Checks

1. **Can the numbers be compared?** Use the same dates and one currency; if currencies differ, ask for the rate. Store revenue is the order total after edits and refunds, so it can include tax and shipping. Ask for both totals and subtract them to get **net sales**. If unknown, use revenue and call every profit figure an upper limit. If Google Ads also counts other actions toward bidding, its conversions are not all sales.
2. **Platform claim against the store.** For each platform on its own: claimed purchases divided by store orders, and claimed value divided by store revenue. Never add platforms together, because two can claim the same order. A share above 100% usually means double counting or other actions in the count. Then run `shopify-ads-conversion-values`.
3. **Store ROAS.** All net sales divided by all ad spend. It includes orders that ads did not bring, so it flatters the ads. Also show ad spend per order.
4. **Break-even ROAS** is 1 divided by the contribution margin: 2.5 for a 40% margin. Profit after ads is net sales times margin, minus spend.
   - Store ROAS below break-even: the ads cost more than all orders earned.
   - Above break-even: the store total is positive. It does not prove that each campaign pays.
   - If only the gross margin is known, the real break-even is higher.
5. **Did extra spend pay?** Compare the two periods: the change in net sales times margin, minus the change in spend. Example: spend rose by 3,000, net sales by 5,000. At a 40% margin that is 2,000 earned for 3,000 spent. Season and stock also move orders, so this is no proof.
6. **Products** (needs the Item ID report and a cost file). Match Item ID to SKU directly or by the user's map, never by title. Divide all store sales of a product by its ad spend and compare with its own break-even. Below: it cannot pay for its ads even with every sale counted. Above: still open. Rule of thumb: no verdict below 20 orders.

## Output

1. Two or three sentences: money left after ads, dates, currency, confidence.
2. Table by period: orders, net sales, ad spend, store ROAS, break-even ROAS, profit after ads.
3. Table by platform: spend, claimed purchases, share of store orders, claimed value, share of store revenue, platform ROAS.
4. The product table, if checked.
5. Up to three next steps with campaign, amount, and where the user makes the change.

## Limits

- The server does not return costs, refund amounts, tax, discounts or the source of an order. It cannot link an ad to an order.
- Top product sales can be before discounts and refunds and can miss lines of large orders, so they may not match revenue.
- A platform may date a purchase by the ad click, the store by the order. Small differences are normal.
- With fewer than 20 orders in a period (rule of thumb), report the numbers and give no budget advice.
