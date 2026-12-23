# Google Play App Details

Get a Google Play app's full store record by app ID. Returns the title, description, developer contact details, rating and star histogram, exact install count, price, version, release and update dates, permissions, data safety summary and media.

## Endpoint

```
GET /v1/googleplay/app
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
| `app_id` | Yes | App ID, the package name (e.g. com.whatsapp) |
| `country` | No | Two-letter store country code (e.g. us, gb, de) (default: us) |
| `language` | No | Language code (e.g. en, de, ja) (default: en) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `app_id` | string | App ID (package name) |
| `title` | string | App title |
| `url` | string | Store page URL |
| `summary` | string | Short description |
| `description` | string | Full description |
| `description_html` | string | Full description in HTML |
| `recent_changes` | string | What's new in the latest version |
| `developer` | object | The developer |
| `developer.name` | string | Developer name |
| `developer.id` | string | Developer's numeric ID |
| `developer.page_id` | string | ID of the developer's store page, a name or a number |
| `developer.url` | string | Developer's store page URL |
| `developer.listed_by_name` | boolean | Whether the developer's store page is addressed by name |
| `developer.website` | string | Developer's website |
| `developer.email` | string | Developer's support email |
| `developer.legal_name` | string | Developer's legal name |
| `developer.legal_email` | string | Developer's legal contact email |
| `developer.legal_address` | string | Developer's legal address |
| `developer.legal_phone` | string | Developer's legal phone number |
| `genre` | string | Main category name |
| `genre_id` | string | Main category ID (e.g. `COMMUNICATION`) |
| `categories` | array | Categories the app is listed in |
| `categories[].name` | string | Category name |
| `categories[].category_id` | string | Category ID (e.g. `GAME_PUZZLE`) |
| `categories[].url` | string | Category page URL |
| `rating` | number | Average star rating |
| `rating_text` | string | Average rating as displayed (e.g. `4.6`) |
| `ratings_count` | integer | Number of ratings |
| `ratings_count_text` | string | Number of ratings as displayed |
| `reviews_count` | integer | Number of written reviews |
| `histogram` | object | Number of ratings by star |
| `histogram.1` | integer | 1-star ratings |
| `histogram.2` | integer | 2-star ratings |
| `histogram.3` | integer | 3-star ratings |
| `histogram.4` | integer | 4-star ratings |
| `histogram.5` | integer | 5-star ratings |
| `ratings_by_device` | array | Average rating by device type |
| `ratings_by_device[].device` | string | `phone`, `tablet`, `watch`, `chromebook`, `tv` or `car` |
| `ratings_by_device[].device_code` | integer | Numeric code of the device type |
| `ratings_by_device[].rating` | number | Average rating on that device type |
| `installs` | string | Install range as displayed (e.g. `10,000,000,000+`) |
| `installs_short` | string | Install range in short form (e.g. `10B+`) |
| `min_installs` | integer | Lower bound of the install range |
| `real_installs` | integer | Exact number of installs |
| `price` | number | Price in the store's currency, 0 when free |
| `price_micros` | integer | Price in millionths of the currency unit |
| `currency` | string | Currency code (e.g. `USD`) |
| `price_text` | string | Price as displayed, with currency symbol |
| `is_free` | boolean | Whether the app is free |
| `offers_in_app_purchases` | boolean | Whether the app offers in-app purchases |
| `in_app_purchases` | string | Price range of in-app purchases, as displayed |
| `contains_ads` | boolean | Whether the app contains ads |
| `content_rating` | string | Content rating (e.g. `Everyone`, `Teen`, `Mature 17+`) |
| `content_rating_icon_url` | string | Content rating icon URL |
| `content_descriptors` | string | Content descriptors shown with the rating (e.g. `Fantasy Violence`) |
| `interactive_elements` | string | Interactive elements shown with the rating (e.g. `Users Interact, In-App Purchases`) |
| `released` | string | Release date as displayed (e.g. `Oct 18, 2010`) |
| `released_at` | string | Date and time released (UTC) |
| `updated` | string | Last update date as displayed (e.g. `Dec 17, 2026`) |
| `updated_at` | string | Date and time last updated (UTC) |
| `version` | string | Current version |
| `android_min_version` | string | Minimum Android version required |
| `android_min_sdk` | integer | Minimum Android API level |
| `android_target_sdk` | integer | Target Android API level |
| `chart_rank` | object | The app's place in a top chart |
| `chart_rank.chart` | string | Chart name (e.g. `top free communication`) |
| `chart_rank.rank` | string | Position as displayed (e.g. `#1`) |
| `preregistration` | boolean | Whether the app is open for pre-registration |
| `early_access` | boolean | Whether the app is in early access |
| `play_pass` | boolean | Whether the app is included in Google Play Pass |
| `family_library_eligible` | boolean | Whether the app can be shared through Family Library |
| `privacy_policy_url` | string | Privacy policy URL |
| `data_safety_summary` | array | Data safety headlines from the store page (e.g. `Data is encrypted in transit`) |
| `data_safety_link` | string | URL of the app's data safety page |
| `permissions` | array | Permissions the app asks for, by group |
| `permissions[].group` | string | Permission group (e.g. `Location`) |
| `permissions[].permissions` | array | Permissions in the group |
| `icon_url` | string | Icon URL |
| `header_image_url` | string | Header image URL |
| `screenshots` | array | Screenshot URLs |
| `video_url` | string | Promo video URL |
| `video_youtube_id` | string | YouTube ID of the promo video |
| `video_thumbnail_url` | string | Promo video thumbnail URL |
| `preview_video_url` | string | Preview video URL (MP4) |
| `tags` | array | Tags shown on the store page |
| `tags[].name` | string | Tag name |
| `tags[].url` | string | URL of the store search for the tag |
| `price_note` | string | Text shown with the price (e.g. `Desktop version sold separately`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googleplay/app?app_id=com.spotify.music" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googleplay/app",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"app_id": "com.spotify.music"}
)
print(response.json())
```

## Example Response

```json
{
  "app_id": "com.spotify.music",
  "title": "Spotify: Music and Podcasts",
  "url": "https://play.google.com/store/apps/details?id=com.spotify.music",
  "summary": "Listen to songs, play podcasts, create playlists and discover music you'll love",
  "description": "With the Spotify music and podcast app, you can play millions of songs, albums and original podcasts for free. We have even added audiobooks, so you can enjoy thousands of stories wherever you are!\n\nStream music and podcasts, listen to audiobooks, discover albums, playlists or even single songs for free on your mobile or tablet. Subscribe to Spotify Premium to download and listen offline wherever you are.\n\nSpotify gives you access to a world of free music, curated playlists, artists, and podcast…",
  "description_html": "With the Spotify music and podcast app, you can play millions of songs, albums and original podcasts for free. We have even added audiobooks, so you can enjoy thousands of stories wherever you are!<br><br>Stream music and podcasts, listen to audiobooks, discover albums, playlists or even single songs for free on your mobile or tablet. Subscribe to Spotify Premium to download and listen offline wherever you are.<br><br>Spotify gives you access to a world of free music, curated playlists, artists,…",
  "recent_changes": "We’re always making changes and improvements to Spotify. To make sure you don’t miss a thing, just keep your Updates turned on.",
  "developer": {
    "name": "Spotify AB",
    "id": "6523013212965523194",
    "page_id": "Spotify AB",
    "url": "https://play.google.com/store/apps/developer?id=Spotify+AB",
    "listed_by_name": true,
    "website": "https://www.spotify.com",
    "email": "support@spotify.com",
    "legal_name": "Spotify AB",
    "legal_email": "support@spotify.com",
    "legal_address": "Regeringsgatan 19\n111 53 Stockholm\nSweden",
    "legal_phone": "+46 10 334 03 65"
  },
  "genre": "Music & Audio",
  "genre_id": "MUSIC_AND_AUDIO",
  "categories": [
    {
      "name": "Music & Audio",
      "category_id": "MUSIC_AND_AUDIO",
      "url": "https://play.google.com/store/apps/category/MUSIC_AND_AUDIO"
    }
  ],
  "rating": 4.349,
  "rating_text": "4.3",
  "ratings_count": 36807601,
  "ratings_count_text": "36,807,601",
  "reviews_count": 1860966,
  "histogram": {
    "1": 3747916,
    "2": 1072393,
    "3": 1320125,
    "4": 3111180,
    "5": 27555971
  },
  "ratings_by_device": [
    {
      "device": "phone",
      "device_code": 2,
      "rating": 4.3197
    },
    {
      "device": "tablet",
      "device_code": 3,
      "rating": 4.6022
    }
  ],
  "installs": "1,000,000,000+",
  "installs_short": "1B+",
  "min_installs": 1000000000,
  "real_installs": 3240523290,
  "price": 0.0,
  "price_micros": 0,
  "currency": "USD",
  "price_text": null,
  "is_free": true,
  "offers_in_app_purchases": true,
  "in_app_purchases": "$4.99 - $203.88 per item",
  "contains_ads": true,
  "content_rating": "Teen",
  "content_rating_icon_url": "https://play-lh.googleusercontent.com/mw_NfsvKM8m6RPv8Fz2GQawCOsqWv010saMnc7zbWalMxuaA9IY8h7E0VMieLxSxAFB98NFeYqbFrXXq",
  "content_descriptors": "Diverse Content: Discretion Advised",
  "interactive_elements": "In-App Purchases",
  "released": "May 27, 2014",
  "released_at": "2014-05-27 13:12:17",
  "updated": "Dec 15, 2026",
  "updated_at": "2026-12-15 14:07:42",
  "version": null,
  "android_min_version": null,
  "android_min_sdk": null,
  "android_target_sdk": 35,
  "chart_rank": {
    "chart": "top free music & audio",
    "rank": "#1"
  },
  "preregistration": false,
  "early_access": false,
  "play_pass": false,
  "family_library_eligible": false,
  "privacy_policy_url": "https://www.spotify.com/legal/privacy-policy/",
  "data_safety_summary": [
    "This app may share these data types with third parties",
    "This app may collect these data types",
    "Data is encrypted in transit"
  ],
  "data_safety_link": "https://play.google.com/store/apps/datasafety?id=com.spotify.music",
  "permissions": [
    {
      "group": "Other",
      "permissions": [
        "view network connections",
        "pair with Bluetooth devices",
        "access Bluetooth settings"
      ]
    },
    {
      "group": "Location",
      "permissions": [
        "approximate location (network-based)",
        "precise location (GPS and network-based)"
      ]
    }
  ],
  "icon_url": "https://play-lh.googleusercontent.com/IzQgYCcnCFCD08GR-3bdtcT8xzOvrNkC84avGT5CwTX2VIqmTmKKJcP_Cd4JoBOdmCMlTndlOzV6hrthg2fOWA",
  "header_image_url": "https://play-lh.googleusercontent.com/WdedaGD6EAXZgy88wZM97aIcenQ5Cqzu_IUWBMMalkZmVe2lhv_3YqIUh-6pFqLv27kZ44cQX3qxyZTXHH-S91Q",
  "screenshots": [
    "https://play-lh.googleusercontent.com/pcsb/AEecphaG_hASwROQamE7HVGdV3koGB3Fj9uu0RoCh--yL--PuNmQLmrsWEuyoUJ8WQcGURjn1aocol2xx0xOmRwf0T0tpERKxHw",
    "https://play-lh.googleusercontent.com/pcsb/AEecphZOkv7M35ePOqpqO-GFASA38pNWnlbbf1eMJbaWhxIgsurq4KuYulDLygek7xnSqGDwH8nbqJJ2_5IUyOMmG0ONhadMwIqY",
    "https://play-lh.googleusercontent.com/pcsb/AEecpha6QHsR4fGHR_dv6w6sAiEioBNkujykGF66tBLQjiFVSbW0C8PDekbxrMM7Oh0O9LH2hXCGthRLESzX2AbSod60Aa6j_g"
  ],
  "video_url": null,
  "video_youtube_id": null,
  "video_thumbnail_url": null,
  "preview_video_url": null,
  "tags": [],
  "price_note": null
}
```
