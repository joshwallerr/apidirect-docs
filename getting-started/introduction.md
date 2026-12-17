# Introduction

API Direct is a pay-as-you-go API that lets you search real-time data across social media and news through a single, unified interface.

## Supported Platforms

- **LinkedIn** - Search posts and articles
- **Twitter / X** - Search tweets and threads
- **Bluesky** - Search posts and users, profiles, feeds, followers, likes, and post engagement
- **Substack** - Search posts, Notes and publications, profiles, archives, comments, and leaderboards
- **Facebook** - Pages, groups, posts, photos, videos, reels, and reviews
- **Reddit** - Search posts and comments
- **YouTube** - Search videos with date filters
- **Instagram** - Search posts by hashtag
- **TikTok** - Search videos with engagement metrics
- **Web Search** - Real-time Google organic search results with country, language, and geo targeting
- **Google AI Mode** - Send a prompt to Google's AI Mode and get a Markdown-formatted answer with citations
- **Forums** - Search discussion boards and Q&A sites across the web
- **News** - Search news articles from thousands of sources worldwide

## Base URL

All API requests are made to:

```
https://apidirect.io
```

## Key Features

**Unified response format** - Every endpoint returns the same core fields: `title`, `url`, `date`, `author`, `source`, `domain`, and `snippet`. This makes it easy to work with data from multiple platforms without writing platform-specific parsing logic.

**Pay as you go** - Each endpoint charges per request or page. Most offer automatic [volume pricing](/docs/pricing#volume-pricing). There are no monthly subscriptions or commitments.

**Free tier** - Most endpoints include 50 free requests each month. Places Search, Place Reviews and Place Photos include 20 each. No card is required to start.

**Real-time data** - Results are fetched in real-time when you make a request. Access posts from the last few seconds to several years ago.

**Simple authentication** - Authenticate with a single API key passed in the `X-API-Key` header.

## Next Steps

- Follow the [Quickstart](/docs/quickstart) guide to make your first API call
- Learn about [Authentication](/docs/authentication)
- Browse the [endpoint documentation](/docs/linkedin-posts) for detailed parameter and response references
