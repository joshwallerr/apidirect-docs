# Google Play Top Charts

Get Google Play's top free, top paid or top grossing chart for any category and country. Returns up to 200 apps in chart order, with developer, category, rating, install range and price.

## Endpoint

```
GET /v1/googleplay/top-charts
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
| `chart` | No | Chart to return: top_free (default), top_paid, top_grossing |
| `category` | No | Category ID (e.g. GAME, GAME_PUZZLE, COMMUNICATION), as listed by Categories (default: APPLICATION) |
| `country` | No | Two-letter store country code (e.g. us, gb, de) (default: us) |
| `language` | No | Language code (e.g. en, de, ja) (default: en) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `apps` | array | Array of apps in chart order |
| `apps[].rank` | integer | Chart position |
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
| `category_name` | string | Category name (e.g. `All games`) |
| `count` | integer | Number of results returned |
| `chart` | string | Chart returned: `top_free`, `top_paid` or `top_grossing` |
| `category` | string | Category ID of the chart |
| `country` | string | Store country code |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googleplay/top-charts?chart=top_free&category=GAME" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googleplay/top-charts",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"chart": "top_free", "category": "GAME"}
)
print(response.json())
```

## Example Response

```json
{
  "apps": [
    {
      "rank": 1,
      "app_id": "com.roblox.client",
      "title": "Roblox",
      "url": "https://play.google.com/store/apps/details?id=com.roblox.client",
      "developer": "Roblox Corporation",
      "category": "Adventure",
      "rating": 4.2729,
      "rating_text": "4.3",
      "installs": "1,000,000,000+",
      "price": 0.0,
      "price_micros": 0,
      "currency": "USD",
      "price_text": null,
      "is_free": true,
      "in_app_purchases": "$0.50 - $199.99 per item",
      "content_rating": "Teen",
      "content_descriptors": "Diverse Content: Discretion Advised",
      "interactive_elements": "Users Interact, In-Game Purchases (Includes Random Items)",
      "description": "ROBLOX – MILLIONS OF GAMES ACROSS EVERY GENRE. PLAY FREE.\n\nRoblox is home to every kind of game, for every kind of player. Compete in high-octane racing games, battle it out in hardcore tactical shooters, or put your survival skills to the test in unpredictable environments. Embark on an epic adventure in immersive RPGs, build massive empires in tycoons, or dive into horror, anime, and sports games with friends worldwide.\n\nRoblox is constantly evolving, with unique experiences and ambitious, hig…",
      "icon_url": "https://play-lh.googleusercontent.com/QqZj22aXblAyYDxLQw-Gg0ycW0QkKhrDnwqgERZU9BMRXZnMlgXfq-94sikG5mEpt_I0lzZxcUzfLblmQgwYzUE",
      "header_image_url": "https://play-lh.googleusercontent.com/POelWkaCZ0mSaCrYISBjWACiR_O_qs-A-8EgA9P_nPk59ppnJELjfuCm8wXHcihJ1qKIsKLZrG0cp7oEloIALg",
      "screenshots": [
        "https://play-lh.googleusercontent.com/HElFiWYK50y1a-GzJGeFDhPEXm66Tw3-udajDPzE8J-DfSaoZJowxc6G8PmVRa2mBh5rgXPE71uZ03lVLQq0Lg",
        "https://play-lh.googleusercontent.com/glTw26cKGa0yTtGPi174FdVSKm6oRBq00drHByHILfWeHYog1gyNfDNd3tneoJoPjWcmLYQijBxvpDaZD4k_",
        "https://play-lh.googleusercontent.com/AQZebeb2g-DFnmknDO6NTiVwZHK0YiMtmZp6ns8nOhbpmTvHfSW4-JO_FI-oS0DjFNoZwq3yN_GN5xEbQe0xA4c"
      ]
    }
  ],
  "category_name": "All games",
  "count": 200,
  "chart": "top_free",
  "category": "GAME",
  "country": "us"
}
```
