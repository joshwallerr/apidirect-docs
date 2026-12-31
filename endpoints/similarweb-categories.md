# Similarweb Website Categories

Get the countries, website categories and subcategories that Similarweb's website rankings cover. The values are the ones Top Websites and Trending Websites accept.

## Endpoint

```
GET /v1/similarweb/categories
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

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `snapshot_date` | string | First day of the month the data covers |
| `countries` | array | Array of countries with a website ranking |
| `countries[].country` | string | 2-letter country code |
| `categories` | array | Website categories |
| `categories[].category` | string | Category to pass as `category` (e.g. `arts-and-entertainment`) |
| `categories[].category_id` | string | Category ID as it appears in results (e.g. `arts_and_entertainment`) |
| `categories[].subcategories` | array | Subcategories to pass as `subcategory` (e.g. `animation-and-comics`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/categories" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/categories",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "snapshot_date": "2026-11-01",
  "countries": [
    {
      "country": "AR"
    },
    {
      "country": "AU"
    }
  ],
  "categories": [
    {
      "category": "arts-and-entertainment",
      "category_id": "arts_and_entertainment",
      "subcategories": [
        "animation-and-comics",
        "arts-and-entertainment",
        "books-and-literature",
        "humor",
        "music",
        "performing-arts",
        "tv-movies-and-streaming",
        "visual-arts-and-design"
      ]
    },
    {
      "category": "business-and-consumer-services",
      "category_id": "business_and_consumer_services",
      "subcategories": [
        "business-and-consumer-services",
        "business-services",
        "marketing-and-advertising"
      ]
    }
  ]
}
```
