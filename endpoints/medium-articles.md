# Medium Article Search

Search Medium articles by keyword. Returns each matching article's ID, title, slug and URL.

## Endpoint

```
GET /v1/medium/articles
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
| `articles` | array | Array of matching articles |
| `articles[].id` | string | Article ID |
| `articles[].title` | string | Article title |
| `articles[].slug` | string | Article URL slug |
| `articles[].url` | string | Article URL |
| `has_next_page` | boolean | Whether more results are available |
| `query` | string | Echo of the search query |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/medium/articles?query=machine%20learning" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/medium/articles",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "machine learning"}
)
print(response.json())
```

## Example Response

```json
{
  "articles": [
    {
      "id": "28ba6b9b08f1",
      "title": "Inference in Netflix’s Model Serving: From Classical ML to LLMs",
      "slug": "inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1",
      "url": "https://medium.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1"
    },
    {
      "id": "d7514c3457d8",
      "title": "Machine learning without Complicated Mathematics",
      "slug": "machine-learning-without-complicated-mathematics-d7514c3457d8",
      "url": "https://medium.com/machine-learning-without-complicated-mathematics-d7514c3457d8"
    }
  ],
  "has_next_page": true,
  "query": "machine learning",
  "pages": 1,
  "count": 50
}
```
