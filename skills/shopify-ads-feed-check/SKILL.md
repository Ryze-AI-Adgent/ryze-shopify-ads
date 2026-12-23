---
name: shopify-ads-feed-check
description: 'Shopify product feed check for Google Shopping with Ryze AI: find Merchant Center disapprovals, wrong prices, sold out products, missing data and weak product titles and descriptions. Sorts the fixes by money and can update product texts in Shopify after a clear yes. Use when asked "fix my Merchant Center disapprovals", "check my product feed", "why are my products not showing in Shopping" or "improve my product titles".'
---

# Shopify ads feed check

You get a list of products with problems, the right value next to the wrong one, and what to fix first. The feed is the product list that Google uses to build Shopping ads.

## Before you start

- Ask for two files from Merchant Center or the feed app: the feed, and the list of product issues. The server does not connect to Merchant Center. Without them, check only the store side and mark the rest "not checked".
- Ask which app builds the feed and which Shopify fields it uses for title and description. This decides whether a text change in Shopify reaches the ads.
- This skill reads first. It can change three texts in the live store: SEO title, SEO description and product description. It changes nothing without a clear yes.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces` first and ask which one. For a missing platform, offer a link from `ryze_create_connection_link`, or files. If a tool asks for a plan, say so once and use files.
2. Call `shopify_get_shop` to confirm the store and currency.
3. Call `shopify_list_products` with `status` "active" and `limit` 50. Pass `next_cursor` back as `cursor` until no more come.
4. Call `shopify_get_product` for products with a possible problem: description, and SKU, price and stock of up to 25 variants. Ask for the products export if a product has more.
5. Call `shopify_get_orders_summary` for the last 28 complete days with `top_products` 50, to put best sellers first.

**From files.**

- The feed: id, title, description, price, sale_price, availability, brand, gtin, link.
- Merchant Center issues: item, status, issue.
- The Shopify products export: SKU, price, compare-at price, stock, barcode. The server does not return the barcode or the compare-at price.
- A Google Shopping report by Item ID: clicks, cost, conversions. The server has no ad results by product.

## Checks

Match feed items to variants by SKU or by the user's ID map, never by title alone.

1. **Not serving.** For each disapproved item, write the cause in plain words, the fix and where the right value comes from. A new title does not bring back an item that is blocked for another reason.
2. **Price.** The feed price must equal the price on the product page. If the feed has a `sale_price`, compare that one with the Shopify price. Show both and ask which is right.
3. **Stock.** Flag items that the feed calls in stock while Shopify shows 0 or less. Ask if the store sells on backorder or does not track stock; the server does not show it.
4. **Missing data.** Flag an empty brand, GTIN, SKU, description or product link. Take a GTIN only from the Shopify barcode or the packaging. Never invent a value; write "needs source".
5. **Titles.** Good order: brand, product type, main feature, then color or size. Google allows up to 150 characters; keep the key words in the first 70 (rule of thumb). Flag words like "sale", prices, all capitals and emoji.
6. **Descriptions and SEO texts.** Flag empty texts, texts that contradict the product, and health or lifetime claims without proof.
7. **Order by money.** With the Item ID report, expected sales are the clicks of an item times the average conversion rate of all items. Rule of thumb for items without sales: 3 or more expected, check first; 1 to 3, watch; below 1, too little data. Without the report, sort by best sellers.

## Output

1. Two or three sentences: products checked, products with a problem, what to fix first.
2. Fix table: product, SKU, problem, feed value, Shopify value, fix, spend if known.
3. New texts, old and new side by side.
4. Up to three next steps, and who makes each one.

## Changes

Offer a change only when checks 4 to 6 found a problem in that text.

- `shopify_update_product_description` replaces the whole description.
- `shopify_update_product_seo` sets the SEO title (up to 255 characters), the SEO description (up to 320) or both. It reaches the ads only if the feed app reads these fields.

Prices, stock, barcodes, product titles, images and Merchant Center settings are changed by the user. Give the exact value.

1. Read the product again with `shopify_get_product`.
2. Show the store, the product, the full old text and the full new text. Say that it goes live at once, costs nothing and has no undo; the old text in the chat is the backup.
3. Wait for a clear yes for these exact products. Work in groups of up to five.
4. Send the complete new description HTML. Keep links, tables and images that were not part of the approval.
5. Read the product back and compare. If it differs, stop and tell the user.

## Limits

- The server does not see the feed, disapprovals, images, barcodes or compare-at prices.
- A better text does not promise more sales.
