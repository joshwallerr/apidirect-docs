# Zillow Location Autocomplete

Get Zillow location suggestions for a partial city, ZIP code, neighborhood, county or street address. Returns each location's name, type, region ID and coordinates.

## Endpoint

```
GET /v1/zillow/autocomplete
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
| `query` | Yes | Part of a city, ZIP code, neighborhood, county or street address (e.g. `Austin`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `suggestions` | array | Array of matching locations |
| `suggestions[].name` | string | Location name (e.g. `Austin, TX`) |
| `suggestions[].type` | string | Location type (e.g. `city`, `zipcode`, `address`) |
| `suggestions[].region_id` | integer | Zillow region ID |
| `suggestions[].latitude` | number | Latitude |
| `suggestions[].longitude` | number | Longitude |
| `query` | string | Search text |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/zillow/autocomplete?query=Austin" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/zillow/autocomplete",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "Austin"}
)
print(response.json())
```

## Example Response

```json
{
  "suggestions": [
    {
      "name": "Austin, TX",
      "type": "city",
      "region_id": 10221,
      "latitude": 30.28244966294375,
      "longitude": -97.79675774321845
    },
    {
      "name": "Austin, MN",
      "type": "city",
      "region_id": 23555,
      "latitude": 43.64884677333361,
      "longitude": -93.01725558601386
    }
  ],
  "query": "Austin",
  "count": 5
}
```
