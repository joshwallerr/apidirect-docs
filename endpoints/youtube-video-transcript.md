# YouTube Video Transcript

Get a YouTube video's transcript by video URL or video ID, with an optional language. Returns the transcript as timed segments, each with its text, start time and end time.

## Endpoint

```
GET /v1/youtube/video/transcript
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
| `url` | Yes | YouTube video URL or 11-character video ID (e.g. `8jPQjjsBbIc`) |
| `language` | No | Preferred transcript language, as a language code (e.g. `en`, `de`, `ja`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `segments` | array | Array of transcript segments |
| `segments[].start_ms` | integer | Start time of the segment in milliseconds |
| `segments[].end_ms` | integer | End time of the segment in milliseconds |
| `segments[].start_time` | string | Start time of the segment in the video (e.g. `0:13`) |
| `segments[].text` | string | Transcript text of the segment |
| `video_id` | string | YouTube video ID |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/youtube/video/transcript?url=8jPQjjsBbIc" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/youtube/video/transcript",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "8jPQjjsBbIc"}
)
print(response.json())
```

## Example Response

```json
{
  "segments": [
    {
      "start_ms": 13240,
      "end_ms": 15800,
      "start_time": "0:13",
      "text": "A few years ago, I broke into my own house."
    },
    {
      "start_ms": 16880,
      "end_ms": 22976,
      "start_time": "0:16",
      "text": "I had just driven home, it was around midnight in the dead of Montreal winter, I had been visiting my friend, Jeff, across town,"
    }
  ],
  "video_id": "8jPQjjsBbIc",
  "count": 101
}
```
