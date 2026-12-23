# Capterra Product Search

Search Capterra for software products by keyword. Returns up to 20 matching products with name, short description, logo, star rating, review count and sponsored flag.

## Endpoint

```
GET /v1/capterra/products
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
| `query` | Yes | Words to search for |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of matching products |
| `products[].product_id` | string | Capterra product ID |
| `products[].uuid` | string | Capterra product UUID |
| `products[].name` | string | Product name |
| `products[].slug` | string | URL slug |
| `products[].url` | string | Capterra page URL |
| `products[].logo` | string | Logo URL |
| `products[].short_description` | string | Short description |
| `products[].rating` | number | Average rating, out of 5 |
| `products[].rating_exact` | number | Average rating, unrounded |
| `products[].review_count` | integer | Number of reviews |
| `products[].is_sponsored` | boolean | Whether it is a sponsored listing |
| `products[].position` | integer | Position in the results |
| `query` | string | Echo of the search query |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/capterra/products?query=slack" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/capterra/products",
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
      "uuid": "964a02e4-2901-4992-aea5-a6d200b696d4",
      "name": "Slack",
      "slug": "Slack",
      "url": "https://www.capterra.com/p/135003/Slack/",
      "logo": "https://gdm-catalog-fmapi-prod.imgix.net/ProductLogo/91f64896-759a-41ae-8d14-d540f90c5870.png",
      "short_description": "Conversations & collaboration in one place",
      "rating": 4.7,
      "rating_exact": 4.665265897903378,
      "review_count": 24748,
      "is_sponsored": false,
      "position": 1
    },
    {
      "product_id": "214558",
      "uuid": "0dacde74-c7e9-4f30-a210-f2ef8698f3ae",
      "name": "Jira Workflow Steps for Slack",
      "slug": "Jira-Workflow-steps-for-Slack",
      "url": "https://www.capterra.com/p/214558/Jira-Workflow-steps-for-Slack/",
      "logo": "https://gdm-catalog-fmapi-prod.imgix.net/ProductLogo/788bc411-2488-42d7-ac35-30bad454d8f9.png",
      "short_description": "Workflow Steps for Jira lets you perform Jira actions right from Slack to stay productive and in the flow. No coding required.",
      "rating": 4.2,
      "rating_exact": 4.181818230585618,
      "review_count": 11,
      "is_sponsored": false,
      "position": 7
    }
  ],
  "query": "slack",
  "count": 20
}
```
