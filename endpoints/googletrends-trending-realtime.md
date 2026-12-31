# Google Trends Realtime Trending

Get the searches that trended in a country over the last 4, 24, 48 or 168 hours on Google Trends. Returns search volume, growth, start and end times, related searches, categories and news article count for each trend.

## Endpoint

```
GET /v1/googletrends/trending/realtime
```

**Price:** $0.005 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `country` | No | 2-letter country code (default: us) |
| `hours` | No | Length of the time window, in hours: 4, 24 (default), 48, 168 |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `trends` | array | Array of trending searches |
| `trends[].query` | string | Trending search term |
| `trends[].traffic` | integer | Approximate number of searches |
| `trends[].started_at` | string | Date and time the trend started (UTC) |
| `trends[].date` | string | Date the trend started (UTC) |
| `trends[].ended_at` | string | Date and time the trend ended (UTC) |
| `trends[].is_active` | boolean | Whether the trend is still active |
| `trends[].category_ids` | array | IDs of the trend's categories (e.g. `17` for sports, `4` for entertainment) |
| `trends[].related_queries` | array | Search terms that belong to the trend |
| `trends[].article_count` | integer | Number of news articles about the trend |
| `trends[].increase_pct` | integer | Growth in searches, in percent |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googletrends/trending/realtime?country=us" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googletrends/trending/realtime",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"country": "us"}
)
print(response.json())
```

## Example Response

```json
{
  "trends": [
    {
      "query": "alexandr wang",
      "traffic": 5000,
      "started_at": "2026-12-29 20:50:00",
      "date": "2026-12-29",
      "ended_at": null,
      "is_active": true,
      "category_ids": [
        3,
        15
      ],
      "related_queries": [
        "alexandr wang",
        "meta ai chief alexandr wang",
        "meta ai chief",
        "ai or human"
      ],
      "article_count": 10,
      "increase_pct": 400
    },
    {
      "query": "ps plus january 2027",
      "traffic": 5000,
      "started_at": "2026-12-29 19:50:00",
      "date": "2026-12-29",
      "ended_at": null,
      "is_active": true,
      "category_ids": [
        6,
        18
      ],
      "related_queries": [
        "ps plus january 2027",
        "free games playstation plus january 2027",
        "sony january 2027 ps plus"
      ],
      "article_count": 11,
      "increase_pct": 100
    }
  ],
  "count": 300
}
```
