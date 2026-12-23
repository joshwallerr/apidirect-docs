# Medium User Articles

Get a Medium user's articles by username, newest first. Returns each article's title, subtitle, claps, responses count, reading time, word count, tags and publish date.

## Endpoint

```
GET /v1/medium/user/articles
```

**Price:** $0.004 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.004 |
| 10,001 to 50,000 | $0.003 |
| 50,001 to 250,000 | $0.002 |
| 250,001 to 1,000,000 | $0.0015 |
| Over 1,000,000 | $0.001 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `username` | Yes | Medium username, with or without @ (e.g. dhh) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 50 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `articles` | array | Array of the user's articles, newest first |
| `articles[].id` | string | Article ID |
| `articles[].title` | string | Article title |
| `articles[].slug` | string | Article URL slug |
| `articles[].subtitle` | string | Article subtitle |
| `articles[].claps` | integer | Number of claps |
| `articles[].reading_time` | number | Estimated reading time in minutes |
| `articles[].word_count` | integer | Number of words |
| `articles[].created_at` | string | Date and time the article was created (UTC) |
| `articles[].date` | string | Date and time published (UTC) |
| `articles[].url` | string | Article URL |
| `articles[].tags` | array | Tags on the article |
| `articles[].tags[].slug` | string | Tag slug (e.g. `machine-learning`) |
| `articles[].tags[].name` | string | Tag name |
| `articles[].creator_id` | string | User ID of the author |
| `articles[].collection_id` | string | ID of the publication the article is in, or null |
| `articles[].responses_count` | integer | Number of responses |
| `has_next_page` | boolean | Whether more results are available |
| `username` | string | Username |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/medium/user/articles?username=ev" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/medium/user/articles",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "ev"}
)
print(response.json())
```

## Example Response

```json
{
  "articles": [
    {
      "id": "2b7898e06891",
      "title": "We’ve acquired Knowable to bring audio to Medium",
      "slug": "weve-acquired-knowable-to-accelerate-our-growth-and-bring-audio-to-medium-2b7898e06891",
      "subtitle": "Today, I’m happy to announce that Medium has acquired Knowable, an audio-first learning company, to bring audio capabilities to our…",
      "claps": 7002,
      "reading_time": 1.441509433962264,
      "word_count": 329,
      "created_at": "2021-11-15 21:07:03",
      "date": "2021-11-16 16:00:03",
      "url": "https://medium.com/blog/weve-acquired-knowable-to-accelerate-our-growth-and-bring-audio-to-medium-2b7898e06891",
      "tags": [
        {
          "slug": "medium",
          "name": "Medium"
        },
        {
          "slug": "audio",
          "name": "Audio"
        }
      ],
      "creator_id": "268314bb7e7e",
      "collection_id": "15f753907972",
      "responses_count": 81
    },
    {
      "id": "3ec28c6f603a",
      "title": "The Medium Model",
      "slug": "the-medium-model-3ec28c6f603a",
      "subtitle": "How we are building a system for high-quality publishing at scale",
      "claps": 22317,
      "reading_time": 7.566037735849057,
      "word_count": 1952,
      "created_at": "2018-04-04 00:41:04",
      "date": "2018-04-05 15:07:57",
      "url": "https://medium.com/blog/the-medium-model-3ec28c6f603a",
      "tags": [
        {
          "slug": "media",
          "name": "Media"
        },
        {
          "slug": "publishing",
          "name": "Publishing"
        }
      ],
      "creator_id": "268314bb7e7e",
      "collection_id": "15f753907972",
      "responses_count": 176
    }
  ],
  "has_next_page": true,
  "username": "ev",
  "pages": 1,
  "count": 50
}
```
