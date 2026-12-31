# Zillow Home Value History

Get the Zestimate history of a Zillow property by URL or property ID (zpid). Returns the home's estimated value at each date over the last 1, 5 or 10 years, plus the earliest and latest values.

## Endpoint

```
GET /v1/zillow/property/value-history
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
| `period` | No | How far back the history goes: 1y, 5y, 10y (default) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `zpid` | string | Zillow property ID (zpid) |
| `history` | array | Zestimates over the period, oldest first |
| `history[].date` | string | Date and time of the Zestimate (UTC) |
| `history[].value` | integer | Zestimate on that date, in US dollars |
| `latest_value` | integer | Most recent Zestimate in the period, in US dollars |
| `earliest_value` | integer | Oldest Zestimate in the period, in US dollars |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/zillow/property/value-history?url=https%3A%2F%2Fwww.zillow.com%2Fhomedetails%2F4205-Avenue-B-Austin-TX-78751%2F29403239_zpid%2F" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/zillow/property/value-history",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.zillow.com/homedetails/4205-Avenue-B-Austin-TX-78751/29403239_zpid/"}
)
print(response.json())
```

## Example Response

```json
{
  "zpid": "29403239",
  "history": [
    {
      "date": "2016-12-31 08:00:00",
      "value": 462439
    },
    {
      "date": "2017-01-31 08:00:00",
      "value": 465248
    }
  ],
  "latest_value": 466300,
  "earliest_value": 462439
}
```
