# Telegram Post Comments

Get the comments on a public Telegram channel post by its link. Returns each comment's author, text, reactions, media and the comment it replies to.

## Endpoint

```
GET /v1/telegram/post/comments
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
| `url` | Yes | Link to a public post (e.g. https://t.me/durov/300) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 100 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `comments` | array | Array of comments |
| `comments[].comment_id` | integer | Comment ID |
| `comments[].date` | string | Date and time posted (UTC) |
| `comments[].author_name` | string | Author's display name |
| `comments[].author` | string | Author's username |
| `comments[].author_url` | string | Author's profile URL |
| `comments[].author_avatar` | string | Author's photo URL |
| `comments[].text` | string | Text content |
| `comments[].links` | array | Links in the text |
| `comments[].mentions` | array | Usernames mentioned in the text |
| `comments[].parent_comment_id` | integer | ID of the comment this one replies to |
| `comments[].reactions` | array | Reactions, one entry per emoji |
| `comments[].reactions[].emoji` | string | Reaction emoji |
| `comments[].reactions[].custom_emoji_id` | string | ID of the custom emoji, for custom reactions |
| `comments[].reactions[].paid` | boolean | Whether it is a paid Stars reaction |
| `comments[].reactions[].count` | integer | Number of times it was used |
| `comments[].reactions[].count_label` | string | Count as displayed (e.g. `9.03K`) |
| `comments[].reactions[].count_is_exact` | boolean | Whether `count` is an exact figure |
| `comments[].reactions_count` | integer | Total reactions across all emoji |
| `comments[].is_edited` | boolean | Whether it was edited after posting |
| `comments[].reply_to` | object | The message this one replies to |
| `comments[].reply_to.author_name` | string | Display name of its author |
| `comments[].reply_to.text` | string | Start of its text |
| `comments[].media` | array | Attached media |
| `comments[].media[].type` | string | `photo`, `video`, `round_video`, `document`, `audio`, `voice`, `sticker` or `location` |
| `comments[].media[].url` | string | Media URL |
| `comments[].media[].thumbnail` | string | Thumbnail URL |
| `comments[].media[].post_id` | integer | ID of the post the item belongs to (album items have their own) |
| `comments[].media[].duration` | string | Duration as displayed (e.g. `0:24`) |
| `comments[].media[].duration_seconds` | integer | Duration in seconds |
| `post_url` | string | URL of the post the comments belong to |
| `comments_available` | boolean | Whether the post has comments enabled |
| `total` | integer | Total number of comments on the post |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/telegram/post/comments?url=https%3A%2F%2Ft.me%2Ftginfo%2F4400" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/telegram/post/comments",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://t.me/tginfo/4400"}
)
print(response.json())
```

## Example Response

```json
{
  "comments": [
    {
      "comment_id": 1808020,
      "date": "2026-04-02 00:16:22",
      "author_name": "Рок",
      "author": "roknrolltg",
      "author_url": "https://t.me/roknrolltg",
      "author_avatar": "https://cdn4.telesco.pe/file/vTaE790r-sOstmF_8YFO0oReg96m7qZTobUmQy5UNrVWboyv4cA5CoVAhVo2gpeU27mVArQ1DVgNSsBR4gWOibDTMAtj9YV_U72ZAzZGdgrQQt1-1womPvpNmrXh3zgWA6nBgw5euzcmDjznSfX4_-V1X7MnIMBO-iU3FErXtDDhkf9dq-2zoW-MUnviMXnszHMI8BSJnXn0xHHG9ZOWel4VQjs8B98EwhSvKE3YF4amdXgLuZZUCso7hzhC7EJY4qZfuh8tHyqDk0tc-duQ5kcscyiIRmJ1KksNfpoz4PNxj-5j3w5Hne-T2mIa_Lt3mGwnUpcqsyH8O7-qG3_XwA.jpg",
      "text": "От РКН более прикольные новости на 1 апреля. Через всех российских операторов связи полностью обрезали доступ к серверам Telegram — теперь даже пинги не проходят (раньше просто замедляли, сейчас заблокировали).  + новая новость - начали жёстко закручивать гайки протоколу MTProto,  встроенные прокси почти не помогают.",
      "links": [],
      "mentions": [],
      "parent_comment_id": null,
      "reactions": [
        {
          "emoji": "🌚",
          "custom_emoji_id": null,
          "paid": false,
          "count": 1,
          "count_label": "1",
          "count_is_exact": true
        },
        {
          "emoji": "🫡",
          "custom_emoji_id": null,
          "paid": false,
          "count": 1,
          "count_label": "1",
          "count_is_exact": true
        }
      ],
      "reactions_count": 3,
      "is_edited": false,
      "reply_to": null,
      "media": []
    }
  ],
  "post_url": "https://t.me/tginfo/4400",
  "comments_available": true,
  "total": 133,
  "has_next_page": true,
  "pages": 1,
  "count": 100
}
```
