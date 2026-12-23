# Google Play Categories

List Google Play's app, game and kids categories. Returns each category's ID, name, type and store URL, for use with Top Charts.

## Endpoint

```
GET /v1/googleplay/categories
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
| `type` | No | Kind of categories to list: apps, games, kids |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `categories` | array | Array of categories |
| `categories[].category_id` | string | Category ID (e.g. `GAME_PUZZLE`) |
| `categories[].name` | string | Category name |
| `categories[].type` | string | `app`, `game` or `kids` |
| `categories[].url` | string | Category page URL |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googleplay/categories" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googleplay/categories",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "categories": [
    {
      "category_id": "APPLICATION",
      "name": "All apps",
      "type": "app",
      "url": "https://play.google.com/store/apps/category/APPLICATION"
    },
    {
      "category_id": "ANDROID_WEAR",
      "name": "Watch apps",
      "type": "app",
      "url": "https://play.google.com/store/apps/category/ANDROID_WEAR"
    }
  ],
  "count": 54
}
```
