# G2 Product Autocomplete

Get G2 product suggestions for a partial name. Returns each product's ID, slug, name, URL, image, seller, rating and review count.

## Endpoint

```
GET /v1/g2/products/autocomplete
```

**Price:** $0.002 per request
**Free tier:** 50 requests/month

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | Yes | Partial product name |
| `limit` | No | Number of suggestions to return, 1-10 (default: 10) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of suggested products |
| `products[].product_id` | integer | G2 product ID |
| `products[].slug` | string | Product slug |
| `products[].name` | string | Product name |
| `products[].url` | string | Product page URL |
| `query` | string | Echo of the search query |
| `products[].seller_name` | string | Seller name |
| `products[].rating` | number | Average star rating, out of 5 |
| `products[].review_count` | integer | Number of reviews |
| `products[].image` | string | Product image URL |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/g2/products/autocomplete?query=crm" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/g2/products/autocomplete",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "crm"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": 506,
      "slug": "salesforce-sales-cloud",
      "name": "Salesforce Sales Cloud",
      "url": "https://www.g2.com/products/salesforce-sales-cloud/reviews",
      "seller_name": "Salesforce",
      "rating": 4.4,
      "review_count": 26448,
      "image": "https://images.g2crowd.com/uploads/product/image/c7667c650c352acba4bfca38ee89457b/salesforce-sales-cloud.png"
    },
    {
      "product_id": 1314270,
      "slug": "crmone",
      "name": "CRMOne",
      "url": "https://www.g2.com/products/crmone/reviews",
      "seller_name": "CrmOne",
      "rating": 4.8,
      "review_count": 1027,
      "image": "https://images.g2crowd.com/uploads/product/image/8d1468ac83883156804fee560dfbc033/crmone.jpg"
    }
  ],
  "query": "crm",
  "count": 10
}
```
