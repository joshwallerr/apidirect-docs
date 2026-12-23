# Product Hunt Product Reviews

Get a Product Hunt product's reviews by its slug. Returns each review's rating, sub-ratings, text, pros, cons, author and date, plus the product's average rating, rating breakdown, pro and con tags and AI review summary.

## Endpoint

```
GET /v1/producthunt/product/reviews
```

**Price:** $0.004 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.004 |
| 10,001 to 50,000 | $0.003 |
| 50,001 to 250,000 | $0.002 |
| 250,001 to 1,000,000 | $0.0015 |
| Over 1,000,000 | $0.001 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `slug` | Yes | Product slug, as in producthunt.com/products/<slug> |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 10 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `product` | object | The product |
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
| `rating_breakdown` | array | Number of reviews at each star rating |
| `rating_breakdown[].rating` | integer | Star rating |
| `rating_breakdown[].count` | integer | Number of reviews with that rating |
| `pro_con_tags` | array | Pros and cons mentioned in reviews |
| `pro_con_tags[].id` | string | Tag ID |
| `pro_con_tags[].name` | string | Tag text |
| `pro_con_tags[].type` | string | `Positive` or `Negative` |
| `pro_con_tags[].count` | integer | Number of mentions |
| `reviews` | array | Array of reviews |
| `reviews[].review_id` | string | Review ID |
| `reviews[].question` | string | Question answered in `answer`, when there is one |
| `reviews[].answer` | string | Answer to `question` |
| `reviews[].answer_html` | string | Answer to `question`, as HTML |
| `reviews[].rating` | integer | Rating given, out of 5 |
| `reviews[].ease_of_use_rating` | integer | Ease of use rating, out of 5 |
| `reviews[].reliability_rating` | integer | Reliability rating, out of 5 |
| `reviews[].value_for_money_rating` | integer | Value for money rating, out of 5 |
| `reviews[].customization_rating` | integer | Customization rating, out of 5 |
| `reviews[].review_type` | string | `founder` or `personal` |
| `reviews[].positive_feedback` | string | What the reviewer likes |
| `reviews[].negative_feedback` | string | What the reviewer dislikes |
| `reviews[].alternatives_feedback` | string | Free-text comment from the reviewer |
| `reviews[].pros` | array | Pros listed in the review |
| `reviews[].cons` | array | Cons listed in the review |
| `reviews[].votes` | integer | Number of upvotes |
| `reviews[].comments` | integer | Number of comments |
| `reviews[].created_at` | string | Date and time posted (UTC) |
| `reviews[].author_id` | string | Author's user ID |
| `reviews[].author` | string | Author's username |
| `reviews[].author_name` | string | Author's display name |
| `reviews[].author_headline` | string | Author's headline |
| `reviews[].author_avatar` | string | Author's photo URL |
| `reviews[].user` | object | Reviewer's profile |
| `reviews[].user.followers` | integer | Number of followers |
| `reviews[].user.followings_count` | integer | Number of users followed |
| `reviews[].user.submitted_posts_count` | integer | Number of launches submitted |
| `reviews[].user.collections_count` | integer | Number of collections |
| `reviews[].user.review_count` | integer | Number of reviews written |
| `reviews[].user.is_maker` | boolean | Whether the user is a maker |
| `reviews[].user.url` | string | Profile URL |
| `reviews[].from_post_slug` | string | Slug of the reviewer's own launch, for founder reviews |
| `reviews[].question_answers` | array | Questions the reviewer answered |
| `reviews[].question_answers[].id` | string | Answer ID |
| `reviews[].question_answers[].question` | string | Question |
| `reviews[].question_answers[].answer` | string | Answer |
| `reviews[].question_answers[].answer_html` | string | Answer as HTML |
| `rating` | number | Average review rating, out of 5 |
| `review_count` | integer | Number of reviews |
| `ai_review_summary` | string | AI-written summary of the reviews |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/producthunt/product/reviews?slug=notion" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/producthunt/product/reviews",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"slug": "notion"}
)
print(response.json())
```

## Example Response

```json
{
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
  ],
  "reviews": [
    {
      "review_id": "678964",
      "question": "Will Notion replace your existing docs, wiki, and task tools?",
      "answer": "It has already",
      "answer_html": "<p>It has already </p>",
      "rating": 4,
      "ease_of_use_rating": 4,
      "reliability_rating": 5,
      "value_for_money_rating": 5,
      "customization_rating": 5,
      "review_type": "personal",
      "positive_feedback": "Notion is the one tool I open every single day. Notes, tasks, project plans, random ideas at 2am, it all lives in one place instead of scattered across ten apps. I started with a simple page and now it's my whole workspace.  What I love is that it bends to how I work. No rigid setup, I just build what I need and change it when things change. Databases and templates save me hours, and it looks clean enough that I actually want to open it.  If your work feels messy and scattered, try Notion. Saved me a from lot of chaos.",
      "negative_feedback": null,
      "alternatives_feedback": null,
      "pros": [
        "note-taking",
        "project management",
        "flexible customization"
      ],
      "cons": [],
      "votes": 0,
      "comments": 0,
      "created_at": "2026-11-28 07:02:17",
      "author_id": "9614422",
      "author": "ashgrey",
      "author_name": "Ashwin",
      "author_headline": "Building Grey Labs and V labs",
      "author_avatar": "https://ph-avatars.imgix.net/9614422/d30f0471-1bb7-401a-be67-01cad994b98f.jpeg",
      "user": {
        "followers": null,
        "followings_count": null,
        "submitted_posts_count": null,
        "collections_count": null,
        "review_count": 2,
        "is_maker": null,
        "url": "https://www.producthunt.com/@ashgrey"
      },
      "from_post_slug": null,
      "question_answers": [
        {
          "id": "89791",
          "question": "Will Notion replace your existing docs, wiki, and task tools?",
          "answer": "It has already",
          "answer_html": "<p>It has already </p>"
        },
        {
          "id": "89789",
          "question": "Do you plan to publish websites with custom domains?",
          "answer": "Yes",
          "answer_html": "<p>Yes</p>"
        }
      ]
    }
  ],
  "rating": 4.83,
  "review_count": 1428,
  "ai_review_summary": "Reviewers mostly praise Notion for bringing notes, docs, tasks, databases, and team knowledge into one flexible workspace that can replace several tools at once. Many say it works well as a shared source of truth for planning, roadmaps, meeting notes, and internal docs, especially for small teams. Makers of [Clueso](https://www.producthunt.com/products/clueso) and [Close](https://www.producthunt.com/products/close) describe using it across company operations and product work. The main complaints…",
  "has_next_page": true,
  "pages": 1,
  "count": 10
}
```
