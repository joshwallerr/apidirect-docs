# Google Short Video Search

Search short videos on Google by keyword, across platforms such as YouTube, TikTok, Instagram and Facebook. Returns title, URL, channel, platform, duration and preview image for each video. Filters by the dates the videos were posted.

## Endpoint

```
GET /v1/web/shorts
```

**Price:** $0.004 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.004 |
| 10,001 to 50,000 | $0.003 |
| 50,001 to 250,000 | $0.002 |
| 250,001 to 1,000,000 | $0.0015 |
| Over 1,000,000 | $0.001 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | Yes | Search keyword |
| `pages` | No | Number of pages to fetch, 1-10 (default: 1). Each page returns up to 10 results |
| `start_date` | No | Earliest date the video was posted, as YYYY-MM-DD |
| `end_date` | No | Latest date the video was posted, as YYYY-MM-DD |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `videos` | array | Array of matching short videos |
| `videos[].video_id` | string | Video ID (for YouTube, TikTok and Instagram, the ID in the video's URL) |
| `videos[].title` | string | Video title |
| `videos[].image_url` | string | Preview image URL |
| `videos[].video_url` | string | Video URL |
| `videos[].channel_name` | string | Name of the channel or account that posted the video |
| `videos[].source` | string | Platform that hosts the video (e.g. `YouTube`, `TikTok`) |
| `videos[].duration` | string | Duration in clock format (e.g. `0:55`) |
| `videos[].aspect_ratio` | number | Aspect ratio, as width divided by height (e.g. `0.6623`) |
| `videos[].position` | integer | Position on the result page |
| `videos[].rank` | integer | Overall rank across the pages returned |
| `query` | string | Search keyword |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/web/shorts?query=coffee%20art" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/web/shorts",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "coffee art"}
)
print(response.json())
```

## Example Response

```json
{
  "videos": [
    {
      "video_id": "ex79wHkVBxE",
      "title": "Latte art for beginners",
      "image_url": "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQD5fUzYRo-BmtxtvksDcaRHT-FvATKz0YHYekuKiiCFDKUd13gpbJgUeg&s=10",
      "video_url": "https://www.youtube.com/shorts/ex79wHkVBxE",
      "channel_name": "subminimal",
      "source": "YouTube",
      "duration": "0:55",
      "aspect_ratio": 0.6623,
      "position": 1,
      "rank": 1
    },
    {
      "video_id": "7525796308456590614",
      "title": "Latte Art Tutorial for Beginners: Heart, Rosetta & Tulip",
      "image_url": "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQa6RMwgXUKM_a_kGRkAJ5XOGBjllB5Qd7Ms0RDVVHhRQWRraeoRK75vR0&s=10",
      "video_url": "https://www.tiktok.com/@jameshoffmanncoffee/video/7525796308456590614?lang=en",
      "channel_name": "jameshoffmanncoffee",
      "source": "TikTok",
      "duration": "2:59",
      "aspect_ratio": 0.6623,
      "position": 2,
      "rank": 2
    }
  ],
  "query": "coffee art",
  "pages": 1,
  "count": 10
}
```
