# Shopify Store Search

Search a Shopify store by keyword. Returns matching products with price, stock status, vendor, type, tags and image, and optionally matching collections, store pages and suggested keywords. Filters by vendor, product type, tag, price and stock.

## Endpoint

```
GET /v1/shopify/store/search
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
| `domain` | Yes | Store domain (e.g. `allbirds.com`) |
| `query` | Yes | Search keyword |
| `vendor` | No | Text the vendor name contains (e.g. `Nike`) |
| `product_type` | No | Text the product type contains (e.g. `Shoes`) |
| `tags` | No | Comma-separated product tags; a product with any of them matches |
| `min_price` | No | Lowest price to include, in the store's currency |
| `max_price` | No | Highest price to include, in the store's currency |
| `in_stock` | No | Set to true to return only products that can be bought now |
| `types` | No | Kinds of result to return, comma-separated: product, collection, page, query (default: product) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of matching products |
| `products[].product_id` | string | Product ID |
| `products[].title` | string | Product title |
| `products[].handle` | string | Product handle, the last part of its URL path |
| `products[].vendor` | string | Vendor name |
| `products[].product_type` | string | Product type set by the store (e.g. `Shoes`) |
| `products[].tags` | array | Product tags |
| `products[].currency` | string | Store's currency code |
| `products[].images` | array | Image URLs |
| `products[].image_details` | array | Details of each image |
| `products[].image_details[].url` | string | Image URL |
| `products[].image_url` | string | Main image URL |
| `products[].url` | string | Product page URL |
| `products[].price_min` | number | Lowest price among the product's variants |
| `products[].price_max` | number | Highest price among the product's variants |
| `products[].original_price_min` | number | Lowest price before the discount among the product's variants |
| `products[].original_price_max` | number | Highest price before the discount among the product's variants |
| `products[].is_available` | boolean | Whether at least one variant can be bought now |
| `products[].is_on_sale` | boolean | Whether at least one variant is discounted |
| `collections` | array | Array of matching collections |
| `collections[].collection_id` | string | Collection ID |
| `collections[].title` | string | Collection title |
| `collections[].handle` | string | Collection handle, the last part of its URL path |
| `collections[].image_url` | string | Collection image URL |
| `collections[].url` | string | Collection page URL |
| `store_pages` | array | Array of matching store pages |
| `store_pages[].title` | string | Page title |
| `store_pages[].handle` | string | Page handle, the last part of its URL path |
| `store_pages[].url` | string | Page URL |
| `query_suggestions` | array | Search keywords the store suggests |
| `market_country` | string | Country the prices are for (e.g. `US`) |
| `query` | string | Search keyword |
| `count` | integer | Number of products returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/shopify/store/search?domain=allbirds.com&query=wool" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/shopify/store/search",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "allbirds.com", "query": "wool"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": "7211508727888",
      "title": "Men's Wool Cruiser - Natural Black (Natural White Sole)",
      "handle": "mens-wool-cruiser-natural-black-white",
      "vendor": "Allbirds",
      "product_type": "Shoes",
      "tags": [
        "01/27 RESTOCK",
        "allbirds::carbon-score => undefined",
        "allbirds::cfId => color-cf080fae5cf0ae25dabb3dc3be7850a3"
      ],
      "currency": "USD",
      "images": [
        "https://cdn.shopify.com/s/files/1/1104/4168/files/A11813_25Q3_Wool-Cruiser-Natural-Black-Natural-White-Sole_PDP_LEFT__1_7e07a1de-3e6c-4a74-b5a9-ec33c6fd3281.png?v=1756337613"
      ],
      "image_details": [
        {
          "url": "https://cdn.shopify.com/s/files/1/1104/4168/files/A11813_25Q3_Wool-Cruiser-Natural-Black-Natural-White-Sole_PDP_LEFT__1_7e07a1de-3e6c-4a74-b5a9-ec33c6fd3281.png?v=1756337613"
        }
      ],
      "image_url": "https://cdn.shopify.com/s/files/1/1104/4168/files/A11813_25Q3_Wool-Cruiser-Natural-Black-Natural-White-Sole_PDP_LEFT__1_7e07a1de-3e6c-4a74-b5a9-ec33c6fd3281.png?v=1756337613",
      "url": "https://allbirds.com/products/mens-wool-cruiser-natural-black-white?_pos=4&_psq=wool&_psid=c6f5ae2ba&_ss=e",
      "price_min": 84.0,
      "price_max": 84.0,
      "original_price_min": 105.0,
      "original_price_max": 105.0,
      "is_available": true,
      "is_on_sale": true
    }
  ],
  "collections": [],
  "store_pages": [],
  "query_suggestions": null,
  "market_country": "US",
  "query": "wool",
  "count": 10
}
```
