# TikTok Shop Product Search

Search TikTok Shop products in the US by keyword. Returns price, original price, discount, rating, units sold, variants, promotions and seller for each product, plus the sellers that match the keyword.

## Endpoint

```
GET /v1/tiktokshop/products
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
| `query` | Yes | Search keyword |
| `pages` | No | Number of pages to fetch, 1-2 (default: 1). Each page returns up to 20 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of matching products |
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
| `products[].price_prefix` | string | Word displayed before the price (e.g. `From`) |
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
| `products[].promotions[].discount_pct` | number | Percent off given by the promotion |
| `sellers` | array | Array of matching sellers |
| `sellers[].seller_id` | string | TikTok Shop seller ID |
| `sellers[].name` | string | Seller name |
| `sellers[].logo` | string | Seller's logo URL |
| `sellers[].is_verified` | boolean | Whether the seller is verified |
| `has_next_page` | boolean | Whether more results are available |
| `query` | string | Search keyword |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tiktokshop/products?query=yoga%20mat" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tiktokshop/products",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "yoga mat"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": "1732419965224915868",
      "title": "8mm Extra-Thick Solid Anti-Slip Yoga Mat, Rectangular Durable Yoga Equipment, Unisex Heavy-Duty Activity Mat with Strap, for Home Gym Pilates Indoor Workout Fitness Use",
      "url": "https://shop.tiktok.com/us/pdp/extra-thick-8mm-yoga-mat-for-men-women-non-slip-heavy-duty/1732419965224915868",
      "slug": "extra-thick-8mm-yoga-mat-for-men-women-non-slip-heavy-duty",
      "image_url": "https://p19-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/4a6047fd671343c5a92bf4ba468f746e~tplv-fhlh96nyum-crop-webp:800:800.webp?dr=12190&t=555f072d&ps=933b5bde&shp=8dbd94bf&shcp=a6e80448&idc=useast5&from=2378011839",
      "brand": null,
      "seller_id": "7494131202416412572",
      "seller_name": "PeakPerformanceNow",
      "rating": 3.8,
      "review_count": 23,
      "sold_count": 304,
      "variant_count": 4,
      "price": 21.6,
      "original_price": 46.89,
      "currency": "USD",
      "currency_symbol": "$",
      "discount_pct": 54.0,
      "is_on_sale": true,
      "price_prefix": "From",
      "variants": [
        {
          "sku_id": "1732419963427394460",
          "price": 22.48,
          "original_price": 46.89,
          "discount_pct": 52.0,
          "is_on_sale": true
        },
        {
          "sku_id": "1732451816062292892",
          "price": 22.04,
          "original_price": 46.89,
          "discount_pct": 53.0,
          "is_on_sale": true
        }
      ],
      "seller_verified": false,
      "seller_logo": "https://p16-oec-general.ttcdn-us.com/tos-alisg-i-aphluv4xwc-sg/a4c0de7387154212a533131b98818b8e~tplv-fhlh96nyum-resize-png:300:300.png?dr=12184&t=555f072d&ps=933b5bde&shp=905da467&shcp=d9d491bf&idc=useast5&from=2422056039",
      "labels": [
        "Free shipping",
        "Holiday Haul"
      ],
      "promotions": [
        {
          "promotion_id": "40",
          "type": "BIG_SALE",
          "type_code": 40,
          "text": "Holiday Haul",
          "starts_at": null,
          "ends_at": null,
          "discount_pct": null
        },
        {
          "promotion_id": "8",
          "type": "PRODUCT_FREE_SHIPPING",
          "type_code": 8,
          "text": "Free shipping",
          "starts_at": null,
          "ends_at": null,
          "discount_pct": null
        }
      ]
    }
  ],
  "sellers": [
    {
      "seller_id": "7495297466480036444",
      "name": "Spreetail",
      "logo": "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/185f19914ae34c7f8fc82eb5f6c7d7da~tplv-fhlh96nyum-resize-png:300:300.png?dr=12184&t=555f072d&ps=933b5bde&shp=905da467&shcp=d9d491bf&idc=useast5&from=2422056039",
      "is_verified": true
    }
  ],
  "has_next_page": true,
  "query": "yoga mat",
  "pages": 1,
  "count": 20
}
```
