# eBay Daily Deals

Get the items on eBay's Daily Deals page for one of 10 eBay sites. Returns the deal price, the price before the discount, shipping, image and URL for each item.

## Endpoint

```
GET /v1/ebay/deals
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
| `country` | No | eBay site to use: us (default), gb, de, au, ca, it, es, at, ch, pl |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `items` | array | Array of deals |
| `items[].item_id` | string | eBay item ID |
| `items[].title` | string | Item title |
| `items[].price_text` | string | Price as displayed |
| `items[].price` | number | Deal price |
| `items[].currency` | string | Currency code of the price |
| `items[].shipping_text` | string | Shipping cost as displayed (e.g. `Free shipping`) |
| `items[].image_url` | string | Main image URL |
| `items[].url` | string | Item page URL |
| `items[].original_price` | number | Price before the discount |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/ebay/deals" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/ebay/deals",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "items": [
    {
      "item_id": "172497053020",
      "title": "Men's Heavy Weight Regular Fleece Lined Zip Up Hoodie Sweater Jacket",
      "price_text": "$20.06",
      "price": 20.06,
      "currency": "USD",
      "shipping_text": "Free shipping",
      "image_url": "https://i.ebayimg.com/images/g/Vu8AAeSwNdtqocXr/s-l400.jpg",
      "url": "https://www.ebay.com/itm/172497053020",
      "original_price": 34.0
    },
    {
      "item_id": "186127911686",
      "title": "Ultra Pro: 9-Pocket Platinum Binder Pages - 100 count 81320",
      "price_text": "$22.99",
      "price": 22.99,
      "currency": "USD",
      "shipping_text": "Free shipping",
      "image_url": "https://i.ebayimg.com/images/g/~DYAAOSw38RmUHGV/s-l300.jpg",
      "url": "https://www.ebay.com/itm/186127911686",
      "original_price": 23.83
    }
  ],
  "count": 102
}
```
