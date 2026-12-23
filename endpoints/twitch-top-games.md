# Twitch Top Games

Get the 30 most watched games and categories on Twitch right now. Returns each game's ID, name, viewer count, tags, box art and directory URL.

## Endpoint

```
GET /v1/twitch/top-games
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
| `games` | array | Array of games, most watched first |
| `games[].game_id` | string | Game ID |
| `games[].name` | string | Game name |
| `games[].full_name` | string | Game display name |
| `games[].viewers` | integer | Number of people watching the game's live streams |
| `games[].box_art_url` | string | Box art image URL |
| `games[].tags` | array | Content tags (e.g. `IRL`, `Shooter`) |
| `games[].url` | string | Game directory page URL |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/twitch/top-games" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/twitch/top-games",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "games": [
    {
      "game_id": "1867279146",
      "name": "Grand Theft Auto VI",
      "full_name": "Grand Theft Auto VI",
      "viewers": 119429,
      "box_art_url": "https://static-cdn.jtvnw.net/ttv-boxart/1867279146_IGDB-144x192.jpg",
      "tags": [
        "Shooter",
        "Driving/Racing Game",
        "Adventure Game"
      ],
      "url": "https://www.twitch.tv/directory/category/Grand Theft Auto VI"
    },
    {
      "game_id": "21779",
      "name": "League of Legends",
      "full_name": "League of Legends",
      "viewers": 93475,
      "box_art_url": "https://static-cdn.jtvnw.net/ttv-boxart/21779-144x192.jpg",
      "tags": [
        "RPG",
        "Strategy",
        "MOBA"
      ],
      "url": "https://www.twitch.tv/directory/category/League of Legends"
    }
  ],
  "count": 30
}
```
