# Twitch Channel Stream

Check whether a Twitch channel is live by username. Returns the live status and, while live, the stream's title, viewer count, start time, game and thumbnail.

## Endpoint

```
GET /v1/twitch/channel/stream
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
| `username` | string | Channel username |
| `full_name` | string | Channel display name |
| `is_live` | boolean | Whether the channel is live now |
| `stream` | object | The channel's current live stream |
| `stream.stream_id` | string | Stream ID |
| `stream.is_live` | boolean | Whether the stream is live now |
| `stream.title` | string | Stream title |
| `stream.viewers` | integer | Current viewer count |
| `stream.started_at` | string | Date and time the stream started (UTC) |
| `stream.type` | string | Stream type (e.g. `live`) |
| `stream.game` | object | Game being streamed |
| `stream.game.game_id` | string | Game ID |
| `stream.game.name` | string | Game name |
| `stream.game.full_name` | string | Game display name |
| `stream.thumbnail` | string | Thumbnail URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/twitch/channel/stream?username=zackrawrr" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/twitch/channel/stream",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "zackrawrr"}
)
print(response.json())
```

## Example Response

```json
{
  "username": "zackrawrr",
  "full_name": "zackrawrr",
  "is_live": false,
  "stream": null
}
```
