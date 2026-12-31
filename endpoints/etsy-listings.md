# Etsy Listing Search

Search Etsy listings by keyword. Returns title, price, original price, image, shop and sponsored status for each listing. Filters by price range and free shipping, with sorting by relevance, price, newest or highest rated.

## Endpoint

```
GET /v1/etsy/listings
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
| `pages` | No | Number of pages to fetch, 1-5 (default: 1). Each page returns up to 12 results |
| `sort_by` | No | Sort order: relevance (default), lowest_price, highest_price, newest, highest_rated |
| `min_price` | No | Lowest price to include, in US dollars |
| `max_price` | No | Highest price to include, in US dollars |
| `free_shipping` | No | Set to true to return only listings with free shipping |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `listings` | array | Array of matching listings |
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
| `listings[].ad_shop_slug` | string | Name of the shop behind a sponsored listing, as used in the shop URL |
| `query` | string | Search keyword |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/etsy/listings?query=leather%20wallet" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/etsy/listings",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "leather wallet"}
)
print(response.json())
```

## Example Response

```json
{
  "listings": [
    {
      "listing_id": "600343535",
      "title": "PERSONALIZED Leather Wallet, Personalized wallet for men, personalized wallet, personalized mens wallet, leather wallet, mens leather wallet",
      "url": "https://www.etsy.com/listing/600343535/personalized-leather-wallet-personalized",
      "image_url": "https://i.etsystatic.com/15980284/r/il/c4c5d3/3188674618/il_794xN.3188674618_b70y.jpg",
      "shop_slug": null,
      "shop_id": "15980284",
      "price": 32.2,
      "currency": "USD",
      "original_price": 80.5,
      "is_sponsored": true,
      "ad_shop_slug": "TexasValleyLeather"
    },
    {
      "listing_id": "1022283131",
      "title": "Personalized Slim Wallet, Fathers Day Gift, Minimalist Leather Card holder",
      "url": "https://www.etsy.com/listing/1022283131/personalized-slim-wallet-fathers-day",
      "image_url": "https://i.etsystatic.com/29649404/r/il/b32acc/3093365398/il_794xN.3093365398_3ayp.jpg",
      "shop_slug": null,
      "shop_id": "29649404",
      "price": 24.95,
      "currency": "USD",
      "original_price": 49.9,
      "is_sponsored": true,
      "ad_shop_slug": "EmpireLeatherGoods"
    }
  ],
  "query": "leather wallet",
  "sort_by": "relevance",
  "pages": 1,
  "count": 12
}
```
