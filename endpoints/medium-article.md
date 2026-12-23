# Medium Article Details

Get a Medium article's details by URL or ID. Returns the title, subtitle, claps, responses count, reading time, word count, tags, author and publication IDs, and the created and published dates.

## Endpoint

```
GET /v1/medium/article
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

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/medium/article?url=https%3A%2F%2Fmedium.com%2Fsignal-v-noise%2Freconsider-41adf356857f" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/medium/article",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://medium.com/signal-v-noise/reconsider-41adf356857f"}
)
print(response.json())
```

## Example Response

```json
{
  "article": {
    "id": "41adf356857f",
    "title": "RECONSIDER",
    "slug": "reconsider-41adf356857f",
    "subtitle": "About 12 years ago, I co-founded a startup called Basecamp: A simple project collaboration tool that helps people make progress together…",
    "claps": 31609,
    "reading_time": 11.599056603773585,
    "word_count": 2822,
    "created_at": "2015-11-04 13:09:13",
    "date": "2015-11-04 13:41:47",
    "url": "https://medium.com/signal-v-noise/reconsider-41adf356857f",
    "tags": [
      {
        "slug": "startup",
        "name": "Startup"
      },
      {
        "slug": "venture-capital",
        "name": "Venture Capital"
      }
    ],
    "creator_id": "54bcbf647830",
    "collection_id": "668e14b18fb1",
    "responses_count": 452
  }
}
```
