# Medium List Details

Get a Medium list by its ID. Returns the list's name, description, owner and total number of articles, plus its articles, 50 per page, with title, subtitle, claps, reading time and tags.

## Endpoint

```
GET /v1/medium/list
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
| `list_id` | Yes | List ID, the code at the end of a list URL (e.g. c7bc6e1ee00f) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 50 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `list` | object | The list |
| `list.id` | string | List ID |
| `list.url` | string | List URL |
| `list.name` | string | List name |
| `list.article_count` | integer | Number of articles returned |
| `list.total` | integer | Total number of articles in the list |
| `list.description` | string | List description |
| `list.owner_username` | string | Username of the list's owner |
| `articles` | array | Array of articles in the list |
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
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/medium/list?list_id=c7bc6e1ee00f" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/medium/list",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"list_id": "c7bc6e1ee00f"}
)
print(response.json())
```

## Example Response

```json
{
  "list": {
    "id": "c7bc6e1ee00f",
    "url": "https://medium.com/@mediumstaff/list/c7bc6e1ee00f",
    "name": "Staff picks",
    "article_count": 50,
    "total": 1164,
    "description": "Stories from across Medium, hand-selected by our team.",
    "owner_username": "mediumstaff"
  },
  "articles": [
    {
      "id": "bd7ed791be14",
      "title": "Reverse Engineering our own algorithm for Better Recommendation Explanations",
      "slug": "reverse-engineering-our-own-algorithm-for-better-recommendation-explanations-bd7ed791be14",
      "subtitle": "“Why am I seeing this in my feed?” is a question we’ve all asked ourselves at some point. And we usually expect a better answer than…",
      "claps": 469,
      "reading_time": 4.644654088050315,
      "word_count": 1010,
      "created_at": "2026-12-21 18:43:01",
      "date": "2026-12-21 19:31:00",
      "url": "https://medium.engineering/reverse-engineering-our-own-algorithm-for-better-recommendation-explanations-bd7ed791be14",
      "tags": [
        {
          "slug": "recommendations",
          "name": "Recommendations"
        },
        {
          "slug": "machine-learning",
          "name": "Machine Learning"
        }
      ],
      "creator_id": "7e93bd9fc8de",
      "collection_id": "2817475205d3",
      "responses_count": 9
    }
  ],
  "has_next_page": true,
  "pages": 1,
  "count": 50
}
```
