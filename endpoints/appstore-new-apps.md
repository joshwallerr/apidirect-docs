# App Store New Apps

Get the App Store's list of newly listed apps, one page at a time. Returns each app's ID, App Store URL, URL slug and the storefronts it is listed in.

## Endpoint

```
GET /v1/appstore/new-apps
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
| `apps` | array | Array of newly listed apps |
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
curl "https://apidirect.io/v1/appstore/new-apps" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/appstore/new-apps",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "apps": [
    {
      "app_id": "1522426795",
      "url": "https://apps.apple.com/tr/app/draw-stack/id1522426795",
      "slug": "draw-stack",
      "storefront": "tr",
      "storefronts": [
        "ae",
        "ar",
        "at"
      ],
      "storefront_count": 48
    },
    {
      "app_id": "1551561249",
      "url": "https://apps.apple.com/us/app/rebase-merge-requests-ci-cd/id1551561249",
      "slug": "rebase-merge-requests-ci-cd",
      "storefront": "us",
      "storefronts": [
        "ae",
        "ar",
        "at"
      ],
      "storefront_count": 51
    }
  ],
  "total_pages": 880,
  "file_url": "https://apps.apple.com/sitemaps_apps_new-app_1_1.xml.gz",
  "index_generated_at": "2026-12-22 10:51:59",
  "file_generated_at": "2026-12-22 10:51:59",
  "count": 225,
  "page": 1
}
```
