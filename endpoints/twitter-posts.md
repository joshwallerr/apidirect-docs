# Twitter Posts

Search Twitter/X posts by keyword. Returns tweet content, author username, URL, publication date, and engagement metrics (likes, retweets, replies, views, and more). Supports fetching multiple pages in a single API call, and filtering by time window or date range.

## Endpoint

```
GET /v1/twitter/posts
```

**Price:** $0.006 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 500,000 | $0.006 |
| 500,001 to 1,000,000 | $0.003 |
| 1,000,001 to 5,000,000 | $0.0015 |
| Over 5,000,000 | $0.00085 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | Yes | Search keyword (max 500 characters). Supports [X's search operators](https://help.x.com/en/using-x/x-advanced-search). |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1) |
| `sort_by` | No | Sort order: `most_recent` or `relevance` (default: `most_recent`) |
| `posted_ago` | No | Only posts from this period: `1h`, `24h`, `7d`, `30d`, or `12m` (default: all time). Works with both sort orders, e.g. `sort_by=relevance&posted_ago=24h` for the top posts of the past day. |
| `start_date` | No | Only posts from this date onward (format: `YYYY-MM-DD`, UTC). Can't be combined with `posted_ago`. |
| `end_date` | No | Only posts up to and including this date (format: `YYYY-MM-DD`, UTC). Can't be combined with `posted_ago`. |
| `get_sentiment` | No | Set to `true` to add AI emotion analysis (Plutchik's Wheel) to each result. Adds +$0.001 per page to the cost. Returns emotion scores, dominant emotion, intensity, and polarity. |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `posts` | array | Array of matching tweets |
| `posts[].title` | string | Tweet title (format: `@username on X`) |
| `posts[].url` | string | Direct link to the tweet |
| `posts[].date` | string | Publication date and time |
| `posts[].author` | string | Twitter username |
| `posts[].source` | string | `"Twitter (X)"` |
| `posts[].domain` | string | `"x.com"` |
| `posts[].snippet` | string | Tweet content text |
| `posts[].likes` | integer | Number of likes |
| `posts[].retweets` | integer | Number of retweets |
| `posts[].replies` | integer | Number of replies |
| `posts[].quotes` | integer | Number of quote tweets |
| `posts[].bookmarks` | integer | Number of bookmarks |
| `posts[].views` | integer/null | Number of views (`null` when unavailable) |
| `posts[].author_followers` | integer | Author's follower count |
| `posts[].author_verified` | boolean | Whether the author is verified (blue checkmark) |
| `posts[].author_location` | string/null | Location on the author's profile, as they wrote it (empty if they set none; `null` when it isn't available) |
| `posts[].lang` | string | Tweet language code (e.g., `"en"`) |
| `posts[].location` | object/null | Place the tweet is tagged with: `id`, `name`, `place_type`, `country_code` (ISO 3166-1 alpha-2). `name` can be in the local language. `null` when the tweet has no tagged place or it isn't available |
| `posts[].is_reply` | boolean | Whether the tweet is a reply |
| `posts[].is_quote` | boolean | Whether the tweet is a quote tweet |
| `posts[].hashtags` | string[] | Hashtags used in the tweet |
| `posts[].user_mentions` | string[] | Usernames mentioned in the tweet |
| `posts[].ai_label` | object/null | X's "Made with AI" label. `null` on the rare results where it can't be read |
| `posts[].ai_label.has_ai_generated_media` | boolean | `true` if X labels the tweet "Made with AI" |
| `posts[].ai_label.detection_source` | string/null | How the label was applied: `"UserDeclared"` (the creator added it) or `"C2paClient"` (X detected it from the file). `null` if there is no label |
| `posts[].sentiment` | object/null | Emotion analysis results. Only present when `get_sentiment=true`. Returns `null` if analysis fails. |
| `posts[].sentiment.emotions` | object | Plutchik emotion scores (0-100) for: `joy`, `trust`, `fear`, `surprise`, `sadness`, `disgust`, `anger`, `anticipation`. |
| `posts[].sentiment.dominant_emotion` | string | The emotion with the highest score. |
| `posts[].sentiment.emotional_intensity` | integer | Overall emotional intensity on a scale of 0-10. |
| `posts[].sentiment.polarity` | string | Overall sentiment polarity: `positive`, `negative`, or `neutral`. |
| `pages` | integer | Number of pages fetched |
| `count` | integer | Total results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/twitter/posts?query=AI&pages=2&sort_by=most_recent" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/twitter/posts",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={
        "query": "AI",
        "pages": 2,
        "sort_by": "most_recent"
    }
)
print(response.json())
```

## Example Response

```json
{
  "posts": [
    {
      "title": "@username on X",
      "url": "https://twitter.com/username/status/...",
      "date": "2024-01-15 14:30:00",
      "author": "username",
      "source": "Twitter (X)",
      "domain": "x.com",
      "snippet": "Tweet content here...",
      "likes": 142,
      "retweets": 38,
      "replies": 12,
      "quotes": 5,
      "bookmarks": 23,
      "views": 18420,
      "author_followers": 5243,
      "author_verified": false,
      "author_location": "Mumbai, India",
      "lang": "en",
      "location": {"id": "7929cea6bd5b32bd", "name": "Mumbai", "place_type": "city", "country_code": "IN"},
      "is_reply": false,
      "is_quote": false,
      "hashtags": ["AI", "MachineLearning"],
      "user_mentions": ["OpenAI"],
      "ai_label": {"has_ai_generated_media": false, "detection_source": null},
      "sentiment": {
        "emotions": {
          "joy": 40,
          "trust": 55,
          "fear": 0,
          "surprise": 10,
          "sadness": 0,
          "disgust": 0,
          "anger": 0,
          "anticipation": 30
        },
        "dominant_emotion": "trust",
        "emotional_intensity": 5,
        "polarity": "positive"
      }
    }
  ],
  "pages": 2,
  "count": 40
}
```
