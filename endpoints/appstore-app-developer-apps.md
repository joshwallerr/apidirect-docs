# App Store Developer Apps

Get all the App Store apps published by the developer of a given app. Returns each app's title, rating, rating count, price, category, age rating and App Store URL.

## Endpoint

```
GET /v1/appstore/app/developer-apps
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
| `app_id` | Yes | App Store app ID, the number after `id` in the app's URL (e.g. `324684580`) |
| `country` | No | App Store storefront country, as a 2-letter code (e.g. `gb`) (default: us) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `apps` | array | Array of the developer's apps |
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
| `app_id` | string | App Store app ID |
| `count` | integer | Number of results returned |
| `country` | string | Storefront country code (e.g. `us`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/appstore/app/developer-apps?app_id=324684580" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/appstore/app/developer-apps",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"app_id": "324684580"}
)
print(response.json())
```

## Example Response

```json
{
  "apps": [
    {
      "store": "apple",
      "app_id": "324684580",
      "title": "Spotify: Music and Podcasts",
      "developer": "Spotify",
      "rating": 4.76657,
      "rating_count": 43821678,
      "price": 0.0,
      "is_free": true,
      "currency": "USD",
      "category": "Music",
      "content_rating": "12+",
      "icon_url": "https://is1-ssl.mzstatic.com/image/thumb/Purple221/v4/b6/7e/e9/b67ee97c-2d08-5e8d-b010-730e05436421/AppIcon-0-0-1x_U007epad-0-1-0-0-85-220.png/100x100bb.jpg",
      "url": "https://apps.apple.com/us/app/spotify-music-and-podcasts/id324684580?uo=4",
      "rank": 1
    },
    {
      "store": "apple",
      "app_id": "1056182234",
      "title": "Spotify for Creators",
      "developer": "Spotify",
      "rating": 4.84357,
      "rating_count": 117793,
      "price": 0.0,
      "is_free": true,
      "currency": "USD",
      "category": "News",
      "content_rating": "12+",
      "icon_url": "https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/42/91/71/42917106-a867-1179-9359-7eada5d6c211/AppIcon-0-0-1x_U007epad-0-1-0-0-85-220.png/100x100bb.jpg",
      "url": "https://apps.apple.com/us/app/spotify-for-creators/id1056182234?uo=4",
      "rank": 2
    }
  ],
  "store": "apple",
  "app_id": "324684580",
  "count": 4,
  "country": "us"
}
```
