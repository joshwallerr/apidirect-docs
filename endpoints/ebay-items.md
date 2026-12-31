# eBay Item Search

Search active eBay listings by keyword. Returns price, condition, buying format, shipping, location, units sold, image and seller for each item. Filters by category, condition, price range, buying format, free shipping, returns and item location, on 13 eBay sites.

## Endpoint

```
GET /v1/ebay/items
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
| `page` | No | Page number, 1-68 (default: 1). Each page returns up to 240 results |
| `country` | No | eBay site to use: us (default), gb, de, au, ca, fr, it, es, nl, at, ch, ie, pl |
| `sort_by` | No | Sort order: relevance (default), newest, ending_soonest, lowest_price, highest_price |
| `condition` | No | Item condition: new, open_box, refurbished, used, for_parts |
| `category` | No | Category ID from `/v1/ebay/categories` (e.g. `625`) |
| `min_price` | No | Lowest price to include, in the site's currency |
| `max_price` | No | Highest price to include, in the site's currency |
| `buy_it_now` | No | Set to true to return only Buy It Now listings |
| `auction` | No | Set to true to return only auctions |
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
| `items` | array | Array of matching items |
| `items[].item_id` | string | eBay item ID |
| `items[].title` | string | Item title |
| `items[].price_text` | string | Price as displayed |
| `items[].price` | number | Item price |
| `items[].price_max` | number | Highest price of a listing with variations (`price` is then the lowest) |
| `items[].currency` | string | Currency code of the price |
| `items[].condition` | string | Item condition (e.g. `Used`) |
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
| `items[].has_best_offer` | boolean | Whether the listing takes Best Offers |
| `items[].rating` | number | Average product rating out of 5 |
| `items[].subtitles` | array | Subtitle lines shown under the title |
| `items[].stock_text` | string | Stock note as displayed (e.g. `Last one`) |
| `query` | string | Search keyword |
| `sort_by` | string | Sort order used |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/ebay/items?query=wireless%20earbuds" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/ebay/items",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "wireless earbuds"}
)
print(response.json())
```

## Example Response

```json
{
  "items": [
    {
      "item_id": "134647981777",
      "title": "Beats Studio Buds+ Plus True Wireless Replacement Earbuds Left Right Side Case",
      "price_text": "$29.99",
      "price": 29.99,
      "price_max": 45.99,
      "currency": "USD",
      "condition": "Very Good - Refurbished",
      "buying_format_text": "Buy It Now",
      "buying_format": "buy_it_now",
      "shipping_text": "Free delivery in 2-4 days",
      "location": "United States",
      "image_url": "https://i.ebayimg.com/images/g/yO0AAOSwVGRm15Zh/s-l500.webp",
      "url": "https://www.ebay.com/itm/134647981777",
      "seller": {
        "username": "openbx",
        "positive_percentage": 99.7,
        "feedback_score": 40100,
        "is_top_rated_plus": true
      },
      "sold_text": "428+ sold",
      "has_best_offer": null,
      "rating": 4.5,
      "subtitles": null,
      "stock_text": null
    },
    {
      "item_id": "389405556111",
      "title": "Apple AirPods 3rd Generation White w/ MagSafe Charging Case MME73AM/A",
      "price_text": "$59.00",
      "price": 59.0,
      "price_max": null,
      "currency": "USD",
      "condition": "Good - Refurbished",
      "buying_format_text": "Buy It Now",
      "buying_format": "buy_it_now",
      "shipping_text": "Free delivery in 1-2 days",
      "location": "United States",
      "image_url": "https://i.ebayimg.com/images/g/3WcAAeSwLrFpSijH/s-l500.webp",
      "url": "https://www.ebay.com/itm/389405556111",
      "seller": {
        "username": "preownedtech",
        "positive_percentage": 99.6,
        "feedback_score": 120800,
        "is_top_rated_plus": true
      },
      "sold_text": "588 sold",
      "has_best_offer": null,
      "rating": 4.5,
      "subtitles": null,
      "stock_text": "Last one"
    }
  ],
  "query": "wireless earbuds",
  "sort_by": "relevance",
  "page": 1,
  "count": 240
}
```
