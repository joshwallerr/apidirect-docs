# TikTok Shop Category Products

Get the products in a TikTok Shop category by category ID, in any of ten markets. Returns price, original price, discount, rating, units sold, variants, promotions and seller for each product.

## Endpoint

```
GET /v1/tiktokshop/category/products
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
| `category_id` | Yes | Category ID (e.g. `601615`) |
| `country` | No | TikTok Shop market, as a two-letter country code: us (default), gb, my, sg, th, ph, vn, id, jp, mx |
| `pages` | No | Number of pages to fetch, 1-5 (default: 1). Each page returns up to 25 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of products in the category |
| `products[].product_id` | string | TikTok Shop product ID |
| `products[].title` | string | Product title |
| `products[].url` | string | Product page URL |
| `products[].slug` | string | Slug used in the page URL |
| `products[].image_url` | string | Main image URL |
| `products[].brand` | string | Brand name |
| `products[].seller_id` | string | TikTok Shop seller ID |
| `products[].seller_name` | string | Name of the seller |
| `products[].rating` | number | Average rating out of 5 |
| `products[].review_count` | integer | Number of reviews |
| `products[].sold_count` | integer | Number of units sold |
| `products[].variant_count` | integer | Number of variants |
| `products[].labels` | array | Labels displayed on the product (e.g. `Free shipping`, `Flash sale`) |
| `products[].price` | number | Current price |
| `products[].original_price` | number | Price before the discount |
| `products[].currency` | string | Currency code of the prices |
| `products[].currency_symbol` | string | Currency symbol of the prices |
| `products[].discount_pct` | number | Percent off the original price |
| `products[].is_on_sale` | boolean | Whether the price is discounted |
| `products[].price_prefix` | string | Word displayed before the price (e.g. `From`) |
| `products[].variants` | array | Variants of the product, each with its own price |
| `products[].variants[].sku_id` | string | SKU ID of the variant |
| `products[].variants[].price` | number | Current price of the variant |
| `products[].variants[].original_price` | number | Price before the discount |
| `products[].variants[].discount_pct` | number | Percent off the original price |
| `products[].variants[].is_on_sale` | boolean | Whether the price is discounted |
| `products[].promotions` | array | Promotions that apply to the product |
| `products[].promotions[].promotion_id` | string | Promotion ID |
| `products[].promotions[].type` | string | Promotion type (e.g. `FLASH_SALE`, `BIG_SALE`, `PRODUCT_FREE_SHIPPING`) |
| `products[].promotions[].type_code` | integer | Numeric code of the promotion type (e.g. `4` for `FLASH_SALE`) |
| `products[].promotions[].text` | string | Promotion name as displayed (e.g. `Holiday Haul`) |
| `products[].promotions[].starts_at` | string | Date and time the promotion starts (UTC) |
| `products[].promotions[].ends_at` | string | Date and time the promotion ends (UTC) |
| `products[].promotions[].discount_pct` | number | Percent off given by the promotion |
| `products[].seller_verified` | boolean | Whether the seller is verified |
| `products[].seller_logo` | string | Seller's logo URL |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tiktokshop/category/products?category_id=601615" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tiktokshop/category/products",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"category_id": "601615"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": "1732418997737853515",
      "title": "2X STRONG FACE CREAM 2oz - for Brightening & Hydration I Dark Spot Care 2pcs",
      "url": "https://shop.tiktok.com/us/pdp/xtra-strong-face-cream-2oz-brighten-hydrate-dark-spot-care/1732418997737853515",
      "slug": "xtra-strong-face-cream-2oz-brighten-hydrate-dark-spot-care",
      "image_url": "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/ff8ba81592874fdb9f0c1bca7125493a~tplv-fhlh96nyum-crop-webp:1200:1200.webp?dr=12190&t=555f072d&ps=933b5bde&shp=8dbd94bf&shcp=d741f1be&idc=useast5&from=2378011839",
      "brand": null,
      "seller_id": "7495587798932621899",
      "seller_name": "WABOTE-PIBLAN",
      "rating": 4.7,
      "review_count": 28,
      "sold_count": 199,
      "variant_count": 4,
      "labels": [
        "Free shipping"
      ],
      "price": 39,
      "original_price": 45,
      "currency": "USD",
      "currency_symbol": "$",
      "discount_pct": 13.0,
      "is_on_sale": true,
      "price_prefix": null,
      "variants": [
        {
          "sku_id": "1732419001906205259",
          "price": 39,
          "original_price": 45,
          "discount_pct": 13.0,
          "is_on_sale": true
        },
        {
          "sku_id": "1732419001906270795",
          "price": 39,
          "original_price": 45,
          "discount_pct": 13.0,
          "is_on_sale": true
        }
      ],
      "promotions": [
        {
          "promotion_id": "8",
          "type": "PRODUCT_FREE_SHIPPING",
          "type_code": 8,
          "text": "Free shipping",
          "starts_at": null,
          "ends_at": null,
          "discount_pct": null
        }
      ],
      "seller_verified": false,
      "seller_logo": "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/1900ffb2154046e1b1e36543d1a05612~tplv-fhlh96nyum-resize-png:300:300.png?dr=12184&t=555f072d&ps=933b5bde&shp=905da467&shcp=d9d491bf&idc=useast5&from=2422056039"
    }
  ],
  "has_next_page": false,
  "pages": 1,
  "count": 19
}
```
