# App Store Categories

Get the list of App Store categories. Returns each category's ID and name, for filtering Top Charts.

## Endpoint

```
GET /v1/appstore/categories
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

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `categories` | array | Array of App Store categories |
| `categories[].category_id` | string | Category ID |
| `categories[].name` | string | Category name |
| `store` | string | Store (`apple`) |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/appstore/categories" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/appstore/categories",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "categories": [
    {
      "category_id": "6000",
      "name": "Business"
    },
    {
      "category_id": "6001",
      "name": "Weather"
    }
  ],
  "store": "apple",
  "count": 26
}
```
