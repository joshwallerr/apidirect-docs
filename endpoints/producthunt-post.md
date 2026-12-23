# Product Hunt Post Details

Get a Product Hunt launch and its product by product or launch slug. Returns the launch's tagline, description, upvotes and ranks, the product's rating and AI review summary, and its makers, topics, media, links, alternatives, rating breakdown and launches.

## Endpoint

```
GET /v1/producthunt/post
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
| `slug` | Yes | Product slug (as in producthunt.com/products/<slug>) or launch slug (as in producthunt.com/posts/<slug>) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `post` | object | The launch |
| `post.post_id` | string | Post ID |
| `post.slug` | string | Post slug |
| `post.name` | string | Launch name |
| `post.tagline` | string | Launch tagline |
| `post.description` | string | Launch description |
| `post.description_source` | string | Which text `description` holds: `launch`, `product` or `tagline` |
| `post.category` | string | Name of the launch's main category |
| `post.category_slug` | string | Slug of the main category |
| `post.category_source` | string | Kind of category in `category`: `topic` or `product_category` |
| `post.categories` | array | Product categories the launch is listed in |
| `post.categories[].category_id` | string | Category ID |
| `post.categories[].name` | string | Category name |
| `post.categories[].slug` | string | Category slug |
| `post.categories[].path` | string | Category path (e.g. `/categories/notes-documents`) |
| `post.categories[].url` | string | Category page URL |
| `post.website` | string | Product website URL |
| `post.launch_url` | string | URL the launch links to |
| `post.url` | string | Launch page URL |
| `post.thumbnail` | string | Thumbnail image URL |
| `post.upvotes` | integer | Number of upvotes |
| `post.launch_day_score` | integer | Score on launch day |
| `post.comments` | integer | Number of comments |
| `post.daily_rank` | string | Rank on the daily leaderboard |
| `post.weekly_rank` | string | Rank on the weekly leaderboard |
| `post.monthly_rank` | string | Rank on the monthly leaderboard |
| `post.featured_at` | string | Date and time featured (UTC) |
| `post.created_at` | string | Date and time posted (UTC) |
| `post.is_featured` | boolean | Whether the launch is featured |
| `post.topics` | array | Topics the launch is filed under |
| `post.topics[].topic_id` | string | Topic ID |
| `post.topics[].slug` | string | Topic slug |
| `post.topics[].name` | string | Topic name |
| `post.topics[].description` | string | Topic description |
| `post.topics[].followers` | integer | Number of followers |
| `post.topics[].image_url` | string | Topic image URL |
| `post.product` | object | Product the launch belongs to |
| `post.product.product_id` | string | Product ID |
| `post.product.slug` | string | Product slug |
| `post.product.name` | string | Product name |
| `post.product.tagline` | string | Product tagline |
| `post.product.description` | string | Product description |
| `post.product.website` | string | Product website URL |
| `post.product.website_domain` | string | Domain of the product website |
| `post.product.url` | string | Product page URL |
| `post.product.logo_url` | string | Product logo URL |
| `post.product.review_count` | integer | Number of reviews |
| `post.product.rating` | number | Average review rating, out of 5 |
| `post.product.followers` | integer | Number of followers |
| `post.product.is_no_longer_online` | boolean | Whether the product is marked as offline |
| `product` | object | Product the launch belongs to |
| `product.product_id` | string | Product ID |
| `product.slug` | string | Product slug |
| `product.name` | string | Product name |
| `product.tagline` | string | Product tagline |
| `product.description` | string | Product description |
| `product.website` | string | Product website URL |
| `product.website_domain` | string | Domain of the product website |
| `product.url` | string | Product page URL |
| `product.logo_url` | string | Product logo URL |
| `product.review_count` | integer | Number of reviews |
| `product.rating` | number | Average review rating, out of 5 |
| `product.followers` | integer | Number of followers |
| `product.is_no_longer_online` | boolean | Whether the product is marked as offline |
| `product.detailed_reviews_count` | integer | Number of detailed reviews |
| `product.detailed_reviews_rating` | number | Average rating of detailed reviews, out of 5 |
| `product.ai_review_summary` | string | AI-written summary of the reviews |
| `product.pro_con_tags` | array | Pros and cons mentioned in reviews |
| `product.pro_con_tags[].id` | string | Tag ID |
| `product.pro_con_tags[].name` | string | Tag text |
| `product.pro_con_tags[].type` | string | `Positive` or `Negative` |
| `product.pro_con_tags[].count` | integer | Number of mentions |
| `topics` | array | Topics the launch is filed under |
| `topics[].topic_id` | string | Topic ID |
| `topics[].slug` | string | Topic slug |
| `topics[].name` | string | Topic name |
| `topics[].description` | string | Topic description |
| `topics[].followers` | integer | Number of followers |
| `topics[].image_url` | string | Topic image URL |
| `media` | array | Gallery images and videos |
| `media[].id` | string | Media ID |
| `media[].type` | string | Media type (e.g. `image`) |
| `media[].image_url` | string | Image URL |
| `media[].width` | integer | Width in pixels |
| `media[].height` | integer | Height in pixels |
| `media[].video_id` | string | Video ID, for videos |
| `media[].video_url` | string | Video URL, for videos |
| `links` | array | Links on the launch |
| `links[].id` | string | Link ID |
| `links[].url` | string | Linked URL |
| `alternatives` | array | Products listed as alternatives |
| `alternatives[].id` | string | Product ID |
| `alternatives[].slug` | string | Product slug |
| `alternatives[].name` | string | Product name |
| `alternatives[].tagline` | string | Product tagline |
| `alternatives[].url` | string | Product page URL |
| `alternatives[].logo_url` | string | Product logo URL |
| `alternatives[].review_count` | integer | Number of reviews |
| `alternatives[].rating` | number | Average review rating, out of 5 |
| `alternatives[].is_no_longer_online` | boolean | Whether the product is marked as offline |
| `rating_breakdown` | array | Number of reviews at each star rating |
| `rating_breakdown[].rating` | integer | Star rating |
| `rating_breakdown[].count` | integer | Number of reviews with that rating |
| `launches` | array | The product's launches |
| `launches[].id` | string | Post ID |
| `launches[].slug` | string | Post slug |
| `launches[].name` | string | Launch name |
| `launches[].tagline` | string | Launch tagline |
| `launches[].description` | string | Launch description |
| `launches[].description_source` | string | Which text `description` holds: `launch`, `product` or `tagline` |
| `launches[].website` | string | Product website URL |
| `launches[].launch_url` | string | URL the launch links to |
| `launches[].url` | string | Launch page URL |
| `launches[].thumbnail` | string | Thumbnail image URL |
| `launches[].upvotes` | integer | Number of upvotes |
| `launches[].launch_day_score` | integer | Score on launch day |
| `launches[].comments` | integer | Number of comments |
| `launches[].daily_rank` | string | Rank on the daily leaderboard |
| `launches[].weekly_rank` | string | Rank on the weekly leaderboard |
| `launches[].monthly_rank` | string | Rank on the monthly leaderboard |
| `launches[].featured_at` | string | Date and time featured (UTC) |
| `launches[].created_at` | string | Date and time posted (UTC) |
| `launches[].is_featured` | boolean | Whether the launch is featured |
| `launches[].product` | object | Product the launch belongs to |
| `launches[].product.product_id` | string | Product ID |
| `launches[].product.slug` | string | Product slug |
| `launches[].product.name` | string | Product name |
| `launches[].product.tagline` | string | Product tagline |
| `launches[].product.description` | string | Product description |
| `launches[].product.website` | string | Product website URL |
| `launches[].product.website_domain` | string | Domain of the product website |
| `launches[].product.url` | string | Product page URL |
| `launches[].product.logo_url` | string | Product logo URL |
| `launches[].product.review_count` | integer | Number of reviews |
| `launches[].product.rating` | number | Average review rating, out of 5 |
| `launches[].product.followers` | integer | Number of followers |
| `launches[].product.is_no_longer_online` | boolean | Whether the product is marked as offline |
| `post.makers` | array | Makers of the launch |
| `post.makers[].id` | string | User ID |
| `post.makers[].username` | string | Username |
| `post.makers[].name` | string | Display name |
| `post.makers[].headline` | string | Profile headline |
| `post.makers[].profile_pic_url` | string | Profile photo URL |
| `post.makers[].url` | string | Profile URL |
| `makers` | array | Makers of the launch |
| `makers[].id` | string | User ID |
| `makers[].username` | string | Username |
| `makers[].name` | string | Display name |
| `makers[].headline` | string | Profile headline |
| `makers[].profile_pic_url` | string | Profile photo URL |
| `makers[].url` | string | Profile URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/producthunt/post?slug=notion" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/producthunt/post",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"slug": "notion"}
)
print(response.json())
```

