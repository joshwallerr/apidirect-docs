# ChatGPT

Use API Direct as an MCP server in ChatGPT to search social media and news from your conversations.

## Setup

1. Open ChatGPT and go to **Settings** > **Connectors**
2. Under **Advanced settings**, toggle **Developer Mode** on
3. Click **Create** and fill in:
   - **Name:** API Direct
   - **Description:** Search social media, reviews, app stores, jobs, company data and news across LinkedIn, Twitter, Reddit, YouTube, Instagram, TikTok, Facebook, Pinterest, Yelp, G2, Crunchbase and more.
   - **Server URL:** the URL below, with your API key from the [API Keys](https://apidirect.io/dashboard/keys) page:

```
https://apidirect.io/mcp?token=YOUR_API_KEY
```

4. Click **Create**

## Usage

Once the app is created, just ask ChatGPT to search any platform in a new conversation:

- "Search LinkedIn for posts about AI agents"
- "Find recent Reddit discussions about React Server Components"
- "Search Twitter for posts about the latest OpenAI release"

ChatGPT will automatically use the API Direct tools and display the results.

## Available Tools

All API Direct endpoints are available as MCP tools. This includes search across LinkedIn, Twitter/X, Facebook, Reddit, YouTube, Instagram, TikTok, Douyin, Xiaohongshu, Pinterest, Snapchat, Telegram, Quora, Twitch, Medium, Bing, forums, and news. There are also tools for reviews (Trustpilot, Yelp, Tripadvisor, G2, Capterra, Glassdoor, Indeed), ecommerce (Amazon, Walmart, eBay, Etsy, AliExpress, Shopify, TikTok Shop), travel and real estate (Airbnb, Booking.com, Zillow), jobs (Upwork, Naukri, Greenhouse, Lever, Ashby, Workday, Workable), app stores (Google Play, App Store), company and website data (Crunchbase, Product Hunt, Similarweb, Websites), search trends and ads (Google Trends, Google Ads Transparency), AI answers (ChatGPT, Gemini, Copilot), and more. See the [endpoint documentation](/docs/linkedin-posts) for the full list.

## Troubleshooting

**Asked to sign in, or a 401 error** — Make sure the `?token=` parameter is included in the URL.

**"Invalid API key"** — Double-check your API key in the [dashboard](https://apidirect.io/dashboard/keys). Keys start with `ak_live_`.

**Developer Mode not available** — Check that your plan supports Developer Mode under **Settings** > **Connectors** > **Advanced settings**.
