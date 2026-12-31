# AliExpress Similar Products

Get products similar to an AliExpress product by URL or product ID. Returns price, original price, discount, number sold, rating, badges, category IDs and images for each one, with sort order, destination country, currency and language.

## Endpoint

```
GET /v1/aliexpress/product/similar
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
| `url` | Yes | AliExpress product URL or product ID (e.g. `3256806780004905`) |
| `sort_by` | No | Sort order of each page: relevance (default), best_sellers, lowest_price, highest_price, newest |
| `pages` | No | Number of pages to fetch, 1-60 (default: 1). Each page returns up to 60 results |
| `country` | No | Destination country, as a 2-letter code (default: us) |
| `currency` | No | Currency of the prices, as a 3-letter code (default: USD) |
| `language` | No | Language of the returned text, as a 2-letter code (default: en) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of similar products |
| `products[].product_id` | string | AliExpress product ID |
| `products[].title` | string | Product title |
| `products[].url` | string | Product page URL |
| `products[].image_url` | string | Main image URL |
| `products[].images` | array | Image URLs of the product |
| `products[].price` | number | Current price |
| `products[].original_price` | number | Price before the discount |
| `products[].currency` | string | Currency code of the prices |
| `products[].discount_pct` | integer | Discount against the original price, in percent |
| `products[].sold_count` | integer | Number sold (e.g. `3000` for `3K+ sold`) |
| `products[].sold_text` | string | Number sold as displayed (e.g. `3K+ sold`) |
| `products[].rating` | number | Average rating out of 5 |
| `products[].listing_type` | string | Type of placement in the results (e.g. `natural`, `ad`, `gem`) |
| `products[].promo_tags` | array | Badges shown on the listing (e.g. `Free shipping`) |
| `products[].sku_id` | string | SKU ID of the variant shown in the listing |
| `products[].category_id` | string | ID of the product's category |
| `products[].category_ids` | array | Category IDs from the top level down |
| `seed_query` | string | Keywords from the product's title used to find similar products |
| `product_title` | string | Title of the product passed in `url` |
| `has_next_page` | boolean | Whether more results are available |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/aliexpress/product/similar?url=3256806780004905" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/aliexpress/product/similar",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "3256806780004905"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": "3256808197659271",
      "title": "KZ EDX PRO X Dynamic Drive Earphone HIFI Bass Music Earbud Sport Noise Cancelling Headset KZ EDXPROX ZSTX ZSN PRO ZAS EDA ZVX",
      "url": "https://www.aliexpress.com/item/3256808197659271.html",
      "image_url": "https://ae-pic-a1.aliexpress-media.com/kf/S45d265bb5b4b40b2a7df46011e81f013h.jpg",
      "images": [
        "https://ae-pic-a1.aliexpress-media.com/kf/S45d265bb5b4b40b2a7df46011e81f013h.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/S97bb001155454bfe96795d741647dbf0h.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/S131c269186114b5bbddc25e7f20ffb65i.jpg"
      ],
      "price": 8.32,
      "original_price": 22.48,
      "currency": "USD",
      "discount_pct": 63,
      "sold_count": 379,
      "sold_text": "379 sold",
      "rating": 4.8,
      "listing_type": "natural",
      "promo_tags": [
        "Free shipping",
        "Clear phone calls",
        "Lowest price in 90 days"
      ],
      "sku_id": "12000044798175701",
      "category_id": "63705",
      "category_ids": [
        "44",
        "100000306",
        "63705"
      ]
    }
  ],
  "seed_query": "KZ EDX In Ear Earphones Dynamic",
  "product_title": "KZ EDX PRO In Ear Earphones Dynamic Earphones HIFI Music Sport Earbuds Sport Noise Cancelling Headset KZ EDX PRO DQ6 ZS10PRO MT1",
  "has_next_page": true,
  "sort_by": "relevance",
  "pages": 1,
  "count": 59
}
```
