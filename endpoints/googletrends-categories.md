# Google Trends Categories

List the Google Trends categories, or filter them by name. Returns each category's ID, name, parent category and level in the tree.

## Endpoint

```
GET /v1/googletrends/categories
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
| `query` | No | Text to filter category names by; all categories when empty |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `categories` | array | Array of categories |
| `categories[].category_id` | integer | Category ID |
| `categories[].name` | string | Category name |
| `categories[].parent_id` | integer | ID of the parent category |
| `categories[].parent_name` | string | Name of the parent category |
| `categories[].depth` | integer | Level in the category tree, where 0 is All categories |
| `query` | string | Name filter in the request |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googletrends/categories?query=sports" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googletrends/categories",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "sports"}
)
print(response.json())
```

## Example Response

```json
{
  "categories": [
    {
      "category_id": 932,
      "name": "Sports Games",
      "parent_id": 41,
      "parent_name": "Computer & Video Games",
      "depth": 3
    },
    {
      "category_id": 118,
      "name": "Water Sports",
      "parent_id": 1002,
      "parent_name": "Water Activities",
      "depth": 3
    }
  ],
  "query": "sports",
  "count": 21
}
```
