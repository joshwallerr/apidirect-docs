# Pinterest Search Suggestions

Get Pinterest search suggestions for a partial search term. Returns up to 12 suggestions, each marked as a search query or an account.

## Endpoint

```
GET /v1/pinterest/autocomplete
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
| `query` | Yes | Start of a search term (e.g. home decor) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `suggestions` | array | Array of search suggestions |
| `suggestions[].term` | string | Suggested search term |
| `suggestions[].display` | string | Suggestion as displayed |
| `suggestions[].type` | string | Suggestion type (e.g. `query` or `user`) |
| `query` | string | Echo of the search query |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/pinterest/autocomplete?query=home%20decor" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/pinterest/autocomplete",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "home decor"}
)
print(response.json())
```

## Example Response

```json
{
  "suggestions": [
    {
      "term": "home decor ideas",
      "display": "home decor ideas",
      "type": "query"
    },
    {
      "term": "home decoration ideas",
      "display": "home decoration ideas",
      "type": "query"
    }
  ],
  "query": "home decor",
  "count": 12
}
```
