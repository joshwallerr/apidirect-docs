# Capterra Categories

Get Capterra's software category directory, optionally filtered by text in the category name. Returns each category's name, slug and URL.

## Endpoint

```
GET /v1/capterra/categories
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
| `query` | No | Text to find in category names |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `categories` | array | Array of matching categories |
| `categories[].name` | string | Category name |
| `categories[].slug` | string | URL slug |
| `categories[].url` | string | Capterra page URL |
| `total` | integer | Number of matching categories |
| `directory_total` | integer | Number of categories in the directory |
| `query` | string | Echo of the search query |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/capterra/categories?query=crm" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/capterra/categories",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "crm"}
)
print(response.json())
```

## Example Response

```json
{
  "categories": [
    {
      "name": "Construction CRM",
      "slug": "construction-crm-software",
      "url": "https://www.capterra.com/construction-crm-software/"
    },
    {
      "name": "CRM",
      "slug": "customer-relationship-management-software",
      "url": "https://www.capterra.com/customer-relationship-management-software/"
    }
  ],
  "total": 11,
  "directory_total": 999,
  "query": "crm",
  "count": 11
}
```
