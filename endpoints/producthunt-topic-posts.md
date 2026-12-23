# Product Hunt Topic Posts

Get the launches in a Product Hunt topic by its slug. Returns each launch's name, tagline, description, categories, topics, launch date and product, with the product's rating, review count and followers.

## Endpoint

```
GET /v1/producthunt/topic/posts
```

**Price:** $0.004 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.004 |
| 10,001 to 50,000 | $0.003 |
| 50,001 to 250,000 | $0.002 |
| 250,001 to 1,000,000 | $0.0015 |
| Over 1,000,000 | $0.001 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `slug` | Yes | Topic slug, as in producthunt.com/topics/<slug> |
| `page` | No | Page number (default: 1). Each page returns up to 15 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `posts` | array | Array of launches |
| `posts[].post_id` | string | Post ID |
| `posts[].slug` | string | Post slug |
| `posts[].name` | string | Launch name |
| `posts[].tagline` | string | Launch tagline |
| `posts[].description` | string | Launch description |
| `posts[].description_source` | string | Which text `description` holds: `launch`, `product` or `tagline` |
| `posts[].category` | string | Name of the launch's main category |
| `posts[].category_slug` | string | Slug of the main category |
| `posts[].categories` | array | Product categories the launch is listed in |
| `posts[].categories[].category_id` | string | Category ID |
| `posts[].categories[].name` | string | Category name |
| `posts[].categories[].slug` | string | Category slug |
| `posts[].categories[].path` | string | Category path (e.g. `/categories/notes-documents`) |
| `posts[].categories[].url` | string | Category page URL |
| `posts[].website` | string | Product website URL |
| `posts[].launch_url` | string | URL the launch links to |
| `posts[].url` | string | Launch page URL |
| `posts[].thumbnail` | string | Thumbnail image URL |
| `posts[].upvotes` | integer | Number of upvotes |
| `posts[].launch_day_score` | integer | Score on launch day |
| `posts[].comments` | integer | Number of comments |
| `posts[].daily_rank` | string | Rank on the daily leaderboard |
| `posts[].weekly_rank` | string | Rank on the weekly leaderboard |
| `posts[].monthly_rank` | string | Rank on the monthly leaderboard |
| `posts[].featured_at` | string | Date and time featured (UTC) |
| `posts[].created_at` | string | Date and time posted (UTC) |
| `posts[].is_featured` | boolean | Whether the launch is featured |
| `posts[].topics` | array | Topics the launch is filed under |
| `posts[].topics[].topic_id` | string | Topic ID |
| `posts[].topics[].slug` | string | Topic slug |
| `posts[].topics[].name` | string | Topic name |
| `posts[].topics[].description` | string | Topic description |
| `posts[].topics[].followers` | integer | Number of followers |
| `posts[].topics[].image_url` | string | Topic image URL |
| `posts[].product` | object | Product the launch belongs to |
| `posts[].product.product_id` | string | Product ID |
| `posts[].product.slug` | string | Product slug |
| `posts[].product.name` | string | Product name |
| `posts[].product.tagline` | string | Product tagline |
| `posts[].product.description` | string | Product description |
| `posts[].product.website` | string | Product website URL |
| `posts[].product.website_domain` | string | Domain of the product website |
| `posts[].product.url` | string | Product page URL |
| `posts[].product.logo_url` | string | Product logo URL |
| `posts[].product.review_count` | integer | Number of reviews |
| `posts[].product.rating` | number | Average review rating, out of 5 |
| `posts[].product.followers` | integer | Number of followers |
| `posts[].product.is_no_longer_online` | boolean | Whether the product is marked as offline |
| `posts[].scheduled_at` | string | Date and time the launch was scheduled for (UTC) |
| `products` | array | Array of products |
| `products[].product_id` | string | Product ID |
| `products[].slug` | string | Product slug |
| `products[].name` | string | Product name |
| `products[].tagline` | string | Product tagline |
| `products[].description` | string | Product description |
| `products[].url` | string | Product page URL |
| `products[].logo_url` | string | Product logo URL |
| `products[].review_count` | integer | Number of reviews |
| `products[].rating` | number | Average review rating, out of 5 |
| `products[].followers` | integer | Number of followers |
| `products[].is_no_longer_online` | boolean | Whether the product is marked as offline |
| `has_next_page` | boolean | Whether more results are available |
| `total` | integer | Total number of launches in the topic |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/producthunt/topic/posts?slug=artificial-intelligence" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/producthunt/topic/posts",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"slug": "artificial-intelligence"}
)
print(response.json())
```

## Example Response

```json
{
  "posts": [
    {
      "post_id": "1184233",
      "slug": "cursor-for-ios-2",
      "name": "Cursor for iOS",
      "tagline": "Build with coding agents from anywhere",
      "description": "Cursor is now available as a native iOS app in public beta, so you can build from anywhere.\n\nUntil now, developers have worked around the limits of their local machines, keeping laptops half-open and caffeinated everywhere they go.\n\nWith Cursor for iOS, you can launch always-on agents in the cloud, or control agents running on your computer from your phone. Kick them off when ideas strike, get notified when work is ready for review, and merge PRs on the go.",
      "description_source": "launch",
      "category": "AI Coding Agents",
      "category_slug": "ai-coding-agents",
      "categories": [
        {
          "category_id": "88",
          "name": "AI Coding Agents",
          "slug": "ai-coding-agents",
          "path": "/categories/ai-coding-agents",
          "url": "https://www.producthunt.com/categories/ai-coding-agents"
        },
        {
          "category_id": "1585",
          "name": "Vibe Coding Tools",
          "slug": "vibe-coding",
          "path": "/categories/vibe-coding",
          "url": "https://www.producthunt.com/categories/vibe-coding"
        }
      ],
      "website": "https://apps.apple.com/app/cursor/id6767085653",
      "launch_url": "https://apps.apple.com/app/cursor/id6767085653",
      "url": "https://www.producthunt.com/posts/cursor-for-ios-2",
      "thumbnail": "https://ph-files.imgix.net/cac4f4a7-fb00-42d1-b741-9dfc26e0a56f.png?auto=format",
      "upvotes": 579,
      "launch_day_score": 528,
      "comments": 53,
      "daily_rank": "1",
      "weekly_rank": "5",
      "monthly_rank": "20",
      "featured_at": "2026-06-30 07:01:00",
      "created_at": "2026-06-30 07:01:00",
      "is_featured": true,
      "topics": [
        {
          "topic_id": "268",
          "slug": "artificial-intelligence",
          "name": "Artificial Intelligence",
          "description": null,
          "followers": null,
          "image_url": null
        },
        {
          "topic_id": "589",
          "slug": "development",
          "name": "Development",
          "description": null,
          "followers": null,
          "image_url": null
        }
      ],
      "product": {
        "product_id": "597151",
        "slug": "cursor",
        "name": "Cursor",
        "tagline": "AI coding agent",
        "description": null,
        "website": null,
        "website_domain": null,
        "url": "https://www.producthunt.com/products/cursor",
        "logo_url": "https://ph-files.imgix.net/d2edfb12-0064-4ea2-af46-12b43bbb2842.png?auto=format",
        "review_count": 997,
        "rating": 4.96,
        "followers": 85930,
        "is_no_longer_online": false
      },
      "scheduled_at": "2026-06-30 07:01:00"
    }
  ],
  "products": [
    {
      "product_id": "112572",
      "slug": "producthunt",
      "name": "Product Hunt",
      "tagline": "The place to discover your next favorite thing",
      "description": null,
      "url": "https://www.producthunt.com/products/producthunt",
      "logo_url": "https://ph-files.imgix.net/d618ea86-70ae-4d12-8ec2-0ed78c723ddf.png?auto=format",
      "review_count": 130,
      "rating": 4.82,
      "followers": 146026,
      "is_no_longer_online": false
    },
    {
      "product_id": "576351",
      "slug": "claude",
      "name": "Claude by Anthropic",
      "tagline": "A family of foundational AI models",
      "description": null,
      "url": "https://www.producthunt.com/products/claude",
      "logo_url": "https://ph-files.imgix.net/ae49ce7d-30a4-457b-823a-2e1ee8d44dbb.png?auto=format",
      "review_count": 1184,
      "rating": 4.97,
      "followers": 116591,
      "is_no_longer_online": false
    }
  ],
  "has_next_page": true,
  "total": 17094,
  "page": 1,
  "count": 15
}
```
