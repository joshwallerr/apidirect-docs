# Capterra Product Autocomplete

Get Capterra's search suggestions for a partial product or category name. Returns suggested products with ID, slug, URL and logo, and suggested categories with slug and URL.

## Endpoint

```
GET /v1/capterra/products/autocomplete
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
| `query` | Yes | A product or category name, or the start of one |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of suggested products |
| `products[].product_id` | string | Capterra product ID |
| `products[].name` | string | Product name |
| `products[].slug` | string | URL slug |
| `products[].url` | string | Capterra page URL |
| `products[].logo` | string | Logo URL |
| `query` | string | Echo of the search query |
| `categories` | array | Array of suggested categories |
| `categories[].name` | string | Category name |
| `categories[].slug` | string | URL slug |
| `categories[].url` | string | Capterra page URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/capterra/products/autocomplete?query=slack" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/capterra/products/autocomplete",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "slack"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": "135003",
      "name": "Slack",
      "slug": "Slack",
      "url": "https://www.capterra.com/p/135003/Slack/",
      "logo": "https://gdm-catalog-fmapi-prod.imgix.net/ProductLogo/91f64896-759a-41ae-8d14-d540f90c5870.png?auto=compress%2Cformat&w=60&h=60&fit=clip"
    },
    {
      "product_id": "10308540",
      "name": "Slack Connect Client Response SLA & QBR Pack",
      "slug": "Slack-Connect-Client-Response-SLA-QBR-Pack",
      "url": "https://www.capterra.com/p/10308540/Slack-Connect-Client-Response-SLA-QBR-Pack/",
      "logo": "https://images.g2crowd.com/uploads/product/image/8d01c964e66340650e31ad9083297849/slack-connect-client-response-sla-qbr-pack.svg"
    }
  ],
  "query": "slack",
  "categories": []
}
```
