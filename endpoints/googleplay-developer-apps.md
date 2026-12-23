# Google Play Developer Apps

Get every app a Google Play developer publishes, by developer ID or name. Returns each app's ID, title, category, rating, install range and price, plus the developer's name, description, icon and cover image.

## Endpoint

```
GET /v1/googleplay/developer/apps
```

**Price:** $0.004 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.004 |
| 10,001 to 50,000 | $0.003 |
| 50,001 to 250,000 | $0.002 |
| 250,001 to 1,000,000 | $0.0015 |
| Over 1,000,000 | $0.001 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `developer` | Yes | Developer's numeric ID (e.g. 5700313618786177705) or name as shown in the store (e.g. WhatsApp LLC) |
| `country` | No | Two-letter store country code (e.g. us, gb, de) (default: us) |
| `language` | No | Language code (e.g. en, de, ja) (default: en) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 50 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `developer` | object | The developer |
| `developer.id` | string | Developer's numeric ID |
| `developer.name` | string | Developer name |
| `developer.description` | string | Developer page description |
| `developer.icon_url` | string | Icon URL |
| `developer.cover_image_url` | string | Developer page cover image URL |
| `developer.url` | string | Developer's store page URL |
| `developer.lookup` | string | How the developer was found: `id` or `name` |
| `apps` | array | Array of the developer's apps |
| `apps[].rank` | integer | Position in the results |
| `apps[].app_id` | string | App ID (package name) |
| `apps[].title` | string | App title |
| `apps[].url` | string | Store page URL |
| `apps[].developer` | string | Developer name |
| `apps[].category` | string | Category name |
| `apps[].rating` | number | Average star rating |
| `apps[].rating_text` | string | Average rating as displayed (e.g. `4.6`) |
| `apps[].installs` | string | Install range as displayed (e.g. `10,000,000,000+`) |
| `apps[].price` | number | Price in the store's currency, 0 when free |
| `apps[].price_micros` | integer | Price in millionths of the currency unit |
| `apps[].currency` | string | Currency code (e.g. `USD`) |
| `apps[].price_text` | string | Price as displayed, with currency symbol |
| `apps[].is_free` | boolean | Whether the app is free |
| `apps[].in_app_purchases` | string | Price range of in-app purchases, as displayed |
| `apps[].content_rating` | string | Content rating (e.g. `Everyone`, `Teen`, `Mature 17+`) |
| `apps[].content_descriptors` | string | Content descriptors shown with the rating (e.g. `Fantasy Violence`) |
| `apps[].interactive_elements` | string | Interactive elements shown with the rating (e.g. `Users Interact, In-App Purchases`) |
| `apps[].description` | string | Full description |
| `apps[].icon_url` | string | Icon URL |
| `apps[].header_image_url` | string | Header image URL |
| `apps[].screenshots` | array | Screenshot URLs |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googleplay/developer/apps?developer=5700313618786177705" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googleplay/developer/apps",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"developer": "5700313618786177705"}
)
print(response.json())
```

## Example Response

```json
{
  "developer": {
    "id": "5700313618786177705",
    "name": "Google LLC",
    "description": "Apps from Google to help you get the most out of your day, across all your devices.",
    "icon_url": "https://play-lh.googleusercontent.com/1-hPxafOxdYpYZEOKzNIkSP43HXCNftVJVttoo4ucl7rsMASXW3Xr6GlXURCubE1tA",
    "cover_image_url": "https://play-lh.googleusercontent.com/6UgEjh8Xuts4nwdWzTnWH8QtLuHqRMUB7dp24JYVE2xcYzq4HA8hFfcAbU-R-PC_9uA1",
    "url": "https://play.google.com/store/apps/dev?id=5700313618786177705",
    "lookup": "id"
  },
  "apps": [
    {
      "rank": 5,
      "app_id": "com.google.android.youtube",
      "title": "YouTube",
      "url": "https://play.google.com/store/apps/details?id=com.google.android.youtube",
      "developer": "Google LLC",
      "category": "Video Players & Editors",
      "rating": 3.8062,
      "rating_text": "3.8",
      "installs": "10,000,000,000+",
      "price": 0.0,
      "price_micros": 0,
      "currency": "USD",
      "price_text": null,
      "is_free": true,
      "in_app_purchases": "$0.05 - $999.99 per item",
      "content_rating": "Teen",
      "content_descriptors": "Diverse Content: Discretion Advised",
      "interactive_elements": "Users Interact, In-App Purchases",
      "description": "Get the official YouTube app on Android phones and tablets. See what the world is watching -- from the hottest music videos to what’s popular in gaming, fashion, beauty, news, learning and more. Subscribe to channels you love, create content of your own, share with friends, and watch on any device.\n\nWatch and subscribe\n● Browse personal recommendations on Home\n● See the latest from your favorite channels in Subscriptions\n● Look up videos you’ve watched, liked, and saved for later in Library\n\nExp…",
      "icon_url": "https://play-lh.googleusercontent.com/QNmuZQc9I6Zbe3mWnSr0hycnENqGFCI5p3yE29Hkxtf22T0IWS6zTrpxULLyyjWpB7ONAXDsDQXnXcVWokl3eg",
      "header_image_url": "https://play-lh.googleusercontent.com/_FjKDuJDbhlGIZN7h5rcVY3NfyP8PZATgR-0MKiYz8DeKofTecT57LU-TTlAGiX07vDBIaXDcZiafhHFU4pI1w",
      "screenshots": [
        "https://play-lh.googleusercontent.com/Gcn9I0m9D3yHqzw_4orNHxeXbYUJINwyjPfTbC_gL9sqbx0SgvvUW-wDnXCTzupHE-dAYfKrKYzFy7C78Und6A",
        "https://play-lh.googleusercontent.com/MIvhtM3ULgv17vLZmwymhvjAbZwTm7bc34_t2GDp1hgvrz6aj5t1LJSpMccdaHHIg1Sn8R_O5zoAQ_chKG13",
        "https://play-lh.googleusercontent.com/FrWMSwX6hdiYK_6Ddd3E1aXuJUI4IPPvhiaTzxOIaGbUBzosrA44hnsko1GS_bJq9OCFLDxrnzLNHcpM2l7QGg"
      ]
    }
  ],
  "pages": 1,
  "count": 50
}
```
