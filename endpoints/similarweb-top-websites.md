# Similarweb Top Websites

Get Similarweb's ranking of the most visited websites, worldwide or in one country. Returns each website's rank, rank change, category, bounce rate, pages per visit and visit duration. Filters by country, category and subcategory.

## Endpoint

```
GET /v1/similarweb/top-websites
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
| `country` | No | 2-letter country code, worldwide when empty |
| `category` | No | Category from Website Categories (e.g. `finance`). Returns 5 websites when used with `country` |
| `subcategory` | No | Subcategory from Website Categories (e.g. `music`), used with `category` |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `websites` | array | Array of websites in rank order |
| `websites[].rank` | integer | Position in the ranking |
| `websites[].domain` | string | Website domain |
| `websites[].rank_change` | integer | Places moved in the ranking since the previous month; positive is up |
| `websites[].is_new` | boolean | Whether the website is new in the ranking |
| `websites[].is_blacklisted` | boolean | Whether Similarweb marks the website as blacklisted |
| `websites[].category_id` | string | Category ID (e.g. `lifestyle/fashion_and_apparel`) |
| `websites[].bounce_rate` | number | Share of visits that view a single page, as a fraction |
| `websites[].pages_per_visit` | number | Average number of pages viewed per visit |
| `websites[].average_visit_duration_seconds` | integer | Average visit duration in seconds |
| `websites[].favicon` | string | Favicon URL |
| `snapshot_date` | string | First day of the month the data covers |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/top-websites?country=us" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/top-websites",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"country": "us"}
)
print(response.json())
```

## Example Response

```json
{
  "websites": [
    {
      "rank": 3,
      "domain": "amazon.com",
      "rank_change": 1,
      "is_new": false,
      "is_blacklisted": false,
      "category_id": "e-commerce_and_shopping/marketplace",
      "bounce_rate": 0.295824,
      "pages_per_visit": 10.086785,
      "average_visit_duration_seconds": 371,
      "favicon": "https://site-images.similarcdn.com/image?url=amazon.com&t=2&s=1&h=43a07f575342a8fbb74cd3ca3ebf33760f2fbfbff603546fb4f7208244147dcc"
    },
    {
      "rank": 4,
      "domain": "facebook.com",
      "rank_change": -1,
      "is_new": false,
      "is_blacklisted": false,
      "category_id": "computers_electronics_and_technology/social_networks_and_online_communities",
      "bounce_rate": 0.296159,
      "pages_per_visit": 12.746437,
      "average_visit_duration_seconds": 635,
      "favicon": "https://site-images.similarcdn.com/image?url=facebook.com&t=2&s=1&h=be773d6b77aa3d59b6a671c5c27ad729b1ae77400e89776e2f749cce6b926c4b"
    }
  ],
  "snapshot_date": "2026-11-01",
  "count": 50
}
```
