# Telegram Channel Posts

Get a public Telegram channel's posts, newest first. Returns text, links, views, reactions, media, link previews, forwards and replies for each post, plus the channel's details.

## Endpoint

```
GET /v1/telegram/channel/posts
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
| `channel` | Yes | Public channel username (with or without @) or t.me link |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 20 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `channel` | object | The channel |
| `channel.title` | string | Channel title |
| `channel.username` | string | Channel username |
| `channel.description` | string | Channel description |
| `channel.description_links` | array | Links in the description |
| `channel.profile_pic_url` | string | Channel photo URL |
| `channel.is_verified` | boolean | Whether the channel is verified |
| `channel.is_scam` | boolean | Whether Telegram marks the channel as a scam |
| `channel.subscriber_count_approx` | integer | Rounded subscriber count |
| `channel.subscriber_count_label` | string | Subscriber count as displayed (e.g. `8.92M`) |
| `channel.counters` | object | Number of items the channel has shared, by type |
| `channel.counters.photos` | integer | Photos shared |
| `channel.counters.videos` | integer | Videos shared |
| `channel.counters.files` | integer | Files shared |
| `channel.counters.links` | integer | Links shared |
| `channel.url` | string | Channel URL |
| `posts` | array | Array of posts, newest first |
| `posts[].post_id` | integer | Post ID within the channel |
| `posts[].channel` | string | Username of the channel the post is in |
| `posts[].url` | string | Post URL |
| `posts[].channel_id` | integer | Telegram's numeric channel ID |
| `posts[].date` | string | Date and time posted (UTC) |
| `posts[].is_edited` | boolean | Whether it was edited after posting |
| `posts[].author_signature` | string | Name the post is signed with |
| `posts[].channel_title` | string | Title of the channel the post is in |
| `posts[].text` | string | Text content |
| `posts[].links` | array | Links in the text |
| `posts[].mentions` | array | Usernames mentioned in the text |
| `posts[].views` | integer | Number of views |
| `posts[].views_label` | string | Views as displayed (e.g. `1.36M`) |
| `posts[].views_is_exact` | boolean | Whether `views` is an exact figure |
| `posts[].reactions` | array | Reactions, one entry per emoji |
| `posts[].reactions[].emoji` | string | Reaction emoji |
| `posts[].reactions[].custom_emoji_id` | string | ID of the custom emoji, for custom reactions |
| `posts[].reactions[].paid` | boolean | Whether it is a paid Stars reaction |
| `posts[].reactions[].count` | integer | Number of times it was used |
| `posts[].reactions[].count_label` | string | Count as displayed (e.g. `9.03K`) |
| `posts[].reactions[].count_is_exact` | boolean | Whether `count` is an exact figure |
| `posts[].reactions_count` | integer | Total reactions across all emoji |
| `posts[].reactions_total_is_exact` | boolean | Whether `reactions_count` is an exact figure |
| `posts[].paid_stars` | integer | Stars given as paid reactions |
| `posts[].is_forwarded` | boolean | Whether the post was forwarded from another channel |
| `posts[].media` | array | Attached media |
| `posts[].media[].type` | string | `photo`, `video`, `round_video`, `document`, `audio`, `voice`, `sticker` or `location` |
| `posts[].media[].url` | string | Media URL |
| `posts[].media[].thumbnail` | string | Thumbnail URL |
| `posts[].media[].post_id` | integer | ID of the post the item belongs to (album items have their own) |
| `posts[].media[].duration` | string | Duration as displayed (e.g. `0:24`) |
| `posts[].media[].duration_seconds` | integer | Duration in seconds |
| `posts[].is_service` | boolean | Whether it is a service message (e.g. a pinned-post notice) |
| `posts[].link_preview` | object | Preview card of the first link |
| `posts[].link_preview.url` | string | Linked URL |
| `posts[].link_preview.site_name` | string | Site name |
| `posts[].link_preview.title` | string | Page title |
| `posts[].link_preview.description` | string | Page description |
| `posts[].link_preview.image` | string | Preview image URL |
| `posts[].link_preview.video` | string | Preview video URL |
| `posts[].reply_to` | object | The message this one replies to |
| `posts[].reply_to.post_id` | integer | ID of the post replied to |
| `posts[].reply_to.url` | string | URL of the post replied to |
| `posts[].reply_to.author_name` | string | Display name of its author |
| `posts[].reply_to.text` | string | Start of its text |
| `posts[].forwarded_from` | object | Where the post was forwarded from |
| `posts[].forwarded_from.name` | string | Name of the original channel or author |
| `posts[].forwarded_from.url` | string | URL of the original post |
| `posts[].forwarded_from.username` | string | Username of the original channel |
| `posts[].forwarded_from.post_id` | integer | ID of the original post |
| `posts[].media[].unavailable_reason` | string | Why the media has no URL, when Telegram gives a reason |
| `has_next_page` | boolean | Whether more results are available |
| `region_withheld` | boolean | Whether Telegram withholds the content in some regions |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/telegram/channel/posts?channel=durov" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/telegram/channel/posts",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"channel": "durov"}
)
print(response.json())
```

