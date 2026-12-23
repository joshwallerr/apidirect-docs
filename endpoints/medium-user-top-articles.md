# Medium User Top Articles

Get a Medium user's top articles by username, sorted by claps. Returns up to 25 articles with title, subtitle, claps, responses count, reading time, word count, tags and publish date.

## Endpoint

```
GET /v1/medium/user/top-articles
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
| `username` | Yes | Medium username, with or without @ (e.g. dhh) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `articles` | array | Array of the user's top articles, most claps first |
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
| `username` | string | Username |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/medium/user/top-articles?username=ev" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/medium/user/top-articles",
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
      "id": "6e9163216052",
      "title": "Words still matter",
      "slug": "words-still-matter-6e9163216052",
      "subtitle": "Medium’s mission — five years in",
      "claps": 23053,
      "reading_time": 3.720754716981132,
      "word_count": 933,
      "created_at": "2017-10-10 15:28:07",
      "date": "2017-10-10 16:07:56",
      "url": "https://medium.com/blog/words-still-matter-6e9163216052",
      "tags": [
        {
          "slug": "medium",
          "name": "Medium"
        },
        {
          "slug": "medium-membership",
          "name": "Medium Membership"
        }
      ],
      "creator_id": "268314bb7e7e",
      "collection_id": "15f753907972",
      "responses_count": 96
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
  "username": "ev",
  "count": 25
}
```
