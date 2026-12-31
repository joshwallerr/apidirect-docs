# Similarweb Amazon Top Brands

Get Similarweb's market data for Amazon in one country, for all categories or one. Returns estimated revenue, first-party and third-party share, organic and paid search share, the brands gaining most revenue share, the most viewed products and the best-selling subcategories.

## Endpoint

```
GET /v1/similarweb/amazon/top-brands
```

**Price:** $0.0075 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.0075 |
| 10,001 to 50,000 | $0.0065 |
| 50,001 to 250,000 | $0.0055 |
| 250,001 to 1,000,000 | $0.0045 |
| Over 1,000,000 | $0.003 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `country` | No | Country of the Amazon marketplace: us (default), ca, gb, de, fr, it |
| `category` | No | Category ID from Amazon Categories (e.g. `165796011`), all categories when empty |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `month` | string | Month the data covers (YYYY-MM) |
| `currency` | string | Currency symbol of the amounts (e.g. `£`) |
| `category` | object | The Amazon category the data covers |
| `category.category_id` | string | Amazon category ID |
| `category.name` | string | Category name |
| `revenue` | object | Revenue in the category |
| `revenue.revenue` | integer | Estimated revenue in the month |
| `revenue.revenue_change` | number | Change in revenue, as a fraction (`0.05` is 5% more) |
| `revenue.first_party_share` | number | Share of revenue from products sold by Amazon, as a fraction |
| `revenue.third_party_share` | number | Share of revenue from third-party sellers, as a fraction |
| `revenue.first_party_share_change` | number | Relative change in the first-party share, as a fraction |
| `revenue.third_party_share_change` | number | Relative change in the third-party share, as a fraction |
| `search` | object | Organic and paid split of Amazon search |
| `search.organic_share` | number | Share of search traffic that is organic, as a fraction |
| `search.paid_share` | number | Share of search traffic that is paid, as a fraction |
| `top_brands` | array | Array of brands, largest gain in revenue share at the top |
| `top_brands[].brand` | string | Brand name |
| `top_brands[].revenue_share` | number | The brand's share of revenue in the category, as a fraction |
| `top_brands[].revenue_share_change_pp` | number | Change in the brand's revenue share (`0.01` is one percentage point) |
| `top_brands[].product_views` | integer | Views of the brand's products |
| `top_brands[].product_views_change_pp` | number | Change in the brand's product views (`0.01` is one percentage point) |
| `top_brands[].conversion_rate` | number | Conversion rate of the brand's products, as a fraction |
| `top_brands[].conversion_rate_change_yoy` | number | Year-over-year change in the conversion rate, as a fraction |
| `top_brands[].average_selling_price` | number | Average selling price, in `currency` |
| `top_brands[].average_selling_price_change_yoy` | number | Year-over-year change in the average selling price, as a fraction |
| `top_products` | array | Products with the most views |
| `top_products[].title` | string | Product title |
| `top_products[].brand` | string | Brand name |
| `top_products[].category_path` | array | Category names from the top level down |
| `top_products[].product_views` | integer | Views of the product |
| `top_products[].product_views_change_yoy` | number | Year-over-year change in product views, as a fraction |
| `top_products[].image_url` | string | Product image URL |
| `top_subcategories` | array | Subcategories with the most units sold |
| `top_subcategories[].category_id` | string | Amazon category ID |
| `top_subcategories[].name` | string | Category name |
| `top_subcategories[].units_sold` | integer | Estimated units sold in the month |
| `top_subcategories[].level` | integer | Depth in the Amazon category tree; 1 is the top level |
| `top_subcategories[].subcategories` | array | Subcategories one level down with the most units sold |
| `top_subcategories[].subcategories[].category_id` | string | Amazon category ID |
| `top_subcategories[].subcategories[].name` | string | Category name |
| `top_subcategories[].subcategories[].units_sold` | integer | Estimated units sold in the month |
| `top_subcategories[].subcategories[].level` | integer | Depth in the Amazon category tree; 1 is the top level |
| `top_subcategories[].subcategories[].subcategories` | array | Subcategories one level down with the most units sold |
| `top_subcategories[].subcategories[].subcategories[].category_id` | string | Amazon category ID |
| `top_subcategories[].subcategories[].subcategories[].name` | string | Category name |
| `top_subcategories[].subcategories[].subcategories[].units_sold` | integer | Estimated units sold in the month |
| `top_subcategories[].subcategories[].subcategories[].level` | integer | Depth in the Amazon category tree; 1 is the top level |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/amazon/top-brands?country=us&category=165796011" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/amazon/top-brands",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"country": "us", "category": "165796011"}
)
print(response.json())
```

## Example Response

```json
{
  "month": "2026-12",
  "currency": "$",
  "category": {
    "category_id": "165796011",
    "name": "Baby Products"
  },
  "revenue": {
    "revenue": 828062512,
    "revenue_change": -0.016638,
    "first_party_share": 0.4456,
    "third_party_share": 0.5544,
    "first_party_share_change": -0.048067,
    "third_party_share_change": 0.042301
  },
  "search": {
    "organic_share": 0.705561,
    "paid_share": 0.29444
  },
  "top_brands": [
    {
      "brand": "Pampers",
      "revenue_share": 0.046539,
      "revenue_share_change_pp": 0.009438,
      "product_views": 4635927,
      "product_views_change_pp": -0.013473,
      "conversion_rate": 0.255421,
      "conversion_rate_change_yoy": 0.286973,
      "average_selling_price": 32.545444,
      "average_selling_price_change_yoy": -0.028451
    },
    {
      "brand": "Momcozy",
      "revenue_share": 0.045125,
      "revenue_share_change_pp": 0.003807,
      "product_views": null,
      "product_views_change_pp": null,
      "conversion_rate": null,
      "conversion_rate_change_yoy": null,
      "average_selling_price": null,
      "average_selling_price_change_yoy": null
    }
  ],
  "top_products": [
    {
      "title": "Huggies Simply Clean Baby Wipes  Unscented  11 Packs  704 Wipes",
      "brand": "HUGGIES",
      "category_path": [
        "Baby Products",
        "Diapering",
        "Wipes & Holders",
        "Wipes & Refills"
      ],
      "product_views": 453463,
      "product_views_change_yoy": 0.022988,
      "image_url": "https://m.media-amazon.com/images/I/818sJzgxnSL.jpg"
    },
    {
      "title": "Momcozy Official Detergent Tablets for Momcozy Bottle Washers  120 Tablets",
      "brand": "Momcozy",
      "category_path": [
        "Baby Products",
        "Feeding",
        "Bottle-Feeding",
        "Sterilizers"
      ],
      "product_views": 400789,
      "product_views_change_yoy": 0.131565,
      "image_url": "https://m.media-amazon.com/images/I/41frFYqIDHL.jpg"
    }
  ],
  "top_subcategories": [
    {
      "category_id": "166777011",
      "name": "Feeding",
      "units_sold": 7434155,
      "level": 2,
      "subcategories": [
        {
          "category_id": "166779011",
          "name": "Bottle-Feeding",
          "units_sold": 1968873,
          "level": 3,
          "subcategories": [
            {
              "category_id": "166781011",
              "name": "Bottles",
              "units_sold": 584561,
              "level": 4
            },
            {
              "category_id": "23720453011",
              "name": "Bottle Cleaning",
              "units_sold": 382661,
              "level": 4
            }
          ]
        },
        {
          "category_id": "166799011",
          "name": "Solid Feeding",
          "units_sold": 1598881,
          "level": 3,
          "subcategories": [
            {
              "category_id": "166801011",
              "name": "Cups",
              "units_sold": 886788,
              "level": 4
            },
            {
              "category_id": "166803011",
              "name": "Utensils",
              "units_sold": 392734,
              "level": 4
            }
          ]
        }
      ]
    }
  ]
}
```
