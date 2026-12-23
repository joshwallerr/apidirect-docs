# G2 Seller Search

Search G2 for software sellers by keyword. Returns matching sellers with rating, review count, product count, website domain and description, plus some of each seller's products.

## Endpoint

```
GET /v1/g2/sellers
```

**Price:** $0.005 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | Yes | Words to search for |
| `page` | No | Page number (default: 1). Each page returns up to 10 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `sellers` | array | Array of matching sellers |
| `sellers[].position` | integer | Position in the list |
| `sellers[].seller_id` | integer | G2 seller ID |
| `sellers[].slug` | string | Seller slug |
| `sellers[].name` | string | Seller name |
| `sellers[].url` | string | Seller page URL |
| `sellers[].logo` | string | Logo URL |
| `sellers[].rating` | number | Average star rating, out of 5 |
| `sellers[].review_count` | integer | Number of reviews |
| `sellers[].product_count` | integer | Number of the seller's products |
| `sellers[].products` | array | Some of the seller's products |
| `sellers[].products[].slug` | string | Product slug |
| `sellers[].products[].name` | string | Product name |
| `total` | integer | Total number of matching results |
| `has_next_page` | boolean | Whether more results are available |
| `result_counts` | object | Number of results for the query, by result type |
| `result_counts.products` | integer | Matching products |
| `result_counts.categories` | integer | Matching categories |
| `result_counts.sellers` | integer | Matching sellers |
| `query` | string | Echo of the search query |
| `type` | string | Result type (`sellers`) |
| `page_size` | integer | Number of results per page |
| `sellers[].description` | string | Seller description |
| `sellers[].domain` | string | Website domain |
| `sellers[].products[].category_name` | string | Name of the category shown with the product |
| `sellers[].products[].image` | string | Product image URL |
| `sellers[].products[].rating` | number | Average star rating, out of 5 |
| `sellers[].products[].review_count` | integer | Number of reviews |
| `result_counts.solutions` | integer | Matching solutions |
| `result_counts.discussions` | integer | Matching discussions |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/g2/sellers?query=crm" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/g2/sellers",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "crm"}
)
print(response.json())
```

## Example Response

```json
{
  "sellers": [
    {
      "position": 1,
      "seller_id": 469,
      "slug": "salesforce",
      "name": "Salesforce",
      "url": "https://www.g2.com/sellers/salesforce",
      "logo": "https://images.g2crowd.com/uploads/vendor/image/469/954c2723510c95b8b746069b7a995766.jpeg",
      "rating": 4.4,
      "review_count": 104692,
      "product_count": 59,
      "products": [
        {
          "slug": "slack",
          "name": "Slack",
          "category_name": "Unified Workspaces",
          "image": "https://images.g2crowd.com/uploads/product/image/f6ee5c9dddbf5c28b136829c8782ed1b/slack.png",
          "rating": 4.5,
          "review_count": 38831
        },
        {
          "slug": "salesforce-sales-cloud",
          "name": "Salesforce Sales Cloud",
          "category_name": "Sales Planning",
          "image": "https://images.g2crowd.com/uploads/product/image/c7667c650c352acba4bfca38ee89457b/salesforce-sales-cloud.png",
          "rating": 4.4,
          "review_count": 26448
        }
      ],
      "description": "Salesforce is a customer relationship management solution that brings customers and companies together. It's one integrated CRM platform that gives all your departments — including marketing, sales, commerce, and service — a single, shared view of every customer.",
      "domain": "salesforce.com"
    }
  ],
  "total": 1685,
  "has_next_page": true,
  "result_counts": {
    "products": 11235,
    "categories": 12,
    "sellers": 1685,
    "solutions": 1,
    "discussions": 1097
  },
  "query": "crm",
  "type": "sellers",
  "page_size": 10,
  "page": 1,
  "count": 10
}
```
