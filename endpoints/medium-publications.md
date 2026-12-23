# Medium Publication Search

Search Medium publications by keyword. Returns each matching publication's name, slug, description, URL and follower count.

## Endpoint

```
GET /v1/medium/publications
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
| `publications` | array | Array of matching publications |
| `publications[].id` | string | Publication ID |
| `publications[].name` | string | Publication name |
| `publications[].slug` | string | Publication slug |
| `publications[].description` | string | Publication description |
| `publications[].url` | string | Publication URL or custom domain |
| `publications[].subscriber_count` | integer | Number of followers |
| `has_next_page` | boolean | Whether more results are available |
| `query` | string | Echo of the search query |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/medium/publications?query=programming" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/medium/publications",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "programming"}
)
print(response.json())
```

## Example Response

```json
{
  "publications": [
    {
      "id": "9a1ae4e15408",
      "name": "Science Spectrum",
      "slug": "science-spectrum",
      "description": "Science Spectrum is here to guide you on your personal path to understanding the fascinating world of science, mathematics, and related topics. Our goal is to make complex concepts accessible to everyone.",
      "url": "sciencespectrumu.com",
      "subscriber_count": 56957
    },
    {
      "id": "64e7c181d820",
      "name": "Ordinary Programmer",
      "slug": "plain-golang-tutorial",
      "description": "The Ordinary Programmer is for coders who embrace simplicity and practicality. We share real-world tips, project stories, and tech insights for developers at every level. You don’t need to be a superstar — just a programmer who loves to learn and build helpful software.",
      "url": "pub.huizhou92.com",
      "subscriber_count": 764
    }
  ],
  "has_next_page": true,
  "query": "programming",
  "pages": 1,
  "count": 50
}
```
