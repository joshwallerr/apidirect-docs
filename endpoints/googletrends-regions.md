# Google Trends Interest by Region

Get Google Trends search interest by country, region or metro area for a search term or topic, or compare up to 5. Returns each area's code, name and value. Filters by country, time range, category and Google service.

## Endpoint

```
GET /v1/googletrends/regions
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
| `resolution` | No | Size of the areas returned, used with `country` (`metro` is for the United States): region, metro |
| `timeframe` | No | Time range as `now 1-H`, `now 4-H`, `now 1-d`, `now 7-d`, `today 1-m`, `today 3-m`, `today 12-m`, `today 5-y`, `all`, or two dates as `YYYY-MM-DD YYYY-MM-DD` (default: today 12-m) |
| `category` | No | Category ID from Categories (`0` is all categories) (default: 0) |
| `property` | No | Google service to measure searches on: web (default), images, news, youtube, shopping |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `regions` | array | Array of areas, highest value first |
| `regions[].region_code` | string | Country, region or metro area code (e.g. `IE`, `US-WY`, `533`) |
| `regions[].region_name` | string | Country, region or metro area name |
| `regions[].value` | integer | Search interest from 0 to 100, where 100 is the area with the most interest; the first term's percent when comparing |
| `regions[].value_text` | string | Value as displayed (e.g. `100`, or `78%` when comparing) |
| `regions[].has_data` | boolean | Whether Google Trends has enough search volume for the area |
| `regions[].values` | object | Each term's percent of the area's searches for the compared terms, keyed by term |
| `regions[].values_text` | object | Each term's percent as displayed (e.g. `78%`), keyed by term |
| `has_data` | boolean | Whether Google Trends has enough search volume for the request |
| `query` | array | Search terms in the request |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googletrends/regions?query=coffee&country=us" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googletrends/regions",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "coffee", "country": "us"}
)
print(response.json())
```

## Example Response

```json
{
  "regions": [
    {
      "region_code": "US-WY",
      "region_name": "Wyoming",
      "value": 100,
      "value_text": "100",
      "has_data": true,
      "values": null,
      "values_text": null
    },
    {
      "region_code": "US-HI",
      "region_name": "Hawaii",
      "value": 50,
      "value_text": "50",
      "has_data": true,
      "values": null,
      "values_text": null
    }
  ],
  "has_data": true,
  "query": [
    "coffee"
  ],
  "count": 51
}
```
