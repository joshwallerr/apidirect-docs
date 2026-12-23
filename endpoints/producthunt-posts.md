# Product Hunt Posts

Get Product Hunt's daily, weekly, monthly or yearly leaderboard for any date. Returns each launch's name, tagline, description, website, category, topics, upvotes, comments and leaderboard ranks, plus the product it belongs to.

## Endpoint

```
GET /v1/producthunt/posts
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
| `period` | No | Leaderboard period: daily (default), weekly, monthly, yearly |
| `date` | No | Leaderboard date (YYYY-MM-DD) |
| `year` | No | Leaderboard year (e.g. 2026) |
| `month` | No | Leaderboard month as a number (e.g. 12) |
| `day` | No | Day of the month, for a daily leaderboard |
| `week` | No | ISO week number, for a weekly leaderboard |
| `page` | No | Page number, 1-10 (default: 1) |
| `featured` | No | Set to true to list only featured launches, or false to list every launch posted (default: true) |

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
| `posts[].category_source` | string | Kind of category in `category`: `topic` or `product_category` |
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
| `posts[].categories` | array | Product categories the launch is listed in |
| `posts[].categories[].category_id` | string | Category ID |
| `posts[].categories[].name` | string | Category name |
| `posts[].categories[].slug` | string | Category slug |
| `posts[].categories[].path` | string | Category path (e.g. `/categories/notes-documents`) |
| `posts[].categories[].url` | string | Category page URL |
| `has_next_page` | boolean | Whether more results are available |
| `date` | string | Leaderboard date (YYYY-MM-DD) |
| `total` | integer | Total number of launches on the leaderboard |
| `period` | string | Echo of the leaderboard period |
| `featured` | string | Echo of the featured filter |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/producthunt/posts?period=daily" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/producthunt/posts",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"period": "daily"}
)
print(response.json())
```

## Example Response

```json
{
  "posts": [
    {
      "post_id": "1351325",
      "slug": "shop-honestly",
      "name": "Shop Honestly",
      "tagline": "Honest reviews from social media, right where you shop",
      "description": "Honest reviews from social media, right where you shop",
      "description_source": "tagline",
      "category": "Chrome Extensions",
      "category_slug": "chrome-extensions",
      "category_source": "topic",
      "website": null,
      "launch_url": null,
      "url": "https://www.producthunt.com/posts/shop-honestly",
      "thumbnail": "https://ph-files.imgix.net/d869e36b-0fc6-4fa7-8f2e-49ab67d506ad.png?auto=format",
      "upvotes": 256,
      "launch_day_score": 256,
      "comments": 75,
      "daily_rank": "1",
      "weekly_rank": "1",
      "monthly_rank": "684",
      "featured_at": "2026-12-22 08:00:01",
      "created_at": "2026-12-22 08:00:01",
      "is_featured": true,
      "topics": [
        {
          "topic_id": "34",
          "slug": "chrome-extensions",
          "name": "Chrome Extensions",
          "description": null,
          "followers": null,
          "image_url": null
        },
        {
          "topic_id": "278",
          "slug": "e-commerce",
          "name": "E-Commerce",
          "description": null,
          "followers": null,
          "image_url": null
        }
      ],
      "product": {
        "product_id": "1161635",
        "slug": "honestly",
        "name": null,
        "tagline": null,
        "description": null,
        "website": null,
        "website_domain": null,
        "url": "https://www.producthunt.com/products/honestly",
        "logo_url": null,
        "review_count": null,
        "rating": null,
        "followers": null,
        "is_no_longer_online": null
      },
      "categories": []
    }
  ],
  "has_next_page": null,
  "date": "2026-12-22",
  "total": null,
  "period": "daily",
  "featured": true,
  "page": 1,
  "count": 19
}
```
