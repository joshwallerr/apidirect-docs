# App Store Top Charts

Get an App Store chart for a storefront country: top free, top paid, top grossing or new apps, for iPhone or iPad, optionally in one category. Returns up to 100 apps in chart order with rating, rating count, price and category.

## Endpoint

```
GET /v1/appstore/top-charts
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
| `chart` | No | Chart to return: top_free (default), top_paid, top_grossing, new_free, new_paid, new |
| `category` | No | Category ID to filter the chart by, from Categories (e.g. `6014` for Games) |
| `device` | No | Device the chart is for: iphone (default), ipad |
| `country` | No | App Store storefront country, as a 2-letter code (e.g. `gb`) (default: us) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `apps` | array | Array of apps in the chart, in rank order |
| `apps[].store` | string | Store (`apple`) |
| `apps[].app_id` | string | App Store app ID |
| `apps[].title` | string | App title |
| `apps[].developer` | string | Developer name |
| `apps[].rating` | number | Average star rating, 1 to 5 |
| `apps[].rating_count` | integer | Number of star ratings |
| `apps[].price` | number | Price in `currency` |
| `apps[].is_free` | boolean | Whether the app is free |
| `apps[].currency` | string | Currency code (e.g. `USD`) |
| `apps[].category` | string | Primary category name |
| `apps[].content_rating` | string | Age rating (e.g. `12+`) |
| `apps[].icon_url` | string | App icon URL |
| `apps[].url` | string | App Store URL of the app |
| `apps[].rank` | integer | Position in the list, from 1 |
| `store` | string | Store (`apple`) |
| `category` | string | Category ID the chart is filtered by |
| `count` | integer | Number of results returned |
| `chart` | string | Chart returned (e.g. `top_free`) |
| `country` | string | Storefront country code (e.g. `us`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/appstore/top-charts?chart=top_free" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/appstore/top-charts",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"chart": "top_free"}
)
print(response.json())
```

## Example Response

```json
{
  "apps": [
    {
      "store": "apple",
      "app_id": "6767364919",
      "title": "Trump Accounts: Official App",
      "developer": "U.S. Department of the Treasury",
      "rating": 4.9,
      "rating_count": 69190,
      "price": 0.0,
      "is_free": true,
      "currency": "USD",
      "category": "Finance",
      "content_rating": "17+",
      "icon_url": "https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/d1/b6/e5/d1b6e56e-2572-85a1-5f58-f2bd0190f7c9/AppIcon-0-0-1x_U007ephone-0-1-0-85-220.png/100x100bb.png",
      "url": "https://apps.apple.com/us/app/trump-accounts-official-app/id6767364919?uo=2",
      "rank": 1
    },
    {
      "store": "apple",
      "app_id": "6760173601",
      "title": "Muse from Meta",
      "developer": "Meta Platforms, Inc.",
      "rating": 4.8,
      "rating_count": 1213486,
      "price": 0.0,
      "is_free": true,
      "currency": "USD",
      "category": "Productivity",
      "content_rating": "17+",
      "icon_url": "https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/93/12/34/93123493-6c45-4597-fb82-2ac462a0cf41/HatchAppIconPublic-0-0-1x_U007epad-0-1-0-sRGB-85-220.png/100x100bb.png",
      "url": "https://apps.apple.com/us/app/muse-from-meta/id6760173601?uo=2",
      "rank": 2
    }
  ],
  "store": "apple",
  "category": null,
  "count": 100,
  "chart": "top_free",
  "country": "us"
}
```
