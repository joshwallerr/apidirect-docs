# Etsy Search Suggestions

Get the search terms Etsy suggests for a word or phrase.

## Endpoint

```
GET /v1/etsy/autocomplete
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
| `query` | Yes | Word or phrase to get suggestions for |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `suggestions` | array | Array of search suggestions |
| `suggestions[].term` | string | Suggested search term |
| `query` | string | Word or phrase the suggestions are for |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/etsy/autocomplete?query=silver%20ring" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/etsy/autocomplete",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "silver ring"}
)
print(response.json())
```

## Example Response

```json
{
  "suggestions": [
    {
      "term": "silver ring"
    },
    {
      "term": "silver rings for women"
    }
  ],
  "query": "silver ring",
  "count": 11
}
```
