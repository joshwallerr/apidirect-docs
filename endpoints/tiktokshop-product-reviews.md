# TikTok Shop Product Reviews

Get customer reviews of a TikTok Shop product by URL or product ID. Returns each review's rating, text, date, photos, purchased variant and reviewer, plus the product's average rating and total number of reviews.

## Endpoint

```
GET /v1/tiktokshop/product/reviews
```

**Price:** $0.0075 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.0075 |
| 10,001 to 50,000 | $0.0065 |
| 50,001 to 250,000 | $0.0055 |
| 250,001 to 1,000,000 | $0.0045 |
| Over 1,000,000 | $0.003 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `url` | Yes | TikTok Shop product URL or product ID (e.g. `1730071339155624540`) |
| `country` | No | TikTok Shop market, as a two-letter country code (default: us) |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 10 results |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `reviews` | array | Array of reviews |
| `reviews[].review_id` | string | Review ID |
| `reviews[].product_id` | string | TikTok Shop product ID |
| `reviews[].rating` | number | Star rating, 1 to 5 |
| `reviews[].review_text` | string | Review text |
| `reviews[].review_datetime_utc` | string | Date and time the review was posted (UTC) |
| `reviews[].review_photos` | array | Photo URLs attached to the review |
| `reviews[].product_variant` | string | The variant the reviewer bought (e.g. `Item: White, 7 Women/6 Men`) |
| `reviews[].is_verified_purchase` | boolean | Whether the reviewer bought the product |
| `reviews[].is_incentivized` | boolean | Whether the review is marked as incentivized |
| `reviews[].author_name` | string | Reviewer's display name |
| `reviews[].author_id` | string | Reviewer's user ID |
| `reviews[].author_avatar` | string | Reviewer's profile photo URL |
| `reviews[].author_country` | string | Reviewer's two-letter country code |
| `reviews[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `rating` | number | Average rating out of 5 |
| `review_count` | integer | Number of reviews |
| `total` | integer | Total number of reviews |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tiktokshop/product/reviews?url=1729450858130215273&country=US" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tiktokshop/product/reviews",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "1729450858130215273", "country": "US"}
)
print(response.json())
```

## Example Response

```json
{
  "reviews": [
    {
      "review_id": "7522633160195229454",
      "product_id": "1729450858130215273",
      "rating": 5,
      "review_text": "These shoes are so comfortable, and lightweight! Even after getting out of the pool they are light.  Very stylish and to make it even better you can wear not only in water, but anywhere",
      "review_datetime_utc": "2025-07-02T23:38:52Z",
      "review_photos": [
        "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/d59120301c424bb09375cfb21c5f361a~tplv-fhlh96nyum-resize-webp:1200:1200.webp?dr=12185&t=555f072d&ps=933b5bde&shp=d21c5c62&shcp=9b759fb9&idc=useast5&from=3525074018",
        "https://p19-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/c91ff08b6eb342549a1d7f8c82668789~tplv-fhlh96nyum-resize-webp:1200:1200.webp?dr=12185&t=555f072d&ps=933b5bde&shp=d21c5c62&shcp=9b759fb9&idc=useast5&from=3525074018"
      ],
      "product_variant": "Item: White, 8 Women/7 Men",
      "is_verified_purchase": true,
      "is_incentivized": false,
      "author_name": "Kimber",
      "author_id": "6973479263778718725",
      "author_avatar": "https://p19-common-sign.tiktokcdn-us.com/tos-useast5-avt-0068-tx/4fbbc1070467b18ab7cad0114b6d6d06~tplv-tiktokx-cropcenter:100:100.jpg?dr=9640&refresh_token=baf89976&x-expires=1798765200&x-signature=M%2FJUVPamkiWqGFQNIZp6PEd96Hs%3D&t=4d5b0474&ps=13740610&shp=a5d48078&shcp=5f8d3399&idc=useast5",
      "author_country": "US"
    }
  ],
  "rating": 4.8,
  "review_count": 6551,
  "total": 6551,
  "has_next_page": true,
  "pages": 1,
  "count": 10
}
```
