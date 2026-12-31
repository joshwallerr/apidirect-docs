# Etsy Listing Reviews

Get the reviews of an Etsy listing by URL or listing ID. Returns each review's star rating, text, date, photos and reviewer.

## Endpoint

```
GET /v1/etsy/listing/reviews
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
| `url` | Yes | Etsy listing URL or listing ID (e.g. `1241528786`) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 14 results |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `reviews` | array | Array of reviews |
| `reviews[].review_id` | string | Review ID |
| `reviews[].rating` | number | Star rating, 1 to 5 |
| `reviews[].review_text` | string | Review text |
| `reviews[].author_name` | string | Reviewer's display name |
| `reviews[].author_link` | string | Reviewer's profile URL |
| `reviews[].review_date` | string | Date the review was posted |
| `reviews[].listing_id` | string | ID of the reviewed listing |
| `reviews[].review_photos` | array | Photo URLs attached to the review |
| `reviews[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `listing_id` | string | Etsy listing ID |
| `shop_slug` | string | Shop name as used in the shop URL |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/etsy/listing/reviews?url=1241528786" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/etsy/listing/reviews",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "1241528786"}
)
print(response.json())
```

## Example Response

```json
{
  "reviews": [
    {
      "review_id": "5355888232",
      "rating": 5,
      "review_text": "Beautiful and exactly what I was looking for. The material is great quality and the engraving looks stunning. Arrived earlier than expected even during the holidays!",
      "author_name": "S",
      "author_link": "https://www.etsy.com/people/bwn1x6mpfhjj3hig",
      "review_date": "2026-12-29",
      "listing_id": "1241528786",
      "review_photos": null
    },
    {
      "review_id": "5329964918",
      "rating": 5,
      "review_text": "Solid. Dad loves it. Would recommend",
      "author_name": "Etsy buyer",
      "author_link": "https://www.etsy.com/people/crippleagent",
      "review_date": "2026-12-29",
      "listing_id": "1241528786",
      "review_photos": null
    }
  ],
  "listing_id": "1241528786",
  "shop_slug": "PremiumEngrave",
  "pages": 1,
  "count": 12
}
```
