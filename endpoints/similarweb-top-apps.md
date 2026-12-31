# Similarweb Top Apps

Get a Google Play or App Store chart for a country: top free, top paid or top grossing. Returns each app's store rank, Similarweb usage rank, rank changes, developer and category. Filters by category, subcategory, device and date.

## Endpoint

```
GET /v1/similarweb/top-apps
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
| `store` | Yes | App store the chart is from: google, apple |
| `country` | No | 2-letter country code (default: us) |
| `category` | No | Category from App Categories (e.g. `games`) |
| `subcategory` | No | Subcategory from App Categories (e.g. `action`), used with `category` |
| `chart` | No | Chart to return: top_free (default), top_paid, top_grossing |
| `device` | No | Device the App Store chart is for: iphone (default), ipad |
| `sort_by` | No | Sort order (`usage_rank` needs `store=google`): store_rank (default), usage_rank |
| `date` | No | Day of the chart (YYYY-MM-DD), latest when empty |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `apps` | array | Array of apps in the chart |
| `apps[].app_id` | string | Google Play package name or App Store ID |
| `apps[].title` | string | App name |
| `apps[].developer` | string | Developer name |
| `apps[].category_id` | string | App store category (e.g. `utilities`) |
| `apps[].store_rank` | integer | Rank in the app store chart |
| `apps[].store_rank_change` | integer | Places moved in the store rank; positive is up |
| `apps[].is_new_in_store_rank` | boolean | Whether the app is marked as new in the store rank |
| `apps[].usage_rank` | integer | Similarweb usage rank |
| `apps[].usage_rank_change` | integer | Places moved in the usage rank; positive is up |
| `apps[].is_new_in_usage_rank` | boolean | Whether the app is marked as new in the usage rank |
| `apps[].icon_url` | string | App icon URL |
| `snapshot_date` | string | Day of the chart |
| `sort_by` | string | Sort order used |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/top-apps?store=apple" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/top-apps",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"store": "apple"}
)
print(response.json())
```

## Example Response

```json
{
  "apps": [
    {
      "app_id": "6447582581",
      "title": "Netflix Game Controller",
      "developer": "Netflix, Inc.",
      "category_id": "entertainment",
      "store_rank": 3,
      "store_rank_change": 1,
      "is_new_in_store_rank": false,
      "usage_rank": null,
      "usage_rank_change": 0,
      "is_new_in_usage_rank": false,
      "icon_url": "https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/50/27/cf/5027cffb-9e65-52c1-b04d-334beae082f4/AppIcon-0-0-1x_U007epad-0-1-85-220.png/175x175bb.jpg"
    },
    {
      "app_id": "6767364919",
      "title": "Trump Accounts: Official App",
      "developer": "U.S. Department of the Treasury",
      "category_id": "finance",
      "store_rank": 4,
      "store_rank_change": -1,
      "is_new_in_store_rank": false,
      "usage_rank": null,
      "usage_rank_change": 0,
      "is_new_in_usage_rank": false,
      "icon_url": "https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/d1/b6/e5/d1b6e56e-2572-85a1-5f58-f2bd0190f7c9/AppIcon-0-0-1x_U007ephone-0-1-0-85-220.png/175x175bb.jpg"
    }
  ],
  "snapshot_date": "2026-12-27",
  "sort_by": "store_rank",
  "count": 51
}
```
