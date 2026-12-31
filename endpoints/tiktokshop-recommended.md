# TikTok Shop Recommended Products

Get the products TikTok Shop recommends to shoppers in the US. Returns price, original price, discount, rating, units sold, variants, promotions and seller for each product.

## Endpoint

```
GET /v1/tiktokshop/recommended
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

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of recommended products |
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
curl "https://apidirect.io/v1/tiktokshop/recommended" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tiktokshop/recommended",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": "1730092103689998966",
      "title": "BEDELITE 300 GSM Fuzzy Fleece Home Textile Blanket - 50x60 in, 3D Stripe Tactile Texture, Fluffy Non-Bulky, Soft for Sofa/Couch/Bed, House Decor, Relaxing Gifts for Women, All-Season Back-to-School Item,friendsgiving hosting ideas",
      "url": "https://shop.tiktok.com/us/pdp/fleece-throw-blanket-by-bedelite-300gsm-soft-pink-microfiber-with-stripes/1730092103689998966",
      "slug": "fleece-throw-blanket-by-bedelite-300gsm-soft-pink-microfiber-with-stripes",
      "image_url": "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/79ab240a76844f9a8400c9818eef82f5~tplv-fhlh96nyum-crop-webp:2048:2048.webp?dr=12190&t=555f072d&ps=933b5bde&shp=8dbd94bf&shcp=a6e80448&idc=useast5&from=2378011839",
      "brand": "BEDELITE",
      "seller_id": "7495848250586008182",
      "seller_name": "BEDELITE",
      "rating": 4.8,
      "review_count": 19021,
      "sold_count": 130391,
      "variant_count": 78,
      "labels": [
        "Flash sale",
        "Free shipping",
        "Holiday Haul"
      ],
      "price": 14.49,
      "original_price": 25.99,
      "currency": "USD",
      "currency_symbol": "$",
      "discount_pct": 44.0,
      "is_on_sale": true,
      "price_prefix": "From",
      "variants": [
        {
          "sku_id": "1732841994300461686",
          "price": 14.99,
          "original_price": 25.99,
          "discount_pct": 42.0,
          "is_on_sale": true
        },
        {
          "sku_id": "1732841994300527222",
          "price": 18.99,
          "original_price": 29.99,
          "discount_pct": 37.0,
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
          "discount_pct": 44.25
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
      "seller_verified": false,
      "seller_logo": "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/8d55a0551c3a4c47a954558904ee4f91~tplv-fhlh96nyum-resize-png:300:300.png?dr=12184&t=555f072d&ps=933b5bde&shp=905da467&shcp=d9d491bf&idc=useast5&from=2422056039"
    }
  ],
  "count": 40
}
```
