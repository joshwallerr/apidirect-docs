# YouTube Playlist Videos

Get the videos in a YouTube playlist, in playlist order, by playlist URL or playlist ID. Returns each video's title, link, channel, view count, duration, thumbnails and when it was published, plus the playlist's title.

## Endpoint

```
GET /v1/youtube/playlist/videos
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
| `url` | Yes | YouTube playlist URL or playlist ID (e.g. `UUX6OQ3DkcsbYNE6H8uQQuVA`) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 200 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `videos` | array | Array of the playlist's videos, in playlist order |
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
| `playlist_id` | string | YouTube playlist ID |
| `playlist_title` | string | Playlist title |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/youtube/playlist/videos?url=UUX6OQ3DkcsbYNE6H8uQQuVA" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/youtube/playlist/videos",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "UUX6OQ3DkcsbYNE6H8uQQuVA"}
)
print(response.json())
```

## Example Response

```json
{
  "videos": [
    {
      "type": "video",
      "video_id": "Cpu37OcZkDs",
      "title": "Rock Paper Scissors Trapdoors",
      "author": "MrBeast",
      "channel_id": "UCX6OQ3DkcsbYNE6H8uQQuVA",
      "views_text": "108M views",
      "views": 108000000,
      "date_text": "3 days ago",
      "video_length": "0:37",
      "position": 1,
      "thumbnails": [
        {
          "url": "https://i.ytimg.com/vi/Cpu37OcZkDs/hqdefault.jpg?sqp=-oaymwE1CKgBEF5IVfKriqkDKAgBFQAAiEIYAXABwAEG8AEB-AG2CIACgA-KAgwIABABGE4gUihlMA8=&rs=AOn4CLAOfFufV2sSwnkPp_SK2X0wjya52Q",
          "width": 168,
          "height": 94
        },
        {
          "url": "https://i.ytimg.com/vi/Cpu37OcZkDs/hqdefault.jpg?sqp=-oaymwE1CMQBEG5IVfKriqkDKAgBFQAAiEIYAXABwAEG8AEB-AG2CIACgA-KAgwIABABGE4gUihlMA8=&rs=AOn4CLDQX7xz6TT4ViGpXEfFfUamWbXGdg",
          "width": 196,
          "height": 110
        }
      ],
      "url": "https://www.youtube.com/watch?v=Cpu37OcZkDs"
    }
  ],
  "playlist_id": "UUX6OQ3DkcsbYNE6H8uQQuVA",
  "playlist_title": "Uploads from MrBeast",
  "pages": 1,
  "count": 200
}
```
