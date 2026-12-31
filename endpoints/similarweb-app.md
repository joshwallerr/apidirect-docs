# Similarweb App Details

Get a Google Play or App Store app's Similarweb data by URL or app ID. Returns developer, category, rating, store and usage ranks with daily history, the countries where it ranks highest, audience interests and competing apps for the US, Germany or Brazil.

## Endpoint

```
GET /v1/similarweb/app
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
| `url` | Yes | Google Play or App Store URL, package name (e.g. `com.spotify.music`) or App Store ID (e.g. `1095459556`) |
| `store` | No | App store the app is in: google, apple |
| `country` | No | Country the ranks are for: us (default), de, br |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `app` | object | The app |
| `app.app_id` | string | Google Play package name or App Store ID |
| `app.store` | string | App store (`google` or `apple`) |
| `app.title` | string | App name |
| `app.url` | string | Similarweb page URL |
| `app.developer` | string | Developer name |
| `app.category_id` | string | App store category (e.g. `music-audio`) |
| `app.price_model` | string | Price model (e.g. `free`) |
| `app.icon_url` | string | App icon URL |
| `app.screenshot_url` | string | Screenshot URL |
| `app.description` | string | App description |
| `app.rating` | number | Average rating out of 5 |
| `app.last_release_date` | string | Date of the latest release |
| `app.snapshot_date` | string | Day the ranks are from |
| `app.ranks` | object | Current ranks in the requested country |
| `app.ranks.store_rank` | integer | Rank in the app store chart |
| `app.ranks.category_store_rank` | integer | Store rank within the app's category |
| `app.ranks.usage_rank` | integer | Similarweb usage rank |
| `app.ranks.category_usage_rank` | integer | Similarweb usage rank within the app's category |
| `app.category_store_rank_change` | integer | Places moved in the category store rank since the previous day; positive is up |
| `app.rank_history` | array | Ranks by day |
| `app.rank_history[].date` | string | Date |
| `app.rank_history[].store_rank` | integer | Rank in the app store chart |
| `app.rank_history[].category_store_rank` | integer | Store rank within the app's category |
| `app.rank_history[].usage_rank` | integer | Similarweb usage rank |
| `app.rank_history[].category_usage_rank` | integer | Similarweb usage rank within the app's category |
| `app.audience_interests` | array | Other app categories the app's users are interested in |
| `app.audience_interests[].category_id` | string | App store category (e.g. `productivity`) |
| `app.audience_interests[].affinity` | number | Affinity of the app's users for the category, from 0 to 1 |
| `app.audience_interests[].app_count` | integer | Number of apps in the category that interest the app's users |
| `app.audience_interests[].top_apps` | array | Top apps in the category among the app's users |
| `app.audience_interests[].top_apps[].app_id` | string | Google Play package name or App Store ID |
| `app.audience_interests[].top_apps[].title` | string | App name |
| `app.competitors` | array | Competing apps |
| `app.competitors[].app_id` | string | Google Play package name or App Store ID |
| `app.competitors[].title` | string | App name |
| `app.competitors[].developer` | string | Developer name |
| `app.competitors[].icon_url` | string | App icon URL |
| `app.countries_available` | array | 2-letter codes of the countries available for the app |
| `app.top_countries` | object | Countries where the app ranks highest |
| `app.top_countries.store_rank` | array | Countries with the highest store rank |
| `app.top_countries.store_rank[].country` | string | 2-letter country code |
| `app.top_countries.store_rank[].rank` | integer | Store rank in the country |
| `app.top_countries.store_rank[].rank_change` | integer | Places moved in the store rank; positive is up |
| `app.top_countries.category_store_rank` | array | Countries with the highest category store rank |
| `app.top_countries.category_store_rank[].country` | string | 2-letter country code |
| `app.top_countries.category_store_rank[].rank` | integer | Category store rank in the country |
| `app.top_countries.category_store_rank[].rank_change` | integer | Places moved in the category store rank; positive is up |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/app?url=com.spotify.music" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/app",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "com.spotify.music"}
)
print(response.json())
```

