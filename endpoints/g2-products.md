# G2 Product Search

Search G2 for software products by keyword. Returns matching products with rating, review count, seller, categories and description, plus the G2 category that matches the query and result counts by type.

## Endpoint

```
GET /v1/g2/products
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
| `page` | No | Page number, 1-500 (default: 1). Each page returns up to 20 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of matching products |
| `products[].position` | integer | Position in the list |
| `products[].product_id` | integer | G2 product ID |
| `products[].slug` | string | Product slug |
| `products[].name` | string | Product name |
| `products[].url` | string | Product page URL |
| `products[].description` | string | Product description |
| `products[].image` | string | Product image URL |
| `products[].rating` | number | Average star rating, out of 5 |
| `products[].review_count` | integer | Number of reviews |
| `products[].category_name` | string | Name of the category shown with the product |
| `products[].category_slug` | string | Slug of the category shown with the product |
| `products[].seller_name` | string | Seller name |
| `products[].seller_slug` | string | Seller slug |
| `products[].seller_id` | integer | G2 seller ID |
| `matched_category` | object | The G2 category that matches the query |
| `matched_category.category_id` | integer | G2 category ID |
| `matched_category.name` | string | Category name |
| `matched_category.slug` | string | Category slug |
| `matched_category.url` | string | Category page URL |
| `matched_category.product_count` | integer | Number of products in the category |
| `matched_category.review_count` | integer | Number of reviews |
| `matched_category.top_products` | array | Top products in the category |
| `matched_category.top_products[].slug` | string | Product slug |
| `matched_category.top_products[].name` | string | Product name |
| `matched_category.top_products[].rating` | number | Average star rating, out of 5 |
| `matched_category.top_products[].review_count` | integer | Number of reviews |
| `result_counts` | object | Number of results for the query, by result type |
| `result_counts.products` | integer | Matching products |
| `result_counts.categories` | integer | Matching categories |
| `result_counts.sellers` | integer | Matching sellers |
| `result_counts.solutions` | integer | Matching solutions |
| `result_counts.discussions` | integer | Matching discussions |
| `total` | integer | Total number of matching results |
| `has_next_page` | boolean | Whether more results are available |
| `query` | string | Echo of the search query |
| `type` | string | Result type (`products`) |
| `page_size` | integer | Number of results per page |
| `products[].domain` | string | Website domain |
| `products[].category_id` | integer | ID of the category shown with the product |
| `products[].categories` | array | Names of the categories the product is in |
| `products[].category_pages` | array | Categories the product is in, with IDs and slugs |
| `products[].category_pages[].category_id` | integer | G2 category ID |
| `products[].category_pages[].name` | string | Category name |
| `products[].category_pages[].slug` | string | Category slug |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/g2/products?query=crm" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/g2/products",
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
      "position": 1,
      "product_id": 506,
      "slug": "salesforce-sales-cloud",
      "name": "Salesforce Sales Cloud",
      "url": "https://www.g2.com/products/salesforce-sales-cloud/reviews",
      "description": "Accelerate revenue from pipeline to paycheck with Salesforce Sales Cloud - your complete growth platform that brings together the power of humans with agents at every step of the sales cycle. Boost productivity with automation and drive revenue with an integrated growth platform. The future of…",
      "image": "https://images.g2crowd.com/uploads/product/image/c7667c650c352acba4bfca38ee89457b/salesforce-sales-cloud.png",
      "rating": 4.4,
      "review_count": 26448,
      "category_name": "Sales Planning",
      "category_slug": "sales-planning",
      "seller_name": "Salesforce",
      "seller_slug": "salesforce",
      "seller_id": 469,
      "domain": "salesforce.com",
      "category_id": 1004265,
      "categories": [
        "Sales Planning",
        "Business Scheduling",
        "Revenue Operations & Intelligence (RO&I)"
      ],
      "category_pages": [
        {
          "category_id": 1004265,
          "name": "Sales Planning",
          "slug": "sales-planning"
        },
        {
          "category_id": 2875,
          "name": "Business Scheduling",
          "slug": "business-scheduling"
        }
      ]
    }
  ],
  "matched_category": {
    "category_id": 179,
    "name": "CRM",
    "slug": "crm",
    "url": "https://www.g2.com/categories/crm",
    "product_count": 2941,
    "review_count": 135982,
    "top_products": [
      {
        "slug": "salesforce-sales-cloud",
        "name": "Salesforce Sales Cloud",
        "rating": 4.4,
        "review_count": 27730
      },
      {
        "slug": "hubspot-sales-hub",
        "name": "HubSpot Sales Hub",
        "rating": 4.4,
        "review_count": 14465
      }
    ]
  },
  "result_counts": {
    "products": 11235,
    "categories": 12,
    "sellers": 1685,
    "solutions": 1,
    "discussions": 1097
  },
  "total": 11235,
  "has_next_page": true,
  "query": "crm",
  "type": "products",
  "page_size": 20,
  "page": 1,
  "count": 20
}
```
