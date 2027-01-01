# Claude Desktop

Use API Direct as an MCP server in Claude Desktop to search social media and news from your conversations.

## Option 1: Connectors (Recommended)

[Add API Direct to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=API%20Direct&connectorUrl=https%3A%2F%2Fapidirect.io%2Fmcp) opens Claude with the connector filled in: check the URL, continue and sign in. Or add it by hand:

1. Open Claude Desktop and go to **Settings** > **Connectors**
2. Click **Add custom connector**
3. Paste the following URL:

```
https://apidirect.io/mcp
```

4. Continue and add the connector. If Claude asks for a sign-in method, choose **OAuth**

Claude then asks you to sign in to API Direct. Log in or create an account, pick the account to bill, and approve.

## Option 2: Config File

If you prefer manual configuration with an API key, add API Direct to your `claude_desktop_config.json`:

**macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`

**Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "apidirect": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://apidirect.io/mcp", "--header", "X-API-Key:${API_DIRECT_API_KEY}"],
      "env": {
        "API_DIRECT_API_KEY": "YOUR_API_KEY"
      }
    }
  }
}
```

Replace `YOUR_API_KEY` with your key from the [API Keys](https://apidirect.io/dashboard/keys) page. Restart Claude Desktop after saving the file.

This option requires Node.js to be installed, as it uses `npx` to run the `mcp-remote` bridge.

## Usage

Once connected, ask Claude to search any supported platform:

- "Search LinkedIn for posts about AI agents"
- "Find recent Reddit discussions about React Server Components"
- "Search Twitter for posts about the latest OpenAI release"

Claude will ask for permission the first time it uses a tool, then return results inline.

## Available Tools

All API Direct endpoints are available as MCP tools. This includes search across LinkedIn, Twitter/X, Facebook, Reddit, YouTube, Instagram, TikTok, Douyin, Xiaohongshu, Pinterest, Snapchat, Telegram, Quora, Twitch, Medium, Bing, forums, and news. There are also tools for reviews (Trustpilot, Yelp, Tripadvisor, G2, Capterra, Glassdoor, Indeed), ecommerce (Amazon, Walmart, eBay, Etsy, AliExpress, Shopify, TikTok Shop), travel and real estate (Airbnb, Booking.com, Zillow), jobs (Upwork, Naukri, Greenhouse, Lever, Ashby, Workday, Workable), app stores (Google Play, App Store), company and website data (Crunchbase, Product Hunt, Similarweb, Websites), search trends and ads (Google Trends, Google Ads Transparency), AI answers (ChatGPT, Gemini, Copilot), and more. See the [endpoint documentation](/docs/linkedin-posts) for the full list.

## Troubleshooting

**Asked to sign in again** — The connection was disconnected or has expired. Open **Settings** > **Connectors** and connect API Direct again.

**"Invalid API key"** — Double-check your API key in the [dashboard](https://apidirect.io/dashboard/keys). Keys start with `ak_live_`.

**Tools not appearing** — Restart Claude Desktop after adding the connector or editing the config file.

**Config file option not working** — Make sure Node.js is installed (`node --version`). The `mcp-remote` package is fetched automatically via `npx`.
