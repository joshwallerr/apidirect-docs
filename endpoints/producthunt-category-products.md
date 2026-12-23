# Product Hunt Category Products

Get the products in a Product Hunt category by its slug. Returns each product's launch with name, tagline, description, categories, topics and launch date, plus the product's rating, review count and followers.

## Endpoint

```
GET /v1/producthunt/category/products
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
| `slug` | Yes | Category slug, as in producthunt.com/categories/<slug> |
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
| `total` | integer | Total number of products in the category |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/producthunt/category/products?slug=ai-meeting-notetakers" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/producthunt/category/products",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"slug": "ai-meeting-notetakers"}
)
print(response.json())
```

## Example Response

```json
{
  "posts": [
    {
      "post_id": "1108834",
      "slug": "recall-2-0",
      "name": "Recall 2.0",
      "tagline": "Curate an AI that knows what you know. ",
      "description": "AI leveled the playing field. Intelligence has been commoditized. We believe the edge is your knowledge. Recall 1.0 was a place to store that knowledge. Summarized, organized and connected. Recall 2.0 turns that knowledge into your edge. AI grounded in everything you've saved and written. \"Condense my research, compare new studies, find the exact clip in my podcast.\" to “Pick a movie based on what I love” Talk to your knowledge, the internet, or both. You pick the model. API &amp; MCP included.",
      "description_source": "launch",
      "category": "Knowledge base software",
      "category_slug": "knowledge-base",
      "categories": [
        {
          "category_id": "43",
          "name": "Knowledge base software",
          "slug": "knowledge-base",
          "path": "/categories/knowledge-base",
          "url": "https://www.producthunt.com/categories/knowledge-base"
        },
        {
          "category_id": "76",
          "name": "Content Management Systems",
          "slug": "cms",
          "path": "/categories/cms",
          "url": "https://www.producthunt.com/categories/cms"
        }
      ],
      "website": "https://www.recall.it/",
      "launch_url": "https://www.recall.it/",
      "url": "https://www.producthunt.com/posts/recall-2-0",
      "thumbnail": "https://ph-files.imgix.net/05a083af-a458-4997-823a-c5441d1c6d8f.gif?auto=format",
      "upvotes": 248,
      "launch_day_score": 210,
      "comments": 29,
      "daily_rank": "7",
      "weekly_rank": "29",
      "monthly_rank": "118",
      "featured_at": "2026-04-14 07:01:00",
      "created_at": "2026-04-14 07:01:00",
      "is_featured": true,
      "topics": [
        {
          "topic_id": "2",
          "slug": "android",
          "name": "Android",
          "description": null,
          "followers": null,
          "image_url": null
        },
        {
          "topic_id": "46",
          "slug": "productivity",
          "name": "Productivity",
          "description": null,
          "followers": null,
          "image_url": null
        }
      ],
      "product": {
        "product_id": "474989",
        "slug": "recall-6",
        "name": "Recall",
        "tagline": "AI gave everyone the same brain, Recall gives AI yours. ",
        "description": null,
        "website": null,
        "website_domain": null,
        "url": "https://www.producthunt.com/products/recall-6",
        "logo_url": "https://ph-files.imgix.net/fb845b46-682e-4a91-9a13-33f534cd58bb.gif?auto=format",
        "review_count": 42,
        "rating": 4.69,
        "followers": 6201,
        "is_no_longer_online": false
      },
      "scheduled_at": "2026-04-14 07:01:00"
    }
  ],
  "products": [
    {
      "product_id": "106091",
      "slug": "notion",
      "name": "Notion",
      "tagline": "The all-in-one workspace",
      "description": null,
      "url": "https://www.producthunt.com/products/notion",
      "logo_url": "https://ph-files.imgix.net/ff3e2acf-884a-4f4c-a383-6edfe3de0d88.png?auto=format",
      "review_count": 1428,
      "rating": 4.83,
      "followers": 19227,
      "is_no_longer_online": false
    },
    {
      "product_id": "474989",
      "slug": "recall-6",
      "name": "Recall",
      "tagline": "AI gave everyone the same brain, Recall gives AI yours. ",
      "description": null,
      "url": "https://www.producthunt.com/products/recall-6",
      "logo_url": "https://ph-files.imgix.net/fb845b46-682e-4a91-9a13-33f534cd58bb.gif?auto=format",
      "review_count": 42,
      "rating": 4.69,
      "followers": 6201,
      "is_no_longer_online": false
    }
  ],
  "has_next_page": true,
  "total": 229,
  "page": 1,
  "count": 15
}
```