## Example Response

```json
{
  "channel": {
    "title": "Pavel Durov",
    "username": "durov",
    "description": "Founder/CEO/Owner of Telegram.\n\nFounder of TON/Gram.\n\nHalf-part troll.",
    "description_links": [],
    "profile_pic_url": "https://cdn4.telesco.pe/file/otv_PmVShnURxpcgAyPe-3c2qT37Q9BXcGYIlghhqeZHyFTRyBKOUwPOzOCyi0gzptT4UJJZMYP1TzkTgeogsjJ3HwC1MiCBn9VvseKixJxwaJnytcRC9BmfzXrOqHmmBLVOKUQcPl3yEuTJR4sPYeQ3-7p2ebH1nahs9-3hhC6C6TxHPfbc5PoeUNzWSS08u2JCYBzhoIizZNDw-HKp5wZgj0Gde-4oNS0PXRayikjwgSk4uqutKRN4-Okc5Ho7xwbHZ647Aee0trq3aaobzZM005IHTJ-pqtOksv5ZPhP4xuFRqKjiQRBloW1aGS9pxC-0bFhYDFYgw4aLDkPBeA.jpg",
    "is_verified": true,
    "is_scam": false,
    "subscriber_count_approx": 9650000,
    "subscriber_count_label": "9.65M",
    "counters": {
      "photos": 108,
      "videos": 47,
      "files": null,
      "links": 210
    },
    "url": "https://t.me/durov"
  },
  "posts": [
    {
      "post_id": 573,
      "channel": "durov",
      "url": "https://t.me/durov/573",
      "channel_id": 1006503122,
      "date": "2026-11-25 12:56:51",
      "is_edited": false,
      "author_signature": "Pavel Durov",
      "channel_title": "Pavel Durov",
      "text": "💰 He actually paid $1,000,000 in Grams for @liar.\n\nhttps://fragment.com/username/liar\n\nI'd say he's trustworthy, but I don't want to damage his new brand.",
      "links": [
        "https://fragment.com/username/liar"
      ],
      "mentions": [
        "liar"
      ],
      "views": 2240000,
      "views_label": "2.24M",
      "views_is_exact": false,
      "reactions": [
        {
          "emoji": null,
          "custom_emoji_id": null,
          "paid": true,
          "count": 2610,
          "count_label": "2.61K",
          "count_is_exact": false
        },
        {
          "emoji": null,
          "custom_emoji_id": "5334575279731909928",
          "paid": false,
          "count": 19600,
          "count_label": "19.6K",
          "count_is_exact": false
        }
      ],
      "reactions_count": 33620,
      "reactions_total_is_exact": false,
      "paid_stars": 2610,
      "is_forwarded": false,
      "media": [],
      "is_service": false,
      "link_preview": {
        "url": "https://fragment.com/username/liar",
        "site_name": "Fragment Auctions",
        "title": "Buy @liar",
        "description": "Check the current availability of @liar, a Telegram collectible username.",
        "image": "https://cdn4.telesco.pe/file/aRJGwiXq99Za8xepjbbicP-K2wqJtMqotGnGiqBsOfqIpg7owRdqdi5CkFdt0JJz5VQV0uHbVgx5jyEs4XamLxIue7Q7xFoWcXWFJUQqS77KkSXcWIwbTa1FgYplZr3LLw2yxNnzhVw3xFZwiSUbqR6XsEEXZgyjUPHTCPSXJowSwSWkpgO2mpGS-ipp9K5TcfVN4npMl9uKjM4Q4sIVClU50uxIor9mW0vZMrZuiSO74jWFYqI1PN5CMBC5oHImPoApMsb_deEuo3yNGgq0Ta9mmVi9njvOwomTNeopyG1z3I2b4BiXhrggREmGyJ68yqCvBU4CeAbxMVnsiG7kSw.jpg",
        "video": null
      },
      "reply_to": {
        "post_id": 572,
        "url": "https://t.me/durov/572",
        "author_name": "Pavel Durov",
        "text": "Someone offered me $1M for the @liar username on Telegram.  I want to believe the money is real.  But it's hard to trust a man who wants to be known as @liar 🤔"
      },
      "forwarded_from": null
    }
  ],
  "has_next_page": true,
  "region_withheld": false,
  "pages": 1,
  "count": 20
}
```
