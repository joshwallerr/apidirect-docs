# TikTok Shop Bulk Product Details

Get up to 15 TikTok Shop products in the US in one request, by product ID or URL. Returns price, original price, discount, rating, units sold, variants, promotions and seller for each product.

## Endpoint

```
GET /v1/tiktokshop/products/bulk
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
| `product_ids` | Yes | Up to 15 product IDs or product URLs, comma-separated (e.g. `1732321333307937078,1729412235795534041`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of products |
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
| `products[].promotions[].discount_pct` | number | Percent off given by the promotion |
| `products[].seller_verified` | boolean | Whether the seller is verified |
| `products[].seller_logo` | string | Seller's logo URL |
| `not_found` | array | Requested product IDs that returned no product |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tiktokshop/products/bulk?product_ids=1732321333307937078%2C1729412235795534041%2C1731252372845989902%2C1732157241964204672%2C1732941433756028947%2C1732927636936167952%2C1732899124171215119%2C1732876720821801638%2C1733001368211723262%2C1732239702573618064%2C1732672362775221112%2C1732686828185883212%2C1730071339155624540%2C1729440357752541788%2C1730819147684549212" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tiktokshop/products/bulk",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"product_ids": "1732321333307937078,1729412235795534041,1731252372845989902,1732157241964204672,1732941433756028947,1732927636936167952,1732899124171215119,1732876720821801638,1733001368211723262,1732239702573618064,1732672362775221112,1732686828185883212,1730071339155624540,1729440357752541788,1730819147684549212"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": "1732321333307937078",
      "title": "BIOHEAL BOH Panthecell Repair Cica Cream Mist 4.05 fl oz | Shake to Mix Milky Face Mist for Skin Barrier Repair, Skin Thickening Glow Spray for Healthy Glass Skin, Hydrating Korean Skincare",
      "url": "https://shop.tiktok.com/us/pdp/bioheal-boh-panthecell-repair-cica-cream-mist-120ml-hydrating-repairing/1732321333307937078",
      "slug": "bioheal-boh-panthecell-repair-cica-cream-mist-120ml-hydrating-repairing",
      "image_url": "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/e0c24ea9623e46359b0c1278a91e8d52~tplv-fhlh96nyum-crop-webp:1000:1000.webp?dr=12190&t=555f072d&ps=933b5bde&shp=8dbd94bf&shcp=d741f1be&idc=useast5&from=2378011839",
      "brand": "BIOHEAL BOH",
      "seller_id": "7496153453575899446",
      "seller_name": "BIOHEAL BOH",
      "rating": 4.8,
      "review_count": 588,
      "sold_count": 5829,
      "variant_count": 1,
      "labels": [
        "Flash sale",
        "Free shipping",
        "Holiday Haul"
      ],
      "price": 24.7,
      "original_price": null,
      "currency": "USD",
      "currency_symbol": "$",
      "discount_pct": null,
      "is_on_sale": false,
      "price_prefix": null,
      "variants": [
        {
          "sku_id": "1732321339416023350",
          "price": 24.7,
          "original_price": null,
          "discount_pct": null,
          "is_on_sale": false
        }
      ],
      "promotions": [
        {
          "promotion_id": "7711338133765457678",
          "type": "FLASH_SALE",
          "type_code": 4,
          "text": "Flash sale",
          "discount_pct": 10.96
        },
        {
          "promotion_id": "40",
          "type": "BIG_SALE",
          "type_code": 40,
          "text": "Holiday Haul",
          "discount_pct": null
        }
      ],
      "seller_verified": true,
      "seller_logo": "https://p16-oec-general-useast5.ttcdn-us.com/tos-useast5-i-omjb5zjo8w-tx/8ac80c4409fa420e929658f2535ae9fd~tplv-fhlh96nyum-resize-png:300:300.png?dr=12184&t=555f072d&ps=933b5bde&shp=905da467&shcp=d9d491bf&idc=useast5&from=2422056039"
    }
  ],
  "not_found": [
    "1732941433756028947"
  ],
  "count": 14
}
```
