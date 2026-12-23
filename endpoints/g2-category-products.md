# G2 Category Products

Get the products in a G2 category in ranking order, by slug or URL. Returns each product's rating, review count, seller, AI summary and top pros and cons. Sort by G2 score, popularity or satisfaction and filter by segment, rating, pricing, solution type, language or feature.

## Endpoint

```
GET /v1/g2/category/products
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
| `category` | Yes | Category slug (e.g. `crm`) or G2 category URL |
| `page` | No | Page number (default: 1). Each page returns up to 15 results |
| `sort_by` | No | Order of the products: g2_score (default), popularity, satisfaction |
| `segment` | No | Segment of the category ranking: all (default), small_business, mid_market, enterprise, free |
| `min_rating` | No | Minimum average star rating: 2, 3, 4, 5 |
| `pricing` | No | Pricing filters, comma-separated: pricing_available, deals |
| `solution_type` | No | Solution type: all_in_one, best_of_breed |
| `language` | No | Language names from `filters.languages[].name`, comma-separated |
| `feature_id` | No | Feature IDs from `filters.features[].id`, comma-separated |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `category` | object | The category |
| `category.category_id` | integer | G2 category ID |
| `category.slug` | string | Category slug |
| `category.name` | string | Category name as displayed (e.g. `Best CRM Software`) |
| `category.url` | string | Category page URL |
| `category.description` | string | Category description |
| `category.title` | string | Category page title |
| `slug` | string | Category slug |
| `products` | array | Array of products in the category, in ranking order |
| `products[].position` | integer | Position in the list |
| `products[].product_id` | integer | G2 product ID |
| `products[].product_uuid` | string | Product UUID |
| `products[].slug` | string | Product slug |
| `products[].name` | string | Product name |
| `products[].url` | string | Product page URL |
| `products[].product_type` | string | Listing type (e.g. `Software`) |
| `products[].image` | string | Product image URL |
| `products[].logo` | string | Logo URL |
| `products[].rating` | number | Average star rating, out of 5 |
| `products[].review_count` | integer | Number of reviews |
| `products[].ai_summary` | string | AI summary of what reviewers say about the product |
| `products[].themes` | array | Pros and cons themes from reviews |
| `products[].themes[].name` | string | Theme name |
| `products[].themes[].type` | string | `pro` or `con` |
| `products[].themes[].mention_count` | integer | Number of mentions in reviews |
| `products[].seller_name` | string | Seller name |
| `products[].seller_slug` | string | Seller slug |
| `products[].seller_id` | integer | G2 seller ID |
| `filters` | object | Filter options for the category |
| `filters.languages` | array | Language options |
| `filters.languages[].id` | integer | Language ID |
| `filters.languages[].name` | string | Language name, for the `language` parameter |
| `filters.features` | array | Feature options |
| `filters.features[].id` | string | Feature ID, for the `feature_id` parameter |
| `filters.features[].name` | string | Feature name |
| `total` | integer | Total number of matching results |
| `total_pages` | integer | Total number of pages available |
| `has_next_page` | boolean | Whether more results are available |
| `sponsored_tiles_dropped` | integer | Number of sponsored listings left out of the page |
| `page_size` | integer | Number of results per page |
| `segment` | string | Market segment used |
| `sort_by` | string | Sort order used |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/g2/category/products?category=crm" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/g2/category/products",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"category": "crm"}
)
print(response.json())
```

## Example Response

```json
{
  "category": {
    "category_id": 179,
    "slug": "crm",
    "name": "Best CRM Software",
    "url": "https://www.g2.com/categories/crm",
    "description": "Customer relationship management (CRM) software is a digital tool designed for businesses to efficiently organize, monitor, and maintain data about their existing and prospective customers. The best CRM software centralizes data from various lead generation, traffic, campaign, and acquisition sources and creates records and profiles.",
    "title": "Best CRM Software"
  },
  "slug": "crm",
  "products": [
    {
      "position": 1,
      "product_id": 506,
      "product_uuid": "16e299ae-0256-44e3-8989-7647815550d4",
      "slug": "salesforce-sales-cloud",
      "name": "Salesforce Sales Cloud",
      "url": "https://www.g2.com/products/salesforce-sales-cloud/reviews",
      "product_type": "Software",
      "image": "https://images.g2crowd.com/uploads/product/image/large_detail/large_detail_c7667c650c352acba4bfca38ee89457b/salesforce-sales-cloud.png",
      "logo": "https://images.g2crowd.com/uploads/product/hd_favicon/826ce87155a61f72d3dfd92c5283eed8/salesforce-sales-cloud.svg",
      "rating": 4.4,
      "review_count": 27730,
      "ai_summary": "Users most consistently praise Salesforce Sales Cloud for keeping customer details, sales activities, and opportunities together in one place. They value its centralized customer data, sales tracking and reporting, and automation because these help teams stay organized and monitor progress. A frequent drawback is that the interface, setup, and customization can feel complex, especially for new users.",
      "themes": [
        {
          "name": "Easy To Use",
          "type": "pro",
          "mention_count": 903
        },
        {
          "name": "High Costs",
          "type": "con",
          "mention_count": 584
        }
      ],
      "seller_name": "Salesforce",
      "seller_slug": "salesforce",
      "seller_id": 469
    }
  ],
  "filters": {
    "languages": [
      {
        "id": 19,
        "name": "English"
      },
      {
        "id": 78,
        "name": "Spanish"
      }
    ],
    "features": [
      {
        "id": "68",
        "name": "Document & Content Mgmt."
      },
      {
        "id": "49",
        "name": "Campaign Management"
      }
    ]
  },
  "total": 2929,
  "total_pages": 196,
  "has_next_page": true,
  "sponsored_tiles_dropped": 2,
  "page_size": 15,
  "segment": "all",
  "sort_by": "g2_score",
  "page": 1,
  "count": 15
}
```
