# G2 Product Reviews

Get a G2 product's reviews by slug or URL. Returns each review's full text, rating, dates and reviewer details, plus rating counts, pros and cons themes and filter counts. Filter by rating, company size, role, industry, region, category, theme or keyword.

## Endpoint

```
GET /v1/g2/product/reviews
```

**Price:** $0.005 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `product` | Yes | Product slug (e.g. `slack`) or G2 product URL |
| `pages` | No | Number of pages to fetch, 1-10 (default: 1). Each page returns up to 10 results |
| `sort_by` | No | Order of the reviews: default (default), newest, most_helpful, highest_rated, lowest_rated |
| `rating` | No | Star rating of the reviews to return, 1-5 |
| `company_size` | No | Reviewer company sizes, comma-separated: small_business, mid_market, enterprise |
| `role` | No | Reviewer roles, comma-separated: user, administrator, executive_sponsor, internal_consultant, consultant, agency, analyst, or role IDs from `filters.role[].value` |
| `region` | No | Reviewer regions, comma-separated: north_america, asia, europe, latin_america, middle_east, africa, anz |
| `industry` | No | Reviewer industry IDs from `filters.industry[].value`, comma-separated |
| `category_id` | No | Category IDs from `filters.category[].value`, comma-separated |
| `theme_id` | No | Pros or cons theme ID from `themes[].theme_id` |
| `query` | No | Words to find in the review text |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `product` | object | The product |
| `product.slug` | string | Product slug |
| `product.name` | string | Product name |
| `product.url` | string | Product page URL |
| `product.rating` | number | Average star rating, out of 5 |
| `product.review_count` | integer | Number of reviews |
| `product.reviews_per_rating` | object | Number of reviews at each star rating |
| `product.reviews_per_rating.5` | integer | Number of 5-star reviews |
| `product.reviews_per_rating.4` | integer | Number of 4-star reviews |
| `product.reviews_per_rating.3` | integer | Number of 3-star reviews |
| `product.reviews_per_rating.2` | integer | Number of 2-star reviews |
| `product.reviews_per_rating.1` | integer | Number of 1-star reviews |
| `product.ai_summary` | string | AI summary of what reviewers say about the product |
| `reviews` | array | Array of reviews |
| `reviews[].review_id` | integer | G2 review ID |
| `reviews[].review_link` | string | Review URL |
| `reviews[].title` | string | Review title |
| `reviews[].review_text` | string | Full review text, all answers combined |
| `reviews[].rating` | number | Star rating given, out of 5 |
| `reviews[].review_date` | string | Date of the review (YYYY-MM-DD) |
| `reviews[].published_date` | string | Date published (YYYY-MM-DD) |
| `reviews[].updated_date` | string | Date last updated, for an updated review (YYYY-MM-DD) |
| `reviews[].submitted_date` | string | Date first submitted, for an updated review (YYYY-MM-DD) |
| `reviews[].submitted_datetime_utc` | string | Date and time submitted (UTC) |
| `reviews[].modified_datetime_utc` | string | Date and time last modified (UTC) |
| `reviews[].answers` | array | Each question the reviewer answered, with the answer |
| `reviews[].answers[].answer` | string | Reviewer's answer |
| `reviews[].answers[].question` | string | Question asked |
| `reviews[].likes` | string | Answer to what the reviewer likes best |
| `reviews[].dislikes` | string | Answer to what the reviewer dislikes |
| `reviews[].problems_solved` | string | Answer to what problems the product solves for the reviewer |
| `reviews[].ai_summary` | string | AI summary of the review |
| `reviews[].author_name` | string | Author's display name |
| `reviews[].author_id` | integer | Reviewer's G2 user ID |
| `reviews[].author_link` | string | Reviewer's profile URL |
| `reviews[].author_avatar` | string | Reviewer's photo URL |
| `reviews[].author_job_title` | string | Reviewer's job title |
| `reviews[].author_industry` | string | Reviewer's industry |
| `reviews[].author_company_size` | string | Reviewer's company size (e.g. `Mid-Market (51-1000 emp.)`) |
| `reviews[].author_details` | array | Reviewer details as listed (job title, industry, company size) |
| `reviews[].is_anonymous` | boolean | Whether the reviewer is anonymous |
| `reviews[].is_verified` | boolean | Whether G2 validated the reviewer |
| `reviews[].is_incentivized` | boolean | Whether the reviewer received an incentive for the review |
| `reviews[].is_video_review` | boolean | Whether it is a video review |
| `reviews[].is_full_text_public` | boolean | Whether the full review text is public |
| `reviews[].is_excluded_from_score` | boolean | Whether the review is excluded from the product's G2 score |
| `reviews[].is_current_user` | boolean | Whether the reviewer is a current user of the product |
| `reviews[].review_source` | string | How the review was collected |
| `reviews[].badges` | array | Badges shown on the review |
| `reviews[].product_id` | integer | G2 product ID |
| `reviews[].product_uuid` | string | Product UUID |
| `reviews[].product_name` | string | Name of the reviewed product |
| `reviews[].seller_id` | integer | G2 seller ID |
| `reviews[].rating_scale` | integer | Top of the rating scale |
| `reviews[].rating_printed` | string | Rating as displayed (e.g. `4.5/5`) |
| `reviews[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `themes` | array | Pros and cons themes from reviews |
| `themes[].theme_id` | string | Theme ID, for the `theme_id` parameter |
| `themes[].name` | string | Theme name |
| `themes[].type` | string | `pro` or `con` |
| `themes[].mention_count` | integer | Number of mentions in reviews |
| `filters` | object | Filter options, with the number of matching reviews for each |
| `filters.company_size` | array | Company size options |
| `filters.company_size[].value` | string | Option ID |
| `filters.company_size[].label` | string | Option label |
| `filters.company_size[].count` | integer | Number of matching reviews |
| `filters.role` | array | Role options |
| `filters.role[].value` | string | Option ID |
| `filters.role[].label` | string | Option label |
| `filters.role[].count` | integer | Number of matching reviews |
| `filters.industry` | array | Industry options |
| `filters.industry[].value` | string | Industry ID, for the `industry` parameter |
| `filters.industry[].label` | string | Option label |
| `filters.industry[].count` | integer | Number of matching reviews |
| `filters.region` | array | Region options |
| `filters.region[].value` | string | Option ID |
| `filters.region[].label` | string | Option label |
| `filters.region[].count` | integer | Number of matching reviews |
| `filters.category` | array | Category options |
| `filters.category[].value` | string | Category ID, for the `category_id` parameter |
| `filters.category[].label` | string | Option label |
| `filters.category[].count` | integer | Number of matching reviews |
| `filtered_review_count` | integer | Number of reviews that match the filters |
| `reachable_review_count` | integer | Number of reviews available for the current sort and filters |
| `has_next_page` | boolean | Whether more results are available |
| `page_size` | integer | Number of results per page |
| `count` | integer | Number of results returned |
| `pages` | integer | Number of pages returned |
| `sort_by` | string | Sort order used |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/g2/product/reviews?product=slack" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/g2/product/reviews",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"product": "slack"}
)
print(response.json())
```

