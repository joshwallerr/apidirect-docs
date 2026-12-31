# Walmart Product Reviews

Get customer reviews of a Walmart product by URL or item ID. Returns each review's rating, title, text, date, helpful votes and reviewer, plus the average rating, the rating breakdown and the aspects reviewers mention.

## Endpoint

```
GET /v1/walmart/product/reviews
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
| `url` | Yes | Walmart product URL or item ID (e.g. `985675140`) |
| `pages` | No | Number of pages to fetch, 1-3 (default: 1). Each page returns up to 40 results |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `reviews_per_rating` | object | Number of ratings at each star level |
| `reviews_per_rating.5` | integer | Number of 5-star ratings |
| `reviews_per_rating.4` | integer | Number of 4-star ratings |
| `reviews_per_rating.3` | integer | Number of 3-star ratings |
| `reviews_per_rating.2` | integer | Number of 2-star ratings |
| `reviews_per_rating.1` | integer | Number of 1-star ratings |
| `reviews_per_rating_pct` | object | Share of ratings at each star level, in percent |
| `reviews_per_rating_pct.5` | integer | Percent of ratings with 5 stars |
| `reviews_per_rating_pct.4` | integer | Percent of ratings with 4 stars |
| `reviews_per_rating_pct.3` | integer | Percent of ratings with 3 stars |
| `reviews_per_rating_pct.2` | integer | Percent of ratings with 2 stars |
| `reviews_per_rating_pct.1` | integer | Percent of ratings with 1 star |
| `aspects` | array | Aspects of the product that reviewers mention |
| `aspects[].name` | string | Aspect name (e.g. `Ease Of Use`) |
| `aspects[].mentions` | integer | Number of reviews that mention the aspect |
| `reviews` | array | Array of reviews |
| `reviews[].review_id` | string | Review ID |
| `reviews[].rating` | number | Star rating, 1 to 5 |
| `reviews[].title` | string | Review title |
| `reviews[].review_text` | string | Review text |
| `reviews[].review_date` | string | Date the review was submitted |
| `reviews[].like_count` | integer | Number of helpful votes |
| `reviews[].dislike_count` | integer | Number of unhelpful votes |
| `reviews[].is_verified_purchase` | boolean | Whether the reviewer bought the product |
| `reviews[].is_recommended` | boolean | Whether the reviewer recommends the product |
| `reviews[].seller_name` | string | Name of the seller |
| `reviews[].author_badges` | array | Badges on the reviewer (e.g. `REVIEW_COUNT`) |
| `reviews[].author_name` | string | Reviewer's display name |
| `reviews[].review_photos` | array | Photo URLs attached to the review |
| `reviews[].product_variant` | array | The variant the reviewer bought |
| `reviews[].product_variant[].name` | string | Option name (e.g. `Size`) |
| `reviews[].product_variant[].value` | string | Option value |
| `reviews[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `rating` | number | Average rating out of 5 |
| `review_count` | integer | Number of ratings |
| `recommended_pct` | integer | Percent of reviewers who recommend the product |
| `reviews_with_text_count` | integer | Number of ratings that include written text |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/walmart/product/reviews?url=985675140" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/walmart/product/reviews",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "985675140"}
)
print(response.json())
```

## Example Response

```json
{
  "reviews_per_rating": {
    "5": 6163,
    "4": 935,
    "3": 403,
    "2": 213,
    "1": 485
  },
  "reviews_per_rating_pct": {
    "5": 75,
    "4": 11,
    "3": 5,
    "2": 3,
    "1": 6
  },
  "aspects": [
    {
      "name": "Ease Of Use",
      "mentions": 191
    },
    {
      "name": "Value For Money",
      "mentions": 179
    }
  ],
  "reviews": [
    {
      "review_id": "457281099",
      "rating": 5,
      "title": "Great Bang for your buck!",
      "review_text": "This thing makes coffee,\nEnd of story",
      "review_date": "2026-12-26",
      "like_count": 0,
      "dislike_count": 0,
      "is_verified_purchase": true,
      "is_recommended": null,
      "seller_name": "Walmart.com",
      "author_badges": [
        "TOP_REVIEWER",
        "REVIEW_COUNT"
      ],
      "author_name": "Saucedaddy3000",
      "review_photos": null,
      "product_variant": []
    },
    {
      "review_id": "456845541",
      "rating": 2,
      "title": "Black %26 Decker Coffee Maker",
      "review_text": "It works and makes decent coffee. issue: after cleaning pot as instructed prior to first use, it was fine for about 2 weeks. now the LED tells me it needs cleaned every time I turn it on. I've cleaned with white vinegar twice but it's never stopped telling me it needs cleaned! I wish I'd have paid a little more and gotten another Mr Coffee!",
      "review_date": "2026-12-23",
      "like_count": 0,
      "dislike_count": 0,
      "is_verified_purchase": true,
      "is_recommended": null,
      "seller_name": "Walmart.com",
      "author_badges": [
        "REVIEW_COUNT"
      ],
      "author_name": "Deb",
      "review_photos": [
        "https://i5.walmartimages.com/dfw/6e29e393-bb85/k2-_a6f9e5ba-af62-4316-a3e5-4d1ad88dcf12.v1.jpg",
        "https://i5.walmartimages.com/dfw/6e29e393-dc12/k2-_53439eed-6450-4b98-b112-33c9e3847e40.v1.jpg"
      ],
      "product_variant": []
    }
  ],
  "rating": 4.5,
  "review_count": 8199,
  "recommended_pct": 83,
  "reviews_with_text_count": 1619,
  "pages": 1,
  "count": 40
}
```
