# Shopify Store Products

Get a Shopify store's products by domain. Returns price, original price, variants, stock status, options, tags, description and images for each product. Filters by title, vendor, product type, tag, SKU, price, stock, sale and publish date.

## Endpoint

```
GET /v1/shopify/store/products
```

**Price:** $0.004 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.004 |
| 10,001 to 50,000 | $0.003 |
| 50,001 to 250,000 | $0.002 |
| 250,001 to 1,000,000 | $0.0015 |
| Over 1,000,000 | $0.001 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `domain` | Yes | Store domain (e.g. `allbirds.com`) |
| `title` | No | Text the product title contains (e.g. `runner`) |
| `vendor` | No | Text the vendor name contains (e.g. `Nike`) |
| `product_type` | No | Text the product type contains (e.g. `Shoes`) |
| `tags` | No | Comma-separated product tags; a product with any of them matches |
| `min_price` | No | Lowest price to include, in the store's currency |
| `max_price` | No | Highest price to include, in the store's currency |
| `in_stock` | No | Set to true to return only products that can be bought now |
| `on_sale` | No | Set to true to return only products with a discounted variant |
| `sku` | No | Text a variant's SKU contains (e.g. `TR3MWHE`) |
| `new_arrivals_days` | No | Only products published within this many days (e.g. `30`) |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Filters are applied to each page of up to 250 products |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of products |
| `products[].product_id` | string | Product ID |
| `products[].title` | string | Product title |
| `products[].handle` | string | Product handle, the last part of its URL path |
| `products[].vendor` | string | Vendor name |
| `products[].product_type` | string | Product type set by the store (e.g. `Shoes`) |
| `products[].tags` | array | Product tags |
| `products[].description_html` | string | Product description as HTML |
| `products[].description` | string | Product description as plain text |
| `products[].options` | array | The choices a buyer makes, such as size or color |
| `products[].options[].name` | string | Option name (e.g. `Size`) |
| `products[].options[].values` | array | Values of the option (e.g. `Small`, `Medium`) |
| `products[].currency` | string | Store's currency code |
| `products[].variants` | array | Variants of the product |
| `products[].variants[].variant_id` | string | Variant ID |
| `products[].variants[].title` | string | Variant title (e.g. `Extra Small`) |
| `products[].variants[].price` | number | Variant price |
| `products[].variants[].sku` | string | Stock keeping unit (SKU) of the variant |
| `products[].variants[].is_available` | boolean | Whether the variant can be bought now |
| `products[].variants[].original_price` | number | Variant price before the discount |
| `products[].variants[].is_on_sale` | boolean | Whether the variant is discounted |
| `products[].variants[].discount_pct` | number | Discount against the original price, in percent |
| `products[].variants[].options` | array | The option values that make up the variant |
| `products[].variants[].grams` | number | Variant weight in grams |
| `products[].variants[].requires_shipping` | boolean | Whether the variant needs to be shipped |
| `products[].variants[].is_taxable` | boolean | Whether tax applies to the variant |
| `products[].variants[].currency` | string | Store's currency code |
| `products[].images` | array | Image URLs |
| `products[].image_details` | array | Details of each image |
| `products[].image_details[].url` | string | Image URL |
| `products[].image_details[].width` | integer | Image width in pixels |
| `products[].image_details[].height` | integer | Image height in pixels |
| `products[].image_details[].variant_ids` | array | IDs of the variants the image belongs to |
| `products[].image_url` | string | Main image URL |
| `products[].published_at` | string | Date and time published (UTC) |
| `products[].created_at` | string | Date and time created (UTC) |
| `products[].updated_at` | string | Date and time last updated (UTC) |
| `products[].url` | string | Product page URL |
| `products[].price_min` | number | Lowest price among the product's variants |
| `products[].price_max` | number | Highest price among the product's variants |
| `products[].original_price_min` | number | Lowest price before the discount among the product's variants |
| `products[].original_price_max` | number | Highest price before the discount among the product's variants |
| `products[].is_available` | boolean | Whether at least one variant can be bought now |
| `products[].variant_count` | integer | Number of variants |
| `products[].available_variant_count` | integer | Number of variants that can be bought now |
| `products[].is_on_sale` | boolean | Whether at least one variant is discounted |
| `products[].max_discount_pct` | number | Largest discount among the product's variants, in percent |
| `products[].is_new_arrival` | boolean | Whether the product was published within `new_arrivals_days` |
| `has_next_page` | boolean | Whether more results are available |
| `market_country` | string | Country the prices are for (e.g. `US`) |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/shopify/store/products?domain=allbirds.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/shopify/store/products",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "allbirds.com"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": "7215691726928",
      "title": "Men's Wool Cruiser - Soft Eucalyptus (Burnt Olive Sole)",
      "handle": "mens-wool-cruiser-soft-eucalyptus-burnt-olive-sole",
      "vendor": "Allbirds",
      "product_type": "Shoes",
      "tags": [
        "11/3/26 DROP",
        "allbirds::cfId => color-05b013256f3222bf20fe5e554ba509fb",
        "allbirds::hue => green"
      ],
      "description_html": "<p>Innovation meets individuality in the Wool Cruiser, an instant icon designed for every day. With an upper made of 100% post consumer recycled wool and polyester, each shoe is a unique expression of its material—a statement-maker as bold as whoever’s wearing it.</p>",
      "description": "Innovation meets individuality in the Wool Cruiser, an instant icon designed for every day. With an upper made of 100% post consumer recycled wool and polyester, each shoe is a unique expression of its material—a statement-maker as bold as whoever’s wearing it.",
      "options": [
        {
          "name": "Size",
          "values": [
            "8",
            "8.5",
            "9",
            "9.5",
            "10",
            "10.5",
            "11",
            "11.5",
            "12",
            "12.5",
            "13",
            "14"
          ]
        }
      ],
      "currency": "USD",
      "variants": [
        {
          "variant_id": "41315823943760",
          "title": "8",
          "price": 84.0,
          "sku": "A12857M080",
          "is_available": true,
          "original_price": 120.0,
          "is_on_sale": true,
          "discount_pct": 30.0,
          "options": [
            "8"
          ],
          "grams": 1000.0,
          "requires_shipping": true,
          "is_taxable": true,
          "currency": "USD"
        },
        {
          "variant_id": "41315823976528",
          "title": "8.5",
          "price": 84.0,
          "sku": "A12857M085",
          "is_available": true,
          "original_price": 120.0,
          "is_on_sale": true,
          "discount_pct": 30.0,
          "options": [
            "8.5"
          ],
          "grams": 1000.0,
          "requires_shipping": true,
          "is_taxable": true,
          "currency": "USD"
        }
      ],
      "images": [
        "https://cdn.shopify.com/s/files/1/1104/4168/files/A12857M085-SOFTEUCALYPTUS_SIDE_TRANSPARENT.png?v=1793753487",
        "https://cdn.shopify.com/s/files/1/1104/4168/files/A12857M085-SOFTEUCALYPTUS_HEEL_TRANSPARENT.png?v=1793753486",
        "https://cdn.shopify.com/s/files/1/1104/4168/files/A12857M085-SOFTEUCALYPTUS_TOP_TRANSPARENT.png?v=1793753487"
      ],
      "image_details": [
        {
          "url": "https://cdn.shopify.com/s/files/1/1104/4168/files/A12857M085-SOFTEUCALYPTUS_SIDE_TRANSPARENT.png?v=1793753487",
          "width": 2000,
          "height": 2000,
          "variant_ids": null
        },
        {
          "url": "https://cdn.shopify.com/s/files/1/1104/4168/files/A12857M085-SOFTEUCALYPTUS_HEEL_TRANSPARENT.png?v=1793753486",
          "width": 2000,
          "height": 2000,
          "variant_ids": null
        }
      ],
      "image_url": "https://cdn.shopify.com/s/files/1/1104/4168/files/A12857M085-SOFTEUCALYPTUS_SIDE_TRANSPARENT.png?v=1793753487",
      "published_at": "2026-12-30 06:30:54",
      "created_at": "2025-08-30 09:35:28",
      "updated_at": "2026-12-30 12:24:13",
      "url": "https://allbirds.com/products/mens-wool-cruiser-soft-eucalyptus-burnt-olive-sole",
      "price_min": 84.0,
      "price_max": 84.0,
      "original_price_min": 120.0,
      "original_price_max": 120.0,
      "is_available": true,
      "variant_count": 13,
      "available_variant_count": 9,
      "is_on_sale": true,
      "max_discount_pct": 30.0,
      "is_new_arrival": null
    }
  ],
  "has_next_page": true,
  "market_country": "US",
  "pages": 1,
  "count": 250
}
```
