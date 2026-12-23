# App Store Sitemap

Get the full App Store app catalog, one page at a time. Returns each app's ID, App Store URL, URL slug and the storefronts it is listed in.

## Endpoint

```
GET /v1/appstore/sitemap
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
| `apps` | array | Array of apps in the catalog |
| `apps[].app_id` | string | App Store app ID |
| `apps[].url` | string | App Store URL of the app |
| `apps[].slug` | string | URL slug of the app's name |
| `apps[].storefront` | string | Storefront code in `url` (e.g. `us`) |
| `apps[].storefronts` | array | Storefront country codes the app is listed in |
| `apps[].storefront_count` | integer | Number of storefronts the app is listed in |
| `total_pages` | integer | Total number of pages |
| `file_url` | string | URL of the App Store sitemap file for this page |
| `index_generated_at` | string | Date and time the sitemap index was generated (UTC) |
| `file_generated_at` | string | Date and time the sitemap file was generated (UTC) |
| `count` | integer | Number of results returned |
| `page` | integer | Current page number |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/appstore/sitemap" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/appstore/sitemap",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "apps": [
    {
      "app_id": "1000372333",
      "url": "https://apps.apple.com/us/app/%E5%B9%BF%E4%B8%9Cfm-%E6%96%B0%E9%97%BB%E9%9F%B3%E4%B9%90%E6%94%B6%E9%9F%B3%E6%9C%BA/id1000372333",
      "slug": "广东fm-新闻音乐收音机",
      "storefront": "us",
      "storefronts": [
        "au",
        "ca",
        "gb"
      ],
      "storefront_count": 10
    },
    {
      "app_id": "1000374830",
      "url": "https://apps.apple.com/us/app/lastdodo/id1000374830",
      "slug": "lastdodo",
      "storefront": "us",
      "storefronts": [
        "ae",
        "at",
        "au"
      ],
      "storefront_count": 16
    }
  ],
  "total_pages": 1707,
  "file_url": "https://apps.apple.com/sitemaps_apps_app_1_1.xml.gz",
  "index_generated_at": "2026-12-22 10:51:59",
  "file_generated_at": "2026-12-22 10:51:59",
  "count": 948,
  "page": 1
}
```
