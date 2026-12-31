# eBay Sold Item Details

Get the sale record of an eBay item by URL or item ID. Returns whether it sold, the date and time sold, the final price, number of bids, buying format, condition, item specifics, images and seller.

## Endpoint

```
GET /v1/ebay/item/sold
```

**Price:** $0.0075 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.0075 |
| 10,001 to 50,000 | $0.0065 |
| 50,001 to 250,000 | $0.0055 |
| 250,001 to 1,000,000 | $0.0045 |
| Over 1,000,000 | $0.003 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `url` | Yes | eBay item URL or item ID (e.g. `287070621317`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `item` | object | The item |
| `item.item_id` | string | eBay item ID |
| `item.title` | string | Item title |
| `item.url` | string | Item page URL |
| `item.listing_status` | string | Listing status: `active` or `ended` |
| `item.is_sold` | boolean | Whether the listing ended in a sale |
| `item.status_text` | string | Outcome of the listing as displayed (e.g. `Item sold on Thu, Dec 24 at 6:06 PM.`) |
| `item.sold_at` | string | Date and time sold (UTC) |
| `item.ended_at` | string | Date and time the listing ended (UTC) |
| `item.started_at` | string | Date and time the listing started (UTC) |
| `item.price` | number | Final price, or the asking price of an active listing |
| `item.currency` | string | Currency code of the price |
| `item.price_type` | string | What `price` holds: `final` or `current_asking` |
| `item.sold_count` | integer | Number of units sold |
| `item.buying_format` | string | Buying format: `fixed_price` or `auction` |
| `item.bid_count` | integer | Number of bids |
| `item.has_best_offer` | boolean | Whether the listing takes Best Offers |
| `item.has_reserve` | boolean | Whether the auction has a reserve price |
| `item.marketplace` | string | eBay site the item was listed on (e.g. `EBAY_US`) |
| `item.seller` | object | The seller |
| `item.seller.username` | string | Seller's eBay username |
| `item.seller.url` | string | Seller's profile URL |
| `item.condition` | string | Item condition (e.g. `Used`) |
| `item.location` | string | Where the item is located |
| `item.shipping_text` | string | Shipping terms as displayed |
| `item.brand` | string | Brand name |
| `item.mpn` | string | Manufacturer part number |
| `item.category_path` | array | Category names from the top level down |
| `item.item_specifics` | object | Item specifics as name and value pairs |
| `item.images` | array | Image URLs |
| `item.converted_price` | number | Price in `converted_currency` |
| `item.converted_currency` | string | Currency code of the converted price |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/ebay/item/sold?url=801055261938" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/ebay/item/sold",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "801055261938"}
)
print(response.json())
```

## Example Response

```json
{
  "item": {
    "item_id": "801055261938",
    "title": "NobleSpirit VINTAGE 1900s Kodak Folding Fim Camera Lot (untested) #5",
    "url": "https://www.ebay.com/itm/801055261938",
    "listing_status": "ended",
    "is_sold": true,
    "status_text": "Item sold on Thu, Dec 24 at 6:06 PM.",
    "sold_at": "2026-12-25 02:06:10",
    "ended_at": "2026-12-25 02:06:10",
    "started_at": "2026-12-18 02:06:10",
    "price": 107.5,
    "currency": "USD",
    "price_type": "final",
    "sold_count": null,
    "buying_format": "auction",
    "bid_count": 16,
    "has_best_offer": false,
    "has_reserve": false,
    "marketplace": "EBAY_US",
    "seller": {
      "username": "noblespirit",
      "url": "https://www.ebay.com/usr/noblespirit"
    },
    "condition": "Used",
    "location": "Concord, New Hampshire, United States",
    "shipping_text": "US $24.00 delivery in 2–4 days Get it between Thu, Dec 31 and Mon, Jan 4 to 20147 .",
    "brand": null,
    "mpn": null,
    "category_path": [
      "Electronics",
      "Cameras & Photo",
      "Mixed Lots"
    ],
    "item_specifics": {
      "Condition": "Used: An item that has been used previously. The item may have some signs of cosmetic wear, but is ...",
      "Items Included": "Film Camera",
      "UPC": "Does not apply"
    },
    "images": [
      "https://i.ebayimg.com/images/g/ghcAAeSwEJdrJJUY/s-l1600.webp",
      "https://i.ebayimg.com/images/g/T94AAeSwwcdrJJUX/s-l1600.webp",
      "https://i.ebayimg.com/images/g/GoMAAeSwk-9rJJUX/s-l1600.webp"
    ],
    "converted_price": null,
    "converted_currency": null
  }
}
```
