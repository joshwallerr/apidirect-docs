# Capterra Product Reviews

Get a Capterra product's reviews with full text. Returns each review's overall and sub-ratings, pros, cons and reviewer details, filtered by rating, company size, role, length of use, frequency of use or topic, and sorted by most helpful, newest or rating.

## Endpoint

```
GET /v1/capterra/product/reviews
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
| `product` | Yes | Capterra product ID (e.g. 135003), product page URL or product name |
| `sort_by` | No | Order of the reviews: most_helpful (default), newest, highest_rated, lowest_rated |
| `rating` | No | Overall star ratings, comma-separated (e.g. 4,5) |
| `company_size` | No | Reviewer company sizes, comma-separated: self_employed, 2-10, 11-50, 51-200, 201-500, 501-1000, 1001-5000, 5001-10000, 10001+ |
| `role` | No | Reviewer roles, comma-separated: user, administrator, other |
| `time_used` | No | Lengths of use, comma-separated (e.g. less_than_1_year,1-3_years) |
| `frequency` | No | How often the reviewer uses the product, comma-separated: daily, weekly, monthly, few_times_a_year |
| `topic` | No | Review topics from review_topics of Product Details, comma-separated (e.g. Pricing) |
| `reviewer_country` | No | Reviewer countries on a country site, as 2-letter codes, comma-separated |
| `industry` | No | Reviewer industry IDs on a country site, comma-separated |
| `site` | No | Capterra site, by domain ending (e.g. com, co.uk, com.au) (default: com) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 25 results |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `reviews` | array | Array of reviews |
| `reviews[].review_id` | string | Review ID |
| `reviews[].kind` | string | `primary` for a full review, `secondary` for a summary review |
| `reviews[].source_site` | string | Site the review was first posted on |
| `reviews[].review_form` | string | Review form the reviewer filled in |
| `reviews[].is_summary` | boolean | Whether the review is a summary of the original |
| `reviews[].title` | string | Review title |
| `reviews[].rating` | number | Reviewer's overall rating, out of 5 |
| `reviews[].ratings` | object | Reviewer's sub-ratings |
| `reviews[].ratings.ease_of_use` | number | Reviewer's ease-of-use rating, out of 5 |
| `reviews[].ratings.features` | integer | Reviewer's features rating, out of 5 |
| `reviews[].ratings.customer_service` | number | Reviewer's customer service rating, out of 5 |
| `reviews[].ratings.value_for_money` | integer | Reviewer's value-for-money rating, out of 5 |
| `reviews[].ratings.likelihood_to_recommend` | integer | Reviewer's likelihood to recommend, 0 to 10 |
| `reviews[].review_text` | string | Overall comments |
| `reviews[].pros` | string | What the reviewer likes |
| `reviews[].cons` | string | What the reviewer dislikes |
| `reviews[].summary` | string | Summary of the review, for summary reviews |
| `reviews[].review_datetime_utc` | string | Date and time posted (UTC) |
| `reviews[].review_date` | string | Date posted, as displayed (e.g. `December 21, 2026`) |
| `reviews[].author_name` | string | Reviewer's name |
| `reviews[].author_job_title` | string | Reviewer's job title |
| `reviews[].author_industry` | string | Reviewer's industry |
| `reviews[].author_time_used` | string | How long the reviewer has used the product (e.g. `1-3 years`) |
| `reviews[].author_avatar` | string | Reviewer's photo URL |
| `reviews[].incentive` | string | Incentive given for the review (e.g. `NONE`, `GIFT_CARD`) |
| `reviews[].channel` | string | How the review was collected (e.g. `ORGANIC`, `SELLER_INVITE`) |
| `reviews[].reasons_for_switching` | string | Reviewer's reasons for switching |
| `reviews[].switched_from` | array | Products the reviewer switched from |
| `reviews[].switched_from[].product_id` | string | Capterra product ID |
| `reviews[].switched_from[].name` | string | Product name |
| `reviews[].switched_from[].slug` | string | URL slug |
| `reviews[].switched_from[].url` | string | Capterra page URL |
| `reviews[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `filters` | object | Filters applied |
| `filters.overall_rating` | array | Overall star rating filter |
| `product_id` | string | Capterra product ID |
| `total` | integer | Number of reviews matching the filters |
| `total_pages` | integer | Total number of pages |
| `has_next_page` | boolean | Whether more results are available |
| `sort_by` | string | Echo of the sort order |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/capterra/product/reviews?product=135003" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/capterra/product/reviews",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"product": "135003"}
)
print(response.json())
```

## Example Response

```json
{
  "reviews": [
    {
      "review_id": "2db4bbe0-7250-48bf-9124-7d41accb6f83",
      "kind": "primary",
      "source_site": "G2",
      "review_form": "G2",
      "is_summary": false,
      "title": "Slack Integration with Platform Delivers a Seamless Client Experience",
      "rating": 5,
      "ratings": {
        "ease_of_use": 5,
        "features": null,
        "customer_service": 5,
        "value_for_money": null,
        "likelihood_to_recommend": 10
      },
      "review_text": "Most clients who are business users can use the solution directly within Slack, so they don’t need to log in every time to a specific platform. It feels more interactive and is easy to use, even for non-technical people.",
      "pros": "The feature I love most is the Slack integration with Claude and many other platforms. We provide a UI/UX experience for clients so they can directly use their application through Slack itself.",
      "cons": "As a Teams user as well, I find the Huddle interface a bit unclear at times. The notification experience—especially when someone calls—could be improved to make it easier to notice and respond.",
      "summary": null,
      "review_datetime_utc": "2026-12-17T20:00:22Z",
      "review_date": "December 17, 2026",
      "author_name": "Sandeep B.",
      "author_job_title": "Associate Software Engineer",
      "author_industry": null,
      "author_time_used": "1-3 years",
      "author_avatar": "https://lh3.googleusercontent.com/a/ACg8ocJVUzCSLPPMwbBjBBic5u1Tu7AM4ri3TdCn-beHawUdEsSsEw=s96-c",
      "incentive": "GIFT_CARD",
      "channel": "G2_INVITE",
      "reasons_for_switching": "Most clients prefer Slack, and it’s easy to provide a client-friendly UI that reduces manual effort for both ends.",
      "switched_from": [
        {
          "product_id": "168668",
          "name": "Microsoft Teams",
          "slug": "Microsoft-Teams",
          "url": "https://www.capterra.com/p/168668/Microsoft-Teams/"
        }
      ]
    }
  ],
  "filters": null,
  "product_id": "135003",
  "total": 24748,
  "total_pages": 990,
  "has_next_page": true,
  "sort_by": "most_helpful",
  "pages": 1,
  "count": 25
}
```
