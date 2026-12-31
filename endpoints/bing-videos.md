# Bing Video Search

Search videos on Bing by keyword, across platforms such as YouTube and TikTok. Returns title, URL, channel, platform, duration, views, publish date and thumbnail for each video. Filters by video length, time period, country and language.

## Endpoint

```
GET /v1/bing/videos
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
| `pages` | No | Number of pages to fetch, 1-4 (default: 1). Each page returns up to 35 results |
| `country` | No | Country to search in, as a 2-letter code (default: us) |
| `language` | No | Language of the results, as a 2-letter code (default: en) |
| `duration` | No | Length of the video: any (default), short, medium, long |
| `time` | No | How far back to search: any (default), day, week, month, year |
| `safe_search` | No | SafeSearch level: off (default), moderate, strict |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `videos` | array | Array of matching videos |
| `videos[].video_id` | string | Bing's ID for the video |
| `videos[].title` | string | Video title |
| `videos[].url` | string | URL of the video on the platform that hosts it |
| `videos[].source` | string | Platform that hosts the video (e.g. `YouTube`, `TikTok`) |
| `videos[].channel_name` | string | Name of the channel or account that posted the video |
| `videos[].channel_url` | string | Channel URL |
| `videos[].thumbnail` | string | Thumbnail URL |
| `videos[].duration` | string | Duration in clock format (e.g. `10:13`) |
| `videos[].duration_seconds` | integer | Duration in seconds |
| `videos[].views` | integer | Number of views |
| `videos[].views_text` | string | View count as displayed (e.g. `245.3K views`) |
| `videos[].published_date` | string | When the video was published, as displayed (e.g. `1 month ago`, `Jul 21, 2025`) |
| `videos[].published_datetime_utc` | string | Approximate date and time published (UTC), worked out from the age Bing displays |
| `videos[].position` | integer | Position in the search results |
| `query` | string | Search keyword |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/bing/videos?query=how%20to%20bake%20bread" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/bing/videos",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "how to bake bread"}
)
print(response.json())
```

## Example Response

```json
{
  "videos": [
    {
      "video_id": "AAC039F5EF653AA133A8AAC039F5EF653AA133A8",
      "title": "How To Make Bread At Home | Jamie Oliver",
      "url": "https://www.youtube.com/watch?v=1NldsAtQlOc",
      "source": "YouTube",
      "channel_name": "Jamie Oliver",
      "channel_url": "https://www.youtube.com/channel/UCpSgg_ECBj25s9moCDfSTsA",
      "thumbnail": "https://th.bing.com/th/id/OVP.1RNvQz_2Tm2XANaxLSJ4VwEsDh?w=354&h=199&c=7&rs=1&qlt=70&r=0&o=7&pid=2.1&rm=3",
      "duration": "10:13",
      "duration_seconds": 613,
      "views": 245300,
      "views_text": "245.3K views",
      "published_date": "1 month ago",
      "published_datetime_utc": "2026-11-30T01:43:10Z",
      "position": 1
    },
    {
      "video_id": "5A74088BE6E7D69C7C845A74088BE6E7D69C7C84",
      "title": "A Bread Baking Tutorial | Bread Baking Basics for Beginners | Homemaking Basics",
      "url": "https://www.youtube.com/watch?v=luP7v2BVWuU",
      "source": "YouTube",
      "channel_name": "Little Village Homestead",
      "channel_url": "https://www.youtube.com/channel/UCGvW4zPgVJgbwKsxdcMXf3A",
      "thumbnail": "https://th.bing.com/th/id/OVP.TksjTPCfTjf5MtTf-UXqSQEsDh?w=354&h=199&c=7&rs=1&qlt=70&r=0&o=7&pid=2.1&rm=3",
      "duration": "22:57",
      "duration_seconds": 1377,
      "views": 1500000,
      "views_text": "1.5M views",
      "published_date": "Jul 21, 2025",
      "published_datetime_utc": "2025-07-21T00:00:00Z",
      "position": 2
    }
  ],
  "query": "how to bake bread",
  "pages": 1,
  "count": 30
}
```
