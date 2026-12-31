# TikTok Shop Flash Sales

Get the products on TikTok Shop's flash sales page in the US or Japan. Returns price, original price, discount, rating, units sold, variants, seller and promotions with their start and end times for each product.

## Endpoint

```
GET /v1/tiktokshop/flash-sales
```

**Price:** $0.005 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `country` | No | TikTok Shop market, as a two-letter country code: us (default), jp |
| `pages` | No | Number of pages to fetch, 1-5 (default: 1). Each page returns up to 40 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of products on the flash sales page |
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
| `products[].sale_ends_at` | string | Date and time the sale event ends (UTC) |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tiktokshop/flash-sales?country=jp" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tiktokshop/flash-sales",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"country": "jp"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": "1731631363674309742",
      "title": "HAKOPE 猫砂 流せる 【売上NO.1】天然エンドウ豆 秒で固まる 消臭効果96％ 6L/2.5kg/袋抗菌防臭 防塵加工済み 猫砂 おから ニオイをとる砂",
      "url": "https://shop.tiktok.com/jp/pdp/hakope-neko-suna-tennen-endou-mame-shou-nioi-96-koukin-boushuu-6-l-2-5-kg/1731631363674309742",
      "slug": "hakope-neko-suna-tennen-endou-mame-shou-nioi-96-koukin-boushuu-6-l-2-5-kg",
      "image_url": "https://p16-oec-sg.ibyteimg.com/tos-alisg-i-aphluv4xwc-sg/cb692312e16a4456b8dd7b670aa82202~tplv-aphluv4xwc-crop-webp:1254:1254.webp?dr=15592&t=555f072d&ps=933b5bde&shp=8dbd94bf&shcp=a6e80448&idc=my&from=2378011839",
      "brand": null,
      "seller_id": "7496210639152646254",
      "seller_name": "CuteTail厳選",
      "rating": 4.7,
      "review_count": 549,
      "sold_count": 6656,
      "variant_count": 6,
      "labels": [
        "Flash sale"
      ],
      "price": 118,
      "original_price": 1480,
      "currency": "JPY",
      "currency_symbol": "円",
      "discount_pct": 92.0,
      "is_on_sale": true,
      "price_prefix": null,
      "variants": [
        {
          "sku_id": "1731631398340691054",
          "price": 118,
          "original_price": 1480,
          "discount_pct": 92.0,
          "is_on_sale": true
        },
        {
          "sku_id": "1731631398340756590",
          "price": 2380,
          "original_price": 4480,
          "discount_pct": 47.0,
          "is_on_sale": true
        }
      ],
      "promotions": [
        {
          "promotion_id": "7724866630546966290",
          "type": "FLASH_SALE",
          "type_code": 4,
          "text": "Flash sale",
          "starts_at": "2026-12-29 15:00:00",
          "ends_at": "2027-01-01 14:59:59",
          "discount_pct": 90.0
        },
        {
          "promotion_id": "7724331989113227009",
          "type": "FLASH_SALE",
          "type_code": 4,
          "text": "Flash sale",
          "starts_at": "2026-12-28 12:35:00",
          "ends_at": "2026-12-30 14:59:00",
          "discount_pct": null
        }
      ],
      "seller_verified": false,
      "seller_logo": "https://p16-oec-sg.ibyteimg.com/tos-alisg-i-aphluv4xwc-sg/04358d6ae87347dfbd2dad6460a92173~tplv-aphluv4xwc-resize-png:300:300.png?dr=15580&t=555f072d&ps=933b5bde&shp=905da467&shcp=d9d491bf&idc=my&from=2422056039",
      "sale_ends_at": "2026-12-30 23:59:59"
    }
  ],
  "has_next_page": true,
  "pages": 1,
  "count": 40
}
```
