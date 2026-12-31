# Naukri Autocomplete

Get Naukri's suggestions for a partly typed location, skill, designation or company. Returns the name, ID and type of each suggestion.

## Endpoint

```
GET /v1/naukri/autocomplete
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
| `query` | Yes | Text to complete (e.g. `bang`) |
| `type` | No | What to suggest: location (default), skill, designation, company |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `suggestions` | array | Array of suggestions |
| `suggestions[].name` | string | Suggested name |
| `suggestions[].suggestion_id` | integer | Naukri ID of the location, skill, designation or company |
| `suggestions[].type` | string | Type of suggestion (e.g. `city`, `locality`, `skill`, `company`) |
| `query` | string | Text the suggestions are for |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/naukri/autocomplete?query=bang&type=location" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/naukri/autocomplete",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "bang", "type": "location"}
)
print(response.json())
```

## Example Response

```json
{
  "suggestions": [
    {
      "name": "Bengaluru",
      "suggestion_id": 97,
      "type": "city"
    },
    {
      "name": "Bangalore Rural",
      "suggestion_id": 6108,
      "type": "city"
    }
  ],
  "query": "bang",
  "count": 20
}
```
