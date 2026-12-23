# Capterra Sitemap

Get every Capterra product ID, 4,000 per page. Returns each product's ID, slug and country-site page URL.

## Endpoint

```
GET /v1/capterra/sitemap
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
| `page` | No | Page number (default: 1). Each page returns up to 4000 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of products |
| `products[].product_id` | string | Capterra product ID |
| `products[].slug_local` | string | URL slug on Capterra's country sites |
| `products[].url_uk` | string | Product page URL on capterra.co.uk |
| `total_pages` | integer | Total number of pages |
| `has_next_page` | boolean | Whether more results are available |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/capterra/sitemap" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/capterra/sitemap",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": "708",
      "slug_local": "ca-identity-suite",
      "url_uk": "https://www.capterra.co.uk/software/708/ca-identity-suite"
    },
    {
      "product_id": "83",
      "slug_local": "traverse",
      "url_uk": "https://www.capterra.co.uk/software/83/traverse"
    }
  ],
  "total_pages": 31,
  "has_next_page": true,
  "page": 1,
  "count": 4000
}
```
