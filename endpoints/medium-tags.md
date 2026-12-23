# Medium Tag Search

Search Medium tags by keyword. Returns each matching tag's slug, name, number of articles, number of followers and page URL.

## Endpoint

```
GET /v1/medium/tags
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
| `query` | Yes | Keywords to search for |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 50 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `tags` | array | Array of matching tags |
| `tags[].slug` | string | Tag slug (e.g. `machine-learning`) |
| `tags[].name` | string | Tag name |
| `tags[].post_count` | integer | Number of articles on Medium with the tag |
| `tags[].followers` | integer | Number of followers |
| `tags[].url` | string | Tag page URL |
| `tags[].sample_posts` | integer | Number of recent articles sampled for the tag |
| `has_next_page` | boolean | Whether more results are available |
| `query` | string | Echo of the search query |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/medium/tags?query=machine" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/medium/tags",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "machine"}
)
print(response.json())
```

## Example Response

```json
{
  "tags": [
    {
      "slug": "machine",
      "name": "Machine",
      "post_count": 1762,
      "followers": 39,
      "url": "https://medium.com/tag/machine",
      "sample_posts": 5
    },
    {
      "slug": "machine-learning",
      "name": "Machine Learning",
      "post_count": 345098,
      "followers": 7373649,
      "url": "https://medium.com/tag/machine-learning",
      "sample_posts": 5
    }
  ],
  "has_next_page": true,
  "query": "machine",
  "pages": 1,
  "count": 50
}
```
