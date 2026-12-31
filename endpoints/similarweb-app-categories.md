# Similarweb App Categories

Get the countries, app categories and subcategories that Similarweb covers for Google Play and the App Store. The values are the ones Top Apps and Trending Apps accept.

## Endpoint

```
GET /v1/similarweb/app-categories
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

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `google` | object | Google Play countries and categories |
| `google.countries` | array | Countries with charts for the store |
| `google.countries[].country` | string | 2-letter country code |
| `google.countries[].has_usage_rank` | boolean | Whether Similarweb publishes usage ranks for the store in the country |
| `google.categories` | array | Categories of the store |
| `google.categories[].category` | string | Category to pass as `category` (e.g. `business`) |
| `google.categories[].subcategories` | array | Subcategories to pass as `subcategory` (e.g. `action`) |
| `apple` | object | App Store countries and categories |
| `apple.countries` | array | Countries with charts for the store |
| `apple.countries[].country` | string | 2-letter country code |
| `apple.countries[].has_usage_rank` | boolean | Whether Similarweb publishes usage ranks for the store in the country |
| `apple.categories` | array | Categories of the store |
| `apple.categories[].category` | string | Category to pass as `category` (e.g. `business`) |
| `apple.categories[].subcategories` | array | Subcategories to pass as `subcategory` (e.g. `action`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/app-categories" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/app-categories",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "google": {
    "countries": [
      {
        "country": "AU",
        "has_usage_rank": true
      },
      {
        "country": "BR",
        "has_usage_rank": true
      }
    ],
    "categories": [
      {
        "category": "family",
        "subcategories": [
          "action-adventure",
          "brain-games",
          "creativity",
          "education",
          "music-video",
          "pretend-play"
        ]
      },
      {
        "category": "games",
        "subcategories": [
          "action",
          "adventure",
          "arcade",
          "board",
          "cards",
          "casino",
          "casual",
          "educational",
          "music",
          "puzzle",
          "racing",
          "role-playing"
        ]
      }
    ]
  },
  "apple": {
    "countries": [
      {
        "country": "AL",
        "has_usage_rank": false
      },
      {
        "country": "DZ",
        "has_usage_rank": false
      }
    ],
    "categories": [
      {
        "category": "games",
        "subcategories": [
          "action",
          "adventure",
          "arcade",
          "board",
          "card",
          "casino",
          "family",
          "music",
          "puzzle",
          "racing",
          "role-playing",
          "simulation"
        ]
      },
      {
        "category": "newsstand",
        "subcategories": [
          "news-politics",
          "fashion-style",
          "home-garden",
          "outdoors-nature",
          "sports-leisure",
          "automotive",
          "arts-photography",
          "brides-weddings",
          "childrens-magazines",
          "computers-internet",
          "cooking-food-drink",
          "crafts-hobbies"
        ]
      }
    ]
  }
}
```
