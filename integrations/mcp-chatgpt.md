# ChatGPT

Use API Direct as an MCP server in ChatGPT to search social media and news from your conversations.

## Setup

1. Open [ChatGPT Plugins](https://chatgpt.com/plugins) in your browser
2. Click **Add** > **Add custom MCP server**
3. Fill in:
   - **Name:** API Direct
   - **Description:** Search social media, reviews, app stores, jobs, company data and news across LinkedIn, Twitter, Reddit, YouTube, Instagram, TikTok, Facebook, Pinterest, Yelp, G2, Crunchbase and more.
   - **Server URL:** the URL below

```
https://apidirect.io/mcp
```

4. Leave **Authentication** on **OAuth**, tick **I understand and want to continue** and click **Create as a plugin**
5. Click **Connect API Direct** and sign in: log in to API Direct or create an account, pick the account to bill, and approve

No API key is needed.

## Usage

Once the plugin is connected, start a new conversation, type `@` and choose **API Direct**, then ask it to search any platform:

- "Search LinkedIn for posts about AI agents"
- "Find recent Reddit discussions about React Server Components"
- "Search Twitter for posts about the latest OpenAI release"

ChatGPT uses the API Direct tools and displays the results.

## Available Tools

All API Direct endpoints are available as MCP tools. This includes search across LinkedIn, Twitter/X, Facebook, Reddit, YouTube, Instagram, TikTok, Douyin, Xiaohongshu, Pinterest, Snapchat, Telegram, Quora, Twitch, Medium, Bing, forums, and news. There are also tools for reviews (Trustpilot, Yelp, Tripadvisor, G2, Capterra, Glassdoor, Indeed), ecommerce (Amazon, Walmart, eBay, Etsy, AliExpress, Shopify, TikTok Shop), travel and real estate (Airbnb, Booking.com, Zillow), jobs (Upwork, Naukri, Greenhouse, Lever, Ashby, Workday, Workable), app stores (Google Play, App Store), company and website data (Crunchbase, Product Hunt, Similarweb, Websites), search trends and ads (Google Trends, Google Ads Transparency), AI answers (ChatGPT, Gemini, Copilot), and more. See the [endpoint documentation](/docs/linkedin-posts) for the full list.

## Troubleshooting

**Asked to sign in, or a 401 error** — Open the plugin in ChatGPT's settings and connect it again.

**No "Add custom MCP server" option** — Set it up in a browser at [chatgpt.com/plugins](https://chatgpt.com/plugins), not in the desktop app. Custom MCP servers are also not on every ChatGPT plan, and a workspace admin can turn them off.