## Example Response

```json
{
  "app": {
    "app_id": "com.spotify.music",
    "store": "google",
    "title": "Spotify: Music and Podcasts",
    "url": "https://www.similarweb.com/app/google/com.spotify.music/",
    "developer": "Spotify AB",
    "category_id": "music-audio",
    "price_model": "free",
    "icon_url": "https://play-lh.googleusercontent.com/IzQgYCcnCFCD08GR-3bdtcT8xzOvrNkC84avGT5CwTX2VIqmTmKKJcP_Cd4JoBOdmCMlTndlOzV6hrthg2fOWA=s180",
    "screenshot_url": "https://play-lh.googleusercontent.com/pcsb/AEecphaG_hASwROQamE7HVGdV3koGB3Fj9uu0RoCh--yL--PuNmQLmrsWEuyoUJ8WQcGURjn1aocol2xx0xOmRwf0T0tpERKxHw=w526-h296",
    "description": "With the Spotify music and podcast app, you can play millions of songs, albums and original podcasts for free. We have even added audiobooks, so you can enjoy thousands of stories wherever you are!\n\nStream music and podcasts, listen to audiobooks, discover albums, playlists or even single songs for free on your mobile or tablet. Subscribe to Spotify Premium to download and listen offline wherever you are.\n\nSpotify gives you access to a world of free music, curated playlists, artists, and podcast…",
    "rating": 4.465278,
    "last_release_date": "2026-01-15",
    "snapshot_date": "2026-12-27",
    "ranks": {
      "store_rank": 28,
      "category_store_rank": 1,
      "usage_rank": 29,
      "category_usage_rank": 1
    },
    "category_store_rank_change": 0,
    "rank_history": [
      {
        "date": "2026-11-30",
        "store_rank": 66,
        "category_store_rank": 1,
        "usage_rank": 27,
        "category_usage_rank": 1
      },
      {
        "date": "2026-12-01",
        "store_rank": 83,
        "category_store_rank": 1,
        "usage_rank": 26,
        "category_usage_rank": 1
      }
    ],
    "audience_interests": [
      {
        "category_id": "productivity",
        "affinity": 0.164147,
        "app_count": 109,
        "top_apps": [
          {
            "app_id": "com.google.android.calendar",
            "title": "Google Calendar"
          },
          {
            "app_id": "com.microsoft.office.outlook",
            "title": "Microsoft Outlook"
          }
        ]
      },
      {
        "category_id": "communication",
        "affinity": 0.159987,
        "app_count": 34,
        "top_apps": [
          {
            "app_id": "com.google.android.apps.messaging",
            "title": "Google Messages"
          },
          {
            "app_id": "com.discord",
            "title": "Discord - Talk, Play, Hang Out"
          }
        ]
      }
    ],
    "competitors": [
      {
        "app_id": "com.google.android.apps.youtube.music",
        "title": "YouTube Music",
        "developer": "Google LLC",
        "icon_url": "https://play-lh.googleusercontent.com/MyptZXmcCyF59phIWPsNCfHq6zSO_ojEdw_4rMYYWPOGdikSjqeOXcoszBZ053VYpINe5K7ZR9KV1nkFWgxdOw=s180"
      },
      {
        "app_id": "com.pinterest",
        "title": "Pinterest",
        "developer": "Pinterest",
        "icon_url": "https://play-lh.googleusercontent.com/VExMwhu9Fe5kz72YnPWP6mHrNA5WfgZ-PJMnBnQmXFpLncTAOaaHtK4b8w7b2xxGxtqycDatYslVyNSLucl9QA=s180"
      }
    ],
    "countries_available": [
      "DZ",
      "AZ",
      "AR",
      "AU",
      "AT",
      "BH",
      "BD",
      "AM",
      "BE",
      "BO",
      "BA",
      "BR"
    ],
    "top_countries": null
  }
}
```
