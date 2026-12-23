# Twitch Game Details

Get a Twitch game or category by its exact name, with its top live streams. Returns the game's ID, description, image and total viewers, and each stream's title, viewer count, start time and channel.

## Endpoint

```
GET /v1/twitch/game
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
| `name` | Yes | Exact game or category name (e.g. VALORANT) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `game` | object | The game |
| `game.game_id` | string | Game ID |
| `game.name` | string | Game name |
| `game.full_name` | string | Game display name |
| `game.viewers` | integer | Number of people watching the game's live streams |
| `game.description` | string | Game description |
| `game.avatar` | string | Game image URL |
| `game.url` | string | Game directory page URL |
| `streams` | array | Array of live streams, most watched first |
| `streams[].stream_id` | string | Stream ID |
| `streams[].title` | string | Stream title |
| `streams[].viewers` | integer | Current viewer count |
| `streams[].started_at` | string | Date and time the stream started (UTC) |
| `streams[].type` | string | Stream type (e.g. `live`) |
| `streams[].channel` | object | Channel broadcasting the stream |
| `streams[].channel.channel_id` | string | Channel ID |
| `streams[].channel.username` | string | Channel username |
| `streams[].channel.full_name` | string | Channel display name |
| `streams[].channel.profile_pic_url` | string | Profile picture URL |
| `streams[].thumbnail` | string | Thumbnail URL |
| `streams[].url` | string | Stream URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/twitch/game?name=VALORANT" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/twitch/game",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"name": "VALORANT"}
)
print(response.json())
```

## Example Response

```json
{
  "game": {
    "game_id": "516575",
    "name": "VALORANT",
    "full_name": "VALORANT",
    "viewers": 39752,
    "description": "Valorant is a character-based 5v5 tactical shooter set on the global stage. Outwit, outplay, and outshine your competition with tactical abilities, precise gunplay, and adaptive teamwork.",
    "avatar": "https://static-cdn.jtvnw.net/ttv-boxart/516575-300x300.jpg",
    "url": "https://www.twitch.tv/directory/category/VALORANT"
  },
  "streams": [
    {
      "stream_id": "322015394784",
      "title": "huss huss huss!!!",
      "viewers": 4588,
      "started_at": "2026-12-22 20:26:25",
      "type": "live",
      "channel": {
        "channel_id": "36340781",
        "username": "tarik",
        "full_name": "tarik",
        "profile_pic_url": null
      },
      "thumbnail": "https://static-cdn.jtvnw.net/previews-ttv/live_user_tarik-640x360.jpg",
      "url": "https://www.twitch.tv/tarik"
    },
    {
      "stream_id": "318736771811",
      "title": "5 STACK DU TS QUE LA WIN",
      "viewers": 2168,
      "started_at": "2026-12-22 17:59:23",
      "type": "live",
      "channel": {
        "channel_id": "154132449",
        "username": "melhssn_",
        "full_name": "melhssn_",
        "profile_pic_url": null
      },
      "thumbnail": "https://static-cdn.jtvnw.net/previews-ttv/live_user_melhssn_-640x360.jpg",
      "url": "https://www.twitch.tv/melhssn_"
    }
  ]
}
```
