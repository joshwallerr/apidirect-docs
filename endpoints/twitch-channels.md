# Twitch Channel Search

Search Twitch channels by name or keyword. Returns up to 30 matching channels with follower counts, Partner and Affiliate status, live status, viewer count and the game being streamed.

## Endpoint

```
GET /v1/twitch/channels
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
| `query` | Yes | Channel name or keyword to search for |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `channels` | array | Array of matching channels |
| `channels[].channel_id` | string | Channel ID |
| `channels[].username` | string | Channel username |
| `channels[].full_name` | string | Channel display name |
| `channels[].description` | string | Channel description |
| `channels[].profile_pic_url` | string | Profile picture URL |
| `channels[].followers` | integer | Number of followers |
| `channels[].is_partner` | boolean | Whether the channel is a Twitch Partner |
| `channels[].is_affiliate` | boolean | Whether the channel is a Twitch Affiliate |
| `channels[].is_live` | boolean | Whether the channel is live now |
| `channels[].viewers` | integer | Current viewer count |
| `channels[].url` | string | Channel URL |
| `channels[].game` | object | Game being streamed, while live |
| `channels[].game.game_id` | string | Game ID |
| `channels[].game.name` | string | Game name |
| `channels[].game.full_name` | string | Game display name |
| `query` | string | Echo of the search query |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/twitch/channels?query=ninja" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/twitch/channels",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "ninja"}
)
print(response.json())
```

## Example Response

```json
{
  "channels": [
    {
      "channel_id": "181582483",
      "username": "ninjayla",
      "full_name": "Ninjayla",
      "description": "Just here to make you laugh 💛 also, I AM NOT MESSAGING YOU ON DISCORD YOU ARE BEING CATFISHED. please report the account! ",
      "profile_pic_url": "https://static-cdn.jtvnw.net/jtv_user_pictures/880b62f9-c4ae-4b43-ac46-da5f462bd11c-profile_image-150x150.png",
      "followers": 159311,
      "is_partner": true,
      "is_affiliate": false,
      "is_live": true,
      "viewers": 280,
      "url": "https://www.twitch.tv/ninjayla",
      "game": {
        "game_id": "1264310518",
        "name": "Marvel Rivals",
        "full_name": "Marvel Rivals"
      }
    },
    {
      "channel_id": "98522342",
      "username": "ninjajessica",
      "full_name": "NinjaJessica",
      "description": "I Play Ember Quinn on Nopixel WL, i play Variety games sometimes aswell",
      "profile_pic_url": "https://static-cdn.jtvnw.net/jtv_user_pictures/a2663f33-1a6e-4260-a5cb-31a7b3835534-profile_image-150x150.png",
      "followers": 13064,
      "is_partner": true,
      "is_affiliate": false,
      "is_live": true,
      "viewers": 5,
      "url": "https://www.twitch.tv/ninjajessica",
      "game": {
        "game_id": "1155182970",
        "name": "Whisper Mountain Outbreak",
        "full_name": "Whisper Mountain Outbreak"
      }
    }
  ],
  "query": "ninja",
  "count": 30
}
```
