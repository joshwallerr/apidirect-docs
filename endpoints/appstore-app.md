# App Store App Details

Get one App Store app by its app ID. Returns the title, developer, price, rating with the star histogram, categories, version, release notes, size, languages and screenshots, with optional EU seller contact details.

## Endpoint

```
GET /v1/appstore/app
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
| `include_seller` | No | Set to true to add the EU seller's name, trader status, email, phone and address |
| `seller_country` | No | EU storefront to read the seller details from, as a 2-letter code (e.g. `de`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `store` | string | Store (`apple`) |
| `app` | object | The app |
| `app.store` | string | Store (`apple`) |
| `app.app_id` | string | App Store app ID |
| `app.bundle_id` | string | Bundle ID (e.g. `com.spotify.client`) |
| `app.title` | string | App title |
| `app.developer` | string | Developer name |
| `app.developer_email` | string | Developer contact email |
| `app.developer_website` | string | Developer's website |
| `app.rating` | number | Average star rating, 1 to 5 |
| `app.rating_count` | integer | Number of star ratings |
| `app.histogram` | object | Number of star ratings at each star level |
| `app.histogram.5` | integer | Number of 5-star ratings |
| `app.histogram.4` | integer | Number of 4-star ratings |
| `app.histogram.3` | integer | Number of 3-star ratings |
| `app.histogram.2` | integer | Number of 2-star ratings |
| `app.histogram.1` | integer | Number of 1-star ratings |
| `app.histogram.total` | integer | Total star ratings in the histogram |
| `app.current_version_score` | number | Average star rating for the current version |
| `app.current_version_rating_count` | integer | Number of star ratings for the current version |
| `app.price` | number | Price in `currency` |
| `app.currency` | string | Currency code (e.g. `USD`) |
| `app.is_free` | boolean | Whether the app is free |
| `app.content_rating` | string | Age rating (e.g. `12+`) |
| `app.description` | string | App description |
| `app.release_notes` | string | Release notes for the current version |
| `app.released` | string | Date and time first released (UTC) |
| `app.updated` | string | Date and time of the latest update (UTC) |
| `app.version` | string | Current version |
| `app.size_bytes` | integer | App size in bytes |
| `app.min_os` | string | Minimum OS version required |
| `app.languages` | array | Supported languages, as 2-letter codes (e.g. `EN`) |
| `app.screenshots` | array | Screenshot URLs |
| `app.icon_url` | string | App icon URL |
| `app.url` | string | App Store URL of the app |
| `app.categories` | array | Category names (e.g. `Music`) |
| `app.developer_store_url` | string | URL of the developer's App Store page |
| `app.seller_name` | string | Seller name shown on EU storefronts |
| `app.seller_is_trader` | boolean | Whether the seller has declared trader status in the EU |
| `app.seller_email` | string | Seller's contact email |
| `app.seller_phone` | string | Seller's phone number |
| `app.seller_address` | string | Seller's address |
| `app.seller_storefront` | string | EU storefront of the seller details (e.g. `de`) |
| `country` | string | Storefront country code (e.g. `us`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/appstore/app?app_id=324684580" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/appstore/app",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"app_id": "324684580"}
)
print(response.json())
```

## Example Response

```json
{
  "store": "apple",
  "app": {
    "store": "apple",
    "app_id": "324684580",
    "bundle_id": "com.spotify.client",
    "title": "Spotify: Music and Podcasts",
    "developer": "Spotify",
    "developer_email": null,
    "developer_website": "https://www.spotify.com/",
    "rating": 4.76659,
    "rating_count": 43817086,
    "histogram": {
      "5": 38363998,
      "4": 3076690,
      "3": 986996,
      "2": 397473,
      "1": 996521,
      "total": 43821678
    },
    "current_version_score": 4.76659,
    "current_version_rating_count": 43817086,
    "price": 0.0,
    "currency": "USD",
    "is_free": true,
    "content_rating": "12+",
    "description": "With the Spotify app, you can explore an extensive library of music and podcasts for free. Curate the best playlists and stream millions of free songs, albums, and original podcasts on your phone or tablet. Subscribe to Spotify Premium to download and listen offline wherever you are, and unlock our catalog of audiobooks.\n\nWhy choose Spotify as your go-to music and podcast app? Here, you can:\n• Listen to over 100 million songs and 6 million podcast titles\n• Explore our selection of specially-craf…",
    "release_notes": "We’re always making changes and improvements to Spotify. To make sure you don’t miss a thing, just keep your Updates turned on.",
    "released": "2011-07-14 11:22:37",
    "updated": "2026-12-17 07:12:30",
    "version": "9.2.10",
    "size_bytes": 343387136,
    "min_os": "16.1",
    "languages": [
      "AF",
      "AM",
      "AR"
    ],
    "screenshots": [
      "https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/7a/19/9d/7a199d58-be0e-4ffb-2b02-3925792502ee/IOS_-_6.9_U201d_-__S01_-_EN_U0028US_U0029__U00281_U0029.png/320x480bb.jpg",
      "https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/22/cd/77/22cd77c0-749a-bc7e-d368-e4649863cc53/IOS_-_6.9_U201d_-__S02_-_EN_U0028US_U0029.png/320x480bb.jpg",
      "https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/16/31/45/16314539-f1df-97ad-9983-ad30c3f82505/IOS_-_6.9_U201d_-__S03_-_EN_U0028US_U0029.png/320x480bb.jpg"
    ],
    "icon_url": "https://is1-ssl.mzstatic.com/image/thumb/Purple221/v4/b6/7e/e9/b67ee97c-2d08-5e8d-b010-730e05436421/AppIcon-0-0-1x_U007epad-0-1-0-0-85-220.png/512x512bb.jpg",
    "url": "https://apps.apple.com/us/app/spotify-music-and-podcasts/id324684580?uo=4",
    "categories": [
      "Music",
      "Entertainment"
    ],
    "developer_store_url": "https://apps.apple.com/us/developer/spotify/id324684583",
    "seller_name": null,
    "seller_is_trader": null,
    "seller_email": null,
    "seller_phone": null,
    "seller_address": null,
    "seller_storefront": null
  },
  "country": "us"
}
```
