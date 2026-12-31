# Google Trends Interest Over Time

Get Google Trends search interest over time for a search term or topic, or compare up to 5. Returns a timeline of values from 0 to 100. Filters by country or region, time range, category and Google service.

## Endpoint

```
GET /v1/googletrends/interest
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
| `query` | Yes | 1 to 5 search terms or topic IDs (e.g. `/m/02vqfm`), separated by commas and compared with each other |
| `country` | No | Country code (e.g. `US`) or region code (e.g. `US-CA`, `GB-ENG`); worldwide when empty |
| `timeframe` | No | Time range as `now 1-H`, `now 4-H`, `now 1-d`, `now 7-d`, `today 1-m`, `today 3-m`, `today 12-m`, `today 5-y`, `all`, or two dates as `YYYY-MM-DD YYYY-MM-DD` (default: today 12-m) |
| `category` | No | Category ID from Categories (`0` is all categories) (default: 0) |
| `property` | No | Google service to measure searches on: web (default), images, news, youtube, shopping |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `timeline` | array | Array of points in time, oldest first |
| `timeline[].date` | string | Start date of the period (UTC) |
| `timeline[].timestamp` | integer | Start of the period as a Unix timestamp in seconds |
| `timeline[].date_text` | string | Period covered, as displayed |
| `timeline[].value` | integer | Search interest from 0 to 100, where 100 is the highest point; the first term's value when comparing |
| `timeline[].has_data` | boolean | Whether Google Trends has enough search volume for the period |
| `timeline[].values` | object | Search interest from 0 to 100 for each term, keyed by term, when comparing |
| `has_data` | boolean | Whether Google Trends has enough search volume for the request |
| `query` | array | Search terms in the request |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googletrends/interest?query=coffee&country=us" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googletrends/interest",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "coffee", "country": "us"}
)
print(response.json())
```

## Example Response

```json
{
  "timeline": [
    {
      "date": "2025-12-28",
      "timestamp": 1766880000,
      "date_text": "Dec 28, 2025 – Jan 3, 2026",
      "value": 80,
      "has_data": true,
      "values": null
    },
    {
      "date": "2026-01-04",
      "timestamp": 1767484800,
      "date_text": "Jan 4 – 10, 2026",
      "value": 73,
      "has_data": true,
      "values": null
    }
  ],
  "has_data": true,
  "query": [
    "coffee"
  ],
  "count": 53
}
```
