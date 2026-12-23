# Twitch Channel Details

Get a Twitch channel's profile by username. Returns the display name, description, creation date, follower count, Partner and Affiliate status, profile and banner images, and the current live stream.

## Endpoint

```
GET /v1/twitch/channel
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

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `channel` | object | The channel |
| `channel.channel_id` | string | Channel ID |
| `channel.username` | string | Channel username |
| `channel.full_name` | string | Channel display name |
| `channel.description` | string | Channel description |
| `channel.created_at` | string | Date and time the channel was created (UTC) |
| `channel.profile_pic_url` | string | Profile picture URL |
| `channel.cover_image_url` | string | Banner image URL |
| `channel.followers` | integer | Number of followers |
| `channel.is_partner` | boolean | Whether the channel is a Twitch Partner |
| `channel.is_affiliate` | boolean | Whether the channel is a Twitch Affiliate |
| `channel.primary_color` | string | Channel's accent color as a hex code (e.g. `00ADFF`) |
| `channel.is_live` | boolean | Whether the channel is live now |
| `channel.stream` | object | The channel's current live stream |
| `channel.stream.stream_id` | string | Stream ID |
| `channel.stream.is_live` | boolean | Whether the stream is live now |
| `channel.stream.title` | string | Stream title |
| `channel.stream.viewers` | integer | Current viewer count |
| `channel.stream.started_at` | string | Date and time the stream started (UTC) |
| `channel.stream.type` | string | Stream type (e.g. `live`) |
| `channel.stream.game` | object | Game being streamed |
| `channel.stream.game.game_id` | string | Game ID |
| `channel.stream.game.name` | string | Game name |
| `channel.stream.game.full_name` | string | Game display name |
| `channel.stream.thumbnail` | string | Thumbnail URL |
| `channel.url` | string | Channel URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/twitch/channel?username=zackrawrr" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/twitch/channel",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "zackrawrr"}
)
print(response.json())
```

## Example Response

```json
{
  "channel": {
    "channel_id": "552120296",
    "username": "zackrawrr",
    "full_name": "zackrawrr",
    "description": "goat sex bird man",
    "created_at": "2020-07-07 19:40:44",
    "profile_pic_url": "https://static-cdn.jtvnw.net/jtv_user_pictures/a9ce83ba-c0bd-49cc-83bd-9d17647a211a-profile_image-300x300.png",
    "cover_image_url": "https://static-cdn.jtvnw.net/jtv_user_pictures/3138a8ed-ce96-4623-9d49-826369b1b7e5-profile_banner-480.png",
    "followers": 2568561,
    "is_partner": true,
    "is_affiliate": false,
    "primary_color": null,
    "is_live": false,
    "stream": null,
    "url": "https://www.twitch.tv/zackrawrr"
  }
}
```
