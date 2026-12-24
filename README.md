# Shopify Ads by Ryze AI

See what your ads really earn. This plugin puts your Shopify orders next to your Google Ads and Meta Ads spend, so you know what is left after product costs and ads, and not only what each ad platform claims. It also finds problems in your product feed, checks a sale before you start it, and groups products for Google Shopping. It works from live data or from your own files.

Ryze AI is independent of Shopify, Google and Meta. They do not make, sponsor or endorse this plugin.

## What you can ask

- "Are my ads profitable? Compare my Shopify orders with Google and Meta for the last 28 days."
- "Which products are disapproved or have the wrong price in my Google feed?"
- "Can I afford 25% off next week and still run ads?"
- "Make custom labels for my Shopping campaigns by margin and stock."
- "Why does Google Ads show more revenue than Shopify?"

## Skills

| Skill | What to ask | What you get |
|---|---|---|
| `shopify-ads-roas` | "What is my real ROAS?" | Profit after ads, and each platform's claim next to store orders |
| `shopify-ads-feed-check` | "Check my product feed" | Wrong prices, stock and texts, with the fix; text updates in Shopify after your yes |
| `shopify-ads-promo-planner` | "How deep can I discount?" | Break-even ROAS, needed extra sales and a stock check for each product |
| `shopify-ads-custom-labels` | "Group my products for Shopping" | A label file for Merchant Center and a campaign split |
| `shopify-ads-conversion-values` | "Is my conversion tracking right?" | Wrong actions and values, and the target ROAS that breaks even |

The feed check is the only skill here that can change something: the SEO title, SEO description and description of a product. Changes are live in your store at once.

## What you need

- **For live data:** a Ryze AI account with an active plan or trial, and Shopify plus Google Ads or Meta Ads connected in it. Google Analytics is optional.
- **For files:** a Shopify order or product export and campaign reports from your ad platforms.
- **In both cases:** your product costs or margin. Ryze AI does not read them from Shopify, and the assistant will ask instead of guessing. For the feed check, add your feed and the issue list from Merchant Center. For ad results by product, add a Google Shopping report by Item ID.

## How it connects

The plugin includes one remote server, `https://tools.get-ryze.ai/mcp`, run by Ryze AI. When you first use live data, your AI assistant asks you to sign in to Ryze AI and choose a workspace. You never paste a password or API key into the chat. The assistant then sends requests to the server, and the server reads from the accounts you connected in Ryze AI.

## What the server can do

All Ryze AI plugins share one server, so it has more tools than this plugin needs. Your assistant can see them once you sign in. They work only on platforms you connected.

- **Read:** campaigns, spend and results from Google Ads, Meta Ads, Microsoft Ads, TikTok Ads and LinkedIn Ads; ads in the public Meta Ad Library; Google Analytics 4 and Search Console reports; Google Drive files and sheets; Shopify products, content and order totals; WordPress posts and pages.
- **Change ads:** turn campaigns, ad groups or ad sets, ads and keywords on or off, change budgets and keyword bids, add keywords, create and edit Google search ads, upload images to Google Ads, and apply or dismiss Google Ads recommendations.
- **Spend money:** turning on a campaign or raising a budget spends money on your ad account. The server can also launch, change, pause and resume campaigns that Ryze AI manages for you, which spend your ad budget and carry a Ryze AI fee.
- **Publish and edit content:** publish WordPress drafts and edit live WordPress posts and pages, edit Shopify product descriptions and article texts, edit the search title and description of Shopify products, collections, pages and articles, and submit a sitemap to Search Console.
- **Edit Google Drive files:** create Google Sheets and Docs, and add or replace content in them.
- **Delete:** delete or archive campaigns, ad groups or ad sets, and ads on Meta, TikTok and LinkedIn, remove Google Ads and Microsoft Ads keywords, remove images and texts from Google Ads asset groups, move WordPress posts and pages to the trash, and delete sitemaps and scheduled reports. Some of these cannot be undone.
- **Send and schedule:** create scheduled tasks that Ryze AI runs on its own and emails the result, and send feedback to the Ryze AI team.
- **Change access:** create a one-time link that connects another platform to your workspace.

It has no tools that control a web browser.

## Stay in control

The skills tell the assistant to read first, show you every change with its old and new value, and wait for your yes. That is an instruction, not a technical lock. You can also:

- open the connector settings in your AI app and, where the app allows it, block the tools you do not want or require a confirmation before they run;
- connect only the platforms you need;
- work from files and not sign in at all.

## Privacy and support

The plugin itself has no scripts, no hooks and no tracking, and it stores nothing. With live data, Ryze AI handles your data under its [privacy policy](https://www.get-ryze.ai/privacy) and [terms](https://www.get-ryze.ai/terms-of-use). For help, go to https://help.get-ryze.ai/.

## License

MIT. See the LICENSE file.
