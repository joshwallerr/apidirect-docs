# TikTok Shop Related Products

Get products related to a TikTok Shop product by URL or product ID. Returns the products TikTok Shop recommends alongside it, or more products from the same seller, each with price, discount, rating, units sold, variants and seller.

## Endpoint

```
GET /v1/tiktokshop/product/related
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
| `url` | Yes | TikTok Shop product URL or product ID (e.g. `1730071339155624540`) |
| `country` | No | TikTok Shop market, as a two-letter country code: us (default), gb, my, sg, th, ph, vn, id, jp, mx |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of related products |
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
| `products[].price` | number | Current price |
| `products[].original_price` | number | Price before the discount |
| `products[].currency` | string | Currency code of the prices |
| `products[].currency_symbol` | string | Currency symbol of the prices |
| `products[].discount_pct` | number | Percent off the original price |
| `products[].is_on_sale` | boolean | Whether the price is discounted |
| `products[].variants` | array | Variants of the product, each with its own price |
| `products[].variants[].sku_id` | string | SKU ID of the variant |
| `products[].variants[].price` | number | Current price of the variant |
| `products[].variants[].original_price` | number | Price before the discount |
| `products[].variants[].discount_pct` | number | Percent off the original price |
| `products[].variants[].is_on_sale` | boolean | Whether the price is discounted |
| `products[].seller_verified` | boolean | Whether the seller is verified |
| `products[].seller_logo` | string | Seller's logo URL |
| `products[].labels` | array | Labels displayed on the product (e.g. `Free shipping`, `Flash sale`) |
| `products[].promotions` | array | Promotions that apply to the product |
| `products[].promotions[].promotion_id` | string | Promotion ID |
| `products[].promotions[].type` | string | Promotion type (e.g. `FLASH_SALE`, `BIG_SALE`, `PRODUCT_FREE_SHIPPING`) |
| `products[].promotions[].type_code` | integer | Numeric code of the promotion type (e.g. `4` for `FLASH_SALE`) |
| `products[].promotions[].text` | string | Promotion name as displayed (e.g. `Holiday Haul`) |
| `products[].promotions[].starts_at` | string | Date and time the promotion starts (UTC) |
| `products[].promotions[].ends_at` | string | Date and time the promotion ends (UTC) |
| `more_from_seller` | object | Other products from the same seller |
| `more_from_seller.seller_id` | string | TikTok Shop seller ID |
| `more_from_seller.name` | string | Seller name |
| `more_from_seller.products` | array | Array of the seller's products |
| `more_from_seller.products[].product_id` | string | TikTok Shop product ID |
| `more_from_seller.products[].title` | string | Product title |
| `more_from_seller.products[].url` | string | Product page URL |
| `more_from_seller.products[].slug` | string | Slug used in the page URL |
| `more_from_seller.products[].image_url` | string | Main image URL |
| `more_from_seller.products[].brand` | string | Brand name |
| `more_from_seller.products[].seller_id` | string | TikTok Shop seller ID |
| `more_from_seller.products[].seller_name` | string | Name of the seller |
| `more_from_seller.products[].rating` | number | Average rating out of 5 |
| `more_from_seller.products[].review_count` | integer | Number of reviews |
| `more_from_seller.products[].sold_count` | integer | Number of units sold |
| `more_from_seller.products[].variant_count` | integer | Number of variants |
| `more_from_seller.products[].labels` | array | Labels displayed on the product (e.g. `Free shipping`, `Flash sale`) |
| `more_from_seller.products[].price` | number | Current price |
| `more_from_seller.products[].original_price` | number | Price before the discount |
| `more_from_seller.products[].currency` | string | Currency code of the prices |
| `more_from_seller.products[].currency_symbol` | string | Currency symbol of the prices |
| `more_from_seller.products[].discount_pct` | number | Percent off the original price |
| `more_from_seller.products[].is_on_sale` | boolean | Whether the price is discounted |
| `more_from_seller.products[].price_prefix` | string | Word displayed before the price (e.g. `From`) |
| `more_from_seller.products[].variants` | array | Variants of the product, each with its own price |
| `more_from_seller.products[].variants[].sku_id` | string | SKU ID of the variant |
| `more_from_seller.products[].variants[].price` | number | Current price of the variant |
| `more_from_seller.products[].variants[].original_price` | number | Price before the discount |
| `more_from_seller.products[].variants[].discount_pct` | number | Percent off the original price |
| `more_from_seller.products[].variants[].is_on_sale` | boolean | Whether the price is discounted |
| `more_from_seller.products[].promotions` | array | Promotions that apply to the product |
| `more_from_seller.products[].promotions[].promotion_id` | string | Promotion ID |
| `more_from_seller.products[].promotions[].type` | string | Promotion type (e.g. `FLASH_SALE`, `BIG_SALE`, `PRODUCT_FREE_SHIPPING`) |
| `more_from_seller.products[].promotions[].type_code` | integer | Numeric code of the promotion type (e.g. `4` for `FLASH_SALE`) |
| `more_from_seller.products[].promotions[].text` | string | Promotion name as displayed (e.g. `Holiday Haul`) |
| `more_from_seller.products[].seller_verified` | boolean | Whether the seller is verified |
| `more_from_seller.products[].seller_logo` | string | Seller's logo URL |
| `more_from_seller.product_count` | integer | Number of products the seller lists |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tiktokshop/product/related?url=1734489346060289696&country=my" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tiktokshop/product/related",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "1734489346060289696", "country": "my"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": "1733731335395247344",
      "title": "Tawaran Terhad dari kolakola: Ekstrak kunyit dan ginseng membantu mencegah rambut menjadi nipis dan gugur; mendorong pertumbuhan rambut baru, penjagaan rambut untuk mendapatkan rambut yang lebih kuat, tebal dan panjang. Kapasiti 50 ml, sesuai untuk lelaki",
      "url": "https://shop.tiktok.com/my/pdp/kolakola-ekstrak-halia-ginseng-untuk-rontok-keguguran/1733731335395247344",
      "slug": "kolakola-ekstrak-halia-ginseng-untuk-rontok-keguguran",
      "image_url": "https://p19-oec-sg.ibyteimg.com/tos-alisg-i-aphluv4xwc-sg/a16e5b6cc1424377ac34c17d836e9ba9~tplv-aphluv4xwc-crop-webp:1254:1254.webp?dr=15592&t=555f072d&ps=933b5bde&shp=8dbd94bf&shcp=607f11de&idc=my3&from=2378011839",
      "brand": "kolakola",
      "seller_id": "7496121861899716848",
      "seller_name": "KOLAKOLA Malaysia",
      "rating": 4.7,
      "review_count": 653,
      "sold_count": 8653,
      "variant_count": 3,
      "price": 11.9,
      "original_price": 28.2,
      "currency": "MYR",
      "currency_symbol": "RM",
      "discount_pct": 58.0,
      "is_on_sale": true,
      "variants": [
        {
          "sku_id": "1734310718748525808",
          "price": 33,
          "original_price": 68,
          "discount_pct": 51.0,
          "is_on_sale": true
        },
        {
          "sku_id": "1733731303462634736",
          "price": 11.9,
          "original_price": 28.2,
          "discount_pct": 58.0,
          "is_on_sale": true
        }
      ],
      "seller_verified": false,
      "seller_logo": "https://p16-oec-sg.ibyteimg.com/tos-alisg-i-aphluv4xwc-sg/4d018ec14ba7444cbc4b7328c9db3381~tplv-aphluv4xwc-resize-png:300:300.png?dr=15580&t=555f072d&ps=933b5bde&shp=905da467&shcp=d9d491bf&idc=my3&from=2422056039",
      "labels": [
        "Flash sale"
      ],
      "promotions": [
        {
          "promotion_id": "7710547026462770996",
          "type": "FLASH_SALE",
          "type_code": 4,
          "text": "Flash sale",
          "starts_at": "2026-12-27 08:50:00",
          "ends_at": "2026-12-30 08:49:00"
        }
      ]
    }
  ],
  "more_from_seller": null,
  "count": 26
}
```
