# Similarweb Browser Market Share

Get browser market share worldwide or in one country. Returns each browser's current share and its share by month, plus the leading browser in each country on worldwide requests. Filters by country and by desktop or tablet.

## Endpoint

```
GET /v1/similarweb/browser-share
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
| `country` | No | 2-letter country code, worldwide when empty |
| `device` | No | Device type, all devices when empty: desktop, tablet |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `snapshot_date` | string | First day of the month the data covers |
| `browsers` | array | Array of browsers |
| `browsers[].name` | string | Browser name (e.g. `Chrome`) |
| `browsers[].share` | number | The browser's share in the latest month, as a fraction |
| `browser_history` | array | Each browser's share by month |
| `browser_history[].name` | string | Browser name (e.g. `Chrome`) |
| `browser_history[].months` | array | Share by month, oldest at the top |
| `browser_history[].months[].month` | string | Month (YYYY-MM) |
| `browser_history[].months[].share` | number | The browser's share in the month, as a fraction |
| `countries` | array | Leading browser in each country, on worldwide requests |
| `countries[].country` | string | 2-letter country code |
| `countries[].leader` | string | Name of the leading browser |
| `countries[].share` | number | The leading browser's share in the country, as a fraction |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/browser-share?country=us" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/browser-share",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"country": "us"}
)
print(response.json())
```

## Example Response

```json
{
  "snapshot_date": "2026-11-01",
  "browsers": [
    {
      "name": "Chrome",
      "share": 0.537417
    },
    {
      "name": "Safari",
      "share": 0.362169
    }
  ],
  "browser_history": [
    {
      "name": "Safari",
      "months": [
        {
          "month": "2025-12",
          "share": 0.392346
        },
        {
          "month": "2026-01",
          "share": 0.371582
        }
      ]
    },
    {
      "name": "Firefox",
      "months": [
        {
          "month": "2025-12",
          "share": 0.021678
        },
        {
          "month": "2026-01",
          "share": 0.023677
        }
      ]
    }
  ],
  "countries": []
}
```
