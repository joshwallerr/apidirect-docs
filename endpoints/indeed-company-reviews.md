# Indeed Company Reviews

Get employee reviews of a company on Indeed by name or slug. Returns each review's title, text, overall and category ratings, reviewer job title and location, date and whether the reviewer is a current employee.

## Endpoint

```
GET /v1/indeed/company/reviews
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
| `company` | Yes | Company name or Indeed company slug (e.g. Microsoft) |
| `pages` | No | Number of pages to fetch, 1-10 (default: 1). Each page returns up to 20 results |
| `sort_by` | No | Sort order: relevance (default), most_helpful, highest_rated, lowest_rated, newest |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `reviews` | array | Array of reviews |
| `reviews[].title` | string | Review title |
| `reviews[].review_text` | string | Review text |
| `reviews[].rating` | integer | Overall rating given, 1 to 5 |
| `reviews[].job_title` | string | Reviewer's job title |
| `reviews[].location` | string | Reviewer's work location |
| `reviews[].review_date` | string | Date posted as displayed (e.g. `December 17, 2026`) |
| `reviews[].is_current_employee` | boolean | Whether the reviewer is a current employee |
| `reviews[].ratings` | object | Ratings by category, 1 to 5 |
| `reviews[].ratings.compensation_benefits` | integer | Compensation and benefits rating |
| `reviews[].ratings.culture_values` | integer | Culture and values rating |
| `reviews[].ratings.job_security_advancement` | integer | Job security and advancement rating |
| `reviews[].ratings.management` | integer | Management rating |
| `reviews[].ratings.work_life_balance` | integer | Work-life balance rating |
| `reviews[].like_count` | integer | Number of people who found the review helpful |
| `reviews[].review_link` | string | Review URL |
| `reviews[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `company` | string | Company the reviews are for |
| `encoded_fcc_id` | string | Indeed's encoded company ID |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/indeed/company/reviews?company=Microsoft" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/indeed/company/reviews",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "Microsoft"}
)
print(response.json())
```

## Example Response

```json
{
  "reviews": [
    {
      "title": "Long hours, and innovation only counts when it helps your manage",
      "review_text": "Long hours, and you're treated like a number instead of a person. Innovation is only recognized when it benefits your manager. If you build something on your own that doesn't serve their goals, expect it to be shut down rather than supported.\n\nGood opportunity to learn hands-on skills and teach yourself new technology if you're motivated.\n\nAdvice to management:\nRecognize employees as people, not headcount. Give credit for good ideas no matter who they come from, and support initiative instead of discouraging it.\n\n\n",
      "rating": 1,
      "job_title": "Data Center Technician",
      "location": "Mount Pleasant, WI",
      "review_date": "November 6, 2026",
      "is_current_employee": true,
      "ratings": {
        "compensation_benefits": 5,
        "culture_values": 1,
        "job_security_advancement": 1,
        "management": 1,
        "work_life_balance": 1
      },
      "like_count": 0,
      "review_link": "https://www.indeed.com/cmp/Microsoft/reviews/long-hours-and-innovation-only-counts-when-it-helps-your-manage?id=00c2228784ce7f0c&uid=f800cbce39f4f7d21c3caeb90d5eef1e"
    }
  ],
  "company": "Microsoft",
  "encoded_fcc_id": "e3a48f8a4a788271",
  "sort_by": "relevance",
  "pages": 1,
  "count": 20
}
```
