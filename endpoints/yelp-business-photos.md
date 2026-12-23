# Yelp Business Photos

Get the photos on a Yelp business's page by business ID. Returns up to 200 photo URLs with their captions.

## Endpoint

```
GET /v1/yelp/business/photos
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
| `photos` | array | Array of photos |
| `photos[].url` | string | Photo URL |
| `photos[].caption` | string | Photo caption |
| `slug` | string | Business's Yelp slug, the part of its URL after /biz/ |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/yelp/business/photos?business_id=mSMZJj2pFvttWLpcDmgrEA" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/yelp/business/photos",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"business_id": "mSMZJj2pFvttWLpcDmgrEA"}
)
print(response.json())
```

## Example Response

```json
{
  "photos": [
    {
      "url": "https://s3-media0.fl.yelpcdn.com/bphoto/ptCPOJoqVokZW7GmQ5F4NQ/l.jpg",
      "caption": "20\" Pepperoni Pizza"
    },
    {
      "url": "https://s3-media0.fl.yelpcdn.com/bphoto/Lny6TZy0tXkAPlmhs9NshQ/l.jpg",
      "caption": "The place we sitted"
    }
  ],
  "slug": "tonys-pizza-napoletana-san-francisco",
  "count": 22
}
```
