# eBay Item Details

Get an eBay item by URL or item ID. Returns price, condition, stock, units sold, images, item specifics, variations, seller, shipping cost, return policy and auction bids. Add a postal code to price shipping to it.

## Endpoint

```
GET /v1/ebay/item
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
| `url` | Yes | eBay item URL or item ID (e.g. `287070621317`) |
| `country` | No | eBay site to use: us (default), gb, de, au, ca, fr, it, es, nl, at, ch, ie, pl |
| `include_description` | No | Set to true to include the seller's full description text |
| `zipcode` | No | Postal code to calculate shipping costs for, in the eBay site's country (e.g. `10001`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `item` | object | The item |
| `item.item_id` | string | eBay item ID |
| `item.title` | string | Item title |
| `item.url` | string | Item page URL |
| `item.price` | number | Item price |
| `item.currency` | string | Currency code of the price |
| `item.original_price` | number | Price before the discount |
| `item.condition` | string | Item condition (e.g. `Used`) |
| `item.availability` | string | Stock status (e.g. `InStock`, `OutOfStock`) |
| `item.brand` | string | Brand name |
| `item.model` | string | Model name |
| `item.mpn` | string | Manufacturer part number |
| `item.image_captions` | array | Text descriptions of the item's images |
| `item.category_path` | array | Category names from the top level down |
| `item.item_specifics` | object | Item specifics as name and value pairs |
| `item.seller` | object | The seller |
| `item.seller.username` | string | Seller's eBay username |
| `item.seller.positive_percentage` | number | Percent of the seller's feedback that is positive |
| `item.seller.feedback_score` | integer | Seller's feedback score |
| `item.seller.store_slug` | string | Name of the seller's store in its URL (e.g. `wirelesssource`) |
| `item.ends_at` | string | Date and time the listing ends (UTC) |
| `item.watchers` | integer | Number of people watching the item |
| `item.stock` | integer | Number of units available |
| `item.sold_count` | integer | Number of units sold |
| `item.buying_format` | string | Buying format: `fixed_price` or `auction` |
| `item.has_best_offer` | boolean | Whether the listing takes Best Offers |
| `item.has_variations` | boolean | Whether the listing has variations, such as color or size |
| `item.description_url` | string | URL of the seller's description page |
| `item.listing_status` | string | Listing status: `active` or `ended` |
| `item.images` | array | Image URLs |
| `item.ship_to` | object | The address shipping is priced for |
| `item.ship_to.country` | string | Country as a three-letter code (e.g. `USA`) |
| `item.ship_to.country_code` | string | Country as a two-letter code (e.g. `US`) |
| `item.ship_to.zipcode` | string | Postal code |
| `item.shipping_status` | string | Result of pricing shipping to the address (e.g. `ok`, `destination_unresolved`) |
| `item.shipping` | object | Shipping price to the address |
| `item.shipping.cost` | number | Shipping cost |
| `item.shipping.currency` | string | Currency code of the shipping cost |
| `item.shipping.country` | string | Destination country as a three-letter code (e.g. `USA`) |
| `item.shipping.is_free` | boolean | Whether shipping is free |
| `item.return_policy` | object | Return terms |
| `item.return_policy.window_days` | integer | Number of days a return is accepted |
| `item.return_policy.method` | string | How the item is returned (e.g. `ReturnByMail`) |
| `item.bid_count` | integer | Number of bids |
| `item.current_bid` | number | Current bid on an auction |
| `item.options` | array | The choices a buyer makes on a listing with variations |
| `item.options[].name` | string | Option name (e.g. `Storage`) |
| `item.options[].value_details` | array | The values of the option |
| `item.options[].value_details[].name` | string | Value name (e.g. `128GB`) |
| `item.options[].value_details[].is_out_of_stock` | boolean | Whether the value is out of stock |
| `item.description` | string | Seller's full description text, returned when `include_description` is true |
| `item.condition_descriptors` | object | Condition and grading of a trading card |
| `item.condition_descriptors.is_graded` | boolean | Whether the card is graded |
| `item.condition_descriptors.condition` | string | Card condition (e.g. `Graded - PSA 10`) |
| `item.condition_descriptors.grader` | string | Short name of the grading company (e.g. `PSA`) |
| `item.condition_descriptors.grader_name` | string | Full name of the grading company |
| `item.condition_descriptors.grade` | string | Grade given to the card (e.g. `10`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/ebay/item?url=287070621317" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/ebay/item",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "287070621317"}
)
print(response.json())
```

