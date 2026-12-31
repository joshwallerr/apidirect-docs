# Similarweb Trending Websites

Get the websites that moved most in Similarweb's ranking, worldwide or in one country. Returns the biggest risers and fallers and the websites that entered or left the top of the ranking, each with its rank change. Filters by country, category and subcategory.

## Endpoint

```
GET /v1/similarweb/trending-websites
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
| `country` | No | 2-letter country code, worldwide when empty |
| `category` | No | Category from Website Categories (e.g. `finance`) |
| `subcategory` | No | Subcategory from Website Categories (e.g. `music`), used with `category` |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `snapshot_date` | string | First day of the month the data covers |
| `rising` | array | Array of websites that climbed the most |
| `rising[].domain` | string | Website domain |
| `rising[].rank` | integer | Current position in the ranking |
| `rising[].rank_change` | integer | Places moved in the ranking since the previous month; positive is up |
| `rising[].is_new` | boolean | Whether the website is new in the ranking |
| `rising[].favicon` | string | Favicon URL |
| `falling` | array | Websites that dropped the most |
| `falling[].domain` | string | Website domain |
| `falling[].rank` | integer | Current position in the ranking |
| `falling[].rank_change` | integer | Places moved in the ranking since the previous month; positive is up |
| `falling[].is_new` | boolean | Whether the website is new in the ranking |
| `falling[].favicon` | string | Favicon URL |
| `entered_top` | array | Websites that entered the top of the ranking |
| `entered_top[].domain` | string | Website domain |
| `entered_top[].rank` | integer | Current position in the ranking |
| `entered_top[].rank_change` | integer | Places moved in the ranking since the previous month; positive is up |
| `entered_top[].is_new` | boolean | Whether the website is new in the ranking |
| `entered_top[].favicon` | string | Favicon URL |
| `left_top` | array | Websites that left the top of the ranking |
| `left_top[].domain` | string | Website domain |
| `left_top[].rank_change` | integer | Places moved in the ranking since the previous month; positive is up |
| `left_top[].is_new` | boolean | Whether the website is new in the ranking |
| `left_top[].favicon` | string | Favicon URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/trending-websites?country=us" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/trending-websites",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"country": "us"}
)
print(response.json())
```

## Example Response

```json
{
  "snapshot_date": "2026-11-01",
  "rising": [
    {
      "domain": "bestbuy.com",
      "rank": 42,
      "rank_change": 33,
      "is_new": false,
      "favicon": "https://site-images.similarcdn.com/image?url=bestbuy.com&t=2&s=1&h=f9e400b3577ff1b7803d677bdf0b08b17c9d6e1d3f523acf10c58553f4ae9a60"
    },
    {
      "domain": "costco.com",
      "rank": 70,
      "rank_change": 19,
      "is_new": false,
      "favicon": "https://site-images.similarcdn.com/image?url=costco.com&t=2&s=1&h=d6ff4c8e6fbcc621a9a4454b1619d6ec9b256624ac0ff5bb9f2b967c81caea90"
    }
  ],
  "falling": [
    {
      "domain": "office.com",
      "rank": 83,
      "rank_change": -28,
      "is_new": false,
      "favicon": "https://site-images.similarcdn.com/image?url=office.com&t=2&s=1&h=c320c9bba8706c784b863ecf11b87fe62249f94477c3fc4a3787b119bc4d9db9"
    },
    {
      "domain": "clever.com",
      "rank": 87,
      "rank_change": -15,
      "is_new": false,
      "favicon": "https://site-images.similarcdn.com/image?url=clever.com&t=2&s=1&h=cab13d778d734aae3a26b37ebcbbca11128a566f800b717f8d0e4bb8095c5a79"
    }
  ],
  "entered_top": [
    {
      "domain": "krillion.io",
      "rank": 63,
      "rank_change": 120,
      "is_new": false,
      "favicon": "https://site-images.similarcdn.com/image?url=krillion.io&t=2&s=1&h=63be012535134c9698a61318e7d5886460da55a43b6417d37c81ac1bac781c94"
    },
    {
      "domain": "nbcnews.com",
      "rank": 85,
      "rank_change": 57,
      "is_new": false,
      "favicon": "https://site-images.similarcdn.com/image?url=nbcnews.com&t=2&s=1&h=ef726ab51876015b7990cb467b8095eb4e7c04a2d42100dec0ad958ff845b61e"
    }
  ],
  "left_top": [
    {
      "domain": "realtor.com",
      "rank_change": -15,
      "is_new": false,
      "favicon": "https://site-images.similarcdn.com/image?url=realtor.com&t=2&s=1&h=b8561e7915042a858314936924bf5e1daac5719c35b778bed9630f35c17f5db9"
    },
    {
      "domain": "shein.com",
      "rank_change": -14,
      "is_new": false,
      "favicon": "https://site-images.similarcdn.com/image?url=shein.com&t=2&s=1&h=ecbcb2231129b025f05b5e745e5933090e0485eba3f0bccfa89960e81ef03819"
    }
  ]
}
```
