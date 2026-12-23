# Product Hunt User Profile

Get a Product Hunt user's profile by username. Returns the user's name, headline, photo, follower, following, collection and review counts and maker status, plus the launches they made and launches they upvoted.

## Endpoint

```
GET /v1/producthunt/user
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
| `username` | Yes | Product Hunt username, with or without @ |
| `page` | No | Page number (default: 1) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `user` | object | The user's profile |
| `user.followers` | integer | Number of followers |
| `user.followings_count` | integer | Number of users followed |
| `user.submitted_posts_count` | integer | Number of launches submitted |
| `user.collections_count` | integer | Number of collections |
| `user.review_count` | integer | Number of reviews written |
| `user.is_maker` | boolean | Whether the user is a maker |
| `user.url` | string | Profile URL |
| `posts` | array | Launches the user made |
| `posts[].post_id` | string | Post ID |
| `posts[].slug` | string | Post slug |
| `posts[].name` | string | Launch name |
| `posts[].tagline` | string | Launch tagline |
| `posts[].description` | string | Launch description |
| `posts[].description_source` | string | Which text `description` holds: `launch`, `product` or `tagline` |
| `posts[].category` | string | Name of the launch's main category |
| `posts[].category_slug` | string | Slug of the main category |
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
| `voted_posts` | array | Launches the user upvoted |
| `voted_posts[].id` | string | Post ID |
| `voted_posts[].slug` | string | Post slug |
| `voted_posts[].name` | string | Launch name |
| `voted_posts[].tagline` | string | Launch tagline |
| `voted_posts[].description` | string | Launch description |
| `voted_posts[].description_source` | string | Which text `description` holds: `launch`, `product` or `tagline` |
| `voted_posts[].url` | string | Launch page URL |
| `voted_posts[].thumbnail` | string | Thumbnail image URL |
| `voted_posts[].upvotes` | integer | Number of upvotes |
| `voted_posts[].launch_day_score` | integer | Score on launch day |
| `voted_posts[].comments` | integer | Number of comments |
| `voted_posts[].daily_rank` | string | Rank on the daily leaderboard |
| `voted_posts[].weekly_rank` | string | Rank on the weekly leaderboard |
| `voted_posts[].monthly_rank` | string | Rank on the monthly leaderboard |
| `voted_posts[].featured_at` | string | Date and time featured (UTC) |
| `voted_posts[].created_at` | string | Date and time posted (UTC) |
| `voted_posts[].is_featured` | boolean | Whether the launch is featured |
| `voted_posts[].product` | object | Product the launch belongs to |
| `voted_posts[].product.product_id` | string | Product ID |
| `voted_posts[].product.slug` | string | Product slug |
| `user.user_id` | string | User ID |
| `user.username` | string | Username |
| `user.name` | string | Display name |
| `user.headline` | string | Profile headline |
| `user.avatar` | string | Profile photo URL |
| `has_next_page` | boolean | Whether more results are available |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/producthunt/user?username=rrhoover" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/producthunt/user",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "rrhoover"}
)
print(response.json())
```

## Example Response

```json
{
  "user": {
    "followers": 197567,
    "followings_count": 2250,
    "submitted_posts_count": 855,
    "collections_count": 40,
    "review_count": 11,
    "is_maker": true,
    "url": "https://www.producthunt.com/@rrhoover",
    "user_id": "2",
    "username": "rrhoover",
    "name": "Ryan Hoover",
    "headline": "Founder of Product Hunt & Weekend Fund",
    "avatar": "https://ph-avatars.imgix.net/2/original.jpeg"
  },
  "posts": [
    {
      "post_id": "182437",
      "slug": "yourstack",
      "name": "YourStack",
      "tagline": "A new community for sharing the products you use and ❤️",
      "description": "<div>YourStack is the place to share and discover your favorite products, now in public beta. Stack your favorite apps, books, games, gadgets, camping gear, headphones, fashion brands, and more.</div>",
      "description_source": "launch",
      "category": "Web App",
      "category_slug": "web-app",
      "website": "https://yourstack.com",
      "launch_url": "https://yourstack.com",
      "url": "https://www.producthunt.com/posts/yourstack",
      "thumbnail": "https://ph-files.imgix.net/115825a9-29f9-4c48-b402-ac33cabfe200.jpeg?auto=format",
      "upvotes": 1264,
      "launch_day_score": 1566,
      "comments": 83,
      "daily_rank": "1",
      "weekly_rank": "1",
      "monthly_rank": "3",
      "featured_at": "2020-01-28 14:00:00",
      "created_at": "2020-01-28 14:00:00",
      "is_featured": true,
      "topics": [
        {
          "topic_id": "21",
          "slug": "web-app",
          "name": "Web App",
          "description": null,
          "followers": null,
          "image_url": null
        },
        {
          "topic_id": "276",
          "slug": "product-hunt",
          "name": "Product Hunt",
          "description": null,
          "followers": null,
          "image_url": null
        }
      ],
      "product": {
        "product_id": "112193",
        "slug": "yourstack",
        "name": "YourStack",
        "tagline": "A fun place to share and discover your favorite products",
        "description": null,
        "website": null,
        "website_domain": null,
        "url": "https://www.producthunt.com/products/yourstack",
        "logo_url": "https://ph-files.imgix.net/115825a9-29f9-4c48-b402-ac33cabfe200.jpeg?auto=format",
        "review_count": null,
        "rating": null,
        "followers": null,
        "is_no_longer_online": true
      }
    }
  ],
  "voted_posts": [
    {
      "id": "1368006",
      "slug": "elyx-2",
      "name": "Elyx",
      "tagline": "Design in your repo, by hand or with any AI agent",
      "description": "Design in your repo, by hand or with any AI agent",
      "description_source": "tagline",
      "url": "https://www.producthunt.com/posts/elyx-2",
      "thumbnail": "https://ph-files.imgix.net/d4b1fef4-b2fc-4b5f-a23e-3a345b0da20e.png?auto=format",
      "upvotes": 117,
      "launch_day_score": 111,
      "comments": 6,
      "daily_rank": "9",
      "weekly_rank": "12",
      "monthly_rank": "203",
      "featured_at": "2026-12-21 08:01:00",
      "created_at": "2026-12-21 08:01:00",
      "is_featured": true,
      "product": {
        "product_id": "1427558",
        "slug": "elyx-2"
      }
    },
    {
      "id": "1351244",
      "slug": "sunflower-e6bf4557-445a-40f6-a606-148848daf847",
      "name": "Sunflower",
      "tagline": "A calm inbox that works, for you",
      "description": "A calm inbox that works, for you",
      "description_source": "tagline",
      "url": "https://www.producthunt.com/posts/sunflower-e6bf4557-445a-40f6-a606-148848daf847",
      "thumbnail": "https://ph-files.imgix.net/5e054039-ff03-44e4-b17a-c66c7875560b.png?auto=format",
      "upvotes": 195,
      "launch_day_score": 177,
      "comments": 37,
      "daily_rank": "6",
      "weekly_rank": "36",
      "monthly_rank": "86",
      "featured_at": "2026-12-16 08:01:00",
      "created_at": "2026-12-16 08:01:00",
      "is_featured": true,
      "product": {
        "product_id": "1411781",
        "slug": "sunflower-3"
      }
    }
  ],
  "has_next_page": true,
  "page": 1,
  "count": 47
}
```
