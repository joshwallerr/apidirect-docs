# Shopify Product Details

Get a Shopify product by URL, or by store domain and product handle. Returns price, original price, stock status, description, options, tags, images and variants with SKU, barcode, weight and stock quantity.

## Endpoint

```
GET /v1/shopify/store/product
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
| `product` | object | The product |
| `product.product_id` | string | Product ID |
| `product.title` | string | Product title |
| `product.handle` | string | Product handle, the last part of its URL path |
| `product.vendor` | string | Vendor name |
| `product.product_type` | string | Product type set by the store (e.g. `Shoes`) |
| `product.tags` | array | Product tags |
| `product.description_html` | string | Product description as HTML |
| `product.description` | string | Product description as plain text |
| `product.options` | array | The choices a buyer makes, such as size or color |
| `product.options[].name` | string | Option name (e.g. `Size`) |
| `product.options[].values` | array | Values of the option (e.g. `Small`, `Medium`) |
| `product.variants` | array | Variants of the product |
| `product.variants[].variant_id` | string | Variant ID |
| `product.variants[].title` | string | Variant title (e.g. `Extra Small`) |
| `product.variants[].price` | number | Variant price |
| `product.variants[].sku` | string | Stock keeping unit (SKU) of the variant |
| `product.variants[].is_available` | boolean | Whether the variant can be bought now |
| `product.variants[].original_price` | number | Variant price before the discount |
| `product.variants[].is_on_sale` | boolean | Whether the variant is discounted |
| `product.variants[].discount_pct` | number | Discount against the original price, in percent |
| `product.variants[].options` | array | The option values that make up the variant |
| `product.variants[].weight` | number | Variant weight, in the unit given by `weight_unit` |
| `product.variants[].weight_unit` | string | Unit of `weight` (e.g. `lb`, `kg`) |
| `product.variants[].grams` | number | Variant weight in grams |
| `product.variants[].requires_shipping` | boolean | Whether the variant needs to be shipped |
| `product.variants[].inventory_quantity` | integer | Stock quantity of the variant |
| `product.variants[].inventory_management` | string | System that tracks the variant's stock (e.g. `shopify`) |
| `product.variants[].inventory_policy` | string | Rule for orders placed when the variant is out of stock (e.g. `deny`) |
| `product.variants[].barcode` | string | Variant barcode |
| `product.variants[].is_taxable` | boolean | Whether tax applies to the variant |
| `product.images` | array | Image URLs |
| `product.image_details` | array | Details of each image |
| `product.image_details[].url` | string | Image URL |
| `product.image_details[].alt` | string | Alt text of the image |
| `product.image_details[].width` | integer | Image width in pixels |
| `product.image_details[].height` | integer | Image height in pixels |
| `product.image_url` | string | Main image URL |
| `product.published_at` | string | Date and time published (UTC) |
| `product.created_at` | string | Date and time created (UTC) |
| `product.updated_at` | string | Date and time last updated (UTC) |
| `product.url` | string | Product page URL |
| `product.price_min` | number | Lowest price among the product's variants |
| `product.price_max` | number | Highest price among the product's variants |
| `product.original_price_min` | number | Lowest price before the discount among the product's variants |
| `product.original_price_max` | number | Highest price before the discount among the product's variants |
| `product.is_available` | boolean | Whether at least one variant can be bought now |
| `product.variant_count` | integer | Number of variants |
| `product.available_variant_count` | integer | Number of variants that can be bought now |
| `product.is_on_sale` | boolean | Whether at least one variant is discounted |
| `product.max_discount_pct` | number | Largest discount among the product's variants, in percent |
| `market_country` | string | Country the prices are for (e.g. `US`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/shopify/store/product?domain=allbirds.com&url=mens-tree-runners-wheat-dark-beige" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/shopify/store/product",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "allbirds.com", "url": "mens-tree-runners-wheat-dark-beige"}
)
print(response.json())
```

## Example Response

