# YouTube Channel Videos

Get a YouTube channel's videos, newest first, by channel URL, channel ID or @handle. Returns each video's title, link, view count, duration, thumbnails and when it was published.

## Endpoint

```
GET /v1/youtube/channel/videos
```

**Price:** $0.005 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `url` | Yes | YouTube channel URL, channel ID (e.g. `UCX6OQ3DkcsbYNE6H8uQQuVA`) or @handle (e.g. `@KhabyLame`) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 200 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `videos` | array | Array of the channel's videos, newest first |
| `videos[].type` | string | Video type (`video`) |
| `videos[].video_id` | string | YouTube video ID |
| `videos[].title` | string | Video title |
| `videos[].author` | string | Channel name, with any collaborating channels (e.g. `MrBeast and Mark Rober`) |
| `videos[].channel_id` | string | YouTube channel ID |
| `videos[].views_text` | string | View count as displayed (e.g. `79M views`) |
| `videos[].views` | integer | Number of views, rounded as in `views_text` |
| `videos[].date_text` | string | When the video was published, as displayed (e.g. `13 days ago`) |
| `videos[].video_length` | string | Video duration (e.g. `23:06`) |
| `videos[].position` | integer | Position in the list, starting at 1 |
| `videos[].thumbnails` | array | Video thumbnails, one entry per size |
| `videos[].thumbnails[].url` | string | Thumbnail image URL |
| `videos[].thumbnails[].width` | integer | Thumbnail width in pixels |
| `videos[].thumbnails[].height` | integer | Thumbnail height in pixels |
| `videos[].url` | string | Direct link to the video |
| `channel_id` | string | YouTube channel ID |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/youtube/channel/videos?url=UCX6OQ3DkcsbYNE6H8uQQuVA" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/youtube/channel/videos",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "UCX6OQ3DkcsbYNE6H8uQQuVA"}
)
print(response.json())
```

## Example Response

```json
{
  "videos": [
    {
      "type": "video",
      "video_id": "hUYP14z7zOQ",
      "title": "I Recreated Video Games in Real Life",
      "author": "MrBeast",
      "channel_id": "UCX6OQ3DkcsbYNE6H8uQQuVA",
      "views_text": "79M views",
      "views": 79000000,
      "date_text": "13 days ago",
      "video_length": "23:06",
      "position": 1,
      "thumbnails": [
        {
          "url": "https://i.ytimg.com/vi/hUYP14z7zOQ/hq720_custom_1.jpg?sqp=CPTI0dkG-oaymwEcCOgCEMoBSFXyq4qpAw4IARUAAIhCGAFwAcABBg==&rs=AOn4CLA_JMlcHi4y0vPGHWHV5yPFbEDiCA",
          "width": 360,
          "height": 202
        },
        {
          "url": "https://i.ytimg.com/vi/hUYP14z7zOQ/hq720_custom_1.jpg?sqp=CPTI0dkG-oaymwEcCNAFEJQDSFXyq4qpAw4IARUAAIhCGAFwAcABBg==&rs=AOn4CLC5bkm6G9QxivODSL42SKFNjeXQfg",
          "width": 720,
          "height": 404
        }
      ],
      "url": "https://www.youtube.com/watch?v=hUYP14z7zOQ"
    },
    {
      "type": "video",
      "video_id": "6C-xmYnZ_Rc",
      "title": "Drive Around Earth In Lamborghini, Keep It!",
      "author": "MrBeast",
      "channel_id": "UCX6OQ3DkcsbYNE6H8uQQuVA",
      "views_text": "155M views",
      "views": 155000000,
      "date_text": "1 month ago",
      "video_length": "49:40",
      "position": 2,
      "thumbnails": [
        {
          "url": "https://i.ytimg.com/vi/6C-xmYnZ_Rc/hq720.jpg?sqp=-oaymwEcCOgCEMoBSFXyq4qpAw4IARUAAIhCGAFwAcABBg==&rs=AOn4CLC9L5f2h43oQUU9ythzv3DCpCij2A",
          "width": 360,
          "height": 202
        },
        {
          "url": "https://i.ytimg.com/vi/6C-xmYnZ_Rc/hq720.jpg?sqp=-oaymwEcCNAFEJQDSFXyq4qpAw4IARUAAIhCGAFwAcABBg==&rs=AOn4CLAJklkR3lTR_xkpZ593lyt1dNpjgA",
          "width": 720,
          "height": 404
        }
      ],
      "url": "https://www.youtube.com/watch?v=6C-xmYnZ_Rc"
    }
  ],
  "channel_id": "UCX6OQ3DkcsbYNE6H8uQQuVA",
  "pages": 1,
  "count": 200
}
```
