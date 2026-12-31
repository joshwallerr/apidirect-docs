# Douyin Comment Replies

Get the replies to a comment on a Douyin video by video URL or ID and comment ID. Returns each reply's text, likes, date, author and IP location, plus the total number of replies.

## Endpoint

```
GET /v1/douyin/comment/replies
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
| `comment_id` | Yes | ID of the comment, as returned by Video Comments (e.g. `7536831226755580735`) |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 20 results |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `replies` | array | Array of replies to the comment |
| `replies[].comment_id` | string | Comment ID of the reply |
| `replies[].video_id` | string | ID of the video the comment is on |
| `replies[].text` | string | Reply text |
| `replies[].likes` | integer | Number of likes |
| `replies[].date` | string | Date and time posted (UTC) |
| `replies[].date_timestamp` | integer | Date posted as a Unix timestamp in seconds |
| `replies[].author` | string | Commenter's Douyin username |
| `replies[].author_name` | string | Commenter's display name |
| `replies[].author_id` | string | Commenter's Douyin user ID |
| `replies[].author_sec_uid` | string | Commenter's secondary user ID (sec_uid) |
| `replies[].author_avatar` | string | URL to the commenter's profile picture |
| `replies[].author_region` | string | 2-letter region code of the commenter |
| `replies[].ip_location` | string | Province or country shown as the commenter's IP location |
| `replies[].is_hot` | boolean | Whether Douyin marks the comment as hot |
| `replies[].parent_comment_id` | string | ID of the comment the reply belongs to |
| `replies[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `total` | integer | Total number of replies to the comment |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/douyin/comment/replies?url=7536099766132935974&comment_id=7536831226755580735" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/douyin/comment/replies",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "7536099766132935974", "comment_id": "7536831226755580735"}
)
print(response.json())
```

## Example Response

```json
{
  "replies": [
    {
      "comment_id": "7549157952268550947",
      "video_id": "7536099766132935974",
      "text": "你是太小众了[尬笑]",
      "likes": 4,
      "date": "2025-09-12 11:08:27",
      "date_timestamp": 1757675307,
      "author": "19880725lavie",
      "author_name": "许多钱",
      "author_id": "109790356969",
      "author_sec_uid": "MS4wLjABAAAAIUOE9ckaorbfIFlPpFlpANUH58AY9E_aZM13Fm9SE-w",
      "author_avatar": "https://p3.douyinpic.com/aweme/100x100/aweme-avatar/tos-cn-i-0813c001_o0AEap30EvfACIJCYltDfAi9dLAFAAagAqmqIt.heic?from=2064092626",
      "author_region": "CN",
      "ip_location": "北京",
      "is_hot": false,
      "parent_comment_id": "7536831226755580735"
    },
    {
      "comment_id": "7547913876655964991",
      "video_id": "7536099766132935974",
      "text": "是呀 村里的[捂脸]",
      "likes": 4,
      "date": "2025-09-09 02:40:50",
      "date_timestamp": 1757385650,
      "author": "KMDX8181",
      "author_name": "国产皮卡哈弗SUV全车件",
      "author_id": "60715638013",
      "author_sec_uid": "MS4wLjABAAAAh5qBIaKfalZVi_gV_E_cKPJNN3Di_WN1Pj7wC7m9rO4",
      "author_avatar": "https://p3.douyinpic.com/aweme/100x100/aweme-avatar/tos-cn-avt-0015_9384c35407c35af1946234f287ace6f3.heic?from=2064092626",
      "author_region": "CN",
      "ip_location": "云南",
      "is_hot": false,
      "parent_comment_id": "7536831226755580735"
    }
  ],
  "total": 55,
  "has_next_page": true,
  "pages": 1,
  "count": 20
}
```
