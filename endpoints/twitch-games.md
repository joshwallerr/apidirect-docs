# Twitch Game Search

Search Twitch games and categories by name. Returns up to 30 matches with each game's ID, name, current viewer count, box art and directory URL.

## Endpoint

```
GET /v1/twitch/games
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
| `query` | Yes | Game or category name, or part of it |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `categories` | array | Array of matching games and categories |
| `categories[].game_id` | string | Game ID |
| `categories[].name` | string | Game name |
| `categories[].full_name` | string | Game display name |
| `categories[].viewers` | integer | Number of people watching the game's live streams |
| `categories[].box_art_url` | string | Box art image URL |
| `categories[].url` | string | Game directory page URL |
| `query` | string | Echo of the search query |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/twitch/games?query=valorant" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/twitch/games",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "valorant"}
)
print(response.json())
```

## Example Response

```json
{
  "categories": [
    {
      "game_id": "516575",
      "name": "VALORANT",
      "full_name": "VALORANT",
      "viewers": 39853,
      "box_art_url": "https://static-cdn.jtvnw.net/ttv-boxart/516575-144x192.jpg",
      "url": "https://www.twitch.tv/directory/category/VALORANT"
    },
    {
      "game_id": "1976148138",
      "name": "Valorian Online",
      "full_name": "Valorian Online",
      "viewers": 472,
      "box_art_url": "https://static-cdn.jtvnw.net/ttv-boxart/1976148138_IGDB-144x192.jpg",
      "url": "https://www.twitch.tv/directory/category/Valorian Online"
    }
  ],
  "query": "valorant",
  "count": 24
}
```
