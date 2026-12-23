# App Store Bulk App Details

Get up to 200 App Store apps in one request by app ID. Returns each app's full record in request order: title, developer, price, rating, categories, version, release notes, release and update dates, size and screenshots.

## Endpoint

```
GET /v1/appstore/apps/bulk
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
| `app_ids` | Yes | App Store app IDs, comma-separated, up to 200 (e.g. `324684580,310633997`) |
| `country` | No | App Store storefront country, as a 2-letter code (e.g. `gb`) (default: us) |
| `include_seller` | No | Set to true to add each app's developer contact email |
| `seller_country` | No | EU storefront to read the seller details from, as a 2-letter code (e.g. `de`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `apps` | array | Array of results, one per app ID, in request order |
| `apps[].store` | string | Store (`apple`) |
| `apps[].app_id` | string | App Store app ID |
| `apps[].country` | string | Storefront country code (e.g. `us`) |
| `apps[].app` | object | The app |
| `apps[].app.store` | string | Store (`apple`) |
| `apps[].app.app_id` | string | App Store app ID |
| `apps[].app.bundle_id` | string | Bundle ID (e.g. `com.spotify.client`) |
| `apps[].app.title` | string | App title |
| `apps[].app.developer` | string | Developer name |
| `apps[].app.developer_email` | string | Developer contact email |
| `apps[].app.developer_website` | string | Developer's website |
| `apps[].app.rating` | number | Average star rating, 1 to 5 |
| `apps[].app.rating_count` | integer | Number of star ratings |
| `apps[].app.current_version_score` | number | Average star rating for the current version |
| `apps[].app.current_version_rating_count` | integer | Number of star ratings for the current version |
| `apps[].app.price` | number | Price in `currency` |
| `apps[].app.currency` | string | Currency code (e.g. `USD`) |
| `apps[].app.is_free` | boolean | Whether the app is free |
| `apps[].app.content_rating` | string | Age rating (e.g. `12+`) |
| `apps[].app.description` | string | App description |
| `apps[].app.release_notes` | string | Release notes for the current version |
| `apps[].app.released` | string | Date and time first released (UTC) |
| `apps[].app.updated` | string | Date and time of the latest update (UTC) |
| `apps[].app.version` | string | Current version |
| `apps[].app.size_bytes` | integer | App size in bytes |
| `apps[].app.min_os` | string | Minimum OS version required |
| `apps[].app.languages` | array | Supported languages, as 2-letter codes (e.g. `EN`) |
| `apps[].app.screenshots` | array | Screenshot URLs |
| `apps[].app.icon_url` | string | App icon URL |
| `apps[].app.url` | string | App Store URL of the app |
| `apps[].app.categories` | array | Category names (e.g. `Music`) |
| `apps[].app.developer_store_url` | string | URL of the developer's App Store page |
| `apps[].status` | string | `COMPLETE`, or `NOT_FOUND` for an ID with no app in the storefront |
| `summary` | object | Totals for the request |
| `summary.action` | string | Request type (`bulkAppDetails`) |
| `summary.stores` | array | Stores included (`apple`) |
| `summary.countries` | array | Storefront country codes requested |
| `summary.requested` | integer | Number of app IDs requested |
| `summary.found` | integer | Number of apps found |
| `summary.not_found` | integer | Number of app IDs with no app found |
| `summary.total_apps` | integer | Number of apps returned |
| `summary.by_store` | object | Number of apps returned, by store |
| `summary.by_store.apple` | integer | Number of App Store apps returned |
| `kind` | string | Response type (`discovery`) |
| `apps[].app.seller_name` | string | Seller name shown on EU storefronts |
| `apps[].app.seller_is_trader` | boolean | Whether the seller has declared trader status in the EU |
| `apps[].app.seller_email` | string | Seller's contact email |
| `apps[].app.seller_phone` | string | Seller's phone number |
| `apps[].app.seller_address` | string | Seller's address |
| `apps[].app.seller_storefront` | string | EU storefront of the seller details (e.g. `de`) |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/appstore/apps/bulk?app_ids=324684580%2C310633997" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/appstore/apps/bulk",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"app_ids": "324684580,310633997"}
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
      "country": "us",
      "app": {
        "store": "apple",
        "app_id": "324684580",
        "bundle_id": "com.spotify.client",
        "title": "Spotify: Music and Podcasts",
        "developer": "Spotify",
        "developer_email": null,
        "developer_website": "https://www.spotify.com/",
        "rating": 4.76657,
        "rating_count": 43821678,
        "current_version_score": 4.76657,
        "current_version_rating_count": 43821678,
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
      "status": "COMPLETE"
    }
  ],
  "summary": {
    "action": "bulkAppDetails",
    "stores": [
      "apple"
    ],
    "countries": [
      "us"
    ],
    "requested": 2,
    "found": 2,
    "not_found": 0,
    "total_apps": 2,
    "by_store": {
      "apple": 2
    }
  },
  "kind": "discovery",
  "count": 2
}
```
