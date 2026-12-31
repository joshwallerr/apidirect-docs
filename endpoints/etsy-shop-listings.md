# Etsy Shop Listings

Get the listings of an Etsy shop by URL or shop name. Returns title, price, original price and image for each listing, plus the shop's total number of listings. Sorts by the shop's own order, price or newest.

## Endpoint

```
GET /v1/etsy/shop/listings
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
| `url` | Yes | Etsy shop URL or shop name (e.g. `PremiumEngrave`) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 41 results |
| `sort_by` | No | Sort order: custom (default), lowest_price, highest_price, newest |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `listings` | array | Array of the shop's listings |
| `listings[].listing_id` | string | Etsy listing ID |
| `listings[].title` | string | Listing title |
| `listings[].url` | string | Listing page URL |
| `listings[].image_url` | string | Main image URL |
| `listings[].shop_slug` | string | Shop name as used in the shop URL |
| `listings[].price` | number | Current price |
| `listings[].currency` | string | Currency code of the prices |
| `listings[].original_price` | number | Price before the discount |
| `shop_slug` | string | Shop name as used in the shop URL |
| `total` | integer | Total number of listings in the shop |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/etsy/shop/listings?url=SilverRainSilver" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/etsy/shop/listings",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "SilverRainSilver"}
)
print(response.json())
```

## Example Response

```json
{
  "listings": [
    {
      "listing_id": "4467667618",
      "title": "Sterling Silver Whale Shark 16G Flat Back Labret Earrings",
      "url": "https://www.etsy.com/listing/4467667618/sterling-silver-whale-shark-16g-flat",
      "image_url": "https://i.etsystatic.com/10967397/r/il/0e9517/7777253510/il_340x270.7777253510_4rxg.jpg",
      "shop_slug": "SilverRainSilver",
      "price": 19.9,
      "currency": "USD",
      "original_price": null
    },
    {
      "listing_id": "1778966176",
      "title": "Mismatched Kawaii Hammerhead Shark and Manta Ray Huggie Hoop Earrings in Sterling Silver, Gold or Rose Gold,  Asymmetric and Detachable",
      "url": "https://www.etsy.com/listing/1778966176/mismatched-kawaii-hammerhead-shark-and",
      "image_url": "https://i.etsystatic.com/10967397/c/1100/1100/630/440/il/a23d89/6267814558/il_340x270.6267814558_a5h1.jpg",
      "shop_slug": "SilverRainSilver",
      "price": 26.56,
      "currency": "USD",
      "original_price": null
    }
  ],
  "shop_slug": "SilverRainSilver",
  "total": 6916,
  "sort_by": "custom",
  "pages": 1,
  "count": 41
}
```
