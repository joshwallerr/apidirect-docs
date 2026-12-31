# TikTok Shop Seller Profile

Get a TikTok Shop seller's profile by seller ID, store URL or any product the seller lists. Returns the name, description, rating, number of reviews, units sold, followers, number of products and videos, and service scores.

## Endpoint

```
GET /v1/tiktokshop/seller
```

**Price:** $0.004 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.004 |
| 10,001 to 50,000 | $0.003 |
| 50,001 to 250,000 | $0.002 |
| 250,001 to 1,000,000 | $0.0015 |
| Over 1,000,000 | $0.001 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `seller_id` | One required | Seller ID or store URL of a US seller (e.g. `7495297466480036444`) |
| `product_id` | One required | ID or URL of any product the seller lists, for a seller in any market (e.g. `1730071339155624540`) |
| `country` | No | TikTok Shop market of the product passed as `product_id`, as a two-letter country code: us (default), gb, my, sg, th, ph, vn, id, jp, mx |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `seller` | object | The seller's profile |
| `seller.seller_id` | string | TikTok Shop seller ID |
| `seller.name` | string | Seller name |
| `seller.creator_name` | string | Seller's creator name on TikTok |
| `seller.description` | string | Seller description |
| `seller.country` | string | Two-letter country code of the market the seller's store is in |
| `seller.url` | string | Store page URL |
| `seller.logo` | string | Seller's logo URL |
| `seller.rating` | number | Average rating out of 5 |
| `seller.best_rating` | number | Highest value on the rating scale |
| `seller.worst_rating` | number | Lowest value on the rating scale |
| `seller.review_count` | integer | Number of reviews the seller has received |
| `seller.sold_count` | integer | Number of units the seller has sold |
| `seller.followers` | integer | Number of followers |
| `seller.video_count` | integer | Number of videos |
| `seller.product_count` | integer | Number of products the seller lists |
| `seller.sub_scores` | array | Service scores in percent |
| `seller.sub_scores[].type` | integer | Score type: `1` for replies within 24 hours, `2` for shipping within 48 hours, `3` for positive feedback |
| `seller.sub_scores[].score_pct` | integer | Score in percent, 0 to 100 |
| `seller.experience_scores` | array | Service scores as displayed on the store |
| `seller.experience_scores[].type` | integer | Numeric code of the score |
| `seller.experience_scores[].label` | string | Score name (e.g. `Positive feedback`, `Chat satisfaction`) |
| `seller.experience_scores[].score_text` | string | Score as displayed (e.g. `85%`, `Fair`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tiktokshop/seller?seller_id=7495297466480036444" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tiktokshop/seller",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"seller_id": "7495297466480036444"}
)
print(response.json())
```

## Example Response

```json
{
  "seller": {
    "seller_id": "7495297466480036444",
    "name": "Spreetail",
    "creator_name": "Spreetail",
    "description": "Shop Spreetail on TikTok Shop! 375.9K sold, 28.6K+ followers. 87+% positive feedback. 0+% Ships in 48h, 98+% replies in 24h. Join the trend!",
    "country": "US",
    "url": "https://www.tiktok.com/shop/store/spreetail/7495297466480036444",
    "logo": "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/185f19914ae34c7f8fc82eb5f6c7d7da~tplv-fhlh96nyum-resize-webp:300:300.webp?dr=12185&t=555f072d&ps=933b5bde&shp=905da467&shcp=8dbd94bf&idc=useast5&from=2422056039",
    "rating": 4.5,
    "best_rating": 5,
    "worst_rating": 0,
    "review_count": 38463,
    "sold_count": 375939,
    "followers": 28689,
    "video_count": 7992,
    "product_count": 8575,
    "sub_scores": [
      {
        "type": 1,
        "score_pct": 98
      },
      {
        "type": 3,
        "score_pct": 87
      }
    ],
    "experience_scores": [
      {
        "type": 4,
        "label": "Positive feedback",
        "score_text": "85%"
      },
      {
        "type": 6,
        "label": "Issue resolution",
        "score_text": "<1h"
      }
    ]
  }
}
```
