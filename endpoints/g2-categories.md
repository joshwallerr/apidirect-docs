# G2 Categories

Get the G2 category directory. Returns each category's ID, slug, name, short name, parent category and top-level group. Filter by name or group.

## Endpoint

```
GET /v1/g2/categories
```

**Price:** $0.004 per request
**Free tier:** 50 requests/month

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | No | Text to find in category names |
| `group` | No | Top-level group name, as listed in `groups` |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `categories` | array | Array of categories |
| `categories[].category_id` | integer | G2 category ID |
| `categories[].slug` | string | Category slug |
| `categories[].name` | string | Category name |
| `categories[].short_name` | string | Short category name |
| `categories[].url` | string | Category page URL |
| `categories[].parent_name` | string | Parent category name |
| `categories[].group_name` | string | Top-level group name |
| `groups` | array | Names of all top-level groups |
| `directory_count` | integer | Number of categories in the directory |
| `count` | integer | Number of results returned |
| `query` | string | Echo of the search query |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/g2/categories?query=crm" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/g2/categories",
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
      "category_id": 179,
      "slug": "crm",
      "name": "CRM Software",
      "short_name": "CRM",
      "url": "https://www.g2.com/categories/crm",
      "parent_name": "Sales Tools",
      "group_name": "Sales Tools"
    },
    {
      "category_id": 1119,
      "slug": "salesforce-crm-document-generation",
      "name": "Salesforce CRM Document Generation Software",
      "short_name": "Salesforce CRM Document Generation",
      "url": "https://www.g2.com/categories/salesforce-crm-document-generation",
      "parent_name": "Sales Acceleration Software",
      "group_name": "Sales Tools"
    }
  ],
  "groups": [
    "AR/VR Software",
    "Analytics Tools & Software",
    "Artificial Intelligence Software"
  ],
  "directory_count": 2266,
  "count": 12,
  "query": "crm"
}
```
