# Telegram Post Details

Get a single post from a public Telegram channel by its link. Returns the text, links, views, reactions, media and link preview.

## Endpoint

```
GET /v1/telegram/post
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
| `url` | Yes | Link to a public post (e.g. https://t.me/durov/300) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `post` | object | The post |
| `post.post_id` | integer | Post ID within the channel |
| `post.channel` | string | Username of the channel the post is in |
| `post.url` | string | Post URL |
| `post.channel_id` | integer | Telegram's numeric channel ID |
| `post.date` | string | Date and time posted (UTC) |
| `post.is_edited` | boolean | Whether it was edited after posting |
| `post.author_signature` | string | Name the post is signed with |
| `post.channel_title` | string | Title of the channel the post is in |
| `post.text` | string | Text content |
| `post.links` | array | Links in the text |
| `post.views` | integer | Number of views |
| `post.views_label` | string | Views as displayed (e.g. `1.36M`) |
| `post.views_is_exact` | boolean | Whether `views` is an exact figure |
| `post.reactions` | array | Reactions, one entry per emoji |
| `post.reactions[].emoji` | string | Reaction emoji |
| `post.reactions[].custom_emoji_id` | string | ID of the custom emoji, for custom reactions |
| `post.reactions[].paid` | boolean | Whether it is a paid Stars reaction |
| `post.reactions[].count` | integer | Number of times it was used |
| `post.reactions[].count_label` | string | Count as displayed (e.g. `9.03K`) |
| `post.reactions[].count_is_exact` | boolean | Whether `count` is an exact figure |
| `post.reactions_count` | integer | Total reactions across all emoji |
| `post.reactions_total_is_exact` | boolean | Whether `reactions_count` is an exact figure |
| `post.paid_stars` | integer | Stars given as paid reactions |
| `post.is_forwarded` | boolean | Whether the post was forwarded from another channel |
| `post.media` | array | Attached media |
| `post.media[].type` | string | `photo`, `video`, `round_video`, `document`, `audio`, `voice`, `sticker` or `location` |
| `post.media[].url` | string | Media URL |
| `post.media[].thumbnail` | string | Thumbnail URL |
| `post.media[].post_id` | integer | ID of the post the item belongs to (album items have their own) |
| `post.media[].duration` | string | Duration as displayed (e.g. `0:24`) |
| `post.media[].duration_seconds` | integer | Duration in seconds |
| `post.is_service` | boolean | Whether it is a service message (e.g. a pinned-post notice) |
| `post.channel_verified` | boolean | Whether the channel is verified |
| `region_withheld` | boolean | Whether Telegram withholds the content in some regions |
| `post.link_preview` | object | Preview card of the first link |
| `post.link_preview.url` | string | Linked URL |
| `post.link_preview.site_name` | string | Site name |
| `post.link_preview.title` | string | Page title |
| `post.link_preview.description` | string | Page description |
| `post.link_preview.image` | string | Preview image URL |
| `post.link_preview.video` | string | Preview video URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/telegram/post?url=https%3A%2F%2Ft.me%2Fdurov%2F300" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/telegram/post",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://t.me/durov/300"}
)
print(response.json())
```

## Example Response

```json
{
  "post": {
    "post_id": 300,
    "channel": "durov",
    "url": "https://t.me/durov/300",
    "channel_id": 1006503122,
    "date": "2024-06-30 06:48:04",
    "is_edited": false,
    "author_signature": "Pavel Durov",
    "channel_title": "Pavel Durov",
    "text": "🇺🇿 This week I visited Uzbekistan – and thoroughly enjoyed it 👍\n\n❤️ Uzbekistan loves Telegram: over 70% of the country’s 37 million people is on Telegram and their entire economy is run on our platform (every business in the country has a Telegram bot or channel). We are proud of this popularity and we love Uzbekistan back ❤️\n\n✨During my trip to Uzbekistan I was amazed by the modern infrastructure of quickly developing Tashkent, the mountainous landscapes of Eastern Uzbekistan, and the rich hist…",
    "links": [],
    "views": 3930000,
    "views_label": "3.93M",
    "views_is_exact": false,
    "reactions": [
      {
        "emoji": null,
        "custom_emoji_id": null,
        "paid": true,
        "count": 542,
        "count_label": "542",
        "count_is_exact": true
      },
      {
        "emoji": "❤‍🔥",
        "custom_emoji_id": null,
        "paid": false,
        "count": 65800,
        "count_label": "65.8K",
        "count_is_exact": false
      }
    ],
    "reactions_count": 85720,
    "reactions_total_is_exact": false,
    "paid_stars": 542,
    "is_forwarded": false,
    "media": [
      {
        "type": "photo",
        "url": "https://cdn4.telesco.pe/file/MIaeLOUjDuq-1BxDyM8__hqXUFLlOpZkCOTCFVHbnk93y53MhJHzImHlJOMmEraiwvmYOgqdH8NR0YBkqdm1THaa-HBjogTmtFZJpDi_Z3R0nRjylL3QxsqOXGPMCz3v8xbAEaSHCYTs3W-YXFECRj4rgToaTU4PgAmoO8t3qCfxDB43mH6hRIeCBoUEVhSaUcgfbCZTBHUl4XWBnh0JCGotOkINwdDQfJplkPTBOTo-n8QMD9BVF6tVdw7XTADF_CeDZGd4iz6NuHVwaBQx79Oy_ONCKt-OJ-KMdDzc2Jd3oLKJDMRSru7diO2f3yr0qRAreLEZoNt6848p5Dl6eg.jpg",
        "thumbnail": null,
        "post_id": 295,
        "duration": null,
        "duration_seconds": null
      },
      {
        "type": "photo",
        "url": "https://cdn4.telesco.pe/file/HFLg9254fqb-Gg4QATxVoGnJz5XzGgylXTOVnvOx1TSGL-DwBfFQG3f9_tglVil20XLDORcMFbXdjQcBW7XYX3LIGzteS7_vZNUzjniCp0YwsA1ZfZaBVgqVEf0MPM1oLWEHkPMkno89v7Z9igtmUzJLaKU3fRuYf7UIzuqoVkzJqAB0EXLXw08c7BZENnGI8eYqzmCT1mzipfs3YRsOzRQRKzxV_jOZApdDlZska9jT8ucEu-mNZ6a9Nic8UUa3M2lGIQtJw3-omPDKOU0CetpDRXcnrEgzHDJ25BXWzb-L4aOvadPYZJ-EjclasQFkhz3b3kkOC6DNhTBu3lsNWQ.jpg",
        "thumbnail": null,
        "post_id": 296,
        "duration": null,
        "duration_seconds": null
      }
    ],
    "is_service": false,
    "channel_verified": true,
    "link_preview": null
  },
  "region_withheld": false
}
```
