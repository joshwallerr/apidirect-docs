# Medium Article Content

Get the full text of a Medium article by URL or ID, as markdown, HTML or plain text. Returns the body and paragraph count, plus the article's title, claps, reading time, tags and publish date.

## Endpoint

```
GET /v1/medium/article/content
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
| `url` | Yes | Article URL or ID (e.g. https://medium.com/signal-v-noise/reconsider-41adf356857f or 41adf356857f) |
| `format` | No | Format of the article body: markdown (default), html, text |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `article` | object | The article |
| `article.id` | string | Article ID |
| `article.title` | string | Article title |
| `article.slug` | string | Article URL slug |
| `article.subtitle` | string | Article subtitle |
| `article.claps` | integer | Number of claps |
| `article.reading_time` | number | Estimated reading time in minutes |
| `article.word_count` | integer | Number of words |
| `article.created_at` | string | Date and time the article was created (UTC) |
| `article.date` | string | Date and time published (UTC) |
| `article.url` | string | Article URL |
| `article.tags` | array | Tags on the article |
| `article.tags[].slug` | string | Tag slug (e.g. `machine-learning`) |
| `article.tags[].name` | string | Tag name |
| `article.creator_id` | string | User ID of the author |
| `article.collection_id` | string | ID of the publication the article is in, or null |
| `article.responses_count` | integer | Number of responses |
| `body` | string | Article text in the requested format |
| `paragraph_count` | integer | Number of paragraphs in the body |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/medium/article/content?url=https%3A%2F%2Fmedium.com%2F%40dhh%2Fthe-day-i-became-a-millionaire-55d7dc4d8293" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/medium/article/content",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://medium.com/@dhh/the-day-i-became-a-millionaire-55d7dc4d8293"}
)
print(response.json())
```

## Example Response

```json
{
  "article": {
    "id": "55d7dc4d8293",
    "title": "The day I became a millionaire",
    "slug": "the-day-i-became-a-millionaire-55d7dc4d8293",
    "subtitle": "I grew up lower-middle class on the outskirts of Copenhagen. Anywhere outside of Scandinavia, the socioeconomic label would probably have…",
    "claps": 43646,
    "reading_time": 6.39811320754717,
    "word_count": 1510,
    "created_at": "2015-11-25 13:58:07",
    "date": "2015-11-25 14:26:27",
    "url": "https://medium.com/signal-v-noise/the-day-i-became-a-millionaire-55d7dc4d8293",
    "tags": [
      {
        "slug": "money",
        "name": "Money"
      },
      {
        "slug": "greatest-hits",
        "name": "Greatest Hits"
      }
    ],
    "creator_id": "54bcbf647830",
    "collection_id": "668e14b18fb1",
    "responses_count": 357
  },
  "body": "### The day I became a millionaire\n\nI grew up lower-middle class on the outskirts of Copenhagen. Anywhere outside of Scandinavia, the socioeconomic label would probably have been ‘poor’, but Danish safety nets and support systems did their best to suspend the facts and offer better.\n\n#### Me in the middle in home-made clothing to go with home-made ninja weapons… oh yeah!\n\nBut don’t worry: This isn’t a rags-to-riches story. I loathe the I-did-it-all-by-myself heroic myth mongering. I got where I…",
  "paragraph_count": 32
}
```
