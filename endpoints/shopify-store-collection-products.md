# Shopify Collection Products

Get the products in a Shopify collection by URL, or by store domain and collection handle. Returns price, original price, variants, stock status, options, tags and images for each product. Filters by title, vendor, type, tag, SKU, price, stock, sale and publish date.

## Endpoint

```
GET /v1/shopify/store/collection/products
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
| `url` | Yes | Collection URL or collection handle (e.g. `all-products`) |
| `domain` | No | Store domain (e.g. `gymshark.com`), needed when `url` is a handle |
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
| `products` | array | Array of products in the collection |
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
curl "https://apidirect.io/v1/shopify/store/collection/products?domain=gymshark.com&url=all-products" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/shopify/store/collection/products",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "gymshark.com", "url": "all-products"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": "6804966211786",
      "title": "Gymshark Arrival Joggers - Grey",
      "handle": "gymshark-arrival-woven-joggers-silhouette-grey-aw22",
      "vendor": "Gymshark | Be a visionary.",
      "product_type": "Mens>Apparel>Pants>joggers",
      "tags": [
        "activity:Hybrid",
        "airport-outfits",
        "all-products"
      ],
      "description_html": "<p><strong>REDEFINING YOUR POTENTIAL</strong></p>\n<p><br>Created to encourage you to aspire more and achieve more, Arrival has everything you’ll need to reach your conditioning goals.</p>\n<p> </p>\n<p><br>• Lightweight material for minimal distractions &amp; full focus<br>• Elasticated drawcord waistband for adjustability<br>• Store your stuff with open side pockets<br>• Zipped ankle cuffs</p>\n<p><br><strong>SIZE &amp; FIT</strong><br>• Slim fit<br>• Tapered shape<br><meta charset=\"utf-8\">• 27.5\"…",
      "description": "REDEFINING YOUR POTENTIAL Created to encourage you to aspire more and achieve more, Arrival has everything you’ll need to reach your conditioning goals. • Lightweight material for minimal distractions & full focus • Elasticated drawcord waistband for adjustability • Store your stuff with open side pockets • Zipped ankle cuffs SIZE & FIT • Slim fit • Tapered shape • 27.5\" inseam based on size M • Model is 5'11\" and wears size M MATERIALS & CARE • 87% Polyester, 13% Elastane • Woven material SKU: A2A1N-GBP4",
      "options": [
        {
          "name": "Size",
          "values": [
            "Extra Small",
            "Small",
            "Medium",
            "Large",
            "Extra Large",
            "Extra Extra Large",
            "Extra Extra Extra Large"
          ]
        }
      ],
      "currency": "USD",
      "variants": [
        {
          "variant_id": "39787065311434",
          "title": "Extra Small",
          "price": 16.0,
          "sku": "A2A1N-GBP4-XS",
          "is_available": true,
          "original_price": 40.0,
          "is_on_sale": true,
          "discount_pct": 60.0,
          "options": [
            "Extra Small"
          ],
          "grams": 0.0,
          "requires_shipping": true,
          "is_taxable": true,
          "currency": "USD"
        },
        {
          "variant_id": "39787065409738",
          "title": "Small",
          "price": 16.0,
          "sku": "A2A1N-GBP4-S",
          "is_available": true,
          "original_price": 40.0,
          "is_on_sale": true,
          "discount_pct": 60.0,
          "options": [
            "Small"
          ],
          "grams": 0.0,
          "requires_shipping": true,
          "is_taxable": true,
          "currency": "USD"
        }
      ],
      "images": [
        "https://cdn.shopify.com/s/files/1/0156/6146/files/A2A1N_GBP4_1.jpg?v=1778767196",
        "https://cdn.shopify.com/s/files/1/0156/6146/files/A2A1N_GBP4_3.jpg?v=1778768176",
        "https://cdn.shopify.com/s/files/1/0156/6146/files/A2A1N_GBP4_4.jpg?v=1778764676"
      ],
      "image_details": [
        {
          "url": "https://cdn.shopify.com/s/files/1/0156/6146/files/A2A1N_GBP4_1.jpg?v=1778767196",
          "width": 1692,
          "height": 2018
        },
        {
          "url": "https://cdn.shopify.com/s/files/1/0156/6146/files/A2A1N_GBP4_3.jpg?v=1778768176",
          "width": 1692,
          "height": 2018
        }
      ],
      "image_url": "https://cdn.shopify.com/s/files/1/0156/6146/files/A2A1N_GBP4_1.jpg?v=1778767196",
      "published_at": "2025-05-05 10:00:00",
      "created_at": "2022-08-09 08:43:55",
      "updated_at": "2026-12-30 12:24:17",
      "url": "https://gymshark.com/products/gymshark-arrival-woven-joggers-silhouette-grey-aw22",
      "price_min": 16.0,
      "price_max": 16.0,
      "original_price_min": 40.0,
      "original_price_max": 40.0,
      "is_available": true,
      "variant_count": 7,
      "available_variant_count": 4,
      "is_on_sale": true,
      "max_discount_pct": 60.0,
      "is_new_arrival": null
    }
  ],
  "has_next_page": true,
  "market_country": "US",
  "pages": 1,
  "count": 250
}
```
