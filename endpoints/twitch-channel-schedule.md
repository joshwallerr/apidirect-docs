# Twitch Channel Schedule

Get a Twitch channel's stream schedule by username. Returns the next scheduled stream and each scheduled stream's start time and cancellation status.

## Endpoint

```
GET /v1/twitch/channel/schedule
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
| `schedule_id` | string | Schedule ID |
| `next_segment` | object | Next scheduled stream |
| `next_segment.segment_id` | string | Scheduled stream ID |
| `next_segment.start_at` | string | Date and time the stream is scheduled to start (UTC) |
| `segments` | array | Array of scheduled streams, in start order |
| `segments[].segment_id` | string | Scheduled stream ID |
| `segments[].start_at` | string | Date and time the stream is scheduled to start (UTC) |
| `segments[].is_cancelled` | boolean | Whether the scheduled stream is cancelled |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/twitch/channel/schedule?username=lirik" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/twitch/channel/schedule",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "lirik"}
)
print(response.json())
```

## Example Response

```json
{
  "username": "lirik",
  "full_name": "LIRIK",
  "schedule_id": "schedule-23161357",
  "next_segment": {
    "segment_id": "eyJzZWdtZW50SUQiOiIyMzkzZjAxZC0zMWFmLTRhNjEtYTM2My1jOGFmMjdiNmY4MGYiLCJpc29ZZWFyIjoyMDI2LCJpc29XZWVrIjo1Mn0=",
    "start_at": "2026-12-23 17:00:00"
  },
  "segments": [
    {
      "segment_id": "eyJzZWdtZW50SUQiOiJiNzU0MDEzZC1iOTRlLTRlNmEtYWFmYi03YmM0NmMzNDEzODciLCJpc29ZZWFyIjoyMDI2LCJpc29XZWVrIjo1MX0=",
      "start_at": "2026-12-20 17:00:00",
      "is_cancelled": false
    },
    {
      "segment_id": "eyJzZWdtZW50SUQiOiI0YjczZTVjYi05ODQzLTQ5ZmQtYjg2Yi0zYzVjMjYwNjQ0YjIiLCJpc29ZZWFyIjoyMDI2LCJpc29XZWVrIjo1Mn0=",
      "start_at": "2026-12-21 17:00:00",
      "is_cancelled": false
    }
  ]
}
```
