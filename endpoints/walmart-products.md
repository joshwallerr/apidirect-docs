# Walmart Product Search

Search Walmart products by keyword. Returns price, original price, rating, review count, seller, availability, fulfillment and image for each product, plus related searches. Supports sort order, price range, Walmart facets and the US, Mexico and Canada sites.

## Endpoint

```
GET /v1/walmart/products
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
| `query` | Yes | Search keyword |
| `page` | No | Page number, 1-10 (default: 1). Each page returns up to 60 results |
| `sort_by` | No | Sort order: relevance (default), lowest_price, highest_price, best_sellers, highest_rated, newest |
| `min_price` | No | Lowest price to include |
| `max_price` | No | Highest price to include |
| `facet` | No | A Walmart search facet as `name:value` (e.g. `brand:Keurig`) |
| `country` | No | Walmart site: us (default), mx, ca |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of matching products |
| `products[].item_id` | string | Walmart item ID |
| `products[].title` | string | Product title |
| `products[].brand` | string | Brand name |
| `products[].url` | string | Product page URL |
| `products[].price` | number | Current price |
| `products[].original_price` | number | Price before the discount |
| `products[].savings_amount` | number | Amount saved against the original price |
| `products[].currency` | string | Currency code of the prices |
| `products[].rating` | number | Average rating out of 5 |
| `products[].review_count` | integer | Number of ratings |
| `products[].availability` | string | Stock status (e.g. `IN_STOCK`, `OUT_OF_STOCK`) |
| `products[].seller_name` | string | Name of the seller |
| `products[].category` | string | Top-level category |
| `products[].image_url` | string | Main image URL |
| `products[].is_sponsored` | boolean | Whether the result is a sponsored placement |
| `products[].is_available` | boolean | Whether the product can be bought now |
| `products[].seller_id` | string | Seller ID |
| `products[].price_min` | number | Lowest price among the product's variants |
| `products[].price_max` | number | Highest price among the product's variants |
| `products[].badge` | string | Badge shown on the result (e.g. `Rollback`) |
| `products[].fulfillment` | object | How the product reaches the buyer |
| `products[].fulfillment.methods` | array | Fulfillment methods offered (e.g. `DELIVERY`, `PICKUP`) |
| `products[].fulfillment.earliest_date` | string | Earliest date and time the product arrives (UTC) |
| `products[].variant_count` | integer | Number of variants |
| `products[].category_path` | array | Category names from the top level down |
| `products[].class_type` | string | Listing class (e.g. `REGULAR`, `VARIANT`) |
| `related_searches` | array | Searches related to the keyword |
| `related_searches[].query` | string | Related search keyword |
| `related_searches[].url` | string | URL of the related search |
| `total` | integer | Total number of matching products |
| `query` | string | Search keyword |
| `sort_by` | string | Sort order used |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/walmart/products?query=coffee%20maker" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/walmart/products",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "coffee maker"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "item_id": "1235377680",
      "title": "Toddy Essential Brewer Cold Brew Coffee Maker",
      "brand": null,
      "url": "https://www.walmart.com/ip/Toddy-Essential-Brewer-Cold-Brew-Coffee-Maker/1235377680?classType=VARIANT&athbdg=L1300",
      "price": 29.88,
      "original_price": 34.97,
      "savings_amount": 5.09,
      "currency": "USD",
      "rating": 4.6,
      "review_count": 221,
      "availability": "IN_STOCK",
      "seller_name": "Walmart.com",
      "category": "Home",
      "image_url": "https://i5.walmartimages.com/seo/Toddy-Essential-Brewer-Cold-Brew-Coffee-Maker_4255a42c-bb55-4464-baff-5aadc5c98086.0f7bd010658ec341b97557e80c59d202.jpeg?odnHeight=180&odnWidth=180&odnBg=FFFFFF",
      "is_sponsored": true,
      "is_available": true,
      "seller_id": "F55CDC31AB754BB68FE0B39041159D63",
      "price_min": 29.88,
      "price_max": 119.52,
      "badge": "Rollback",
      "fulfillment": {
        "methods": [
          "DELIVERY"
        ],
        "earliest_date": "2026-12-31 22:59:00"
      },
      "variant_count": null,
      "category_path": [
        "Home",
        "Appliances",
        "Kitchen Appliances",
        "Coffee Shop",
        "Coffee Makers"
      ],
      "class_type": "VARIANT"
    }
  ],
  "related_searches": [
    {
      "query": "coffee filters",
      "url": "https://www.walmart.com/search?q=coffee%20filters&searchMethod=relatedSearch"
    },
    {
      "query": "coffee",
      "url": "https://www.walmart.com/search?q=coffee&searchMethod=relatedSearch"
    }
  ],
  "total": 5343,
  "query": "coffee maker",
  "sort_by": "relevance",
  "page": 1,
  "count": 49
}
```
