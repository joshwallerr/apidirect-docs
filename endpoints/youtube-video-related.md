# YouTube Related Videos

Get the videos related to a YouTube video by video URL or video ID. Returns each related video's title, link, channel, view count, duration, thumbnails and when it was published.

## Endpoint

```
GET /v1/youtube/video/related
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
| `url` | Yes | YouTube video URL or 11-character video ID (e.g. `aircAruvnKk`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `videos` | array | Array of related videos |
| `videos[].type` | string | Video type (`video`) |
| `videos[].video_id` | string | YouTube video ID |
| `videos[].title` | string | Video title |
| `videos[].author` | string | Channel name, with any collaborating channels (e.g. `MrBeast and Mark Rober`) |
| `videos[].channel_id` | string | YouTube channel ID |
| `videos[].views_text` | string | View count as displayed (e.g. `9.9M views`) |
| `videos[].views` | integer | Number of views, rounded as in `views_text` |
| `videos[].date_text` | string | When the video was published, as displayed (e.g. `9y ago`) |
| `videos[].video_length` | string | Video duration (e.g. `23:06`) |
| `videos[].position` | integer | Position in the list, starting at 1 |
| `videos[].thumbnails` | array | Video thumbnails, one entry per size |
| `videos[].thumbnails[].url` | string | Thumbnail image URL |
| `videos[].thumbnails[].width` | integer | Thumbnail width in pixels |
| `videos[].thumbnails[].height` | integer | Thumbnail height in pixels |
| `videos[].url` | string | Direct link to the video |
| `video_id` | string | ID of the video the results are related to |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/youtube/video/related?url=aircAruvnKk" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/youtube/video/related",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "aircAruvnKk"}
)
print(response.json())
```

## Example Response

```json
{
  "videos": [
    {
      "type": "video",
      "video_id": "IHZwWFHWa-w",
      "title": "Gradient descent, how neural networks learn | Deep Learning Chapter 2",
      "author": "3Blue1Brown",
      "channel_id": "UCYO_jab_esuFRV4b17AJtAw",
      "views_text": "9.9M views",
      "views": 9900000,
      "date_text": "9y ago",
      "video_length": "20:33",
      "position": 1,
      "thumbnails": [
        {
          "url": "https://i.ytimg.com/vi/IHZwWFHWa-w/hqdefault.jpg?sqp=-oaymwEbCKgBEF5IVfKriqkDDggBFQAAiEIYAXABwAEG&rs=AOn4CLAFRzhl1cT820PYxXZ5Dz0v1UqSLw",
          "width": 168,
          "height": 94
        },
        {
          "url": "https://i.ytimg.com/vi/IHZwWFHWa-w/hqdefault.jpg?sqp=-oaymwEcCNACELwBSFXyq4qpAw4IARUAAIhCGAFwAcABBg==&rs=AOn4CLCPouoRbgRHG0Wjcw50cl5jyDKwEg",
          "width": 336,
          "height": 188
        }
      ],
      "url": "https://www.youtube.com/watch?v=IHZwWFHWa-w"
    },
    {
      "type": "video",
      "video_id": "wjZofJX0v4M",
      "title": "Transformers, the tech behind LLMs | Deep Learning Chapter 5",
      "author": "3Blue1Brown",
      "channel_id": "UCYO_jab_esuFRV4b17AJtAw",
      "views_text": "12M views",
      "views": 12000000,
      "date_text": "2y ago",
      "video_length": "27:14",
      "position": 2,
      "thumbnails": [
        {
          "url": "https://i.ytimg.com/vi/wjZofJX0v4M/hqdefault.jpg?sqp=-oaymwEbCKgBEF5IVfKriqkDDggBFQAAiEIYAXABwAEG&rs=AOn4CLAKaU0aq5oUTcjo2yq0TksFpHh6IQ",
          "width": 168,
          "height": 94
        },
        {
          "url": "https://i.ytimg.com/vi/wjZofJX0v4M/hqdefault.jpg?sqp=-oaymwEcCNACELwBSFXyq4qpAw4IARUAAIhCGAFwAcABBg==&rs=AOn4CLCLBy-XOBFyiLvL0MD8eEDgNwGrJw",
          "width": 336,
          "height": 188
        }
      ],
      "url": "https://www.youtube.com/watch?v=wjZofJX0v4M"
    }
  ],
  "video_id": "aircAruvnKk",
  "count": 19
}
```
