# AliExpress Deals

Search discounted AliExpress products by keyword. Returns price, original price, discount, number sold, rating, badges, category IDs and images for each product, with the largest discount first on each page. Filters by minimum discount.

## Endpoint

```
GET /v1/aliexpress/deals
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
| `min_discount` | No | Smallest discount to include, in percent, 0-99 (default: 0) |
| `sort_by` | No | Sort order of each page: relevance, best_sellers (default), lowest_price, highest_price, newest |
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
| `products[].listing_type` | string | Type of placement in the results (e.g. `natural`, `ad`, `gem`) |
| `products[].promo_tags` | array | Badges shown on the listing (e.g. `Free shipping`) |
| `products[].sku_id` | string | SKU ID of the variant shown in the listing |
| `products[].category_id` | string | ID of the product's category |
| `products[].category_ids` | array | Category IDs from the top level down |
| `has_next_page` | boolean | Whether more results are available |
| `query` | string | Search keyword |
| `sort_by` | string | Sort order used |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/aliexpress/deals?query=wireless%20earbuds" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/aliexpress/deals",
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
      "product_id": "3256809756842484",
      "title": "QCY MeloBuds N60 HT19 Wireless Bluetooth 6.0 Earphones 56dB Hybrid ANC LDAC Hi-Res Audio with Coaxial Dual Driver Earbuds 45Hrs",
      "url": "https://www.aliexpress.com/item/3256809756842484.html",
      "image_url": "https://ae-pic-a1.aliexpress-media.com/kf/S7a7e48d797f9422788f43012f0307c62N.jpg",
      "images": [
        "https://ae-pic-a1.aliexpress-media.com/kf/S7a7e48d797f9422788f43012f0307c62N.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/S0418502bbd544676aa83741e348508edj.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/Sc537e32951a143578d48ebe2297552c5v.jpg"
      ],
      "price": 29.06,
      "original_price": 97.03,
      "currency": "USD",
      "discount_pct": 70,
      "sold_count": 6000,
      "sold_text": "6K+ sold",
      "rating": 4.7,
      "listing_type": "natural",
      "promo_tags": [
        "Free shipping",
        "QCY | Wireless | ABS | Waterproof | Type C",
        "Lowest price in 90 days"
      ],
      "sku_id": "12000051561065653",
      "category_id": "63705",
      "category_ids": [
        "44",
        "100000306",
        "63705"
      ]
    }
  ],
  "has_next_page": true,
  "query": "wireless earbuds",
  "sort_by": "best_sellers",
  "page": 1,
  "count": 55
}
```
