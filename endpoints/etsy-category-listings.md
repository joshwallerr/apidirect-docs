# Etsy Category Listings

Get the listings in an Etsy category by category path. Returns title, price, original price, image, shop and sponsored status for each listing. Filters by price range and free shipping, with sorting by relevance, price, newest or highest rated.

## Endpoint

```
GET /v1/etsy/category/listings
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
| `category` | Yes | Etsy category path (e.g. `jewelry` or `jewelry/rings`) |
| `pages` | No | Number of pages to fetch, 1-10 (default: 1). Each page returns up to 64 results |
| `sort_by` | No | Sort order: relevance (default), lowest_price, highest_price, newest, highest_rated |
| `min_price` | No | Lowest price to include, in US dollars |
| `max_price` | No | Highest price to include, in US dollars |
| `free_shipping` | No | Set to true to return only listings with free shipping |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `listings` | array | Array of listings in the category |
| `listings[].listing_id` | string | Etsy listing ID |
| `listings[].title` | string | Listing title |
| `listings[].url` | string | Listing page URL |
| `listings[].image_url` | string | Main image URL |
| `listings[].shop_slug` | string | Shop name as used in the shop URL |
| `listings[].shop_id` | string | Etsy shop ID |
| `listings[].price` | number | Current price |
| `listings[].currency` | string | Currency code of the prices |
| `listings[].original_price` | number | Price before the discount |
| `listings[].is_sponsored` | boolean | Whether the listing is a sponsored placement |
| `category` | string | Category path (e.g. `jewelry/rings`) |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/etsy/category/listings?category=jewelry%2Frings" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/etsy/category/listings",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"category": "jewelry/rings"}
)
print(response.json())
```

## Example Response

```json
{
  "listings": [
    {
      "listing_id": "4634831690",
      "title": "Three Stone Lab Grown Diamond Ring, 10K 14K 18K Solid Gold, Round Cut Trilogy Engagement Ring, Anniversary Ring for Women",
      "url": "https://www.etsy.com/listing/4634831690/three-stone-lab-grown-diamond-ring-10k",
      "image_url": "https://i.etsystatic.com/37734550/r/il/04213d/9000673230/il_fullxfull.9000673230_98bq.jpg",
      "shop_slug": "lafensy",
      "shop_id": "37734550",
      "price": 202.5,
      "currency": "USD",
      "original_price": 450.0,
      "is_sponsored": true
    },
    {
      "listing_id": "4556600724",
      "title": "Solid Gold Botanical Leaf Ring | Vintage Floral Band (10K/14K/18K) Gift For Christmas",
      "url": "https://www.etsy.com/listing/4556600724/solid-gold-floral-ring-leaf-pattern-gold",
      "image_url": "https://i.etsystatic.com/64312313/r/il/11b1c1/8563277533/il_fullxfull.8563277533_pkkd.jpg",
      "shop_slug": "BalimJewelry",
      "shop_id": "64312313",
      "price": 220.0,
      "currency": "USD",
      "original_price": 400.0,
      "is_sponsored": true
    }
  ],
  "category": "jewelry/rings",
  "sort_by": "relevance",
  "pages": 1,
  "count": 64
}
```
