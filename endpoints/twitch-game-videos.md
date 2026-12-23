# Twitch Game Videos

Get Twitch videos for a game or category across all channels, most viewed or newest first. Returns up to 100 videos with title, duration, views, publish date, thumbnail and the channel each belongs to.

## Endpoint

```
GET /v1/twitch/game/videos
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
| `name` | Yes | Exact game or category name (e.g. Just Chatting) |
| `sort_by` | No | Order of the videos: most_viewed (default), newest |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `game` | object | The game |
| `game.game_id` | string | Game ID |
| `game.name` | string | Game name |
| `game.full_name` | string | Game display name |
| `videos` | array | Array of videos |
| `videos[].video_id` | string | Video ID |
| `videos[].title` | string | Video title |
| `videos[].duration` | integer | Duration in seconds |
| `videos[].views` | integer | Number of views |
| `videos[].date` | string | Date and time published (UTC) |
| `videos[].game` | object | Game or category of the video |
| `videos[].game.game_id` | string | Game ID |
| `videos[].game.name` | string | Game name |
| `videos[].game.full_name` | string | Game display name |
| `videos[].owner` | object | Channel the video belongs to |
| `videos[].owner.channel_id` | string | Channel ID |
| `videos[].owner.username` | string | Channel username |
| `videos[].owner.full_name` | string | Channel display name |
| `videos[].thumbnail` | string | Thumbnail URL |
| `videos[].url` | string | Video URL |
| `sort_by` | string | Echo of the sort order |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/twitch/game/videos?name=Just%20Chatting" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/twitch/game/videos",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"name": "Just Chatting"}
)
print(response.json())
```

## Example Response

```json
{
  "game": {
    "game_id": "509658",
    "name": "Just Chatting",
    "full_name": "Just Chatting"
  },
  "videos": [
    {
      "video_id": "2960360634",
      "title": "WINLINE SLAY 2026",
      "duration": 18149,
      "views": 12264924,
      "date": "2026-12-16 14:20:34",
      "game": {
        "game_id": "509658",
        "name": "Just Chatting",
        "full_name": "Just Chatting"
      },
      "owner": {
        "channel_id": "86277097",
        "username": "buster",
        "full_name": "buster"
      },
      "thumbnail": "https://static-cdn.jtvnw.net/cf_vods/dgeft87wbj63p/327d8508a10d6bbb212a_buster_317458674517_1797430827//thumb/thumb0-640x360.jpg",
      "url": "https://www.twitch.tv/videos/2960360634"
    },
    {
      "video_id": "2963348292",
      "title": "🟩 NOT ENDING STREAM UNTIL I AM EMERALD IN LEAGUE OF LEGENDS 🟩 DAY 1 🟩",
      "duration": 164530,
      "views": 2515488,
      "date": "2026-12-19 20:01:58",
      "game": {
        "game_id": "509658",
        "name": "Just Chatting",
        "full_name": "Just Chatting"
      },
      "owner": {
        "channel_id": "567928581",
        "username": "mooda",
        "full_name": "mooda"
      },
      "thumbnail": "https://static-cdn.jtvnw.net/cf_vods/d2nvs31859zcd8/2158d91c43e0f58c74fe_mooda_318910396632_1797710513//thumb/thumb0-640x360.jpg",
      "url": "https://www.twitch.tv/videos/2963348292"
    }
  ],
  "sort_by": "most_viewed",
  "count": 100
}
```
