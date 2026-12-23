# Telegram Channel Search

Search the posts of a public Telegram channel by keyword or hashtag. Returns matching posts, newest first, with text, views, reactions and media.

## Endpoint

```
GET /v1/telegram/channel/search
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
| `query` | Yes | Words to find in the channel's posts, or a #hashtag |
| `pages` | No | Number of pages to fetch, 1-2 (default: 1). Each page returns up to 20 results |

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
| `posts[].reactions_count` | integer | Total reactions across all emoji |
| `posts[].reactions_total_is_exact` | boolean | Whether `reactions_count` is an exact figure |
| `posts[].paid_stars` | integer | Stars given as paid reactions |
| `posts[].is_forwarded` | boolean | Whether the post was forwarded from another channel |
| `posts[].link_preview` | object | Preview card of the first link |
| `posts[].link_preview.url` | string | Linked URL |
| `posts[].link_preview.site_name` | string | Site name |
| `posts[].link_preview.title` | string | Page title |
| `posts[].link_preview.description` | string | Page description |
| `posts[].link_preview.image` | string | Preview image URL |
| `posts[].link_preview.video` | string | Preview video URL |
| `posts[].is_service` | boolean | Whether it is a service message (e.g. a pinned-post notice) |
| `posts[].media` | array | Attached media |
| `posts[].media[].type` | string | `photo`, `video`, `round_video`, `document`, `audio`, `voice`, `sticker` or `location` |
| `posts[].media[].url` | string | Media URL |
| `posts[].media[].thumbnail` | string | Thumbnail URL |
| `posts[].media[].post_id` | integer | ID of the post the item belongs to (album items have their own) |
| `posts[].media[].duration` | string | Duration as displayed (e.g. `0:24`) |
| `posts[].media[].duration_seconds` | integer | Duration in seconds |
| `posts[].reactions` | array | Reactions, one entry per emoji |
| `posts[].reactions[].emoji` | string | Reaction emoji |
| `posts[].reactions[].custom_emoji_id` | string | ID of the custom emoji, for custom reactions |
| `posts[].reactions[].paid` | boolean | Whether it is a paid Stars reaction |
| `posts[].reactions[].count` | integer | Number of times it was used |
| `posts[].reactions[].count_label` | string | Count as displayed (e.g. `9.03K`) |
| `posts[].reactions[].count_is_exact` | boolean | Whether `count` is an exact figure |
| `has_next_page` | boolean | Whether more results are available |
| `region_withheld` | boolean | Whether Telegram withholds the content in some regions |
| `results_cap` | integer | Maximum number of matches a search returns |
| `query` | string | Echo of the search query |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/telegram/channel/search?channel=telegram&query=update" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/telegram/channel/search",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"channel": "telegram", "query": "update"}
)
print(response.json())
```

## Example Response

```json
{
  "channel": {
    "title": "Telegram News",
    "username": "telegram",
    "description": "The official Telegram on Telegram. Much recursion. Very Telegram. Wow.",
    "description_links": [],
    "profile_pic_url": "https://cdn1.telesco.pe/file/hf-XBgBlqnyX97Hh0pLLHQza70qu-on6ahmt2y3rQitYq1338aNPvxxhBdpv5Vs6Zs57lk_Yw-Go9lUYhGTh9SGGRF2laEIea5cyTmSi0OAUeaEAmkagjdYjoGCrFyn_DZi-t_XJMhCRIwLepxdUMX412XgIpC-pXftRNFOZKsHkBARBMpscPMu8X7L0Ww4azN-12426nTgV_OUqV_j79qUAvesGs0_SXtzjkafUZmtQx-ceOQkcagSd8727Yvph3mplocvSIQtOgGwWQq8eZY-pH33hvGxMHLtbdG7hzqYVuT-5kk6l1wyTP_Ul3kLVDOXSj91MAIPsGF6rZvy7vA.jpg",
    "is_verified": true,
    "is_scam": false,
    "subscriber_count_approx": 8910000,
    "subscriber_count_label": "8.91M",
    "counters": {
      "photos": 16,
      "videos": 228,
      "files": null,
      "links": 378
    },
    "url": "https://t.me/telegram"
  },
  "posts": [
    {
      "post_id": 439,
      "channel": "telegram",
      "url": "https://t.me/telegram/439",
      "channel_id": 1005640892,
      "date": "2026-04-09 07:02:48",
      "is_edited": true,
      "author_signature": null,
      "channel_title": "Telegram News",
      "text": "For all the features from this update, like scanning documents on iOS, extra security alerts to protect user privacy, and even more options for polls – check out our blog:\nhttps://telegram.org/blog/ai-editor-mighty-polls-and-more\n\nMarch Features\n1 • 2 • 3 • 4 • 5 • 6 • 7 • 8 • 9 • More",
      "links": [
        "https://telegram.org/blog/ai-editor-mighty-polls-and-more",
        "https://t.me/telegram/429",
        "https://t.me/telegram/430"
      ],
      "mentions": [],
      "views": 3110000,
      "views_label": "3.11M",
      "views_is_exact": false,
      "reactions_count": null,
      "reactions_total_is_exact": null,
      "paid_stars": null,
      "is_forwarded": false,
      "link_preview": {
        "url": "https://telegram.org/blog/ai-editor-mighty-polls-and-more",
        "site_name": "Telegram",
        "title": "AI Editor, Mighty Polls, Live Photos, Bots Managed by Bots, and More",
        "description": "In today's update we introduce an AI Editor that can translate, transform, or fix your text in just two taps, new features for Polls like attaching media and suggesting new responses for active polls, support for Live and Motion Photos in all apps, bots that…",
        "image": "https://cdn4.telesco.pe/file/P4BIKmTHTAeUpoGDkob2eq-08fcE4h66Dei5MiiZEizDvytePMXJXoaY_0NOxi1M2Nd_n93ODg6WApdUSnxYZBfgKCemsftKv0pU4vBExMZwXHN318LmPFf9FmIC8YNPDRXksbXJDu76xP7f4iGjo4JrRl49YD4ceqV0W7k3j160sOn9UfCiqQKPV73-6NW3UUU0dDf5rUksQxkG2p_8VqABPem0c3LECXocZN6e0qhcfkQUhTgPBiaWdjwqmOgPB3CNj5V2ZA7lMd8P45TRuDBxhiQnEBG7rXoXO_CXhYLIo7c1KcVxtdjQEsKW9iTnkBlCuaRAXppKhU1i_1O7kQ.jpg",
        "video": null
      },
      "is_service": false,
      "media": [],
      "reactions": []
    }
  ],
  "has_next_page": true,
  "region_withheld": false,
  "results_cap": 22,
  "query": "update",
  "pages": 1,
  "count": 20
}
```
