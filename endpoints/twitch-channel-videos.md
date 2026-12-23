# Twitch Channel Videos

Get a Twitch channel's videos by username: past broadcasts, highlights, uploads or all. Returns up to 100 videos with title, duration, views, publish date, game and thumbnail, newest or most viewed first.

## Endpoint

```
GET /v1/twitch/channel/videos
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
| `username` | Yes | Channel username, as in twitch.tv/<username> (e.g. pokimane) |
| `type` | No | Kind of video to return: archive (default), highlight, upload, all |
| `sort_by` | No | Order of the videos: newest (default), most_viewed |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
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
| `videos[].thumbnail` | string | Thumbnail URL |
| `videos[].url` | string | Video URL |
| `username` | string | Channel username |
| `sort_by` | string | Echo of the sort order |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/twitch/channel/videos?username=pokimane" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/twitch/channel/videos",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "pokimane"}
)
print(response.json())
```

## Example Response

```json
{
  "videos": [
    {
      "video_id": "2936430732",
      "title": "HELLO <3 !! nice people only :)",
      "duration": 8609,
      "views": 154892,
      "date": "2026-11-21 19:03:47",
      "game": {
        "game_id": "509658",
        "name": "Just Chatting",
        "full_name": "Just Chatting"
      },
      "thumbnail": "https://static-cdn.jtvnw.net/cf_vods/d2nvs31859zcd8/ec26c08da59a11f6f7e0_pokimane_320000507863_1795287822//thumb/thumb0-640x360.jpg",
      "url": "https://www.twitch.tv/videos/2936430732"
    },
    {
      "video_id": "2926037201",
      "title": "🌹 hello!!! (but in 4k) updates, trying new doja cat drink, shopping, & more !!",
      "duration": 9257,
      "views": 207798,
      "date": "2026-11-11 18:55:38",
      "game": {
        "game_id": "509658",
        "name": "Just Chatting",
        "full_name": "Just Chatting"
      },
      "thumbnail": "https://static-cdn.jtvnw.net/cf_vods/d2nvs31859zcd8/891c5b6ce81e812edab8_pokimane_319875320791_1794423334//thumb/thumb0-640x360.jpg",
      "url": "https://www.twitch.tv/videos/2926037201"
    }
  ],
  "username": "pokimane",
  "sort_by": "newest",
  "count": 100
}
```
