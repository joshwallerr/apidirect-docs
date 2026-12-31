# Zillow Walk and Transit Scores

Get the Walk Score, Transit Score and Bike Score of a Zillow property by URL or property ID (zpid). Each score runs from 0 to 100 and comes with a short description such as Very Walkable.

## Endpoint

```
GET /v1/zillow/property/scores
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
| `url` | Yes | Zillow property URL or property ID (e.g. `29403239`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `zpid` | string | Zillow property ID (zpid) |
| `walk_score` | integer | Walk Score, 0 to 100 |
| `walk_description` | string | Walk Score in words (e.g. `Very Walkable`) |
| `transit_score` | integer | Transit Score, 0 to 100 |
| `transit_description` | string | Transit Score in words (e.g. `Good Transit`) |
| `bike_score` | integer | Bike Score, 0 to 100 |
| `bike_description` | string | Bike Score in words (e.g. `Somewhat Bikeable`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/zillow/property/scores?url=https%3A%2F%2Fwww.zillow.com%2Fhomedetails%2F4205-Avenue-B-Austin-TX-78751%2F29403239_zpid%2F" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/zillow/property/scores",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.zillow.com/homedetails/4205-Avenue-B-Austin-TX-78751/29403239_zpid/"}
)
print(response.json())
```

## Example Response

```json
{
  "zpid": "29403239",
  "walk_score": 82,
  "walk_description": "Very Walkable",
  "transit_score": 58,
  "transit_description": "Good Transit",
  "bike_score": 99,
  "bike_description": "Biker's Paradise"
}
```
