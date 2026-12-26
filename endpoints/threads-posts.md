# Threads Posts

Search Threads posts by keyword. Returns post text, engagement metrics (likes, replies, reposts, quotes, reshares), author metadata, attached media, and link previews.

## Endpoint

```
GET /v1/threads/posts
```

**Price:** $0.005 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 50,000 | $0.005 |
| 50,001 to 250,000 | $0.003 |
| 250,001 to 1,000,000 | $0.002 |
| Over 1,000,000 | $0.001 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | Yes | Search keyword (max 500 characters) |
| `pages` | No | Number of pages to fetch, 1-200 (default: 1). The first page returns about 20 posts and later pages about 10; you are billed per page returned. |
| `sort_by` | No | Sort order: `most_recent` or `relevance` (default: `relevance`) |
| `get_sentiment` | No | Set to `true` to add AI emotion analysis (Plutchik's Wheel) to each result. Adds +$0.001 per page to the cost. Returns emotion scores, dominant emotion, intensity, and polarity. |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `posts` | array | Array of matching posts |
| `posts[].title` | string | Post title (format: @username on Threads) |
| `posts[].url` | string | Direct link to the post |
| `posts[].date` | string | Publication date and time (UTC, YYYY-MM-DD HH:MM:SS) |
| `posts[].author` | string | Author's Threads username |
| `posts[].source` | string | `"Threads"` |
| `posts[].domain` | string | `"threads.com"` |
| `posts[].snippet` | string | Post text content |
| `posts[].likes` | integer | Number of likes |
| `posts[].replies` | integer | Number of replies |
| `posts[].reposts` | integer | Number of reposts |
| `posts[].quotes` | integer | Number of quote posts |
| `posts[].reshares` | integer | Number of times reshared to other surfaces |
| `posts[].author_name` | string | Author's display name (empty on some search results) |
| `posts[].author_verified` | boolean | Whether the author is verified |
| `posts[].is_reply` | boolean | Whether the post is a reply |
| `posts[].media_type` | string | Post type: `text`, `image`, `video`, or `carousel` |
| `posts[].image_url` | string | Cover image URL for image/video/carousel posts, empty for text-only (temporary; valid ~6-24 hours) |
| `posts[].video_url` | string | Direct video URL for video posts, empty otherwise (temporary; valid ~6-24 hours) |
| `posts[].width` | integer | Media width in pixels (0 when not applicable) |
| `posts[].height` | integer | Media height in pixels (0 when not applicable) |
| `posts[].has_audio` | boolean | Whether the post's video has audio |
| `posts[].reply_control` | string | Who can reply (e.g. `everyone`) |
| `posts[].hashtags` | array | Hashtags used in the post |
| `posts[].mentions` | array | Usernames mentioned in the post |
| `posts[].carousel_media` | array | Slides for carousel posts (`media_id`, `is_video`, `image_url`, `video_url`, `width`, `height`); empty otherwise |
| `posts[].link_preview` | object \| null | Link preview for posts sharing a URL (`url`, `display_url`, `title`, `description`, `image_url`, `favicon_url`), or null |
| `posts[].quoted_post` | object \| null | The embedded quoted/reposted post (same post shape, without `ai_label`), or null |
| `posts[].location` | object/null | Place the post is tagged with: `id` and `name`. `null` when the post has no tagged place or it isn't available |
| `posts[].post_id` | string | Threads post ID |
| `posts[].code` | string | Post shortcode (used in the post URL) |
| `posts[].ai_label` | object | Threads' AI label. Not included on `quoted_post` |
| `posts[].ai_label.detection_method` | string | How Threads applied the label, for example `"SELF_DISCLOSURE_FLOW"` (the creator labelled the post), `"C2PA_METADATA"` (detected from the file), or `"NONE"` (no label) |
| `posts[].sentiment` | object/null | Emotion analysis results. Only present when `get_sentiment=true`. Returns `null` if analysis fails. |
| `posts[].sentiment.emotions` | object | Plutchik emotion scores (0-100) for: `joy`, `trust`, `fear`, `surprise`, `sadness`, `disgust`, `anger`, `anticipation`. |
| `posts[].sentiment.dominant_emotion` | string | The emotion with the highest score. |
| `posts[].sentiment.emotional_intensity` | integer | Overall emotional intensity on a scale of 0-10. |
| `posts[].sentiment.polarity` | string | Overall sentiment polarity: `positive`, `negative`, or `neutral`. |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/threads/posts?query=technology&pages=2" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/threads/posts",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "technology", "pages": 2}
)
print(response.json())
```

## Example Response

```json
{
  "posts": [
    {
      "title": "@technologybrief on Threads",
      "url": "https://www.threads.com/@technologybrief/post/DaqCqtWHdiU",
      "date": "2026-07-08 14:22:31",
      "author": "technologybrief",
      "source": "Threads",
      "domain": "threads.com",
      "snippet": "Most people don't realize how many tech giants are already deep in bear-market territory.",
      "likes": 1284,
      "replies": 96,
      "reposts": 41,
      "quotes": 12,
      "reshares": 23,
      "author_name": "Technology Brief",
      "author_verified": true,
      "is_reply": false,
      "media_type": "image",
      "image_url": "https://scontent.cdninstagram.com/v/t51.82787-15/photo.jpg",
      "video_url": "",
      "width": 1080,
      "height": 1350,
      "has_audio": false,
      "reply_control": "everyone",
      "hashtags": [],
      "mentions": [],
      "carousel_media": [],
      "link_preview": null,
      "quoted_post": null,
      "location": {"id": "1419441198562551", "name": "Salzburg, Austria"},
      "post_id": "3938972555089402004",
      "code": "DaqCqtWHdiU",
      "ai_label": {"detection_method": "NONE"}
    }
  ],
  "pages": 2,
  "count": 30
}
```