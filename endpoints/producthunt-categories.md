# Product Hunt Categories

List Product Hunt product categories. Returns each category's ID, name, path and URL, with the subcategories under it.

## Endpoint

```
GET /v1/producthunt/categories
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
| `page` | No | Page number (default: 1) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `categories` | array | Array of product categories |
| `categories[].category_id` | string | Category ID |
| `categories[].name` | string | Category name |
| `categories[].path` | string | Category path (e.g. `/categories/notes-documents`) |
| `categories[].url` | string | Category page URL |
| `categories[].subcategories` | array | Subcategories under the category |
| `categories[].subcategories[].category_id` | string | Category ID |
| `categories[].subcategories[].name` | string | Subcategory name |
| `categories[].subcategories[].path` | string | Subcategory path |
| `has_next_page` | boolean | Whether more results are available |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/producthunt/categories" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/producthunt/categories",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "categories": [
    {
      "category_id": "34",
      "name": "Productivity",
      "path": "/categories/productivity",
      "url": "https://www.producthunt.com/categories/productivity",
      "subcategories": [
        {
          "category_id": "1288",
          "name": "AI notetakers",
          "path": "/categories/ai-meeting-notetakers"
        },
        {
          "category_id": "1848",
          "name": "AI Presentation Software",
          "path": "/categories/ai-presentation-software"
        }
      ]
    }
  ],
  "has_next_page": true,
  "page": 1,
  "count": 248
}
```
