# eBay Categories

Get eBay's categories with their IDs, for one of 13 eBay sites. Returns each category's ID, name and URL name, plus the names of the top-level departments. Filters by category name.

## Endpoint

```
GET /v1/ebay/categories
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
| `query` | No | Text to find in the category name (e.g. `camera`) |
| `country` | No | eBay site to use: us (default), gb, de, au, ca, fr, it, es, nl, at, ch, ie, pl |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `categories` | array | Array of categories |
| `categories[].category_id` | string | eBay category ID |
| `categories[].name` | string | Category name |
| `categories[].slug` | string | Category name in its URL (e.g. `Cameras-Photo`) |
| `departments` | array | Names of the top-level departments |
| `query` | string | Text searched for in the category name |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/ebay/categories?query=camera" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/ebay/categories",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "camera"}
)
print(response.json())
```

## Example Response

```json
{
  "categories": [
    {
      "category_id": "625",
      "name": "Cameras & Photo",
      "slug": "Cameras-Photo"
    },
    {
      "category_id": "259318",
      "name": "Cameras",
      "slug": "Pet-Cameras"
    }
  ],
  "departments": [
    "eBay Motors",
    "Electronics",
    "Collectibles & Art",
    "Home & Garden",
    "Clothing, Shoes & Accessories",
    "Toys & Hobbies",
    "Sporting Goods",
    "Books, Movies & Music",
    "Health & Beauty",
    "Business & Industrial",
    "Jewelry & Watches",
    "Baby Essentials"
  ],
  "query": "camera",
  "count": 2
}
```
