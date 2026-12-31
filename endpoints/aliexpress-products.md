# AliExpress Product Search

Search AliExpress products by keyword. Returns price, original price, discount, number sold, rating, badges, category IDs and images for each product. Filters by price range, ship-from country and free shipping, with sort order, destination country, currency and language.

## Endpoint

```
GET /v1/aliexpress/products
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
| `query` | Yes | Search keyword |
| `page` | No | Page number, 1-60 (default: 1). Each page returns up to 60 results |
| `sort_by` | No | Sort order of each page: relevance (default), best_sellers, lowest_price, highest_price, newest |
| `min_price` | No | Lowest price to include, in the requested currency |
| `max_price` | No | Highest price to include, in the requested currency |
| `ship_from` | No | Country the products ship from, as a 2-letter code (e.g. `US`) |
| `free_shipping` | No | Set to true to return only products that offer free shipping |
| `country` | No | Destination country, as a 2-letter code (default: us) |
| `currency` | No | Currency of the prices, as a 3-letter code (default: USD) |
| `language` | No | Language of the returned text, as a 2-letter code (default: en) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `products` | array | Array of matching products |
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
| `products[].store_name` | string | Store name |
| `products[].store_url` | string | Store page URL |
| `products[].listing_type` | string | Type of placement in the results (e.g. `natural`, `ad`, `gem`) |
| `products[].promo_tags` | array | Badges shown on the listing (e.g. `Free shipping`) |
| `products[].sku_id` | string | SKU ID of the variant shown in the listing |
| `products[].store_id` | string | Store ID, the number in the store URL |
| `products[].seller_id` | string | ID of the store's seller account |
| `products[].store_country` | string | Country the store is based in (e.g. `China`) |
| `products[].store_positive_percentage` | number | Store's positive feedback percentage, from 0 to 100 |
| `products[].store_feedback_count` | integer | Number of feedback ratings left for the store |
| `products[].category_id` | string | ID of the product's category |
| `products[].category_ids` | array | Category IDs from the top level down |
| `products[].delivery_text` | string | Delivery details as displayed |
| `has_next_page` | boolean | Whether more results are available |
| `query` | string | Search keyword |
| `sort_by` | string | Sort order used |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/aliexpress/products?query=wireless%20earbuds" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/aliexpress/products",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "wireless earbuds"}
)
print(response.json())
```

## Example Response

```json
{
  "products": [
    {
      "product_id": "3256808684058149",
      "title": "Baseus EP10 Pro ANC Earbuds Wireless Bluetooth 6.0 Earphones 50dB Realtime Adaptive Headphones 6 Mic Hi-Res LDAC IP55  Ear Buds",
      "url": "https://www.aliexpress.com/item/3256808684058149.html",
      "image_url": "https://ae-pic-a1.aliexpress-media.com/kf/Sa21551e144154e10bccedd360936647fp.jpg",
      "images": [
        "https://ae-pic-a1.aliexpress-media.com/kf/Sa21551e144154e10bccedd360936647fp.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/Sfd86e5f8c447481b892f93e8ee8c04a3Z.png",
        "https://ae-pic-a1.aliexpress-media.com/kf/S130855c9e3574056acd14cf5c3ccabb5Q.jpg"
      ],
      "price": 28.8,
      "original_price": 42.99,
      "currency": "USD",
      "discount_pct": 33,
      "sold_count": 20000,
      "sold_text": "20K+ sold",
      "rating": 4.8,
      "store_name": "BASEUS Co.,Ltd. Store",
      "store_url": "https://www.aliexpress.com/store/1101264109",
      "listing_type": "natural",
      "promo_tags": [
        "Free shipping",
        "baseus | True Wireless | Plastic | Waterproof | Type C"
      ],
      "sku_id": "12000048855325410",
      "store_id": "1101264109",
      "seller_id": "240512386",
      "store_country": "Hong Kong,China",
      "store_positive_percentage": 97.3,
      "store_feedback_count": 585768,
      "category_id": "63705",
      "category_ids": [
        "44",
        "100000306",
        "63705"
      ],
      "delivery_text": null
    }
  ],
  "has_next_page": true,
  "query": "wireless earbuds",
  "sort_by": "relevance",
  "page": 1,
  "count": 58
}
```
