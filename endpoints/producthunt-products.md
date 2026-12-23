# Product Hunt Product Search

Search Product Hunt products by keyword. Returns each product's name, tagline, description, page URL, logo, rating, review count and followers.

## Endpoint

```
GET /v1/producthunt/products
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
| `query` | Yes | Search keywords |
| `page` | No | Page number (default: 1) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of matching products |
| `products[].product_id` | string | Product ID |
| `products[].slug` | string | Product slug |
| `products[].name` | string | Product name |
| `products[].tagline` | string | Product tagline |
| `products[].description` | string | Product description |
| `products[].url` | string | Product page URL |
| `products[].logo_url` | string | Product logo URL |
| `products[].review_count` | integer | Number of reviews |
| `products[].rating` | number | Average review rating, out of 5 |
| `products[].followers` | integer | Number of followers |
| `products[].is_no_longer_online` | boolean | Whether the product is marked as offline |
| `has_next_page` | boolean | Whether more results are available |
| `query` | string | Echo of the search query |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/producthunt/products?query=ai" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/producthunt/products",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "ai"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": "526014",
      "slug": "ai-4",
      "name": "/ai",
      "tagline": "Access ChatGPT anywhere you type '/ai'",
      "description": null,
      "url": "https://www.producthunt.com/products/ai-4",
      "logo_url": "https://ph-files.imgix.net/e1d2a77c-afed-47b6-af24-133df1d4dbde.png?auto=format",
      "review_count": 2,
      "rating": 5.0,
      "followers": null,
      "is_no_longer_online": false
    },
    {
      "product_id": "1271767",
      "slug": "coldtea",
      "name": "Coldtea",
      "tagline": "Make your software self-driving",
      "description": null,
      "url": "https://www.producthunt.com/products/coldtea",
      "logo_url": "https://ph-files.imgix.net/291d98b3-d38a-487d-92ec-57922a911d1d.png?auto=format",
      "review_count": 3,
      "rating": 4.67,
      "followers": null,
      "is_no_longer_online": false
    }
  ],
  "has_next_page": true,
  "query": "ai",
  "page": 1,
  "count": 10
}
```
