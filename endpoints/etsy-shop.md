# Etsy Shop Details

Get an Etsy shop by URL or shop name. Returns sales, average rating, followers, location, year opened, active listing count, main category, featured listings and seller details.

## Endpoint

```
GET /v1/etsy/shop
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
| `url` | Yes | Etsy shop URL or shop name (e.g. `PremiumEngrave`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `shop` | object | The shop |
| `shop.url` | string | Shop page URL |
| `shop.shop_slug` | string | Shop name as used in the shop URL |
| `shop.name` | string | Shop name |
| `shop.sold_count` | integer | Total number of sales |
| `shop.rating` | number | Average rating out of 5 |
| `shop.location` | string | Shop location (e.g. `Minneapolis, Minnesota`) |
| `shop.opened_year` | integer | Year the shop opened |
| `shop.followers` | integer | Number of followers |
| `shop.shop_id` | string | Etsy shop ID |
| `shop.active_listing_count` | integer | Number of active listings |
| `shop.featured_listings` | array | Array of the shop's featured listings |
| `shop.featured_listings[].listing_id` | string | Etsy listing ID |
| `shop.featured_listings[].title` | string | Listing title |
| `shop.featured_listings[].price` | number | Current price |
| `shop.featured_listings[].currency` | string | Currency code of the prices |
| `shop.featured_listings[].original_price` | number | Price before the discount |
| `shop.featured_listings[].image_url` | string | Main image URL |
| `shop.featured_listings[].url` | string | Listing page URL |
| `shop.featured_listings[].is_sponsored` | boolean | Whether the listing is a sponsored placement |
| `shop.description` | string | The shop's one-line description |
| `shop.story_headline` | string | Headline of the shop's story |
| `shop.business_info` | object | The shop's seller details |
| `shop.business_info.is_trader` | boolean | Whether Etsy lists the shop as a professional seller, or trader, in the EU |
| `shop.business_info.is_business` | boolean | Whether the seller is a business |
| `shop.business_info.legal_name` | string | Seller's legal name |
| `shop.business_info.address` | string | Seller's address on one line |
| `shop.business_info.email` | string | Seller's contact email |
| `shop.business_info.phone_number` | string | Seller's phone number |
| `shop.business_info.registration_number` | string | Business registration number |
| `shop.business_info.region` | string | Region the seller is in (e.g. `MN, United States`) |
| `shop.business_info.country` | string | Country the seller is in |
| `shop.business_info.business_address_matches_seller_address` | boolean | Whether the business address matches the seller's address |
| `shop.business_info.is_eu_compliant` | boolean | Whether the shop is marked as complying with EU law |
| `shop.business_info.published_details` | string | Seller's name, address, email and phone number as displayed |
| `shop.business_info.trader_info` | string | Etsy's statement on the shop's trader status in the EU |
| `shop.business_info.address_lines` | array | Seller's address, one entry per line |
| `shop.business_info.emails` | array | Array of the seller's contact emails |
| `shop.country` | string | Country the shop is in |
| `shop.primary_category` | string | The shop's main top-level category |
| `shop.category_path` | array | Category names from the shop's main category down |
| `shop.listing_categories` | array | Top-level categories of the shop's listings |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/etsy/shop?url=PremiumEngrave" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/etsy/shop",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "PremiumEngrave"}
)
print(response.json())
```

## Example Response

```json
{
  "shop": {
    "url": "https://www.etsy.com/shop/PremiumEngrave",
    "shop_slug": "PremiumEngrave",
    "name": "PremiumEngrave",
    "sold_count": 45386,
    "rating": 5.0,
    "location": "Minneapolis, Minnesota",
    "opened_year": 2022,
    "followers": 5022,
    "shop_id": "35016605",
    "active_listing_count": 148,
    "featured_listings": [
      {
        "listing_id": "1402158940",
        "title": "Engraved Leather Wallet: Personalized Gift for Him",
        "price": 28.0,
        "currency": "USD",
        "original_price": 70.0,
        "image_url": "https://i.etsystatic.com/35016605/c/2500/1987/0/299/il/482f6c/4670430353/il_340x270.4670430353_4kp3.jpg",
        "url": "https://www.etsy.com/listing/1402158940/engraved-leather-wallet-personalized",
        "is_sponsored": false
      },
      {
        "listing_id": "1422995171",
        "title": "Personalized Leather Trifold Wallet | Engraved Initials, Anniversary Gift",
        "price": 27.2,
        "currency": "USD",
        "original_price": 68.0,
        "image_url": "https://i.etsystatic.com/35016605/r/il/2e14d5/4700536481/il_340x270.4700536481_d903.jpg",
        "url": "https://www.etsy.com/listing/1422995171/personalized-leather-trifold-wallet",
        "is_sponsored": false
      }
    ],
    "description": "Unique One-Of-A-Kind Premium Gifts",
    "story_headline": "More Than a Gift – A Lasting Memory",
    "business_info": {
      "is_trader": true,
      "is_business": true,
      "legal_name": null,
      "address": null,
      "email": null,
      "phone_number": null,
      "registration_number": "1133272400026",
      "region": "MN, United States",
      "country": "United States",
      "business_address_matches_seller_address": true,
      "is_eu_compliant": false,
      "published_details": null,
      "trader_info": "PremiumEngrave is considered a professional seller, or trader, in the EU.",
      "address_lines": null,
      "emails": null
    },
    "country": "United States",
    "primary_category": "Bags & Purses",
    "category_path": [
      "Bags & Purses",
      "Wallets & Money Clips",
      "Wallets"
    ],
    "listing_categories": [
      "Bags & Purses"
    ]
  }
}
```
