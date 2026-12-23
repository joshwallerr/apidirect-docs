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
| `url` | Yes | Link to a G2 review (e.g. https://www.g2.com/products/slack/reviews/slack-review-13951763) |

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
curl "https://apidirect.io/v1/g2/review?url=https%3A%2F%2Fwww.g2.com%2Fproducts%2Fslack%2Freviews%2Fslack-review-13951763" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/g2/review",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.g2.com/products/slack/reviews/slack-review-13951763"}
)
print(response.json())
```

## Example Response

```json
{
  "review": {
    "review_id": 13951763,
    "review_link": "https://www.g2.com/products/slack/reviews/slack-review-13951763",
    "title": "Organized Teamwork, but Notifications and Navigation Need Work",
    "review_text": "I use Slack for team communication and collaboration, and the experience has been great. I like how it keeps communication organized and efficient, with dedicated channels that make it easy to manage projects and keep discussions separate. Quick messaging, easy file sharing, and integrations with other tools save me time and improve productivity. Slack makes teamwork smoother, faster, and more efficient. The initial setup was easy and straightforward; creating channels and inviting team members…",
    "rating": 3.0,
    "review_date": "2026-11-02",
    "published_date": "2026-11-02",
    "updated_date": null,
    "submitted_date": null,
    "submitted_datetime_utc": null,
    "modified_datetime_utc": null,
    "answers": [
      {
        "answer": "I use Slack for team communication and collaboration, and the experience has been great. I like how it keeps communication organized and efficient, with dedicated channels that make it easy to manage projects and keep discussions separate. Quick messaging, easy file sharing, and integrations with other tools save me time and improve productivity. Slack makes teamwork smoother, faster, and more efficient. The initial setup was easy and straightforward; creating channels and inviting team members didn’t take much time.",
        "question": "What do you like best about Slack?"
      },
      {
        "answer": "I sometimes find the number of notifications and channels a little overwhelming. Too many notifications can distract me from important tasks, and it can be difficult to find the right conversation quickly. I think a simpler interface would make daily use smoother, especially for new users.",
        "question": "What do you dislike about Slack?"
      }
    ],
    "likes": "I use Slack for team communication and collaboration, and the experience has been great. I like how it keeps communication organized and efficient, with dedicated channels that make it easy to manage projects and keep discussions separate. Quick messaging, easy file sharing, and integrations with other tools save me time and improve productivity. Slack makes teamwork smoother, faster, and more efficient. The initial setup was easy and straightforward; creating channels and inviting team members didn’t take much time.",
    "dislikes": "I sometimes find the number of notifications and channels a little overwhelming. Too many notifications can distract me from important tasks, and it can be difficult to find the right conversation quickly. I think a simpler interface would make daily use smoother, especially for new users.",
    "problems_solved": "I use Slack's channels to manage different projects and discussions. File sharing and integrations save me time and improve productivity, making teamwork smoother, faster, and more efficient.",
    "ai_summary": null,
    "author_name": "Paras H.",
    "author_id": 10279349,
    "author_link": "https://www.g2.com/users/3d19d736-3faa-49a9-afe7-6774e2073d50",
    "author_avatar": "https://lh3.googleusercontent.com/a/ACg8ocIyf62iypIBd8xkEhq5FIVtOF0p9uWsp-nF7N3ZDHthFFB3E0c=s96-c",
    "author_job_title": null,
    "author_industry": null,
    "author_company_size": "Small-Business (50 or fewer emp.)",
    "author_details": [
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
    "rating_printed": "3/5"
  }
}
```