## Example Response

```json
{
  "item": {
    "item_id": "287070621317",
    "title": "Apple iPhone 13 A2482 Unlocked 128GB Blue (Fair)",
    "url": "https://www.ebay.com/itm/287070621317",
    "price": 249.93,
    "currency": "USD",
    "original_price": 899.0,
    "condition": "Refurbished",
    "availability": "InStock",
    "brand": "Apple",
    "model": "Apple iPhone 13",
    "mpn": "A2482",
    "image_captions": [
      "Apple iPhone 13 A2482 with blue rear glass, silver trim, and “Good” label on white dust screen.",
      "Apple iPhone 13 A2482 with black frame, silver Apple logo, and pink-purple wave design on rear.",
      "Apple iPhone 13 A2482 with unlocked screen, blue gradient background, and black Apple logo on left side."
    ],
    "category_path": [
      "eBay",
      "Electronics",
      "Cell Phones & Accessories"
    ],
    "item_specifics": {
      "Brand": "Apple",
      "Camera Resolution": "12 MP",
      "Chipset Model": "Apple A15 Bionic (5 NM)",
      "Color": "Blue",
      "Condition": "Good - Refurbished",
      "Connectivity": "Bluetooth, Wi-Fi, Lightning, NFC, GPS, Glonass, Galileo",
      "Contract": "Without Contract",
      "Lock Status": "Network Unlocked",
      "MPN": "A2482",
      "Manufacturer Color": "Blue",
      "Model": "Apple iPhone 13",
      "Model Number": "A2482",
      "Network": "Unlocked",
      "Operating System": "iOS",
      "Processor": "Hexa Core",
      "RAM": "4 GB",
      "SIM Card Slot": "Single SIM",
      "Screen Size": "6.1 in",
      "Seller Notes": "“This item is in fair condition, showing signs of use from normal wear. It is backed by a 1 year ...",
      "Storage Capacity": "128 GB",
      "Style": "Bar",
      "UPC": "659455878421"
    },
    "seller": {
      "username": "wireless-source",
      "positive_percentage": 97.7,
      "feedback_score": 27453,
      "store_slug": "wirelesssource"
    },
    "ends_at": "2027-01-12 20:55:43",
    "watchers": 91,
    "stock": 10,
    "sold_count": 10,
    "buying_format": "fixed_price",
    "has_best_offer": false,
    "has_variations": false,
    "description_url": "https://itm.ebaydesc.com/itmdesc/287070621317?t=1793485360000&category=9355&seller=wireless-source&excSoj=1&ver=1&excTrk=1&lsite=0&ittenable=true&domain=ebay.com&descgauge=1&cspheader=1&oneClk=2&secureDesc=1&lang=en",
    "listing_status": "active",
    "images": [
      "https://i.ebayimg.com/images/g/o0MAAeSwNL5pZV~E/s-l1600.jpg",
      "https://i.ebayimg.com/images/g/m~MAAeSweMVpZV~H/s-l1600.jpg",
      "https://i.ebayimg.com/images/g/5A4AAeSwzTppZV~L/s-l1600.jpg"
    ],
    "ship_to": {
      "country": "USA",
      "country_code": "US",
      "zipcode": "20147"
    },
    "shipping_status": "ok",
    "shipping": {
      "cost": 0.0,
      "currency": "USD",
      "country": "USA",
      "is_free": true
    },
    "return_policy": {
      "window_days": 30,
      "method": "ReturnByMail"
    },
    "bid_count": null,
    "current_bid": null,
    "options": [],
    "description": null,
    "condition_descriptors": null
  }
}
```
