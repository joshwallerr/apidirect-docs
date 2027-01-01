# Claude Code

Use API Direct as an MCP server in Claude Code to search social media and news directly from your terminal.

## Setup

Run this command:

```bash
claude mcp add --transport http apidirect https://apidirect.io/mcp
```

Then sign in. In Claude Code, run `/mcp`, choose **apidirect** and follow the steps in your browser: log in to API Direct or create an account, pick the account to bill, and approve. `claude mcp login apidirect` does the same from your shell.

That's it. Claude Code can now use every API Direct endpoint: social media, ecommerce, travel, real estate, reviews, jobs, app stores, company and website data, AI answers, forums and news.

### Using an API key instead

To connect without signing in, send a key from the [API Keys](https://apidirect.io/dashboard/keys) page in a header:

```bash
claude mcp add --transport http apidirect https://apidirect.io/mcp --header "X-API-Key: YOUR_API_KEY"
```

## Usage

Ask Claude Code to search any supported platform. For example:

- "Search LinkedIn for posts about AI agents"
- "Find recent Reddit discussions about React Server Components"
- "Search Twitter for posts about the latest OpenAI release"
- "Get @elonmusk's Twitter profile"
- "Show me the latest tweets from @OpenAI"
- "What's trending on Twitter right now?"
- "Find YouTube videos about MCP servers"
- "Search news for articles about climate policy"

Claude Code will automatically call the right tool and return results.

## Available Tools

All API Direct endpoints are available as MCP tools. This includes search across LinkedIn, Twitter/X, Facebook, Reddit, YouTube, Instagram, TikTok, Douyin, Xiaohongshu, Pinterest, Snapchat, Telegram, Quora, Twitch, Medium, Bing, forums, and news. There are also tools for reviews (Trustpilot, Yelp, Tripadvisor, G2, Capterra, Glassdoor, Indeed), ecommerce (Amazon, Walmart, eBay, Etsy, AliExpress, Shopify, TikTok Shop), travel and real estate (Airbnb, Booking.com, Zillow), jobs (Upwork, Naukri, Greenhouse, Lever, Ashby, Workday, Workable), app stores (Google Play, App Store), company and website data (Crunchbase, Product Hunt, Similarweb, Websites), search trends and ads (Google Trends, Google Ads Transparency), AI answers (ChatGPT, Gemini, Copilot), and more. See the [endpoint documentation](/docs/linkedin-posts) for the full list.

## Removing the Server

```bash
claude mcp remove apidirect
```

## Troubleshooting

**"needs you to sign in"** — Run `/mcp`, choose **apidirect** and authenticate, or run `claude mcp login apidirect`.

**"Invalid API key"** — Double-check your API key in the [dashboard](https://apidirect.io/dashboard/keys). Keys start with `ak_live_`.

**"Rate limit exceeded"** — You've hit your plan's rate limit. Check your [usage](https://apidirect.io/dashboard) or upgrade your plan.
