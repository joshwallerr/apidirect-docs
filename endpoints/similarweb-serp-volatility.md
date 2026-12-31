# Similarweb SERP Volatility

Get Similarweb's volatility index for Google search results. Returns the daily score for desktop and mobile over the latest 90 days, with averages for the latest 30 days, the 30 days before and the whole period.

## Endpoint

```
GET /v1/similarweb/serp-volatility
```

**Price:** $0.0075 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.0075 |
| 10,001 to 50,000 | $0.0065 |
| 50,001 to 250,000 | $0.0055 |
| 250,001 to 1,000,000 | $0.0045 |
| Over 1,000,000 | $0.003 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `average_current` | integer | Average index for desktop and mobile over the latest 30 days |
| `average_previous` | integer | Average index for desktop and mobile over the 30 days before |
| `average_total` | integer | Average index for desktop and mobile over all 90 days |
| `desktop` | object | Volatility of desktop search results |
| `desktop.average_current` | integer | Average desktop index over the latest 30 days |
| `desktop.average_previous` | integer | Average desktop index over the 30 days before |
| `desktop.average_total` | integer | Average desktop index over all 90 days |
| `desktop.days` | array | Index by day, oldest at the top |
| `desktop.days[].date` | string | Date |
| `desktop.days[].risk_index` | integer | Volatility index for the day; higher means bigger ranking changes |
| `mobile` | object | Volatility of mobile search results |
| `mobile.average_current` | integer | Average mobile index over the latest 30 days |
| `mobile.average_previous` | integer | Average mobile index over the 30 days before |
| `mobile.average_total` | integer | Average mobile index over all 90 days |
| `mobile.days` | array | Index by day, oldest at the top |
| `mobile.days[].date` | string | Date |
| `mobile.days[].risk_index` | integer | Volatility index for the day; higher means bigger ranking changes |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/serp-volatility" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/serp-volatility",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "average_current": 40,
  "average_previous": 47,
  "average_total": 42,
  "desktop": {
    "average_current": 41,
    "average_previous": 45,
    "average_total": 41,
    "days": [
      {
        "date": "2026-10-02",
        "risk_index": 39
      },
      {
        "date": "2026-10-03",
        "risk_index": 41
      }
    ]
  },
  "mobile": {
    "average_current": 40,
    "average_previous": 49,
    "average_total": 43,
    "days": [
      {
        "date": "2026-10-02",
        "risk_index": 43
      },
      {
        "date": "2026-10-03",
        "risk_index": 45
      }
    ]
  }
}
```
