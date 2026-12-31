# TikTok Shop Best Sellers

Get TikTok Shop's best-selling products in the US, in rank order. Returns price, original price, discount, rating, units sold, variants, promotions and seller for each product.

## Endpoint

```
GET /v1/tiktokshop/best-sellers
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
| `products` | array | Array of best-selling products, in rank order |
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
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tiktokshop/best-sellers" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tiktokshop/best-sellers",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": "1731236289885213002",
      "title": "【New Year's Gift】SEESE 6-in-1 Cordless Pressure Washer Gun, 1000 PSI Portable Electric Power Washer with 1 Rechargeable 21V Battery, Foam Sprayer, Winter Road Salt Removal, Car & Bathroom Cleaning, Fences, Driveways, Patios & Home Cleaning, White Elephant",
      "url": "https://shop.tiktok.com/us/pdp/cordless-pressure-washer-by-shintyool-portable-bottle-charger-base-perfect-for-car-home-cleaning-gar/1731236289885213002",
      "slug": "cordless-pressure-washer-by-shintyool-portable-bottle-charger-base-perfect-for-car-home-cleaning-gar",
      "image_url": "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/40df5ced27dd49019e8467ebe1787b56~tplv-fhlh96nyum-crop-webp:1382:1346.webp?dr=12190&t=555f072d&ps=933b5bde&shp=8dbd94bf&shcp=a6e80448&idc=useast5&from=2378011839",
      "brand": "SEESE",
      "seller_id": "7495813187623356746",
      "seller_name": "SEESE Store",
      "rating": 4.2,
      "review_count": 45003,
      "sold_count": 651721,
      "variant_count": 3,
      "labels": [
        "Flash sale",
        "Free shipping",
        "Holiday Haul"
      ],
      "price": 37.88,
      "original_price": 59,
      "currency": "USD",
      "currency_symbol": "$",
      "discount_pct": 36.0,
      "is_on_sale": true,
      "price_prefix": "From",
      "variants": [
        {
          "sku_id": "1731985915991724362",
          "price": 45.53,
          "original_price": 99,
          "discount_pct": 54.0,
          "is_on_sale": true
        },
        {
          "sku_id": "1731985915991658826",
          "price": 42.67,
          "original_price": 79,
          "discount_pct": 46.0,
          "is_on_sale": true
        }
      ],
      "promotions": [
        {
          "promotion_id": "7711338133765457678",
          "type": "FLASH_SALE",
          "type_code": 4,
          "text": "Flash sale",
          "starts_at": null,
          "ends_at": null,
          "discount_pct": 35.8
        },
        {
          "promotion_id": "40",
          "type": "BIG_SALE",
          "type_code": 40,
          "text": "Holiday Haul",
          "starts_at": null,
          "ends_at": null,
          "discount_pct": null
        }
      ],
      "seller_verified": true,
      "seller_logo": "https://p19-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/2b19c26ab3334635be3164884a579a6f~tplv-fhlh96nyum-resize-png:300:300.png?dr=12184&t=555f072d&ps=933b5bde&shp=905da467&shcp=d9d491bf&idc=useast5&from=2422056039"
    }
  ],
  "count": 19
}
```
