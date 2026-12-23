# Twitch Top Streams

Get the 30 most watched live streams on Twitch right now. Returns each stream's title, viewer count, start time, game, thumbnail and the channel broadcasting it.

## Endpoint

```
GET /v1/twitch/top-streams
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
| `streams[].game` | object | Game being streamed |
| `streams[].game.game_id` | string | Game ID |
| `streams[].game.name` | string | Game name |
| `streams[].game.full_name` | string | Game display name |
| `streams[].thumbnail` | string | Thumbnail URL |
| `streams[].url` | string | Stream URL |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/twitch/top-streams" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/twitch/top-streams",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "streams": [
    {
      "stream_id": "318736218851",
      "title": "TEASER DEL DOCUMENTAL 🥊 DÍA 14 EN VICE CITY 🍸 EL MEJOR ATRACO DEL JUEGO 🏧 PAPEL Y BOLI ✍- Grand Theft Auto VI #14",
      "viewers": 38402,
      "started_at": "2026-12-22 17:08:55",
      "type": "live",
      "channel": {
        "channel_id": "90075649",
        "username": "illojuan",
        "full_name": "IlloJuan",
        "profile_pic_url": "https://static-cdn.jtvnw.net/jtv_user_pictures/43bec3fa-0027-4d4f-91ce-f3ebc1ec264d-profile_image-150x150.png"
      },
      "game": {
        "game_id": "1867279146",
        "name": "Grand Theft Auto VI",
        "full_name": "Grand Theft Auto VI"
      },
      "thumbnail": "https://static-cdn.jtvnw.net/previews-ttv/live_user_illojuan-640x360.jpg",
      "url": "https://www.twitch.tv/illojuan"
    },
    {
      "stream_id": "322015855840",
      "title": "🌫️LIVE🌫️CLICK🌫️AI DRAMA🌫️NEWS🌫️VIDEOS🌫️CLIPS🌫️REACTS🌫️GAMES🌫️MAKING GOTY🌫️LIVE ON AIR🌫️COOL🌫️PULL UP QUICK🌫️BEFORE PC GOES OUT",
      "viewers": 38057,
      "started_at": "2026-12-22 21:06:31",
      "type": "live",
      "channel": {
        "channel_id": "71092938",
        "username": "xqc",
        "full_name": "xQc",
        "profile_pic_url": "https://static-cdn.jtvnw.net/jtv_user_pictures/xqc-profile_image-9298dca608632101-150x150.jpeg"
      },
      "game": {
        "game_id": "509658",
        "name": "Just Chatting",
        "full_name": "Just Chatting"
      },
      "thumbnail": "https://static-cdn.jtvnw.net/previews-ttv/live_user_xqc-640x360.jpg",
      "url": "https://www.twitch.tv/xqc"
    }
  ],
  "count": 29
}
```
