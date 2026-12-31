# Similarweb Amazon Categories

Get the Amazon categories and subcategories that Similarweb's Amazon data covers in one country, each with its category ID, name and slug.

## Endpoint

```
GET /v1/similarweb/amazon/categories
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
| `country` | No | Country of the Amazon marketplace: us (default), ca, gb, de, fr, it |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `categories` | array | Array of top-level categories |
| `categories[].category_id` | string | Amazon category ID |
| `categories[].name` | string | Category name |
| `categories[].slug` | string | Category slug (e.g. `diy-tools`) |
| `categories[].subcategories` | array | Subcategories of the category |
| `categories[].subcategories[].category_id` | string | Amazon category ID |
| `categories[].subcategories[].name` | string | Category name |
| `categories[].subcategories[].slug` | string | Subcategory slug (e.g. `diy-tools/storage-home-organisation`) |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/amazon/categories?country=gb" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/amazon/categories",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"country": "gb"}
)
print(response.json())
```

## Example Response

```json
{
  "categories": [
    {
      "category_id": "79903031",
      "name": "DIY & Tools",
      "slug": "diy-tools",
      "subcategories": [
        {
          "category_id": "1939593031",
          "name": "Storage & Home Organisation",
          "slug": "diy-tools/storage-home-organisation"
        },
        {
          "category_id": "1938263031",
          "name": "Electrical",
          "slug": "diy-tools/electrical"
        }
      ]
    }
  ],
  "count": 26
}
```
