# Workday Countries

Get the countries Workday career sites filter jobs by, with each country's name, ISO code and Workday country ID. Search by part of a country name or an ISO code.

## Endpoint

```
GET /v1/workday/countries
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
| `query` | No | Part of a country name, or an ISO code (e.g. `united`, `US`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `countries` | array | Array of matching countries |
| `countries[].name` | string | Country name |
| `countries[].code` | string | ISO country code (e.g. `AE`) |
| `countries[].country_id` | string | Workday country ID, accepted by the `country` filter |
| `query` | string | Search text |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/workday/countries?query=united" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/workday/countries",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "united"}
)
print(response.json())
```

## Example Response

```json
{
  "countries": [
    {
      "name": "United Arab Emirates",
      "code": "AE",
      "country_id": "7b4fa1f369bd4604ba3692682fcbe345"
    },
    {
      "name": "United Kingdom",
      "code": "GB",
      "country_id": "29247e57dbaf46fb855b224e03170bc7"
    }
  ],
  "query": "united",
  "count": 3
}
```
