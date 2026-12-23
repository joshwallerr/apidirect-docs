# Snapchat User Stories

Get the current public story of a Snapchat account by username. Returns the story's title, thumbnail, date and snap count, and each snap's media type, media URL, preview image and display time.

## Endpoint

```
GET /v1/snapchat/user/stories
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
| `username` | Yes | Snapchat username (e.g. kyliejenner) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `story` | object | The account's current public story |
| `story.story_id` | string | Story ID |
| `story.title` | string | Story title |
| `story.thumbnail` | string | Thumbnail URL |
| `story.video_preview_url` | string | Preview video URL |
| `story.url` | string | Story URL |
| `story.date` | string | Date and time posted (UTC) |
| `story.snap_count` | integer | Number of snaps |
| `stories` | array | Array of snaps in the current story |
| `stories[].snap_index` | integer | Position of the snap, from 0 |
| `stories[].snap_id` | string | Snap ID |
| `stories[].media_type` | string | `image` or `video` |
| `stories[].media_url` | string | Media URL |
| `stories[].media_preview_url` | string | Preview image URL |
| `stories[].duration_ms` | integer | Display time in milliseconds, for image snaps |
| `username` | string | Snapchat username |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/snapchat/user/stories?username=kyliejenner" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/snapchat/user/stories",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "kyliejenner"}
)
print(response.json())
```

## Example Response

```json
{
  "story": null,
  "stories": [],
  "username": "kyliejenner",
  "count": 0
}
```
