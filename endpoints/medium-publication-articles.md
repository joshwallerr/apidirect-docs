# Medium Publication Articles

Get a Medium publication's articles by slug, newest first. Returns each article's title, subtitle, claps, responses count, reading time, word count, tags, author ID and publish date.

## Endpoint

```
GET /v1/medium/publication/articles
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
| `slug` | Yes | Publication slug (e.g. towards-data-science) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 50 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `articles` | array | Array of the publication's articles, newest first |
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
curl "https://apidirect.io/v1/medium/publication/articles?slug=towards-data-science" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/medium/publication/articles",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"slug": "towards-data-science"}
)
print(response.json())
```

## Example Response

```json
{
  "articles": [
    {
      "id": "7b4cc0efd235",
      "title": "DIY AI: How to Build a Linear Regression Model from Scratch",
      "slug": "diy-ai-how-to-build-a-linear-regression-model-from-scratch-7b4cc0efd235",
      "subtitle": "How to implement a linear regression model in Python without using machine learning libraries",
      "claps": 332,
      "reading_time": 14.169811320754716,
      "word_count": 3225,
      "created_at": "2025-01-07 16:29:13",
      "date": "2025-02-03 18:54:44",
      "url": "https://medium.com/data-science/diy-ai-how-to-build-a-linear-regression-model-from-scratch-7b4cc0efd235",
      "tags": [
        {
          "slug": "ai",
          "name": "AI"
        },
        {
          "slug": "data-science",
          "name": "Data Science"
        }
      ],
      "creator_id": "3da2be442381",
      "collection_id": "7f60cf5620c9",
      "responses_count": 11
    },
    {
      "id": "7688c89e7c02",
      "title": "Are Public Agencies Letting Open-Source Software Down?",
      "slug": "are-public-agencies-letting-open-source-software-down-7688c89e7c02",
      "subtitle": "Open-source software is everywhere, yet public agencies and institutions often fall short in supporting and sustaining these projects.",
      "claps": 204,
      "reading_time": 10.155660377358492,
      "word_count": 2413,
      "created_at": "2025-01-18 19:15:23",
      "date": "2025-02-03 18:46:56",
      "url": "https://medium.com/data-science/are-public-agencies-letting-open-source-software-down-7688c89e7c02",
      "tags": [
        {
          "slug": "open-source",
          "name": "Open Source"
        },
        {
          "slug": "gis",
          "name": "GIS"
        }
      ],
      "creator_id": "900848afe1e0",
      "collection_id": "7f60cf5620c9",
      "responses_count": 6
    }
  ],
  "has_next_page": true,
  "pages": 1,
  "count": 50
}
```
