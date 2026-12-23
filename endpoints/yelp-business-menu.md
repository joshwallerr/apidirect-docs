# Yelp Business Menu

Get a restaurant's menu on Yelp by business ID. Returns the menu's sections with each item's name, description, price and photo, plus a link to the menu on the restaurant's own website.

## Endpoint

```
GET /v1/yelp/business/menu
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
| `business_id` | Yes | Yelp business ID (e.g. `mSMZJj2pFvttWLpcDmgrEA`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `sections` | array | Array of menu sections |
| `sections[].section` | string | Section name |
| `sections[].items` | array | Items in the section |
| `sections[].items[].name` | string | Item name |
| `sections[].items[].description` | string | Item description |
| `sections[].items[].price` | string | Price as displayed |
| `sections[].items[].image_url` | string | Item photo URL |
| `section_count` | integer | Number of sections |
| `item_count` | integer | Number of items |
| `menu_available` | boolean | Whether the restaurant has a menu on Yelp |
| `external_menu_url` | string | Link to the menu on the restaurant's own website |
| `slug` | string | Business's Yelp slug, the part of its URL after /biz/ |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/yelp/business/menu?business_id=5uUs2b4bQdS3WS8z16LJKw" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/yelp/business/menu",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"business_id": "5uUs2b4bQdS3WS8z16LJKw"}
)
print(response.json())
```

## Example Response

```json
{
  "sections": [
    {
      "section": "The Pizza Shop by Flour",
      "items": [
        {
          "name": "Classic",
          "description": "Bianco di Napoli Organic Tomatoes | Hand Pulled Mozzarella | Parm",
          "price": "$25.00",
          "image_url": "https://s3-media0.fl.yelpcdn.com/bphoto/K2hjeb_-QvycqiAGtQhzng/60s.jpg"
        },
        {
          "name": "Square",
          "description": "an ode to Di Fara",
          "price": "$34.00",
          "image_url": "https://s3-media0.fl.yelpcdn.com/bphoto/_p1wJj1zGNLL8PWTHC4EFw/60s.jpg"
        }
      ]
    }
  ],
  "section_count": 1,
  "item_count": 5,
  "menu_available": true,
  "external_menu_url": "https://www.flourhoboken.com/menus/",
  "slug": "the-pizza-shop-by-flour-hoboken"
}
```
