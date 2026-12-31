# Google Autocomplete

Get the searches Google suggests for a word or the start of a phrase. Returns each suggestion and the part of it that matches your text. Filters by country and language.

## Endpoint

```
GET /v1/web/autocomplete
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
| `query` | Yes | Word or start of a phrase to complete (e.g. `best running sh`) |
| `language` | No | Language of the suggestions, as a 2-letter code (default: en) |
| `country` | No | Country the suggestions are for, as a 2-letter code (default: us) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `suggestions` | array | Array of suggested searches |
| `suggestions[].term` | string | Suggested search |
| `suggestions[].highlights` | array | Parts of the suggestion that match the query |
| `suggestions[].highlights[].offset` | integer | Where the matching part starts, in characters from the start of the suggestion |
| `suggestions[].highlights[].length` | integer | Length of the matching part in characters |
| `query` | string | Text the suggestions are for |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/web/autocomplete?query=best%20running%20sh" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/web/autocomplete",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "best running sh"}
)
print(response.json())
```

## Example Response

```json
{
  "suggestions": [
    {
      "term": "best running shoes",
      "highlights": [
        {
          "offset": 0,
          "length": 15
        }
      ]
    },
    {
      "term": "best running shoes for men",
      "highlights": [
        {
          "offset": 0,
          "length": 15
        }
      ]
    }
  ],
  "query": "best running sh",
  "count": 10
}
```