```json
{
  "product": {
    "product_id": "6586109395024",
    "title": "Men's Tree Runner - Wheat (Beige Sole)",
    "handle": "mens-tree-runners-wheat-dark-beige",
    "vendor": "Allbirds",
    "product_type": "Shoes",
    "tags": [
      "01/27 RESTOCK",
      "allbirds::carbon-score => 4.52",
      "allbirds::cfId => color-mens-tree-runners-wheat-dark-beige"
    ],
    "description_html": "<p>The Allbirds Tree Runner is a breathable and lightweight sneaker made with responsibly sourced eucalyptus tree fiber that feels silky smooth and cool on your skin. These shoes are perfect for everyday casual wear, walking, and warmer weather.</p>",
    "description": "The Allbirds Tree Runner is a breathable and lightweight sneaker made with responsibly sourced eucalyptus tree fiber that feels silky smooth and cool on your skin. These shoes are perfect for everyday casual wear, walking, and warmer weather.",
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
    "variants": [
      {
        "variant_id": "39480897110096",
        "title": "8",
        "price": 100.0,
        "sku": "TR3MWHE080",
        "is_available": false,
        "original_price": null,
        "is_on_sale": false,
        "discount_pct": 0.0,
        "options": [
          "8"
        ],
        "weight": 1.896,
        "weight_unit": "lb",
        "grams": 860.0,
        "requires_shipping": true,
        "inventory_quantity": 0,
        "inventory_management": "shopify",
        "inventory_policy": "deny",
        "barcode": "843416189873",
        "is_taxable": true
      },
      {
        "variant_id": "39480897208400",
        "title": "11",
        "price": 100.0,
        "sku": "TR3MWHE110",
        "is_available": false,
        "original_price": null,
        "is_on_sale": false,
        "discount_pct": 0.0,
        "options": [
          "11"
        ],
        "weight": 2.176,
        "weight_unit": "lb",
        "grams": 987.0,
        "requires_shipping": true,
        "inventory_quantity": 87,
        "inventory_management": "shopify",
        "inventory_policy": "deny",
        "barcode": "843416189903",
        "is_taxable": true
      }
    ],
    "images": [
      "https://cdn.shopify.com/s/files/1/1104/4168/files/TR2MWHE_SHOE_LEFT_GLOBAL_MENS_TREE_RUNNER_WHEAT_DARK_BEIGE.png?v=1751166706",
      "https://cdn.shopify.com/s/files/1/1104/4168/files/TR2MWHE_SHOE_BACK_GLOBAL_MENS_TREE_RUNNER_WHEAT_DARK_BEIGE.png?v=1751166706",
      "https://cdn.shopify.com/s/files/1/1104/4168/files/TR2MWHE_SHOE_TOP_GLOBAL_MENS_TREE_RUNNER_WHEAT_DARK_BEIGE.png?v=1751166706"
    ],
    "image_details": [
      {
        "url": "https://cdn.shopify.com/s/files/1/1104/4168/files/TR2MWHE_SHOE_LEFT_GLOBAL_MENS_TREE_RUNNER_WHEAT_DARK_BEIGE.png?v=1751166706",
        "alt": null,
        "width": 1600,
        "height": 1600
      },
      {
        "url": "https://cdn.shopify.com/s/files/1/1104/4168/files/TR2MWHE_SHOE_BACK_GLOBAL_MENS_TREE_RUNNER_WHEAT_DARK_BEIGE.png?v=1751166706",
        "alt": null,
        "width": 1600,
        "height": 1600
      }
    ],
    "image_url": "https://cdn.shopify.com/s/files/1/1104/4168/files/TR2MWHE_SHOE_LEFT_GLOBAL_MENS_TREE_RUNNER_WHEAT_DARK_BEIGE.png?v=1751166706",
    "published_at": "2026-12-23 15:00:37",
    "created_at": "2021-07-20 00:32:27",
    "updated_at": "2026-12-30 12:24:14",
    "url": "https://allbirds.com/products/mens-tree-runners-wheat-dark-beige",
    "price_min": 100.0,
    "price_max": 100.0,
    "original_price_min": null,
    "original_price_max": null,
    "is_available": false,
    "variant_count": 7,
    "available_variant_count": 0,
    "is_on_sale": false,
    "max_discount_pct": 0.0
  },
  "market_country": "US"
}
```
