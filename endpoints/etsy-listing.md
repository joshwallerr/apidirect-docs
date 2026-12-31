# Etsy Listing Details

Get an Etsy listing by URL or listing ID. Returns price, original price, sale status, favorites, stock, description, tags, materials, images, variations, category and shop.

## Endpoint

```
GET /v1/etsy/listing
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
| `url` | Yes | Etsy listing URL or listing ID (e.g. `1241528786`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `listing` | object | The listing |
| `listing.url` | string | Listing page URL |
| `listing.listing_id` | string | Etsy listing ID |
| `listing.title` | string | Listing title |
| `listing.price` | number | Current price |
| `listing.currency` | string | Currency code of the prices |
| `listing.original_price` | number | Price before the discount |
| `listing.is_on_sale` | boolean | Whether the listing is on sale |
| `listing.price_usd` | number | Price in US dollars |
| `listing.favorites_count` | integer | Number of times the listing has been favorited |
| `listing.stock` | integer | Number of units in stock |
| `listing.shop_id` | string | Etsy shop ID |
| `listing.shop_slug` | string | Shop name as used in the shop URL |
| `listing.description` | string | Listing description |
| `listing.tags` | array | Tags on the listing |
| `listing.materials` | array | Materials the item is made of |
| `listing.images` | array | Image URLs |
| `listing.image_count` | integer | Number of images |
| `listing.options` | array | The variations a buyer chooses from, such as color or size |
| `listing.options[].name` | string | Variation name (e.g. `Color`) |
| `listing.options[].position` | integer | Position of the variation on the listing, starting at 0 |
| `listing.options[].value_details` | array | The values of the variation |
| `listing.options[].value_details[].value_id` | string | Value ID |
| `listing.options[].value_details[].name` | string | Value name (e.g. `Light Brown`) |
| `listing.options[].value_count` | integer | Number of values the variation has |
| `listing.category_path` | array | Category names from the top level down |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/etsy/listing?url=1241528786" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/etsy/listing",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "1241528786"}
)
print(response.json())
```

## Example Response

```json
{
  "listing": {
    "url": "https://www.etsy.com/listing/1241528786",
    "listing_id": "1241528786",
    "title": "Personalized Leather RFID Wallet, Engraved Genuine Leather Custom Wallet, Anniversary Gift For Him, Husband, Boyfriend, Men, Father, Dad",
    "price": 32.0,
    "currency": "USD",
    "original_price": 80.0,
    "is_on_sale": true,
    "price_usd": 32.0,
    "favorites_count": 20347,
    "stock": 1264,
    "shop_id": "35016605",
    "shop_slug": "PremiumEngrave",
    "description": "This Personalized Leather RFID Wallet is the perfect Engraved Genuine Leather Custom Wallet, ideal as an Anniversary Gift for Him, Husband, Boyfriend, Men, Father, or Dad. Show your loved one you care with a timeless and practical gift.\n\nWe offer 3 different colors (Light Brown, Coffee Brown, and Black). You can simply add initials, favorite catchphrase, quote or inside joke, even a logo to make It extra unique and special! Colors may appear slightly different in person versus on the computer sc…",
    "tags": [
      "Fathers Day Gift",
      "Leather Wallet",
      "Personalized Wallet",
      "Engraved Wallet",
      "Gift For Boyfriend",
      "Mens Wallet",
      "Slim Leather Wallet",
      "Gift For Him",
      "Bifold Wallet",
      "Custom Wallet",
      "Gift For Men",
      "RFID Leather Wallet"
    ],
    "materials": [
      "Leather",
      "Leather",
      "Nylon"
    ],
    "images": [
      "https://i.etsystatic.com/35016605/r/il/a5f633/4007318605/il_fullxfull.4007318605_mj36.jpg",
      "https://i.etsystatic.com/35016605/r/il/4ca749/3959645938/il_fullxfull.3959645938_mdoe.jpg",
      "https://i.etsystatic.com/35016605/r/il/1e93ec/4668917675/il_fullxfull.4668917675_aqlz.jpg"
    ],
    "image_count": 10,
    "options": [
      {
        "name": "Engraving Side",
        "position": 0,
        "value_details": [
          {
            "value_id": "2705057689",
            "name": "No Engraving"
          },
          {
            "value_id": "2682504520",
            "name": "Front Side Only"
          }
        ],
        "value_count": 8
      },
      {
        "name": "Color",
        "position": 1,
        "value_details": [
          {
            "value_id": "2682504516",
            "name": "Light Brown"
          },
          {
            "value_id": "2705057691",
            "name": "Coffee Brown"
          }
        ],
        "value_count": 3
      }
    ],
    "category_path": [
      "Bags & Purses",
      "Wallets & Money Clips",
      "Wallets"
    ]
  }
}
```
