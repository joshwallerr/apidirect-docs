# Similarweb Search

Search Similarweb by keyword, brand or domain. Returns matching websites, companies, Google Play apps and App Store apps, each with its description, category and the domain or app ID used by the other endpoints.

## Endpoint

```
GET /v1/similarweb/search
```

**Price:** $0.005 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | Yes | Keyword, brand or domain to search for |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `websites` | array | Array of matching websites |
| `websites[].domain` | string | Website domain |
| `websites[].description` | string | Website description |
| `websites[].category_id` | string | Category ID (e.g. `lifestyle/fashion_and_apparel`) |
| `websites[].favicon` | string | Favicon URL |
| `websites[].desktop_screenshot_url` | string | URL of a desktop screenshot of the website |
| `websites[].mobile_screenshot_url` | string | URL of a mobile screenshot of the website |
| `companies` | array | Matching companies |
| `companies[].domain` | string | Website domain |
| `companies[].name` | string | Company name |
| `companies[].category_id` | string | Category ID (e.g. `lifestyle/fashion_and_apparel`) |
| `companies[].description` | string | Company description |
| `companies[].logo` | string | Logo URL |
| `google_play_apps` | array | Matching Google Play apps |
| `google_play_apps[].app_id` | string | Google Play package name |
| `google_play_apps[].store` | string | App store (`google` or `apple`) |
| `google_play_apps[].title` | string | App name |
| `google_play_apps[].developer` | string | Developer name |
| `google_play_apps[].category_id` | string | Google Play category (e.g. `health-fitness`) |
| `google_play_apps[].description` | string | App description |
| `google_play_apps[].icon_url` | string | App icon URL |
| `google_play_apps[].url` | string | Similarweb page URL |
| `google_play_apps[].screenshots` | array | Screenshot URLs |
| `app_store_apps` | array | Matching App Store apps |
| `app_store_apps[].app_id` | string | App Store ID |
| `app_store_apps[].store` | string | App store (`google` or `apple`) |
| `app_store_apps[].title` | string | App name |
| `app_store_apps[].developer` | string | Developer name |
| `app_store_apps[].category_id` | string | App Store category (e.g. `shopping`) |
| `app_store_apps[].description` | string | App description |
| `app_store_apps[].icon_url` | string | App icon URL |
| `app_store_apps[].url` | string | Similarweb page URL |
| `app_store_apps[].screenshots` | array | Screenshot URLs |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/search?query=spotify" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/search",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "spotify"}
)
print(response.json())
```

## Example Response

```json
{
  "websites": [
    {
      "domain": "spotify.com",
      "description": "Spotify is a digital music service that gives you access to millions of songs.",
      "category_id": "arts_and_entertainment/music",
      "favicon": "https://site-images.similarcdn.com/image?url=spotify.com&t=2&s=1&h=2568efe3e14a060e5353b625cd312e03aa31f963afbffa0453ab53d7b0e11640",
      "desktop_screenshot_url": "https://site-images.similarcdn.com/image?url=spotify.com&t=1&s=1&h=2568efe3e14a060e5353b625cd312e03aa31f963afbffa0453ab53d7b0e11640",
      "mobile_screenshot_url": "https://site-images.similarcdn.com/image?url=spotify.com&t=4&s=1&h=2568efe3e14a060e5353b625cd312e03aa31f963afbffa0453ab53d7b0e11640"
    },
    {
      "domain": "spotify.app.link",
      "description": "Spotify is a digital music service that gives you access to millions of songs.",
      "category_id": "sports/basketball",
      "favicon": "https://site-images.similarcdn.com/image?url=spotify.app.link&t=2&s=1&h=87045d0cbdd29e37bf8d0ce6c22cd895c20e49d53ef99874160f8e47963b9340",
      "desktop_screenshot_url": "https://site-images.similarcdn.com/image?url=spotify.app.link&t=1&s=1&h=87045d0cbdd29e37bf8d0ce6c22cd895c20e49d53ef99874160f8e47963b9340",
      "mobile_screenshot_url": "https://site-images.similarcdn.com/image?url=spotify.app.link&t=4&s=1&h=87045d0cbdd29e37bf8d0ce6c22cd895c20e49d53ef99874160f8e47963b9340"
    }
  ],
  "companies": [
    {
      "domain": "lifeatspotify.com",
      "name": "Spotify AB",
      "category_id": "jobs_and_career",
      "description": "Find answers about applying, interviewing, student opportunities, and work flexibility at Spotify.",
      "logo": "https://static-us-east-1.similarcdn.com/si/company_data/merged_v2/firmographics_logos/3faafad477e704b1bff1c026675aec4ff5ac06fb857ecd0058d3bd5941b80c05.jpg"
    },
    {
      "domain": "spotfypremium.com",
      "name": "Spotify Premium APK",
      "category_id": null,
      "description": "Spotify Premium APK provides a distinctive range of music playlists, audiobooks, podcasts, workout playlists, latest concert information and tickets, free of cost.",
      "logo": null
    }
  ],
  "google_play_apps": [
    {
      "app_id": "com.spotify.music",
      "store": "google",
      "title": "Spotify: Music and Podcasts",
      "developer": "Spotify AB",
      "category_id": "music-audio",
      "description": "With the Spotify music and podcast app, you can play millions of songs, albums and original podcasts for free. We have even added audiobooks, so you can enjoy thousands of stories wherever you are!\n\nStream music and podcasts, listen to audiobooks, discover albums, playlists or even single songs for free on your mobile or tablet. Subscribe to Spotify Premium to download and listen offline wherever you are.\n\nSpotify gives you access to a world of free music, curated playlists, artists, and podcast…",
      "icon_url": "https://play-lh.googleusercontent.com/IzQgYCcnCFCD08GR-3bdtcT8xzOvrNkC84avGT5CwTX2VIqmTmKKJcP_Cd4JoBOdmCMlTndlOzV6hrthg2fOWA=s180",
      "url": "https://www.similarweb.com/app/google-play/com.spotify.music/statistics",
      "screenshots": [
        "https://play-lh.googleusercontent.com/pcsb/AEecphaG_hASwROQamE7HVGdV3koGB3Fj9uu0RoCh--yL--PuNmQLmrsWEuyoUJ8WQcGURjn1aocol2xx0xOmRwf0T0tpERKxHw=w526-h296",
        "https://play-lh.googleusercontent.com/pcsb/AEecphZOkv7M35ePOqpqO-GFASA38pNWnlbbf1eMJbaWhxIgsurq4KuYulDLygek7xnSqGDwH8nbqJJ2_5IUyOMmG0ONhadMwIqY=w526-h296",
        "https://play-lh.googleusercontent.com/pcsb/AEecpha6QHsR4fGHR_dv6w6sAiEioBNkujykGF66tBLQjiFVSbW0C8PDekbxrMM7Oh0O9LH2hXCGthRLESzX2AbSod60Aa6j_g=w526-h296"
      ]
    }
  ],
  "app_store_apps": [
    {
      "app_id": "324684580",
      "store": "apple",
      "title": "Spotify: Music and Podcasts",
      "developer": "Spotify",
      "category_id": "music",
      "description": "With the Spotify app, you can explore an extensive library of music and podcasts for free. Curate the best playlists and stream millions of free songs, albums, and original podcasts on your phone or tablet. Subscribe to Spotify Premium to download and listen offline wherever you are, and unlock our catalog of audiobooks.\n\nWhy choose Spotify as your go-to music and podcast app? Here, you can:\n• Listen to over 100 million songs and 6 million podcast titles\n• Explore our selection of specially-craf…",
      "icon_url": "https://is1-ssl.mzstatic.com/image/thumb/Purple221/v4/b6/7e/e9/b67ee97c-2d08-5e8d-b010-730e05436421/AppIcon-0-0-1x_U007epad-0-1-0-0-85-220.png/175x175bb.jpg",
      "url": "https://www.similarweb.com/app/app-store/324684580/statistics",
      "screenshots": [
        "https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/7a/19/9d/7a199d58-be0e-4ffb-2b02-3925792502ee/IOS_-_6.9_U201d_-__S01_-_EN_U0028US_U0029__U00281_U0029.png/1290x2796.png",
        "https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/22/cd/77/22cd77c0-749a-bc7e-d368-e4649863cc53/IOS_-_6.9_U201d_-__S02_-_EN_U0028US_U0029.png/1290x2796.png",
        "https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/16/31/45/16314539-f1df-97ad-9983-ad30c3f82505/IOS_-_6.9_U201d_-__S03_-_EN_U0028US_U0029.png/1290x2796.png"
      ]
    }
  ]
}
```
