# G2 Product Integrations

Get the products a G2 product integrates with, by slug or URL. Returns each integration's name, slug, URL, logo, rating and review count.

## Endpoint

```
GET /v1/g2/product/integrations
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
| `product` | Yes | Product slug (e.g. `slack`) or G2 product URL |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 9 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `product` | object | The product |
| `product.slug` | string | Product slug |
| `product.url` | string | URL of the product's integrations page |
| `integrations` | array | Array of products it integrates with |
| `integrations[].position` | integer | Position in the list |
| `integrations[].slug` | string | Product slug |
| `integrations[].name` | string | Product name |
| `integrations[].url` | string | Product page URL |
| `integrations[].logo` | string | Logo URL |
| `integrations[].rating` | number | Average star rating, out of 5 |
| `integrations[].review_count` | integer | Number of reviews |
| `total_pages` | integer | Total number of pages available |
| `has_next_page` | boolean | Whether more results are available |
| `page_size` | integer | Number of results per page |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/g2/product/integrations?product=slack" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/g2/product/integrations",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"product": "slack"}
)
print(response.json())
```

## Example Response

```json
{
  "product": {
    "slug": "slack",
    "url": "https://www.g2.com/products/slack/integrations"
  },
  "integrations": [
    {
      "position": 1,
      "slug": "15five",
      "name": "15Five",
      "url": "https://www.g2.com/products/15five/reviews",
      "logo": "https://images.g2crowd.com/uploads/product/hd_favicon/29b56e5813e4bade8f27509797387be5/15five.svg",
      "rating": 4.6,
      "review_count": 2051
    },
    {
      "position": 2,
      "slug": "3cx",
      "name": "3CX",
      "url": "https://www.g2.com/products/3cx/reviews",
      "logo": "https://images.g2crowd.com/uploads/product/hd_favicon/ff153aac01ae613678696e629e52116c/3cx.svg",
      "rating": 4.4,
      "review_count": 612
    }
  ],
  "total_pages": 55,
  "has_next_page": true,
  "page_size": 9,
  "pages": 1,
  "count": 9
}
```
