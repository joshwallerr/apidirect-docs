# YouTube Channel Shorts

Get a YouTube channel's Shorts by channel URL, channel ID or @handle. Returns each Short's title, link, view count and thumbnails, with the channel's name and ID.

## Endpoint

```
GET /v1/youtube/channel/shorts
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
| `url` | Yes | YouTube channel URL, channel ID (e.g. `UC86suRFnqiw8zN6LIYxddYQ`) or @handle (e.g. `@KhabyLame`) |
| `pages` | No | Number of pages to fetch, 1-8 (default: 1). Each page returns up to 200 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `videos` | array | Array of the channel's Shorts |
| `videos[].type` | string | Video type (`shorts`) |
| `videos[].video_id` | string | YouTube video ID |
| `videos[].title` | string | Title of the Short |
| `videos[].views_text` | string | View count as displayed (e.g. `242K views`) |
| `videos[].views` | integer | Number of views, rounded as in `views_text` |
| `videos[].thumbnails` | array | Thumbnails of the Short, one entry per size |
| `videos[].thumbnails[].url` | string | Thumbnail image URL |
| `videos[].thumbnails[].width` | integer | Thumbnail width in pixels |
| `videos[].thumbnails[].height` | integer | Thumbnail height in pixels |
| `videos[].url` | string | Direct link to the Short |
| `videos[].position` | integer | Position in the list, starting at 1 |
| `videos[].channel_id` | string | YouTube channel ID |
| `videos[].author` | string | Channel name |
| `channel_id` | string | YouTube channel ID |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/youtube/channel/shorts?url=https%3A%2F%2Fwww.youtube.com%2F%40KhabyLame" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/youtube/channel/shorts",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.youtube.com/@KhabyLame"}
)
print(response.json())
```

## Example Response

```json
{
  "videos": [
    {
      "type": "shorts",
      "video_id": "0k8TdksO3CY",
      "title": "Yup… definitely getting fired. Possibly getting sued too #learnfromkhaby #comedy",
      "views_text": "244K views",
      "views": 244000,
      "thumbnails": [
        {
          "url": "https://i.ytimg.com/vi/0k8TdksO3CY/oardefault.jpg?sqp=-oaymwEdCJUDENAFSFWQAgHyq4qpAwwIARUAAIhCcAHAAQY=&rs=AOn4CLACgxLdTgndtL3QxH3KqdbBVj7fIg",
          "width": 405,
          "height": 720
        },
        {
          "url": "https://i.ytimg.com/vi/0k8TdksO3CY/oardefault.jpg?sqp=-oaymwEgCJUDEOAESFWQAgHyq4qpAw8IARUAAIhCcAHAAQbIAQE=&rs=AOn4CLBx2TDewTUPSad-KZm2bXekOfFqkg",
          "width": 405,
          "height": 608
        }
      ],
      "url": "https://www.youtube.com/shorts/0k8TdksO3CY",
      "position": 1,
      "channel_id": "UC86suRFnqiw8zN6LIYxddYQ",
      "author": "Khaby. Lame"
    },
    {
      "type": "shorts",
      "video_id": "6Tniz3ioRps",
      "title": "Less explaining. More creating\rTry @AdobeFirefly for free today. #adobepartner",
      "views_text": "261K views",
      "views": 261000,
      "thumbnails": [
        {
          "url": "https://i.ytimg.com/vi/6Tniz3ioRps/oardefault.jpg?sqp=-oaymwEdCJUDENAFSFWQAgHyq4qpAwwIARUAAIhCcAHAAQY=&rs=AOn4CLDNGKaInHfQSLeqBJQBe_50EBM8jg",
          "width": 405,
          "height": 720
        },
        {
          "url": "https://i.ytimg.com/vi/6Tniz3ioRps/oardefault.jpg?sqp=-oaymwEgCJUDEOAESFWQAgHyq4qpAw8IARUAAIhCcAHAAQbIAQE=&rs=AOn4CLBBp6_F3HAqGp_-XuNwtwQ0M4R2fA",
          "width": 405,
          "height": 608
        }
      ],
      "url": "https://www.youtube.com/shorts/6Tniz3ioRps",
      "position": 2,
      "channel_id": "UC86suRFnqiw8zN6LIYxddYQ",
      "author": "Khaby. Lame"
    }
  ],
  "channel_id": "UC86suRFnqiw8zN6LIYxddYQ",
  "pages": 1,
  "count": 200
}
```
