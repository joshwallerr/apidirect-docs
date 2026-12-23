# Yelp Popular Dishes

Get a restaurant's popular dishes on Yelp by business ID. Returns up to 50 dishes, each with its name and photo.

## Endpoint

```
GET /v1/yelp/business/dishes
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
| `business_id` | Yes | Yelp business ID (e.g. `mSMZJj2pFvttWLpcDmgrEA`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `dishes` | array | Array of popular dishes |
| `dishes[].name` | string | Dish name |
| `dishes[].image_url` | string | Dish photo URL |
| `dishes[].photo_id` | string | Yelp ID of the dish photo |
| `slug` | string | Business's Yelp slug, the part of its URL after /biz/ |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/yelp/business/dishes?business_id=mSMZJj2pFvttWLpcDmgrEA" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/yelp/business/dishes",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"business_id": "mSMZJj2pFvttWLpcDmgrEA"}
)
print(response.json())
```

## Example Response

```json
{
  "dishes": [
    {
      "name": "Margherita Pizza",
      "image_url": "https://s3-media0.fl.yelpcdn.com/bphoto/gNW6CZw9FS15fVWjP1hjJQ/258s.jpg",
      "photo_id": "gNW6CZw9FS15fVWjP1hjJQ"
    },
    {
      "name": "Cal Italia Pizza",
      "image_url": "https://s3-media0.fl.yelpcdn.com/bphoto/aZz-JB_PhkHIXMgNnRVD4Q/258s.jpg",
      "photo_id": "aZz-JB_PhkHIXMgNnRVD4Q"
    }
  ],
  "slug": "tonys-pizza-napoletana-san-francisco",
  "count": 12
}
```
