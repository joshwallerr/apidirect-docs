# Yelp Find Business

Find a Yelp business by name, optionally narrowed by city. Returns up to 10 matches with business ID, name, address line, Yelp URL and how closely each name matches.

## Endpoint

```
GET /v1/yelp/business/find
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
| `name` | Yes | Business name to look up (e.g. `Blue Bottle Coffee`) |
| `location` | No | City or area to narrow the matches (e.g. `San Francisco`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `businesses` | array | Array of matching businesses |
| `businesses[].business_id` | string | Yelp business ID |
| `businesses[].name` | string | Business name |
| `businesses[].slug` | string | Business's Yelp slug, the part of its URL after /biz/ |
| `businesses[].url` | string | Yelp page URL |
| `businesses[].subtitle` | string | Address line shown under the name |
| `businesses[].name_similarity` | number | How closely the name matches the one searched, 0 to 1 |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/yelp/business/find?name=Blue%20Bottle%20Coffee&location=San%20Francisco" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/yelp/business/find",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"name": "Blue Bottle Coffee", "location": "San Francisco"}
)
print(response.json())
```

## Example Response

```json
{
  "businesses": [
    {
      "business_id": "Bcvvia9zPFe3BV6c6Ld9Kw",
      "name": "Blue Bottle Coffee - Sansome",
      "slug": "blue-bottle-coffee-sansome-san-francisco-2",
      "url": "https://www.yelp.com/biz/blue-bottle-coffee-sansome-san-francisco-2",
      "subtitle": "115 Sansome St, San Francisco",
      "name_similarity": 0.75
    },
    {
      "business_id": "vJaF4HdnmSVF_V0BjeKjtg",
      "name": "Blue Bottle Coffee - Ferry Building",
      "slug": "blue-bottle-coffee-ferry-building-san-francisco-2",
      "url": "https://www.yelp.com/biz/blue-bottle-coffee-ferry-building-san-francisco-2",
      "subtitle": "1 Ferry Building, San Francisco",
      "name_similarity": 0.6
    }
  ],
  "count": 10
}
```
