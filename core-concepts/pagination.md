# Pagination

API Direct endpoints support pagination to retrieve multiple pages of results. There are two pagination patterns depending on the endpoint.

## Pattern 1: `page` Parameter

Some endpoints use a `page` parameter where you request one page at a time. Each request returns a single page of results.

**Endpoints using `page`:** LinkedIn Posts, Reddit Posts, Forum Posts, Amazon, Trustpilot Company Search, Category Companies and User Profile, Substack Search Posts, Search Users, Search Publications and Category Publications, G2 Product Search, Category Products, Seller Search and Seller Details, Crunchbase News, App Store New Apps and Sitemap, Capterra Category Products and Sitemap, Product Hunt Posts, Product Search, User Search, User Profile, Topics, Topic Posts, Categories, Category Products, Collections and Discussions

```bash
# Get page 1
curl "https://apidirect.io/v1/reddit/posts?query=python&page=1" \
  -H "X-API-Key: YOUR_API_KEY"

# Get page 2
curl "https://apidirect.io/v1/reddit/posts?query=python&page=2" \
  -H "X-API-Key: YOUR_API_KEY"
```

The response includes the current `page` number:

```json
{
  "posts": [...],
  "page": 2,
  "count": 20
}
```

## Pattern 2: `pages` Parameter

Other endpoints use a `pages` parameter that fetches multiple pages in a single API call. This is useful for retrieving larger result sets without making multiple requests.

