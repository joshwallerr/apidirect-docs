# G2 Review Details

Get a single G2 review by its URL. Returns the title, full text, rating, answers to each question, dates, reviewer details and validation flags.

## Endpoint

```
GET /v1/g2/review
```

**Price:** $0.005 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `url` | Yes | Link to a G2 review (e.g. https://www.g2.com/products/slack/reviews/slack-review-26776) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `review` | object | The review |
| `review.review_id` | integer | G2 review ID |
| `review.review_link` | string | Review URL |
| `review.title` | string | Review title |
| `review.review_text` | string | Full review text, all answers combined |
| `review.rating` | number | Star rating given, out of 5 |
| `review.review_date` | string | Date of the review (YYYY-MM-DD) |
| `review.published_date` | string | Date published (YYYY-MM-DD) |
| `review.updated_date` | string | Date last updated, for an updated review (YYYY-MM-DD) |
| `review.submitted_date` | string | Date first submitted, for an updated review (YYYY-MM-DD) |
| `review.submitted_datetime_utc` | string | Date and time submitted (UTC) |
| `review.modified_datetime_utc` | string | Date and time last modified (UTC) |
| `review.answers` | array | Each question the reviewer answered, with the answer |
| `review.answers[].answer` | string | Reviewer's answer |
| `review.answers[].question` | string | Question asked |
| `review.likes` | string | Answer to what the reviewer likes best |
| `review.dislikes` | string | Answer to what the reviewer dislikes |
| `review.problems_solved` | string | Answer to what problems the product solves for the reviewer |
| `review.ai_summary` | string | AI summary of the review |
| `review.author_name` | string | Author's display name |
| `review.author_id` | integer | Reviewer's G2 user ID |
| `review.author_link` | string | Reviewer's profile URL |
| `review.author_avatar` | string | Reviewer's photo URL |
| `review.author_job_title` | string | Reviewer's job title |
| `review.author_industry` | string | Reviewer's industry |
| `review.author_company_size` | string | Reviewer's company size (e.g. `Mid-Market (51-1000 emp.)`) |
| `review.author_details` | array | Reviewer details as listed (job title, industry, company size) |
| `review.is_anonymous` | boolean | Whether the reviewer is anonymous |
| `review.is_verified` | boolean | Whether G2 validated the reviewer |
| `review.is_incentivized` | boolean | Whether the reviewer received an incentive for the review |
| `review.is_video_review` | boolean | Whether it is a video review |
| `review.is_full_text_public` | boolean | Whether the full review text is public |
| `review.is_excluded_from_score` | boolean | Whether the review is excluded from the product's G2 score |
| `review.is_current_user` | boolean | Whether the reviewer is a current user of the product |
| `review.review_source` | string | How the review was collected |
| `review.badges` | array | Badges shown on the review |
| `review.product_id` | integer | G2 product ID |
| `review.product_uuid` | string | Product UUID |
| `review.product_name` | string | Name of the reviewed product |
| `review.seller_id` | integer | G2 seller ID |
| `review.rating_scale` | integer | Top of the rating scale |
| `review.rating_printed` | string | Rating as displayed (e.g. `4.5/5`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/g2/review?url=https%3A%2F%2Fwww.g2.com%2Fproducts%2Fslack%2Freviews%2Fslack-review-26776" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/g2/review",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.g2.com/products/slack/reviews/slack-review-26776"}
)
print(response.json())
```

## Example Response

```json
{
  "review": {
    "review_id": 26776,
    "review_link": "https://www.g2.com/products/slack/reviews/slack-review-26776",
    "title": "The Best Team Chat App",
    "review_text": "Slack pulls together the features that you want and need, rarely missing the mark. It gives your team a rich platform on which to communicate, while still allowing for segmentation and interaction on the fly. Mobile versions are polished and highly functional.\n\nSlack's only weakness is in its number of integrations. This issue will solve itself in time.\n\nFind out the specific need your have and the integrations you want. This will help you determine which solution is really best for you.\n\nSlack allows for team collaboration and chat. Not only can it be used for pure business, but also as a means of allowing your team to interact and have fun.",
    "rating": 5.0,
    "review_date": "2014-09-22",
    "published_date": "2014-09-22",
    "updated_date": null,
    "submitted_date": null,
    "submitted_datetime_utc": null,
    "modified_datetime_utc": null,
    "answers": [
      {
        "answer": "Slack pulls together the features that you want and need, rarely missing the mark. It gives your team a rich platform on which to communicate, while still allowing for segmentation and interaction on the fly. Mobile versions are polished and highly functional.",
        "question": "What do you like best about Slack?"
      },
      {
        "answer": "Slack's only weakness is in its number of integrations. This issue will solve itself in time.",
        "question": "What do you dislike about Slack?"
      }
    ],
    "likes": "Slack pulls together the features that you want and need, rarely missing the mark. It gives your team a rich platform on which to communicate, while still allowing for segmentation and interaction on the fly. Mobile versions are polished and highly functional.",
    "dislikes": "Slack's only weakness is in its number of integrations. This issue will solve itself in time.",
    "problems_solved": "Slack allows for team collaboration and chat. Not only can it be used for pure business, but also as a means of allowing your team to interact and have fun.",
    "ai_summary": null,
    "author_name": "Gavin M.",
    "author_id": 21517,
    "author_link": "https://www.g2.com/users/6d84d22e-ac52-44a9-a925-e86f0b48760f",
    "author_avatar": "https://images.g2crowd.com/uploads/avatar/image/116346/thumb_square_3e7770f53201639fbec2c269c5f0870e.jpeg",
    "author_job_title": "Senior Product Owner / Head of Product",
    "author_industry": "Information Technology and Services",
    "author_company_size": "Small-Business (50 or fewer emp.)",
    "author_details": [
      "Senior Product Owner / Head of Product",
      "Information Technology and Services",
      "Small-Business (50 or fewer emp.)"
    ],
    "is_anonymous": false,
    "is_verified": false,
    "is_incentivized": false,
    "is_video_review": false,
    "is_full_text_public": true,
    "is_excluded_from_score": false,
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
}
```
