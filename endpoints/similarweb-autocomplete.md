# Similarweb Autocomplete

Get Similarweb's suggestions for the start of a domain, brand or app name. Returns matching website domains, and Google Play and App Store apps with developer and rating count. Filters by websites or apps.

## Endpoint

```
GET /v1/similarweb/autocomplete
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
| `query` | Yes | Start of a domain, brand or app name |
| `type` | No | What to suggest: all (default), websites, apps |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `websites` | array | Array of suggested websites |
| `websites[].domain` | string | Website domain |
| `websites[].favicon` | string | Favicon URL |
| `websites[].is_virtual` | boolean | Whether Similarweb marks the entry as a virtual website |
| `google_play_apps` | array | Suggested Google Play apps |
| `google_play_apps[].app_id` | string | Google Play package name |
| `google_play_apps[].store` | string | App store (`google` or `apple`) |
| `google_play_apps[].title` | string | App name |
| `google_play_apps[].developer` | string | Developer name |
| `google_play_apps[].rating_count` | integer | Number of ratings |
| `google_play_apps[].icon_url` | string | App icon URL |
| `app_store_apps` | array | Suggested App Store apps |
| `app_store_apps[].app_id` | string | App Store ID |
| `app_store_apps[].store` | string | App store (`google` or `apple`) |
| `app_store_apps[].title` | string | App name |
| `app_store_apps[].developer` | string | Developer name |
| `app_store_apps[].rating_count` | integer | Number of ratings |
| `app_store_apps[].icon_url` | string | App icon URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/autocomplete?query=spotify" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/autocomplete",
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
      "favicon": "https://site-images.similarcdn.com/image?url=spotify.com&t=2&s=1&h=2568efe3e14a060e5353b625cd312e03aa31f963afbffa0453ab53d7b0e11640",
      "is_virtual": false
    },
    {
      "domain": "spotify.app.link",
      "favicon": "https://site-images.similarcdn.com/image?url=spotify.app.link&t=2&s=1&h=87045d0cbdd29e37bf8d0ce6c22cd895c20e49d53ef99874160f8e47963b9340",
      "is_virtual": false
    }
  ],
  "google_play_apps": [
    {
      "app_id": "com.spotify.music",
      "store": "google",
      "title": "Spotify: Music and Podcasts",
      "developer": "Spotify AB",
      "rating_count": 36821163,
      "icon_url": "https://site-images.similarcdn.com/url?url=https%3A%2F%2Fplay-lh.googleusercontent.com%2FIzQgYCcnCFCD08GR-3bdtcT8xzOvrNkC84avGT5CwTX2VIqmTmKKJcP_Cd4JoBOdmCMlTndlOzV6hrthg2fOWA%3Ds180&h=8153701c98cf9e344873cc0a0d89d4c5bb720ce3a3ead583eaceddb04f6b1c2f"
    },
    {
      "app_id": "fm.anchor.android",
      "store": "google",
      "title": "Spotify for Creators",
      "developer": "Spotify AB",
      "rating_count": 85401,
      "icon_url": "https://site-images.similarcdn.com/url?url=https%3A%2F%2Fplay-lh.googleusercontent.com%2FLsJlnsamYWU2b65Jv47LjqbzJgfLTui6WZr35WT8-iiUY_ujGEz-CrE-YdmT6O6WiREKvAP3W4QdMxAAICkv3DM%3Ds180&h=8cd84de4892492762e731f756f6e6674a4cefecf56717abf969de5be014707b8"
    }
  ],
  "app_store_apps": [
    {
      "app_id": "324684580",
      "store": "apple",
      "title": "Spotify: Music and Podcasts",
      "developer": "Spotify",
      "rating_count": 43886564,
      "icon_url": "https://site-images.similarcdn.com/url?url=https%3A%2F%2Fis1-ssl.mzstatic.com%2Fimage%2Fthumb%2FPurple221%2Fv4%2Fb6%2F7e%2Fe9%2Fb67ee97c-2d08-5e8d-b010-730e05436421%2FAppIcon-0-0-1x_U007epad-0-1-0-0-85-220.png%2F175x175bb.png&h=820154830a09935d9a51d36cb846668181e9541b30b46730c84ab4e9268f5181"
    },
    {
      "app_id": "1056182234",
      "store": "apple",
      "title": "Spotify for Creators",
      "developer": "Spotify",
      "rating_count": 117792,
      "icon_url": "https://site-images.similarcdn.com/url?url=https%3A%2F%2Fis1-ssl.mzstatic.com%2Fimage%2Fthumb%2FPurple211%2Fv4%2F42%2F91%2F71%2F42917106-a867-1179-9359-7eada5d6c211%2FAppIcon-0-0-1x_U007epad-0-1-0-0-85-220.png%2F175x175bb.png&h=62e2c5ef3d8391214aafdc69e30dda17bcd08d201bf46620dc43dcc190436e40"
    }
  ]
}
```
