# Introduction

API Direct is a pay-as-you-go API that lets you search real-time data across social media and news through a single, unified interface.

[Get API Key](/signup) [Quickstart](/docs/quickstart)

## Supported Platforms

- [**LinkedIn**](/platforms/linkedin) - Search posts and articles
- [**Twitter / X**](/platforms/twitter) - Search tweets and threads
- [**Bluesky**](/platforms/bluesky) - Search posts and users, profiles, feeds, followers, likes, and post engagement
- [**Substack**](/platforms/substack) - Search posts, Notes and publications, profiles, archives, comments, and leaderboards
- [**Facebook**](/platforms/facebook) - Pages, groups, posts, photos, videos, reels, and reviews
- [**Reddit**](/platforms/reddit) - Search posts and comments
- [**YouTube**](/platforms/youtube) - Search videos with date filters
- [**Instagram**](/platforms/instagram) - Search posts by hashtag
- [**TikTok**](/platforms/tiktok) - Search videos with engagement metrics
- [**Threads**](/platforms/threads) - Search posts and users, profiles, and user posts
- [**Truth Social**](/platforms/truthsocial) - Search posts
- [**Pinterest**](/platforms/pinterest) - Search pins, boards and users, pin details, comments, and boards
- [**Snapchat**](/platforms/snapchat) - Profiles, stories, highlights, Spotlight videos, and lenses
- [**Telegram**](/platforms/telegram) - Search channels, channel posts, post details, and comments
- [**Quora**](/platforms/quora) - Questions, answers, comments, profiles, topics, and spaces
- [**Twitch**](/platforms/twitch) - Search channels and games, streams, videos, clips, and schedules
- [**Medium**](/platforms/medium) - Search articles, users and publications, article content, responses, and lists
- [**Douyin**](/platforms/douyin) - Search videos and users, video details, comments, profiles, trending searches, hashtags, and music
- [**Xiaohongshu**](/platforms/xiaohongshu) - Search users, note details, comments, profiles, followers, and trending notes
- [**Trustpilot**](/platforms/trustpilot) - Company reviews, company search, categories, and reviewer profiles
- [**Yelp**](/platforms/yelp) - Search businesses, business details, reviews, photos, and menus
- [**Tripadvisor**](/platforms/tripadvisor) - Search hotels, restaurants and attractions, location details, reviews, and photos
- [**Airbnb**](/platforms/airbnb) - Search listings, listing details, reviews, calendars, and hosts
- [**Booking.com**](/platforms/booking) - Search hotels, hotel details, reviews, availability, and destinations
- [**Zillow**](/platforms/zillow) - Search properties and agents, property details, comps, value history, and market trends
- [**G2**](/platforms/g2) - Search products, product details, reviews, pricing, features, and categories
- [**Capterra**](/platforms/capterra) - Search products, product details, reviews, pricing, alternatives, and categories
- [**Glassdoor**](/platforms/glassdoor) - Company search, company details, reviews, jobs, interviews, and salaries
- [**Indeed**](/platforms/indeed) - Search jobs, job details, company reviews, and salaries
- [**Upwork**](/platforms/upwork) - Search jobs, job details, and search filters
- [**Naukri**](/platforms/naukri) - Search jobs, job details, similar jobs, and company details
- [**Greenhouse**](/platforms/greenhouse) - A company's open jobs and job details
- [**Lever**](/platforms/lever) - A company's open jobs and job details
- [**Ashby**](/platforms/ashby) - A company's open jobs and job details
- [**Workday**](/platforms/workday) - Company career sites, open jobs, job details, and similar jobs
- [**Workable**](/platforms/workable) - Search jobs, a company's open jobs, and job details
- [**Crunchbase**](/platforms/crunchbase) - Companies, people, investors, funding rounds, acquisitions, events, and news
- [**Similarweb**](/platforms/similarweb) - Website traffic, competitors, top websites and apps, technologies, and market share
- [**Product Hunt**](/platforms/producthunt) - Launches, products, reviews, topics, collections, discussions, and users
- [**Amazon**](/platforms/amazon) - Search products, product details, best sellers, and seller profiles
- [**Walmart**](/platforms/walmart) - Search products, product details, variants, and customer reviews
- [**eBay**](/platforms/ebay) - Search items, item details, sold prices, seller profiles, and deals
- [**Etsy**](/platforms/etsy) - Search listings, listing details, reviews, shops, and categories
- [**AliExpress**](/platforms/aliexpress) - Search products, product details, reviews, shipping, stores, and deals
- [**Shopify**](/platforms/shopify) - Any Shopify store's products, collections, pages, search, and contact details
- [**TikTok Shop**](/platforms/tiktokshop) - Search products and sellers, product details, reviews, best sellers, and deals
- [**Google Play**](/platforms/googleplay) - Search apps, app details, reviews, top charts, and developer apps
- [**App Store**](/platforms/appstore) - Search apps, app details, reviews, top charts, and categories
- [**Google Maps**](/platforms/places) - Search places, place details, reviews, and photos
- [**Bing**](/platforms/bing) - Web, image, video, news, and shopping search results
- [**Google Trends**](/platforms/googletrends) - Interest over time and by region, related queries, and trending searches
- [**Google Ads Transparency**](/platforms/googleads) - Search advertisers, advertiser details, the ads they run, and political ads
- [**Websites**](/platforms/website) - Page content, crawls, structured data, contacts, tech stack, WHOIS, DNS, and SSL certificates
- [**ChatGPT**](/platforms/chatgpt) - Send a prompt to ChatGPT and get its answer with citations
- [**Gemini**](/platforms/gemini) - Send a prompt to Gemini and get its answer with reference links
- [**Copilot**](/platforms/copilot) - Send a prompt to Copilot and get its answer with citations
- [**Web Search**](/docs/web-search) - Real-time Google organic search results with country, language, and geo targeting
- [**Google AI Mode**](/docs/google-ai-mode) - Send a prompt to Google's AI Mode and get a Markdown-formatted answer with citations
- [**Forums**](/docs/forum-posts) - Search discussion boards and Q&A sites across the web
- [**News**](/docs/news-articles) - Search news articles from thousands of sources worldwide

## Base URL

All API requests are made to:

```
https://apidirect.io
```

## Key Features

**Unified response format** - Every endpoint returns the same core fields: `title`, `url`, `date`, `author`, `source`, `domain`, and `snippet`. This makes it easy to work with data from multiple platforms without writing platform-specific parsing logic.

**Pay as you go** - Each endpoint charges per request or page. Most offer automatic [volume pricing](/docs/pricing#volume-pricing). There are no monthly subscriptions or commitments.

**Free tier** - Most endpoints include 50 free requests each month. Places Search, Place Reviews, Place Photos, Pinterest Pin Search and Pinterest Board Pins include 20 each. No card is required to start.

**Real-time data** - Results are fetched in real-time when you make a request. Access posts from the last few seconds to several years ago.

**Simple authentication** - Authenticate with a single API key passed in the `X-API-Key` header.

## Next Steps

- Follow the [Quickstart](/docs/quickstart) guide to make your first API call
- Learn about [Authentication](/docs/authentication)
- Browse the [endpoint directory](/endpoints) for detailed parameter and response references
