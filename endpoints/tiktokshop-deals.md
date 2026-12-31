# TikTok Shop Deals

Get the discounted products on TikTok Shop's deals page in the US. Returns price, original price, discount, rating, units sold, variants, seller and the date the sale ends for each product.

## Endpoint

```
GET /v1/tiktokshop/deals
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

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of discounted products |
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
| `products[].seller_verified` | boolean | Whether the seller is verified |
| `products[].seller_logo` | string | Seller's logo URL |
| `products[].sale_ends_at` | string | Date and time the sale ends (UTC) |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tiktokshop/deals" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tiktokshop/deals",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": "1731690879829578686",
      "title": "Crocs Adult Classic Unfurgettable Vegan Suede Lined Clogs, Fuzzy Slippers",
      "url": "https://shop.tiktok.com/us/pdp/crocs-adult-classic-unfurgettable-vegan-suede-clogs-comfort-style/1731690879829578686",
      "slug": "crocs-adult-classic-unfurgettable-vegan-suede-clogs-comfort-style",
      "image_url": "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/ac02b396448b475cbe50e45855d12b3a~tplv-fhlh96nyum-crop-webp:1200:1200.webp?dr=12190&t=555f072d&ps=933b5bde&shp=8dbd94bf&shcp=a6e80448&idc=useast5&from=2378011839",
      "brand": "Crocs",
      "seller_id": "7495832567110863806",
      "seller_name": "CROCS US SHOP",
      "rating": 4.8,
      "review_count": 5022,
      "sold_count": 55795,
      "variant_count": 42,
      "labels": [
        "Free shipping",
        "Holiday Haul"
      ],
      "price": 38.24,
      "original_price": 69.99,
      "currency": "USD",
      "currency_symbol": "$",
      "discount_pct": 45.0,
      "is_on_sale": true,
      "price_prefix": "From",
      "variants": [
        {
          "sku_id": "1731740345494836158",
          "price": 47.24,
          "original_price": 69.99,
          "discount_pct": 33.0,
          "is_on_sale": true
        },
        {
          "sku_id": "1731740345495819198",
          "price": 47.24,
          "original_price": 69.99,
          "discount_pct": 33.0,
          "is_on_sale": true
        }
      ],
      "promotions": [
        {
          "promotion_id": "40",
          "type": "BIG_SALE",
          "type_code": 40,
          "text": "Holiday Haul"
        },
        {
          "promotion_id": "8",
          "type": "PRODUCT_FREE_SHIPPING",
          "type_code": 8,
          "text": "Free shipping"
        }
      ],
      "seller_verified": true,
      "seller_logo": "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/0e1e83bcdab948b9aa9e6474e87a8a80~tplv-fhlh96nyum-resize-png:300:300.png?dr=12184&t=555f072d&ps=933b5bde&shp=905da467&shcp=d9d491bf&idc=useast5&from=2422056039",
      "sale_ends_at": "2026-12-30 07:59:59"
    }
  ],
  "count": 40
}
```
