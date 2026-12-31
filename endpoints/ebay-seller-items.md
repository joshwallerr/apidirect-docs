# eBay Seller Items

Get an eBay seller's active listings by username or profile URL. Returns price, condition, buying format, shipping, units sold and image for each item. Filters by category, condition, price range, free shipping, returns and item location.

## Endpoint

```
GET /v1/ebay/seller/items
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
| `username` | Yes | eBay seller username or profile URL (e.g. `musicmagpie`) |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 240 results |
| `country` | No | eBay site to use: us (default), gb, de, au, ca, fr, it, es, nl, at, ch, ie, pl |
| `sort_by` | No | Sort order: relevance (default), newest, ending_soonest, lowest_price, highest_price |
| `condition` | No | Item condition: new, open_box, refurbished, used, for_parts |
| `category` | No | Category ID from `/v1/ebay/categories` (e.g. `625`) |
| `min_price` | No | Lowest price to include, in the site's currency |
| `max_price` | No | Highest price to include, in the site's currency |
| `free_shipping` | No | Set to true to return only listings with free shipping |
| `returns_accepted` | No | Set to true to return only listings that accept returns |
| `best_offer` | No | Set to true to return only listings that accept Best Offers |
| `item_location` | No | Where the item is: `domestic`, `regional` (North America on `us` and `ca`, the European Union on European sites) or `worldwide` |
| `pickup_zipcode` | No | UK postcode to search around for items to collect in person, for country `gb` only (e.g. `SW1A 1AA`) |
| `pickup_radius` | No | Distance from `pickup_zipcode` in miles: 10, 25 (default), 50, 100, 200, 500 |
| `zipcode` | No | Postal code to calculate shipping costs for, in the eBay site's country (e.g. `10001`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `items` | array | Array of the seller's active listings |
| `items[].item_id` | string | eBay item ID |
| `items[].title` | string | Item title |
| `items[].price_text` | string | Price as displayed |
| `items[].price` | number | Item price |
| `items[].price_max` | number | Highest price of a listing with variations (`price` is then the lowest) |
| `items[].currency` | string | Currency code of the price |
| `items[].condition` | string | Item condition (e.g. `Used`) |
| `items[].subtitles` | array | Subtitle lines shown under the title |
| `items[].buying_format_text` | string | Buying format or number of bids as displayed (e.g. `Buy It Now`, `2 bids`) |
| `items[].buying_format` | string | Buying format: `buy_it_now`, `best_offer` or `auction` |
| `items[].shipping_text` | string | Shipping cost and delivery as displayed (e.g. `Free delivery`) |
| `items[].location` | string | Where the item is located |
| `items[].image_url` | string | Main image URL |
| `items[].url` | string | Item page URL |
| `items[].seller` | object | The seller |
| `items[].seller.username` | string | Seller's eBay username |
| `items[].seller.positive_percentage` | number | Percent of the seller's feedback that is positive |
| `items[].seller.feedback_score` | integer | Seller's feedback score, rounded as displayed |
| `items[].seller.is_top_rated_plus` | boolean | Whether the listing has the Top Rated Plus badge |
| `items[].sold_text` | string | Number of units sold as displayed (e.g. `1,814 sold`) |
| `items[].stock_text` | string | Stock note as displayed (e.g. `Last one`) |
| `items[].rating` | number | Average product rating out of 5 |
| `username` | string | Seller's eBay username |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/ebay/seller/items?username=musicmagpie" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/ebay/seller/items",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "musicmagpie"}
)
print(response.json())
```

## Example Response

```json
{
  "items": [
    {
      "item_id": "291190983135",
      "title": "Various Artists : Trance Masters CD Value Guaranteed from eBay’s biggest seller!",
      "price_text": "$4.43",
      "price": 4.43,
      "price_max": null,
      "currency": "USD",
      "condition": "Pre-Owned",
      "subtitles": [
        "Great Prices & Quality from musicMagpie. 10m+ Feedbacks"
      ],
      "buying_format_text": "Buy It Now",
      "buying_format": "buy_it_now",
      "shipping_text": "+$5.08 delivery",
      "location": "United Kingdom",
      "image_url": "https://i.ebayimg.com/images/g/6sEAAOSwo6FjRFTV/s-l500.webp",
      "url": "https://www.ebay.com/itm/291190983135",
      "seller": {
        "username": "musicmagpie",
        "positive_percentage": 98.9,
        "feedback_score": 14200000,
        "is_top_rated_plus": null
      },
      "sold_text": "735 sold",
      "stock_text": "Last one",
      "rating": 4.5
    },
    {
      "item_id": "291660935588",
      "title": "Prince: Live at the Aladdin, Las Vegas DVD (2003) cert E FREE Shipping, Save £s",
      "price_text": "$5.77",
      "price": 5.77,
      "price_max": null,
      "currency": "USD",
      "condition": "Pre-Owned",
      "subtitles": [
        "Great Prices & Quality from musicMagpie. 10m+ Feedbacks"
      ],
      "buying_format_text": "Buy It Now",
      "buying_format": "buy_it_now",
      "shipping_text": "+$3.81 delivery",
      "location": "United Kingdom",
      "image_url": "https://i.ebayimg.com/images/g/c1wAAOSwDrVbEYL6/s-l500.webp",
      "url": "https://www.ebay.com/itm/291660935588",
      "seller": {
        "username": "musicmagpie",
        "positive_percentage": 98.9,
        "feedback_score": 14200000,
        "is_top_rated_plus": null
      },
      "sold_text": "117 sold",
      "stock_text": "Last one",
      "rating": 5.0
    }
  ],
  "username": "musicmagpie",
  "sort_by": "relevance",
  "pages": 1,
  "count": 240
}
```
