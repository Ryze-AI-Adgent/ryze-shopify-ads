---
name: shopify-ads-custom-labels
description: 'Groups Shopify products for Google Shopping and Performance Max by margin, sales, stock and price, writes the custom label file for Merchant Center, and proposes a campaign split with a safe target for each group. Use when asked "how do I group products in Shopping", "make custom labels for my feed", "split my Performance Max by margin" or "which products need their own campaign".'
---

# Shopify ads custom labels

You get a label file for Merchant Center and a short plan for which groups need their own campaign. A custom label is a private tag in the Google product feed. Shoppers never see it.

## Before you start

- Ask for costs per SKU: product cost, shipping, payment fee, other costs. The server does not return costs. Never assume a margin. A product without costs gets `margin-unknown`.
- Ask for the feed, or a list that links each Google item ID to a SKU. Labels need the exact item ID.
- Ask for the target ROAS of the Shopping and Performance Max campaigns. ROAS means sales divided by ad spend. The server does not return it.
- Ask which custom labels are in use now, so the new ones do not clash with them.
- Default dates: the last 28 complete days. State them.
- This skill writes a file and a plan. The user uploads the file and changes the campaigns.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces` first and ask which one. For a missing platform, offer a link from `ryze_create_connection_link`, or files. If a tool asks for a plan, say so once and use files.
2. Call `shopify_get_shop` for the store and currency.
3. Call `shopify_list_products` with `status` "active" and `limit` 50, and follow `next_cursor` to the end. This gives stock and the price range by product.
4. Call `shopify_get_product` for SKU, price and stock by variant (up to 25). For over 100 products, ask for the export instead.
5. Call `shopify_get_orders_summary` with `top_products` 50. If `truncated` is true, use shorter date ranges and add them up.
6. Call `google_ads_list_accounts`, `google_ads_list_campaigns` and `google_ads_get_performance` with `level` "campaign" for the Shopping and Performance Max campaigns.

**From files.** Products export (SKU, price, stock), order export (SKU, quantity, payment status), cost file, and a Google Shopping report by Item ID (campaign, cost, conversions). Ask for the last one even with live data; the server does not have it.

## Checks

1. **Margin and break-even.** Margin is the price minus all costs per unit, divided by the price, with tax left out. Break-even ROAS is 1 divided by the margin. A product that earns nothing per unit has no break-even: keep it out of the ads.
2. **Give the labels.** These limits are a rule of thumb. The user may change them.

| Label | Values |
|---|---|
| `custom_label_0` margin | `margin-high` 40% or more, `margin-mid` 30% to under 40%, `margin-low` under 30%, `margin-unknown` |
| `custom_label_1` units sold in the period | `sales-top` 20 or more, `sales-steady` 5 to 19, `sales-slow` 1 to 4, `sales-none`, `sales-unknown` |
| `custom_label_2` stock | `stock-out` 0, `stock-low` under 21 days, `stock-ok`, `stock-unknown` |
| `custom_label_3` price | three bands that fit the catalog |
| `custom_label_4` | left free, for example for a sale |

Days of stock are the stock divided by units sold per day. With no sales and stock left, use `stock-ok`.
3. **Unknown is not zero.** The order summary lists at most 50 products. If a product is not in it, use `sales-unknown` unless the order export shows zero.
4. **Target against break-even.** Flag each product whose break-even ROAS is above the target of its campaign. Example: a 22% margin breaks even at 4.55, so a campaign that hits a target of 300% (3.0) still loses money on it.
5. **Spend in the wrong place** (needs the Item ID report). List items that spend while sold out, items that are not in the store any more, and good sellers with no spend.
6. **Campaign split.** Start with one group per margin label, not one campaign per product. The target of a group must be above the highest break-even in it. Set no target for `margin-unknown`. Rule of thumb: a group with fewer than 30 conversions in the period joins the group with the next lower margin. Use sales and stock labels to exclude or divide products inside a group.

## Output

1. Two or three sentences: products labeled, biggest conflict between target and break-even, spend behind it.
2. The label file as a tab-separated block: `id`, `custom_label_0`, `custom_label_1`, `custom_label_2`, `custom_label_3`. Use item IDs exactly as in the feed.
3. Group table: products, conversions if known, highest break-even, lowest safe target.
4. Up to three next steps: add the file in Merchant Center as a supplemental source, check that the labels arrived, then change the campaigns.

## Limits

- Google allows five labels, up to 100 characters per value and up to 1,000 different values per label.
- Labels are a snapshot. Build the file again when sales or stock have moved.
- Sales in the order summary are by product, not by variant. Give all variants the same label, or use the order export.
- Margins are at the current price, before returns. If an ad platform counts tax as sales, the real break-even is higher.
