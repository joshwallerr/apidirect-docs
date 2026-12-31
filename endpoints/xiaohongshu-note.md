# Xiaohongshu Note Details

Get a Xiaohongshu note by URL or note ID. Returns the full text, images, hashtags, likes, saves, comments, shares, author, IP location and the top comments.

## Endpoint

```
GET /v1/xiaohongshu/note
```

**Price:** $0.017 per request
**Free tier:** 20 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.017 |
| 10,001 to 50,000 | $0.0145 |
| 50,001 to 250,000 | $0.012 |
| 250,001 to 1,000,000 | $0.01 |
| Over 1,000,000 | $0.007 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `url` | Yes | Note URL or note ID (e.g. `6b226841000000000b0389e8`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `note` | object | The note |
| `note.note_id` | string | Note ID |
| `note.url` | string | Note URL |
| `note.title` | string | Note title |
| `note.text` | string | Full text of the note |
| `note.likes` | integer | Number of likes |
| `note.saves` | integer | Number of saves |
| `note.comments` | integer | Number of comments |
| `note.shares` | integer | Number of shares |
| `note.date` | string | Date and time posted (UTC) |
| `note.ip_location` | string | IP location, as a province or city in China, or a country |
| `note.author_name` | string | Author's display name |
| `note.author_id` | string | Author's user ID |
| `note.is_video` | boolean | Whether the note is a video |
| `note.author_avatar` | string | Author's profile picture URL |
| `note.author_url` | string | Author's profile URL |
| `note.images` | array | Image URLs |
| `note.hashtags` | array | Names of the hashtags on the note |
| `note.hashtag_details` | array | The hashtags on the note with their IDs |
| `note.hashtag_details[].name` | string | Hashtag name |
| `note.hashtag_details[].hashtag_id` | string | Hashtag ID |
| `note.author` | string | Author's Xiaohongshu ID |
| `note.author_verified` | boolean | Whether the author is verified |
| `note.language` | string | Language code of the note (e.g. `zh`) |
| `note.cover_image_url` | string | Cover image URL |
| `note.is_live_photo` | boolean | Whether the note contains live photos |
| `note.top_comments` | array | The comments shown first on the note |
| `note.top_comments[].comment_id` | string | Comment ID |
| `note.top_comments[].text` | string | Comment text |
| `note.top_comments[].likes` | integer | Number of likes |
| `note.top_comments[].date` | string | Date and time posted (UTC) |
| `note.top_comments[].ip_location` | string | IP location, as a province or city in China, or a country |
| `note.top_comments[].author_name` | string | Author's display name |
| `note.top_comments[].author_id` | string | Author's user ID |
| `note.top_comments[].reply_count` | integer | Number of replies |
| `note.top_comments[].note_id` | string | ID of the note the comment is on |
| `note.top_comments[].note_url` | string | URL of the note the comment is on |
| `note.top_comments[].is_author` | boolean | Whether the commenter is the note's author |
| `note.top_comments[].author_avatar` | string | Author's profile picture URL |
| `note.top_comments[].author_is_ai_agent` | boolean | Whether the commenter is an AI agent account |
| `note.top_comments[].images` | array | Image URLs |
| `note.updated_at` | string | Date and time the note was last updated (UTC) |
| `note.video_duration` | integer | Video duration in seconds |
| `note.is_likes_estimated` | boolean | Whether `likes` is a rounded figure |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/xiaohongshu/note?url=https%3A%2F%2Fwww.xiaohongshu.com%2Fexplore%2F6b226841000000000b0389e8%3Fxsec_token%3DAB3JvUaa37u94qJWLEu9CJa0z5ZOpARBYvXT0C_TxrS5I%253D" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/xiaohongshu/note",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.xiaohongshu.com/explore/6b226841000000000b0389e8?xsec_token=AB3JvUaa37u94qJWLEu9CJa0z5ZOpARBYvXT0C_TxrS5I%3D"}
)
print(response.json())
```

## Example Response

```json
{
  "note": {
    "note_id": "6b226841000000000b0389e8",
    "url": "https://www.xiaohongshu.com/explore/6b226841000000000b0389e8?xsec_token=AB3JvUaa37u94qJWLEu9CJa0z5ZOpARBYvXT0C_TxrS5I%3D",
    "title": "这个羊年，准备好当主角了吗？",
    "text": "天生有角，就该亮出锋芒。\n把新年的约定俗成，\n玩出自己的新主张。\n怎么穿，怎么玩，必须由你说了算。\n露头角，当主角。\n\t\n耐克羊年「露头角」系列，\n用“扬、阳、羊”三大原创符号，\n玩转三阳开泰的好寓意。\n为运动与日常装备注入全新表达，\n让敢露头角的你穿出新年新花样。\n\t\n全新装备即将全线发售，\n入手耐克羊年「露头角」系列，\n羊年亮出主角光环。\n\t\n#耐克羊年露头角系列[话题]#\n#露头角当主角[话题]#\n#耐克羊年限定[话题]#",
    "likes": 3093,
    "saves": 171,
    "comments": 116,
    "shares": 239,
    "date": "2026-12-16 10:30:25",
    "ip_location": null,
    "author_name": "NIKE",
    "author_id": "5c65661700000000100130cf",
    "is_video": false,
    "author_avatar": "https://sns-avatar-qc.rednotecdn.com/avatar/1040g2jo317afvkjmka005n35cobk2c6fblabqa8?imageView2/2/w/120/format/jpg",
    "author_url": "https://www.xiaohongshu.com/user/profile/5c65661700000000100130cf",
    "images": [
      "https://sns-web-i10.rednotecdn.com/202612300955/bc00d9b619a1569b9490fda87da6c5e2/notes_pre_post/1040g3k0328pkeg8eie005n35cobk2c6f220c0k8!rnh5jpg",
      "https://sns-web-i10.rednotecdn.com/202612300955/186704e5f618546701a02f27ec4036c3/notes_pre_post/1040g3k0328pkeg8eie0g5n35cobk2c6f1e9fekg!rnh5jpg",
      "https://sns-web-i10.rednotecdn.com/202612300955/c45fe33248383547afe3fde7fb45522d/notes_pre_post/1040g3k0328pkeg8eie105n35cobk2c6ffhmu9ug!rnh5jpg"
    ],
    "hashtags": [
      "耐克羊年露头角系列",
      "露头角当主角",
      "耐克羊年限定"
    ],
    "hashtag_details": [
      {
        "name": "耐克羊年露头角系列",
        "hashtag_id": "6b1ba5bc0000000030026d0d"
      },
      {
        "name": "露头角当主角",
        "hashtag_id": "6b20b3ed000000002b03e842"
      }
    ],
    "author": "49314015495",
    "author_verified": false,
    "language": "zh",
    "cover_image_url": "https://sns-web-i10.rednotecdn.com/202612300955/bc00d9b619a1569b9490fda87da6c5e2/notes_pre_post/1040g3k0328pkeg8eie005n35cobk2c6f220c0k8!rnh5jpg",
    "is_live_photo": true,
    "top_comments": [
      {
        "comment_id": "6b226e920000000030000a85",
        "text": "郑钦文你帅啊啊啊！想要这张的花絮！！！！！",
        "likes": 202,
        "date": "2026-12-16 10:57:23",
        "ip_location": "广东",
        "author_name": "钦文的猪脚饭",
        "author_id": "66b89a06000000001d031cd4",
        "reply_count": 5,
        "note_id": "6b226841000000000b0389e8",
        "note_url": "https://www.xiaohongshu.com/explore/6b226841000000000b0389e8",
        "is_author": false,
        "author_avatar": "https://sns-avatar-qc.rednotecdn.com/avatar/1040g2jo31tvc78dlgo6g5ploj837e76kb64h6ug?imageView2/2/w/120/format/jpg",
        "author_is_ai_agent": false,
        "images": [
          "https://sns-img-qc.xhscdn.com/comment/1040g4b8328ra7odbiie05ploj837e76ko3bs740"
        ]
      },
      {
        "comment_id": "6b2348500000000005037bbc",
        "text": "哇塞 ！ 星星",
        "likes": 6,
        "date": "2026-12-17 02:26:26",
        "ip_location": "江苏",
        "author_name": "君然",
        "author_id": "566616a303eb847d4221c703",
        "reply_count": 6,
        "note_id": "6b226841000000000b0389e8",
        "note_url": "https://www.xiaohongshu.com/explore/6b226841000000000b0389e8",
        "is_author": false,
        "author_avatar": "https://sns-avatar-qc.rednotecdn.com/avatar/1040g2jo32780s21o6c0043pmleba7ho3dpkj12o?imageView2/2/w/120/format/jpg",
        "author_is_ai_agent": false,
        "images": [
          "https://sns-img-qc.xhscdn.com/comment/1040g4b8328s4qajj2i0g43pmleba7ho3k9rs1a8"
        ]
      }
    ],
    "updated_at": "2026-12-16 10:30:25",
    "video_duration": null,
    "is_likes_estimated": null
  }
}
```
