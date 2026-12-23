# Google Play App Search

Search Google Play apps and games by keyword, optionally free or paid only. Returns each app's ID, title, developer, category, rating, install range, price, content rating, description, icon and screenshots, in store order.

## Endpoint

```
GET /v1/googleplay/apps
```

**Price:** $0.005 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | Yes | Search words, as typed in the store's search box |
| `price` | No | Filter the results by price: all (default), free, paid |
| `country` | No | Two-letter store country code (e.g. us, gb, de) (default: us) |
| `language` | No | Language code (e.g. en, de, ja) (default: en) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 50 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `apps` | array | Array of matching apps, in store order |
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
| `apps[].original_price` | number | Price before the current discount |
| `apps[].original_price_text` | string | Price before the current discount, as displayed |
| `query` | string | Echo of the search query |
| `pages` | integer | Number of pages returned |
| `price` | string | Echo of the price filter |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googleplay/apps?query=photo%20editor" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googleplay/apps",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "photo editor"}
)
print(response.json())
```

## Example Response

```json
{
  "apps": [
    {
      "rank": 5,
      "app_id": "com.canva.editor",
      "title": "Canva: AI Photo & Video Editor",
      "url": "https://play.google.com/store/apps/details?id=com.canva.editor",
      "developer": "Canva",
      "category": "Art & Design",
      "rating": 4.7873,
      "rating_text": "4.8",
      "installs": "500,000,000+",
      "price": 0.0,
      "price_micros": 0,
      "currency": "USD",
      "price_text": null,
      "is_free": true,
      "in_app_purchases": "$1.49 - $300.00 per item",
      "content_rating": "Everyone 10+",
      "content_descriptors": "Diverse Content: Discretion Advised",
      "interactive_elements": "Users Interact, In-App Purchases",
      "description": "Canva is your free photo editor, logo maker, collage maker, and video editor in one editing app! Design digital art faster with powerful magic AI tools built-in, like the AI image generator that allows you to transform text to image in just a few minutes Make stunning social media posts and reels, presentations or flyers, create logos, CVs, photo collages and video collages from customizable templates.\n\nEdit photos & design anything with the AI art generator🖌️: Video editor, collage maker, meme…",
      "icon_url": "https://play-lh.googleusercontent.com/pcsb/AEecphbK9YCboEnSg5GLjbIdhos77XyxlHQlf2zzVaAUnchFH97nlmffciKS3MwmFTVjnsvLS8h1RkVg-hmAQO8wb0itYFHrzlE",
      "header_image_url": "https://play-lh.googleusercontent.com/9QO46V1ds8Bpn9ttUFw1FVA8I_cc8vN9J1Ktc5cGAU81o7sZ8rdSAwkJOLAbItpG5g2touOD-oOnsT71khBF",
      "screenshots": [
        "https://play-lh.googleusercontent.com/HCOw-cmDzAXUsysIZDjRTINdgDrbEClE8usizzkrGAw5KWw_k-1ua4V1icUtZTxxxiSfpxpaYCwConAq4k1L1g",
        "https://play-lh.googleusercontent.com/pcsb/AEecpha49R_Mi6g0sza35qXlh9pTeV9x-QjNVT9g_L8JkSr7NwQ6ZKqDDe6-nVpu1rqkicV29nCRn1BdxKqnuG4mzAX3QVv4DqvJ",
        "https://play-lh.googleusercontent.com/vdiTx1cPbu14-9OWR9OthsHlZIuqE_fbqb5TJSSL1bmLWscqTA44Zh-9jFToCb8YxJo9-yhRWvF6xj9VZzsu"
      ],
      "original_price": null,
      "original_price_text": null
    }
  ],
  "query": "photo editor",
  "pages": 1,
  "price": "all",
  "count": 22
}
```
