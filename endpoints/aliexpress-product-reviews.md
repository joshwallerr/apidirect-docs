# AliExpress Product Reviews

Get buyer reviews of an AliExpress product by URL or product ID. Returns each review's rating, text, date, photos, variant, shipping service and reviewer country, plus the average rating and rating breakdown. Filters by reviews with photos or with a follow-up.

## Endpoint

```
GET /v1/aliexpress/product/reviews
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
| `url` | Yes | AliExpress product URL or product ID (e.g. `3256806780004905`) |
| `filter` | No | Which reviews to return (`with_follow_up`: reviews the buyer later added to): all (default), with_photos, with_follow_up |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 20 results |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `reviews` | array | Array of reviews |
| `reviews[].review_id` | string | Review ID |
| `reviews[].rating` | number | Star rating, 1 to 5 |
| `reviews[].review_text` | string | Review text |
| `reviews[].author_name` | string | Reviewer's display name |
| `reviews[].author_country` | string | Reviewer's country, as a 2-letter code (e.g. `MX`) |
| `reviews[].review_date` | string | Date the review was posted |
| `reviews[].product_variant` | string | The variant the reviewer bought (e.g. `Color:2PCS 45W Black Length:1m`) |
| `reviews[].shipping_service` | string | Shipping service used for the order |
| `reviews[].review_photos` | array | Photo URLs attached to the review |
| `reviews[].is_anonymous` | boolean | Whether the review was posted anonymously |
| `reviews[].labels` | array | Aspects of the product the reviewer rated |
| `reviews[].labels[].name` | string | Aspect name (e.g. `Quality of sound`) |
| `reviews[].labels[].value` | string | The reviewer's rating of the aspect, in words |
| `reviews[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `reviews_per_rating` | object | Number of reviews at each star level |
| `reviews_per_rating.5` | integer | Number of 5-star ratings |
| `reviews_per_rating.4` | integer | Number of 4-star ratings |
| `reviews_per_rating.3` | integer | Number of 3-star ratings |
| `reviews_per_rating.2` | integer | Number of 2-star ratings |
| `reviews_per_rating.1` | integer | Number of 1-star ratings |
| `rating` | number | Average rating out of 5 |
| `positive_percentage` | number | AliExpress's positive rating percentage for the product, from 0 to 100 |
| `total` | integer | Number of reviews that match the filter |
| `total_pages` | integer | Number of pages of reviews that match the filter |
| `positive_count` | integer | Number of 4-star and 5-star ratings |
| `neutral_count` | integer | Number of 3-star ratings |
| `negative_count` | integer | Number of 1-star and 2-star ratings |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/aliexpress/product/reviews?url=3256806823912613" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/aliexpress/product/reviews",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "3256806823912613"}
)
print(response.json())
```

## Example Response

```json
{
  "reviews": [
    {
      "review_id": "60096908604302276",
      "rating": 5.0,
      "review_text": "Vendedor Super Profissional. Enviou os produtos muito rápido! Os cabos de carregamento parecem ser bons. Testados no carregador original Samsung de 45 watts com o telefone Samsung S22 Ultra, detecta Carregamento Super Rápido 2.0 o que significa que é totalmente compatível com o carregador e com o telefone. Tomara que tenham boa durabilidade.",
      "author_name": "AliExpress Shopper",
      "author_country": "BR",
      "review_date": "2026-05-06",
      "product_variant": "Color:45W-Black White Length:1.5m ",
      "shipping_service": "AliExpress Selection Standard Shipping",
      "review_photos": [
        "https://ae-pic-a1.aliexpress-media.com/kf/A746f29c31dbf4aa0aae0ea87f77b65d2d.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/A92d65db03bc245edafffb9db45d42727u.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/A84af8f287a3d44ceba191d9763e9d65fi.jpg"
      ],
      "is_anonymous": true,
      "labels": []
    }
  ],
  "reviews_per_rating": {
    "5": 4111,
    "4": 494,
    "3": 193,
    "2": 0,
    "1": 0
  },
  "rating": 4.9,
  "positive_percentage": 98.0,
  "total": 787,
  "total_pages": 40,
  "positive_count": 4605,
  "neutral_count": 193,
  "negative_count": 0,
  "has_next_page": true,
  "pages": 1,
  "count": 20
}
```
