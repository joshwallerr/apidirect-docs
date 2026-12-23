# Twitch Channel Clips

Get a Twitch channel's most viewed clips by username, for the last day, week, month or all time. Returns up to 100 clips with title, views, duration, creation date, game and the user who made each clip.

## Endpoint

```
GET /v1/twitch/channel/clips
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
| `period` | No | Time window the clips were made in: last_day, last_week (default), last_month, all_time |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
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
| `clips[].clipper` | string | Display name of the user who made the clip |
| `clips[].url` | string | Clip URL |
| `username` | string | Channel username |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/twitch/channel/clips?username=xqc&period=all_time" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/twitch/channel/clips",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "xqc", "period": "all_time"}
)
print(response.json())
```

## Example Response

```json
{
  "clips": [
    {
      "clip_id": "3942697259",
      "slug": "DeliciousDelightfulPicklesWOOP",
      "title": "xqc makes the wrong choice",
      "views": 964997,
      "date": "2020-12-09 19:18:10",
      "duration": 44,
      "game": {
        "game_id": "65876",
        "name": "Cyberpunk 2077",
        "full_name": "Cyberpunk 2077"
      },
      "clipper": "sopranohh",
      "url": "https://www.twitch.tv/xqc/clip/DeliciousDelightfulPicklesWOOP"
    },
    {
      "clip_id": "379398706",
      "slug": "NimbleProductiveAsparagusHeyGuys-s77ZvN10Yr-O2sfo",
      "title": "wow",
      "views": 786688,
      "date": "2021-04-04 21:34:33",
      "duration": 26,
      "game": {
        "game_id": "32982",
        "name": "Grand Theft Auto V",
        "full_name": "Grand Theft Auto V"
      },
      "clipper": "shungiteeworks",
      "url": "https://www.twitch.tv/xqc/clip/NimbleProductiveAsparagusHeyGuys-s77ZvN10Yr-O2sfo"
    }
  ],
  "username": "xqc",
  "count": 100
}
```