Check the endpoint’s parameters for its page limit and [how many pages count toward usage](#billing-note).

```bash
# Fetch 3 pages of results in one call
curl "https://apidirect.io/v1/twitter/posts?query=AI&pages=3" \
  -H "X-API-Key: YOUR_API_KEY"
```

The response includes the number of `pages` fetched:

```json
{
  "posts": [...],
  "pages": 3,
  "count": 60
}
```

## Page Limits

| Endpoint | Param | Max Pages |
|----------|-------|-----------|
| LinkedIn Posts | `page` | 25 |
| LinkedIn Person Posts | `page` | 30 |
| LinkedIn Company Posts | `page` | 50 |
| LinkedIn Companies | `page` | 100 |
| LinkedIn Jobs | `page` | 40 |
| Reddit Posts | `page` | 12 |
| Forum Posts | `page` | 10 |
| Twitter (all paginated endpoints except following) | `pages` | 20 |
| Twitter User Following | `pages` | 175 |
| Facebook (page posts/photos/videos/reviews, group posts, search posts/pages/videos/events) | `pages` | 15 |
| Facebook Post Comments | `pages` | 20 |
| Facebook Page Reels, Group Search | `pages` | 10 |
| Reddit Comments | `pages` | 10 |
| Reddit Search Users | `pages` | 4 |
| Reddit Search Subreddits | `pages` | 10 |
| Reddit Post Comments | `pages` | 80 |
| Reddit User Posts, User Comments, Subreddit Posts | `pages` | 40 |
| Reddit Trending Posts | `pages` | 20 |
| YouTube Videos | `pages` | 20 |
| YouTube Channels | `pages` | 20 |
| YouTube Comments | `pages` | 20 |
| Truth Social User Posts | `pages` | 20 |
| Bluesky (all paginated endpoints) | `pages` | 20 |
| Substack Search Posts | `page` | 101 |
| Substack Search Users | `page` | 4 |
| Substack Search Publications | `page` | 4 |
| Substack Publication Posts | `pages` | 100 |
| Substack Category Publications | `page` | 21 |
| Substack User Posts | `pages` | 60 |
| Substack User Activity | `pages` | 250 |
| Substack Notes | `pages` | 250 |
| Substack Category Feed | `pages` | 250 |
| Instagram Posts | `pages` | 20 |
| Instagram User Posts | `pages` | 20 |
| Instagram User Followers | `pages` | 40 |
| Instagram User Following | `pages` | 40 |
| Instagram Post Comments | `pages` | 20 |
| Instagram Comment Replies | `pages` | 10 |
| Instagram Hashtag Posts | `pages` | 10 |
| TikTok Videos | `pages` | 10 |
| Web Search | `pages` | 10 |
| Trustpilot Company Reviews | `pages` | 10 |
| Trustpilot Company Search, Category Companies, User Profile | `page` | 500 |
| G2 Product Search | `page` | 500 |
| G2 Product Reviews | `pages` | 10 |
| G2 Product Integrations | `pages` | 20 |
| Pinterest (all paginated endpoints) | `pages` | 20 |
| Telegram Channel Posts and Post Comments | `pages` | 20 |
| Telegram Channel Search | `pages` | 2 |
| Quora Question Answers, Question Followers, Question Comments, Answer Upvoters, Answer Comments, Comment Replies, Post Comments, User Followers, User Following, User Spaces, User Topics and Space People | `pages` | 20 |
| Quora User Answers, User Questions, User Posts, Topic Answers and Space Posts | `pages` | 2 |
| Yelp Area Search | `pages` | 40 |
| Yelp Business Reviews | `pages` | 10 |
| Glassdoor Company Jobs | `pages` | 20 |
| Glassdoor Company Interviews and Company Salaries | `pages` | 10 |
| Indeed Job Search | `pages` | 40 |
| Indeed Company Reviews | `pages` | 10 |
| Crunchbase Company Search, Investor Search, People Search, Funding Round Search, Acquisition Search, IPO Search, Event Search, Hub Search, School Search, Company Lists, Person Lists, Funding Round Investors and Event Lists | `pages` | 100 |
| Google Play (all paginated endpoints) | `pages` | 20 |
| App Store App Reviews | `pages` | 10 |
| Capterra Product Reviews | `pages` | 20 |
| Facebook Ad Library Search and Ad Variations | `pages` | 20 |
| Product Hunt Posts | `page` | 10 |
| Product Hunt Product Reviews | `pages` | 20 |
| Medium (all paginated endpoints) | `pages` | 20 |

## Pattern 3: `limit` Parameter

The News Articles endpoint uses a `limit` parameter to control how many results are returned per request (1-100, default 10). Unlike `page` or `pages`, this is not paginated — you get up to `limit` results in a single call.

**Endpoints using `limit`:** News Articles

```bash
# Get 50 news articles
curl "https://apidirect.io/v1/news/articles?query=technology&limit=50" \
  -H "X-API-Key: YOUR_API_KEY"
```

The response includes the requested `limit` and actual `count`:

```json
{
  "articles": [...],
  "limit": 50,
  "count": 50
}
```

## Billing Note

Each billable page counts as one request toward the endpoint’s monthly free allowance and [volume pricing](/docs/pricing#volume-pricing). If you are one page away from a lower rate and use three pages, the first uses your current rate and the next two use the lower rate.

If results run out early, the following endpoints count **pages fetched**, with a minimum of one per successful call. A fetched page can be empty. Any charge is reduced in proportion to the unused pages.

- All per-page endpoints on Bluesky, Facebook, Substack and Threads
- Twitter [Search Posts](/docs/twitter-posts) and [Search Users](/docs/twitter-users)
- Instagram [User Followers](/docs/instagram-user-followers) and [User Following](/docs/instagram-user-following)
- All per-page Reddit endpoints except [Search Comments](/docs/reddit-comments)
- All per-page TikTok endpoints except [Search Videos](/docs/tiktok-videos) and [Search Users](/docs/tiktok-users)
- All per-page endpoints on G2, Pinterest, Snapchat, Telegram, Quora, Twitch, Yelp, Glassdoor, Indeed, Crunchbase, Google Play, App Store, Capterra, Product Hunt and Medium

Other per-page endpoints count **pages requested**. For example, `pages=3` on [Web Search](/docs/web-search) counts as three requests even if fewer results are available.

The News Articles endpoint is billed as a single request regardless of the `limit` value.

## Endpoints Without Pagination

Some endpoints return everything the platform exposes in a single billed request, so they take no pagination parameter at all: Instagram User Stories, Instagram User Highlights, Instagram Highlight Stories, and Instagram Post Likes.
