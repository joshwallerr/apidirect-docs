# Twitch Game Clips

Get the most viewed Twitch clips for a game or category across all channels, for the last day, week, month or all time. Returns up to 100 clips with title, views, duration, date, channel and the user who made each clip.

## Endpoint

```
GET /v1/twitch/game/clips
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
| `period` | No | Time window the clips were made in: last_day, last_week (default), last_month, all_time |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `game` | object | The game |
| `game.game_id` | string | Game ID |
| `game.name` | string | Game name |
| `game.full_name` | string | Game display name |
| `clips` | array | Array of clips, most viewed first |
| `clips[].clip_id` | string | Clip ID |
| `clips[].slug` | string | Clip slug, as in its URL |
| `clips[].title` | string | Clip title |
| `clips[].views` | integer | Number of views |
| `clips[].date` | string | Date and time the clip was made (UTC) |
| `clips[].duration` | integer | Duration in seconds |
| `clips[].game` | object | Game or category of the clip |
| `clips[].game.game_id` | string | Game ID |
| `clips[].game.name` | string | Game name |
| `clips[].game.full_name` | string | Game display name |
| `clips[].broadcaster` | object | Channel the clip is from |
| `clips[].broadcaster.channel_id` | string | Channel ID |
| `clips[].broadcaster.username` | string | Channel username |
| `clips[].broadcaster.full_name` | string | Channel display name |
| `clips[].clipper` | string | Display name of the user who made the clip |
| `clips[].url` | string | Clip URL |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/twitch/game/clips?name=VALORANT&period=all_time" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/twitch/game/clips",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"name": "VALORANT", "period": "all_time"}
)
print(response.json())
```

## Example Response

```json
{
  "game": {
    "game_id": "516575",
    "name": "VALORANT",
    "full_name": "VALORANT"
  },
  "clips": [
    {
      "clip_id": "1781766988",
      "slug": "ModernEasyLapwingBCWarrior-FZTCQ5rmbrQmpVZC",
      "title": "nahh",
      "views": 17780515,
      "date": "2024-03-20 02:35:27",
      "duration": 22,
      "game": {
        "game_id": "516575",
        "name": "VALORANT",
        "full_name": "VALORANT"
      },
      "broadcaster": {
        "channel_id": "246450563",
        "username": "stableronaldo",
        "full_name": "stableronaldo"
      },
      "clipper": "Daniel193761",
      "url": "https://www.twitch.tv/stableronaldo/clip/ModernEasyLapwingBCWarrior-FZTCQ5rmbrQmpVZC"
    },
    {
      "clip_id": "2953283186",
      "slug": "ViscousCovertMuleYee-27478H6BAz0Jzw8L",
      "title": "？？？「みるくふぁくとりー！ﾌｧﾝｻﾞ」",
      "views": 964311,
      "date": "2025-07-10 12:29:57",
      "duration": 11,
      "game": {
        "game_id": "516575",
        "name": "VALORANT",
        "full_name": "VALORANT"
      },
      "broadcaster": {
        "channel_id": "952340772",
        "username": "hiiragitsurugi",
        "full_name": "柊ツルギ"
      },
      "clipper": "ひまじんやで",
      "url": "https://www.twitch.tv/hiiragitsurugi/clip/ViscousCovertMuleYee-27478H6BAz0Jzw8L"
    }
  ],
  "count": 100
}
```
