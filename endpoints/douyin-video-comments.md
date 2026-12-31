# Douyin Video Comments

Get the top-level comments on a Douyin video by URL or video ID. Returns each comment's text, likes, reply count, date, author and IP location, plus the total number of comments on the video.

## Endpoint

```
GET /v1/douyin/video/comments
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
| `url` | Yes | Douyin video page URL or video ID (e.g. `7536099766132935974`) |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 50 results |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `comments` | array | Array of top-level comments |
| `comments[].comment_id` | string | Comment ID |
| `comments[].video_id` | string | ID of the video the comment is on |
| `comments[].text` | string | Comment text |
| `comments[].likes` | integer | Number of likes |
| `comments[].date` | string | Date and time posted (UTC) |
| `comments[].date_timestamp` | integer | Date posted as a Unix timestamp in seconds |
| `comments[].author` | string | Commenter's Douyin username |
| `comments[].author_name` | string | Commenter's display name |
| `comments[].author_id` | string | Commenter's Douyin user ID |
| `comments[].author_sec_uid` | string | Commenter's secondary user ID (sec_uid) |
| `comments[].author_avatar` | string | URL to the commenter's profile picture |
| `comments[].author_region` | string | 2-letter region code of the commenter |
| `comments[].ip_location` | string | Province or country shown as the commenter's IP location |
| `comments[].reply_count` | integer | Number of replies to the comment |
| `comments[].is_hot` | boolean | Whether Douyin marks the comment as hot |
| `comments[].parent_comment_id` | string | ID of the comment this one replies to (`0` for a top-level comment) |
| `comments[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `total` | integer | Total number of comments on the video |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/douyin/video/comments?url=7536099766132935974" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/douyin/video/comments",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "7536099766132935974"}
)
print(response.json())
```

## Example Response

```json
{
  "comments": [
    {
      "comment_id": "7536232982354182958",
      "video_id": "7536099766132935974",
      "text": "没有人觉得库迪好喝吗[宕机]",
      "likes": 3078,
      "date": "2025-08-08 15:12:59",
      "date_timestamp": 1754665979,
      "author": "90853543582",
      "author_name": "🌈七岁.",
      "author_id": "745949191211884",
      "author_sec_uid": "MS4wLjABAAAAwPB3T_dUoJ8Cq0xZVNi_ByULHnAUGWyRO13MunVDMNQ",
      "author_avatar": "https://p3-pc.douyinpic.com/aweme/100x100/aweme-avatar/tos-cn-avt-0015_3a0419c22aea2cf82fd016ea621c9f3c.jpeg?from=2064092626",
      "author_region": "CN",
      "ip_location": "云南",
      "reply_count": 516,
      "is_hot": true,
      "parent_comment_id": "0"
    },
    {
      "comment_id": "7536831226755580735",
      "video_id": "7536099766132935974",
      "text": "COSTA 太小众了 感觉 很少见到",
      "likes": 97,
      "date": "2025-08-10 06:15:37",
      "date_timestamp": 1754806537,
      "author": "KMDX8181",
      "author_name": "国产皮卡哈弗SUV全车件",
      "author_id": "60715638013",
      "author_sec_uid": "MS4wLjABAAAAh5qBIaKfalZVi_gV_E_cKPJNN3Di_WN1Pj7wC7m9rO4",
      "author_avatar": "https://p3-pc.douyinpic.com/aweme/100x100/aweme-avatar/tos-cn-avt-0015_9384c35407c35af1946234f287ace6f3.jpeg?from=2064092626",
      "author_region": "CN",
      "ip_location": "云南",
      "reply_count": 55,
      "is_hot": true,
      "parent_comment_id": "0"
    }
  ],
  "total": 16663,
  "has_next_page": true,
  "pages": 1,
  "count": 49
}
```