## Example Response

```json
{
  "product": {
    "slug": "slack",
    "name": "Slack",
    "url": "https://www.g2.com/products/slack/reviews",
    "rating": 4.5,
    "review_count": 40896,
    "reviews_per_rating": {
      "5": 30802,
      "4": 8321,
      "3": 1345,
      "2": 287,
      "1": 141
    },
    "ai_summary": "Users most consistently praise Slack for organized channels and quick team communication. They value having project conversations, files, and updates together, which helps teams get answers faster and spend less time in email; integrations also reduce switching between apps. A frequent drawback is that busy channels can create notification overload and make important messages harder to track."
  },
  "reviews": [
    {
      "review_id": 7765407,
      "review_link": "https://www.g2.com/products/slack/reviews/slack-review-7765407",
      "title": "Slack Makes Team Communication Easy and Simple",
      "review_text": "I like Slack because it makes communication with my teammates quick and easy. It lets me share files, discuss work, and stay up to date without having to send a bunch of emails. Having everything organised in one place saves time and keeps teamwork running much more smoothly.\n\nSometimes Slack sends too many notifications, and it can get distracting. When there are lots of messages across different channels, it’s hard to keep track of everything and stay focused. Also, searching for older message…",
      "rating": 5.0,
      "review_date": "2026-12-06",
      "published_date": "2026-12-06",
      "updated_date": "2026-12-06",
      "submitted_date": "2023-02-26",
      "submitted_datetime_utc": "2023-02-27T04:26:20Z",
      "modified_datetime_utc": "2026-12-06T16:54:10Z",
      "answers": [
        {
          "answer": "I like Slack because it makes communication with my teammates quick and easy. It lets me share files, discuss work, and stay up to date without having to send a bunch of emails. Having everything organised in one place saves time and keeps teamwork running much more smoothly.",
          "question": "What do you like best about Slack?"
        },
        {
          "answer": "Sometimes Slack sends too many notifications, and it can get distracting. When there are lots of messages across different channels, it’s hard to keep track of everything and stay focused. Also, searching for older messages can take longer than I expect at times, which makes it a bit frustrating when I’m trying to find something quickly.",
          "question": "What do you dislike about Slack?"
        }
      ],
      "likes": "I like Slack because it makes communication with my teammates quick and easy. It lets me share files, discuss work, and stay up to date without having to send a bunch of emails. Having everything organised in one place saves time and keeps teamwork running much more smoothly.",
      "dislikes": "Sometimes Slack sends too many notifications, and it can get distracting. When there are lots of messages across different channels, it’s hard to keep track of everything and stay focused. Also, searching for older messages can take longer than I expect at times, which makes it a bit frustrating when I’m trying to find something quickly.",
      "problems_solved": "Slack helps me stay connected with my team and makes day-to-day work communication much easier. I can quickly share updates, ask questions, send files, and get replies without having to wait on email. It also keeps all conversations in one place, which makes it easier to follow ongoing work discussions and saves me time. Overall, it helps teamwork move faster and feel more organised.",
      "ai_summary": null,
      "author_name": "Ubed A.",
      "author_id": 4107775,
      "author_link": "https://www.g2.com/users/b8a0cda8-5fc5-4b98-b8a3-b0c98991fdfa",
      "author_avatar": "https://images.g2crowd.com/uploads/avatar/image/1822613/thumb_square_f543d4c03b2cc35f362f64ba6b306799.jpg",
      "author_job_title": "Senior Process Executive",
      "author_industry": null,
      "author_company_size": "Mid-Market (51-1000 emp.)",
      "author_details": [
        "Senior Process Executive",
        "Mid-Market (51-1000 emp.)"
      ],
      "is_anonymous": false,
      "is_verified": false,
      "is_incentivized": false,
      "is_video_review": false,
      "is_full_text_public": true,
      "is_excluded_from_score": true,
      "is_current_user": false,
      "review_source": null,
      "badges": [],
      "product_id": 3437,
      "product_uuid": "bdac866e-7e0a-490c-b679-c43570cce3ce",
      "product_name": "Slack",
      "seller_id": 469,
      "rating_scale": 5,
      "rating_printed": "5/5"
    }
  ],
  "themes": [
    {
      "theme_id": "2549263",
      "name": "Easy Daily Navigation",
      "type": "pro",
      "mention_count": 1922
    },
    {
      "theme_id": "2549806",
      "name": "Real-Time Team Messaging",
      "type": "pro",
      "mention_count": 1807
    }
  ],
  "filters": {
    "company_size": [
      {
        "value": "179",
        "label": "Small Business (50 or fewer emp.)",
        "count": 16500
      },
      {
        "value": "180",
        "label": "Mid-Market (51-1000 emp.)",
        "count": 16583
      }
    ],
    "role": [
      {
        "value": "1",
        "label": "User",
        "count": 31691
      },
      {
        "value": "2",
        "label": "Administrator",
        "count": 4327
      }
    ],
    "industry": [
      {
        "value": "274",
        "label": "Computer Software",
        "count": 6112
      },
      {
        "value": "313",
        "label": "Information Technology and Services",
        "count": 5324
      }
    ],
    "region": [
      {
        "value": "North America",
        "label": "North America",
        "count": 28169
      },
      {
        "value": "Asia",
        "label": "Asia",
        "count": 6810
      }
    ],
    "category": [
      {
        "value": "19",
        "label": "Video Conferencing",
        "count": 20
      },
      {
        "value": "100",
        "label": "Enterprise Search Software",
        "count": 726
      }
    ]
  },
  "filtered_review_count": 40896,
  "reachable_review_count": 100,
  "has_next_page": true,
  "page_size": 10,
  "count": 10,
  "pages": 1,
  "sort_by": "default"
}
```
