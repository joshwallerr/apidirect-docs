# Similarweb Device Market Share

Get the share of web traffic from mobile, desktop and tablet devices, worldwide or in one country. Returns each device type's current share and its share by month, plus the leading device type in each country on worldwide requests.

## Endpoint

```
GET /v1/similarweb/device-share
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

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `snapshot_date` | string | First day of the month the data covers |
| `devices` | array | Array of device types |
| `devices[].name` | string | `mobile`, `desktop` or `tablet` |
| `devices[].share` | number | The device type's share in the latest month, as a fraction |
| `device_history` | array | Each device type's share by month |
| `device_history[].name` | string | `mobile`, `desktop` or `tablet` |
| `device_history[].months` | array | Share by month, oldest at the top |
| `device_history[].months[].month` | string | Month (YYYY-MM) |
| `device_history[].months[].share` | number | The device type's share in the month, as a fraction |
| `countries` | array | Leading device type in each country, on worldwide requests |
| `countries[].country` | string | 2-letter country code |
| `countries[].leader` | string | Name of the leading device type |
| `countries[].share` | number | The leading device type's share in the country, as a fraction |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/device-share?country=gb" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/device-share",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"country": "gb"}
)
print(response.json())
```

## Example Response

```json
{
  "snapshot_date": "2026-11-01",
  "devices": [
    {
      "name": "mobile",
      "share": 0.68059
    },
    {
      "name": "desktop",
      "share": 0.296595
    }
  ],
  "device_history": [
    {
      "name": "desktop",
      "months": [
        {
          "month": "2025-12",
          "share": 0.263565
        },
        {
          "month": "2026-01",
          "share": 0.2965
        }
      ]
    },
    {
      "name": "tablet",
      "months": [
        {
          "month": "2025-12",
          "share": 0.024152
        },
        {
          "month": "2026-01",
          "share": 0.024917
        }
      ]
    }
  ],
  "countries": []
}
```
