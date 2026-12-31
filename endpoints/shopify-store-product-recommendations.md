# Shopify Product Recommendations

Get the products a Shopify store recommends for a given product, by product URL or by store domain and product handle. Returns price, original price, stock status, variants, options, tags and images for each one.

## Endpoint

```
GET /v1/shopify/store/product/recommendations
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
| `url` | Yes | Product URL or product handle (e.g. `mens-tree-runners-wheat-dark-beige`) |
| `domain` | No | Store domain (e.g. `allbirds.com`), needed when `url` is a handle |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of recommended products |
| `products[].product_id` | string | Product ID |
| `products[].title` | string | Product title |
| `products[].handle` | string | Product handle, the last part of its URL path |
| `products[].vendor` | string | Vendor name |
| `products[].product_type` | string | Product type set by the store (e.g. `Shoes`) |
| `products[].tags` | array | Product tags |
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
| `products[].variants[].inventory_quantity` | integer | Stock quantity of the variant |
| `products[].variants[].inventory_management` | string | System that tracks the variant's stock (e.g. `shopify`) |
| `products[].variants[].inventory_policy` | string | Rule for orders placed when the variant is out of stock (e.g. `deny`) |
| `products[].variants[].barcode` | string | Variant barcode |
| `products[].variants[].is_taxable` | boolean | Whether tax applies to the variant |
| `products[].variants[].currency` | string | Store's currency code |
| `products[].images` | array | Image URLs |
| `products[].image_details` | array | Details of each image |
| `products[].image_details[].url` | string | Image URL |
| `products[].image_url` | string | Main image URL |
| `products[].published_at` | string | Date and time published (UTC) |
| `products[].created_at` | string | Date and time created (UTC) |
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
| `market_country` | string | Country the prices are for (e.g. `US`) |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/shopify/store/product/recommendations?domain=allbirds.com&url=mens-tree-runners-wheat-dark-beige" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/shopify/store/product/recommendations",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "allbirds.com", "url": "mens-tree-runners-wheat-dark-beige"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": "7289263751248",
      "title": "Men's Allbirds Flip Flop - Mid Yellow",
      "handle": "mens-allbirds-flip-flop-mid-yellow",
      "vendor": "Allbirds",
      "product_type": "Shoes",
      "tags": [
        "01/27 RESTOCK",
        "allbirds::carbon-score => undefined",
        "allbirds::cfId => color-7067c5c2a1b688839ff7d69b5fd52165"
      ],
      "description": "Sun on your feet. Comfort underneath. Light, easy, and made for warm weather, these flip flops bring everyday comfort to sunny days, beach walks, and everything in between. Just slip them on and go.",
      "options": [
        {
          "name": "Size",
          "values": [
            "8",
            "9",
            "10",
            "11",
            "12",
            "13",
            "14"
          ]
        }
      ],
      "currency": "USD",
      "variants": [
        {
          "variant_id": "41981670293584",
          "title": "8",
          "price": 30.0,
          "sku": "A12602M080",
          "is_available": true,
          "original_price": 50.0,
          "is_on_sale": true,
          "discount_pct": 40.0,
          "options": [
            "8"
          ],
          "grams": 584.0,
          "requires_shipping": true,
          "inventory_quantity": 32,
          "inventory_management": "shopify",
          "inventory_policy": "deny",
          "barcode": "196942304228",
          "is_taxable": true,
          "currency": "USD"
        },
        {
          "variant_id": "41981670326352",
          "title": "9",
          "price": 30.0,
          "sku": "A12602M090",
          "is_available": true,
          "original_price": 50.0,
          "is_on_sale": true,
          "discount_pct": 40.0,
          "options": [
            "9"
          ],
          "grams": 590.0,
          "requires_shipping": true,
          "inventory_quantity": 166,
          "inventory_management": "shopify",
          "inventory_policy": "deny",
          "barcode": "196942304358",
          "is_taxable": true,
          "currency": "USD"
        }
      ],
      "images": [
        "https://cdn.shopify.com/s/files/1/1104/4168/files/A12597_26Q1_Allbirds-Flip-Flop-Mid-Yellow_PDP_LEFT.png?v=1769462015",
        "https://cdn.shopify.com/s/files/1/1104/4168/files/A12597_26Q1_Allbirds-Flip-Flop-Mid-Yellow_PDP_BACK.png?v=1769462015",
        "https://cdn.shopify.com/s/files/1/1104/4168/files/A12597_26Q1_Allbirds-Flip-Flop-Mid-Yellow_PDP_TD.png?v=1769462018"
      ],
      "image_details": [
        {
          "url": "https://cdn.shopify.com/s/files/1/1104/4168/files/A12597_26Q1_Allbirds-Flip-Flop-Mid-Yellow_PDP_LEFT.png?v=1769462015"
        },
        {
          "url": "https://cdn.shopify.com/s/files/1/1104/4168/files/A12597_26Q1_Allbirds-Flip-Flop-Mid-Yellow_PDP_BACK.png?v=1769462015"
        }
      ],
      "image_url": "https://cdn.shopify.com/s/files/1/1104/4168/files/A12597_26Q1_Allbirds-Flip-Flop-Mid-Yellow_PDP_LEFT.png?v=1769462015",
      "published_at": "2026-09-25 22:22:15",
      "created_at": "2026-01-26 20:34:51",
      "url": "https://allbirds.com/products/mens-allbirds-flip-flop-mid-yellow?pr_prod_strat=jac&pr_rec_id=f1da18347&pr_rec_pid=7289263751248&pr_ref_pid=6586109395024&pr_request_id=b4fc1e6b-0d83-4369-8132-f21568a2b28e-1798633455&pr_seq=uniform",
      "price_min": 30.0,
      "price_max": 30.0,
      "original_price_min": 50.0,
      "original_price_max": 50.0,
      "is_available": true,
      "variant_count": 7,
      "available_variant_count": 7,
      "is_on_sale": true,
      "max_discount_pct": 40.0
    }
  ],
  "market_country": "US",
  "count": 10
}
```
