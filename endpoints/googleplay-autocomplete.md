# Google Play Search Suggestions

Get Google Play's search suggestions for a partial query. Returns the suggested search terms, with a store search link for each.

## Endpoint

```
GET /v1/googleplay/autocomplete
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
| `query` | Yes | Partial search text, as typed in the store's search box |
| `country` | No | Two-letter store country code (e.g. us, gb, de) (default: us) |
| `language` | No | Language code (e.g. en, de, ja) (default: en) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `suggestions` | array | Array of suggested search terms |
| `suggestions[].term` | string | Suggested search term |
| `suggestions[].url` | string | URL of the store search for the term |
| `query` | string | Echo of the search query |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googleplay/autocomplete?query=photo%20ed" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googleplay/autocomplete",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "photo ed"}
)
print(response.json())
```

## Example Response

```json
{
  "suggestions": [
    {
      "term": "photo editor",
      "url": "https://play.google.com/store/search?q=photo+editor&c=apps"
    },
    {
      "term": "photo editor free",
      "url": "https://play.google.com/store/search?q=photo+editor+free&c=apps"
    }
  ],
  "query": "photo ed",
  "count": 5
}
```
