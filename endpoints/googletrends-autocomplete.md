# Google Trends Autocomplete

Find Google Trends topics that match a search term. Returns each topic's ID, name and type, such as a beverage, a company or a mobile phone.

## Endpoint

```
GET /v1/googletrends/autocomplete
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
| `query` | Yes | Search term to find topics for |
| `language` | No | Language code for the topic names and types, such as `en`, `de` or `ja` (default: en) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `suggestions` | array | Array of matching topics |
| `suggestions[].topic_id` | string | Google Trends topic ID |
| `suggestions[].name` | string | Topic name |
| `suggestions[].type` | string | What the topic is (e.g. `Beverage`, `Footwear company`) |
| `suggested_for` | string | Text the suggestions are for, where shorter than the query (e.g. `amazo`) |
| `query` | string | Search term in the request |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googletrends/autocomplete?query=coffee" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googletrends/autocomplete",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "coffee"}
)
print(response.json())
```

## Example Response

```json
{
  "suggestions": [
    {
      "topic_id": "/m/078n6m",
      "name": "Coffee table",
      "type": "Topic"
    },
    {
      "topic_id": "/m/0h3nq30",
      "name": "Coffee",
      "type": "Color"
    }
  ],
  "suggested_for": null,
  "query": "coffee",
  "count": 5
}
```