## Example Response

```json
{
  "post": {
    "post_id": "1338937",
    "slug": "notion-notetaker",
    "name": "Notion Notetaker",
    "tagline": "Meeting memory for you, your team and your AI agents",
    "description": "Notion is an all-in-one workspace that combines note-taking, project management, and task organization. It allows users to create customized databases, documents, and calendars to streamline their personal and professional workflows.",
    "description_source": "product",
    "category": "Note and writing apps",
    "category_slug": "notes-documents",
    "category_source": "product_category",
    "categories": [
      {
        "category_id": "35",
        "name": "Note and writing apps",
        "slug": "notes-documents",
        "path": "/categories/notes-documents",
        "url": "https://www.producthunt.com/categories/notes-documents"
      },
      {
        "category_id": "36",
        "name": "Project management software",
        "slug": "project-management",
        "path": "/categories/project-management",
        "url": "https://www.producthunt.com/categories/project-management"
      }
    ],
    "website": "https://www.notion.so",
    "launch_url": "https://www.notion.com/product/notetaker",
    "url": "https://www.producthunt.com/posts/notion-notetaker",
    "thumbnail": "https://ph-files.imgix.net/8f957b7a-18b9-4d2f-96d0-80e0cd375b08.svg?auto=format",
    "upvotes": 214,
    "launch_day_score": 189,
    "comments": 5,
    "daily_rank": "3",
    "weekly_rank": "28",
    "monthly_rank": "78",
    "featured_at": "2026-12-05 08:01:00",
    "created_at": "2026-12-05 08:01:00",
    "is_featured": true,
    "topics": [
      {
        "topic_id": "268",
        "slug": "artificial-intelligence",
        "name": "Artificial Intelligence",
        "description": null,
        "followers": null,
        "image_url": "https://ph-files.imgix.net/0418cd04-f440-4021-8cf9-56be06164b0d.png?auto=format"
      }
    ],
    "product": {
      "product_id": "106091",
      "slug": "notion",
      "name": "Notion",
      "tagline": "The all-in-one workspace",
      "description": "Notion is an all-in-one workspace that combines note-taking, project management, and task organization. It allows users to create customized databases, documents, and calendars to streamline their personal and professional workflows.",
      "website": "https://www.notion.so",
      "website_domain": "notion.so",
      "url": "https://www.producthunt.com/products/notion",
      "logo_url": "https://ph-files.imgix.net/ff3e2acf-884a-4f4c-a383-6edfe3de0d88.png?auto=format",
      "review_count": 1428,
      "rating": 4.83,
      "followers": 19227,
      "is_no_longer_online": false
    },
    "makers": []
  },
  "product": {
    "product_id": "106091",
    "slug": "notion",
    "name": "Notion",
    "tagline": "The all-in-one workspace",
    "description": "Notion is an all-in-one workspace that combines note-taking, project management, and task organization. It allows users to create customized databases, documents, and calendars to streamline their personal and professional workflows.",
    "website": "https://www.notion.so",
    "website_domain": "notion.so",
    "url": "https://www.producthunt.com/products/notion",
    "logo_url": "https://ph-files.imgix.net/ff3e2acf-884a-4f4c-a383-6edfe3de0d88.png?auto=format",
    "review_count": 1428,
    "rating": 4.83,
    "followers": 19227,
    "is_no_longer_online": false,
    "detailed_reviews_count": 1428,
    "detailed_reviews_rating": 4.83,
    "ai_review_summary": "Reviewers mostly praise Notion for bringing notes, docs, tasks, databases, and team knowledge into one flexible workspace that can replace several tools at once. Many say it works well as a shared source of truth for planning, roadmaps, meeting notes, and internal docs, especially for small teams. Makers of [Clueso](https://www.producthunt.com/products/clueso) and [Close](https://www.producthunt.com/products/close) describe using it across company operations and product work. The main complaints…",
    "pro_con_tags": [
      {
        "id": "2291",
        "name": "all-in-one workspace",
        "type": "Positive",
        "count": 198
      },
      {
        "id": "1529",
        "name": "flexible customization",
        "type": "Positive",
        "count": 99
      }
    ]
  },
  "topics": [
    {
      "topic_id": "268",
      "slug": "artificial-intelligence",
      "name": "Artificial Intelligence",
      "description": null,
      "followers": null,
      "image_url": "https://ph-files.imgix.net/0418cd04-f440-4021-8cf9-56be06164b0d.png?auto=format"
    }
  ],
  "media": [
    {
      "id": "1066749",
      "type": "image",
      "image_url": "https://ph-files.imgix.net/c676fe01-ca21-42f4-9873-fb5b561e94a9.gif?auto=format",
      "width": 960,
      "height": 540,
      "video_id": null,
      "video_url": null
    },
    {
      "id": "1066748",
      "type": "image",
      "image_url": "https://ph-files.imgix.net/a9e7425a-7510-46a8-a663-d3b858590075.png?auto=format",
      "width": 1932,
      "height": 1066,
      "video_id": null,
      "video_url": null
    }
  ],
  "links": [
    {
      "id": "1898559",
      "url": "https://www.notion.com/product/notetaker"
    }
  ],
  "alternatives": [
    {
      "id": "93519",
      "slug": "coda",
      "name": "Coda",
      "tagline": "A new doc for teams",
      "url": "https://www.producthunt.com/products/coda",
      "logo_url": "https://ph-files.imgix.net/795e67b6-8dd9-4ca8-b057-48a91dee51ea.jpeg?auto=format",
      "review_count": 39,
      "rating": 4.72,
      "is_no_longer_online": false
    },
    {
      "id": "112736",
      "slug": "craft-do",
      "name": "Craft.do",
      "tagline": "Your space for notes, tasks, and big ideas",
      "url": "https://www.producthunt.com/products/craft-do",
      "logo_url": "https://ph-files.imgix.net/f311c239-8bb3-466f-b115-e7cc9228f438.png?auto=format",
      "review_count": 37,
      "rating": 4.59,
      "is_no_longer_online": false
    }
  ],
  "rating_breakdown": [
    {
      "rating": 5,
      "count": 1222
    },
    {
      "rating": 4,
      "count": 182
    }
  ],
  "launches": [
    {
      "id": "1279890",
      "slug": "notion-context-for-your-agents",
      "name": "Notion: Context for your agents",
      "tagline": "Switch AI agents without re-explaining your work",
      "description": "Notion is an all-in-one workspace that combines note-taking, project management, and task organization. It allows users to create customized databases, documents, and calendars to streamline their personal and professional workflows.",
      "description_source": "product",
      "website": "https://www.notion.so",
      "launch_url": null,
      "url": "https://www.producthunt.com/posts/notion-context-for-your-agents",
      "thumbnail": "https://ph-files.imgix.net/ff3e2acf-884a-4f4c-a383-6edfe3de0d88.png?auto=format",
      "upvotes": 200,
      "launch_day_score": 176,
      "comments": 5,
      "daily_rank": "3",
      "weekly_rank": "29",
      "monthly_rank": "116",
      "featured_at": "2026-10-17 07:01:00",
      "created_at": "2026-10-17 07:01:00",
      "is_featured": true,
      "product": {
        "product_id": "106091",
        "slug": "notion",
        "name": "Notion",
        "tagline": "The all-in-one workspace",
        "description": "Notion is an all-in-one workspace that combines note-taking, project management, and task organization. It allows users to create customized databases, documents, and calendars to streamline their personal and professional workflows.",
        "website": "https://www.notion.so",
        "website_domain": "notion.so",
        "url": "https://www.producthunt.com/products/notion",
        "logo_url": "https://ph-files.imgix.net/ff3e2acf-884a-4f4c-a383-6edfe3de0d88.png?auto=format",
        "review_count": 1428,
        "rating": 4.83,
        "followers": 19227,
        "is_no_longer_online": false
      }
    }
  ],
  "makers": []
}
```
