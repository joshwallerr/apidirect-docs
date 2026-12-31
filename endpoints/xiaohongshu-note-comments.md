# Xiaohongshu Note Comments

Get the comments on a Xiaohongshu note by URL or note ID. Returns each comment's text, likes, date, IP location, author, images, reply count and first replies. Sort by recommended, newest or most liked.

## Endpoint

```
GET /v1/xiaohongshu/note/comments
```

**Price:** $0.017 per page
**Free tier:** 20 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.017 |
| 10,001 to 50,000 | $0.0145 |
| 50,001 to 250,000 | $0.012 |
| 250,001 to 1,000,000 | $0.01 |
| Over 1,000,000 | $0.007 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `url` | Yes | Note URL or note ID (e.g. `6b226841000000000b0389e8`) |
| `sort_by` | No | Sort order: recommended (default), newest, most_liked |
| `pages` | No | Number of pages to fetch, 1-10 (default: 1). Each page returns up to 15 results |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `comments` | array | Array of comments |
| `comments[].comment_id` | string | Comment ID |
| `comments[].text` | string | Comment text |
| `comments[].likes` | integer | Number of likes |
| `comments[].date` | string | Date and time posted (UTC) |
| `comments[].ip_location` | string | IP location, as a province or city in China, or a country |
| `comments[].author_name` | string | Author's display name |
| `comments[].author_id` | string | Author's user ID |
| `comments[].reply_count` | integer | Number of replies |
| `comments[].note_id` | string | ID of the note the comment is on |
| `comments[].note_url` | string | URL of the note the comment is on |
| `comments[].images` | array | Image URLs |
| `comments[].is_author` | boolean | Whether the commenter is the note's author |
| `comments[].author_avatar` | string | Author's profile picture URL |
| `comments[].author` | string | Author's Xiaohongshu ID |
| `comments[].author_is_ai_agent` | boolean | Whether the commenter is an AI agent account |
| `comments[].mentioned_users` | array | Users mentioned in the text |
| `comments[].mentioned_users[].user_id` | string | User ID |
| `comments[].mentioned_users[].full_name` | string | Display name |
| `comments[].replies` | array | First replies to the comment |
| `comments[].replies[].comment_id` | string | Comment ID of the reply |
| `comments[].replies[].text` | string | Reply text |
| `comments[].replies[].likes` | integer | Number of likes |
| `comments[].replies[].date` | string | Date and time posted (UTC) |
| `comments[].replies[].ip_location` | string | IP location, as a province or city in China, or a country |
| `comments[].replies[].author_name` | string | Author's display name |
| `comments[].replies[].author_id` | string | Author's user ID |
| `comments[].replies[].reply_to_comment_id` | string | ID of the comment being replied to |
| `comments[].replies[].reply_to_author_name` | string | Display name of the user being replied to |
| `comments[].replies[].reply_to_author_id` | string | User ID of the user being replied to |
| `comments[].replies[].is_author` | boolean | Whether the commenter is the note's author |
| `comments[].replies[].author_avatar` | string | Author's profile picture URL |
| `comments[].replies[].author` | string | Author's Xiaohongshu ID |
| `comments[].replies[].author_is_ai_agent` | boolean | Whether the commenter is an AI agent account |
| `comments[].replies[].mentioned_users` | array | Users mentioned in the text |
| `comments[].replies[].mentioned_users[].user_id` | string | User ID |
| `comments[].replies[].mentioned_users[].full_name` | string | Display name |
| `comments[].replies[].images` | array | Image URLs |
| `comments[].replies[].comment_tags` | array | Labels shown on the comment |
| `comments[].replies[].comment_tags[].text` | string | Label (e.g. `user_top` for a pinned comment, `is_author` for the note's author) |
| `comments[].comment_tags` | array | Labels shown on the comment |
| `comments[].comment_tags[].text` | string | Label (e.g. `user_top` for a pinned comment, `is_author` for the note's author) |
| `comments[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `has_next_page` | boolean | Whether more results are available |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/xiaohongshu/note/comments?url=6b226841000000000b0389e8&sort_by=newest" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/xiaohongshu/note/comments",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "6b226841000000000b0389e8", "sort_by": "newest"}
)
print(response.json())
```

## Example Response

```json
{
  "comments": [
    {
      "comment_id": "6b330895000000003203d157",
      "text": "把郑钦文画的像村姑，明明男的模特妆容都很正常",
      "likes": 2,
      "date": "2026-12-29 01:10:46",
      "ip_location": "黑龙江",
      "author_name": "火中生蜉蝣",
      "author_id": "5c2ac006000000000702bea2",
      "reply_count": 0,
      "note_id": "6b226841000000000b0389e8",
      "note_url": "https://www.xiaohongshu.com/explore/6b226841000000000b0389e8",
      "images": [],
      "is_author": null,
      "author_avatar": "https://sns-avatar-qc.rednotecdn.com/avatar/1040g2jo324hbbbf80m005n1ao031tfl2ubkkje8?imageView2/2/w/1440/format/jpg",
      "author": "539286958",
      "author_is_ai_agent": null,
      "mentioned_users": [],
      "replies": [],
      "comment_tags": []
    },
    {
      "comment_id": "6b2f3e2f000000002c015439",
      "text": "网球裙应援服不要那么敷衍好嘛？",
      "likes": 1,
      "date": "2026-12-26 04:10:23",
      "ip_location": "上海",
      "author_name": "是瑞奇呀喵",
      "author_id": "68bda8c3000000001a00b99f",
      "reply_count": 0,
      "note_id": "6b226841000000000b0389e8",
      "note_url": "https://www.xiaohongshu.com/explore/6b226841000000000b0389e8",
      "images": [],
      "is_author": null,
      "author_avatar": "https://sns-avatar-qc.rednotecdn.com/avatar/1040g2jo31vmsbin0isd05q5tl31mhecv6os8aq0?imageView2/2/w/1440/format/jpg",
      "author": "18923752431",
      "author_is_ai_agent": null,
      "mentioned_users": [],
      "replies": [],
      "comment_tags": []
    }
  ],
  "has_next_page": true,
  "sort_by": "newest",
  "pages": 1,
  "count": 15
}
```
