# Yelp Business ID Lookup

Get a Yelp business ID from a yelp.com/biz/ business page URL. Returns the business ID, name, slug and URL.

## Endpoint

```
GET /v1/yelp/business/lookup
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
| `url` | Yes | Yelp business page URL (e.g. `https://www.yelp.com/biz/tonys-pizza-napoletana-san-francisco`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `business_id` | string | Yelp business ID |
| `name` | string | Business name |
| `slug` | string | Business's Yelp slug, the part of its URL after /biz/ |
| `url` | string | Yelp page URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/yelp/business/lookup?url=https%3A%2F%2Fwww.yelp.com%2Fbiz%2Ftonys-pizza-napoletana-san-francisco" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/yelp/business/lookup",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.yelp.com/biz/tonys-pizza-napoletana-san-francisco"}
)
print(response.json())
```

## Example Response

```json
{
  "business_id": "mSMZJj2pFvttWLpcDmgrEA",
  "name": "Tony's Pizza Napoletana",
  "slug": "tonys-pizza-napoletana-san-francisco",
  "url": "https://www.yelp.com/biz/tonys-pizza-napoletana-san-francisco"
}
```
