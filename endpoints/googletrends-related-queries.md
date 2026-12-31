# Google Trends Related Queries

Get the Google Trends queries related to a search term or topic. Returns the most searched related queries and the ones growing fastest. Filters by country or region, time range, category and Google service.

## Endpoint

```
GET /v1/googletrends/related-queries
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
| `query` | Yes | Search term or topic ID (e.g. `/m/02vqfm`) |
| `country` | No | Country code (e.g. `US`) or region code (e.g. `US-CA`, `GB-ENG`); worldwide when empty |
| `timeframe` | No | Time range as `now 1-H`, `now 4-H`, `now 1-d`, `now 7-d`, `today 1-m`, `today 3-m`, `today 12-m`, `today 5-y`, `all`, or two dates as `YYYY-MM-DD YYYY-MM-DD` (default: today 12-m) |
| `category` | No | Category ID from Categories (`0` is all categories) (default: 0) |
| `property` | No | Google service to measure searches on: web (default), images, news, youtube, shopping |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `top_queries` | array | Array of the most searched related queries |
| `top_queries[].value` | integer | Search interest from 0 to 100, where 100 is the most searched related query |
| `top_queries[].value_text` | string | Value as displayed (e.g. `100`) |
| `top_queries[].url` | string | Google Trends page of the related query |
| `top_queries[].query` | string | Related query |
| `rising_queries` | array | Array of the related queries with the largest growth in searches |
| `rising_queries[].value` | integer | Growth in searches, in percent |
| `rising_queries[].value_text` | string | Growth as displayed (e.g. `+4,000%`, `Breakout`) |
| `rising_queries[].url` | string | Google Trends page of the related query |
| `rising_queries[].query` | string | Related query |
| `has_data` | boolean | Whether Google Trends has enough search volume for the request |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googletrends/related-queries?query=coffee&country=us" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googletrends/related-queries",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "coffee", "country": "us"}
)
print(response.json())
```

## Example Response

```json
{
  "top_queries": [
    {
      "value": 100,
      "value_text": "100",
      "url": "https://trends.google.com/trends/explore?q=coffee+near+me&date=today+12-m&geo=US",
      "query": "coffee near me"
    },
    {
      "value": 82,
      "value_text": "82",
      "url": "https://trends.google.com/trends/explore?q=coffee+shop&date=today+12-m&geo=US",
      "query": "coffee shop"
    }
  ],
  "rising_queries": [
    {
      "value": 4100,
      "value_text": "+4,100%",
      "url": "https://trends.google.com/trends/explore?q=coffee+shops+nearby&date=today+12-m&geo=US",
      "query": "coffee shops nearby"
    },
    {
      "value": 2000,
      "value_text": "+2,000%",
      "url": "https://trends.google.com/trends/explore?q=caraway+coffee+maker&date=today+12-m&geo=US",
      "query": "caraway coffee maker"
    }
  ],
  "has_data": true
}
```
