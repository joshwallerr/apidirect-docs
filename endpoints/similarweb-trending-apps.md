# Similarweb Trending Apps

Get the apps that moved most in a Google Play or App Store chart. Returns the biggest risers and fallers and the apps that entered or left the top, each with store rank, usage rank and their changes. Filters by country, category, subcategory, chart and device.

## Endpoint

```
GET /v1/similarweb/trending-apps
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

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `snapshot_date` | string | Day of the chart |
| `rising` | array | Array of apps that climbed the most |
| `rising[].app_id` | string | Google Play package name or App Store ID |
| `rising[].title` | string | App name |
| `rising[].developer` | string | Developer name |
| `rising[].category_id` | string | App store category (e.g. `entertainment`) |
| `rising[].store_rank` | integer | Rank in the app store chart |
| `rising[].store_rank_change` | integer | Places moved in the store rank; positive is up |
| `rising[].usage_rank` | integer | Similarweb usage rank |
| `rising[].usage_rank_change` | integer | Places moved in the usage rank; positive is up |
| `rising[].icon_url` | string | App icon URL |
| `falling` | array | Apps that dropped the most |
| `falling[].app_id` | string | Google Play package name or App Store ID |
| `falling[].title` | string | App name |
| `falling[].developer` | string | Developer name |
| `falling[].category_id` | string | App store category (e.g. `entertainment`) |
| `falling[].store_rank` | integer | Rank in the app store chart |
| `falling[].store_rank_change` | integer | Places moved in the store rank; positive is up |
| `falling[].usage_rank` | integer | Similarweb usage rank |
| `falling[].usage_rank_change` | integer | Places moved in the usage rank; positive is up |
| `falling[].icon_url` | string | App icon URL |
| `entered_top` | array | Apps that entered the top of the chart |
| `entered_top[].app_id` | string | Google Play package name or App Store ID |
| `entered_top[].title` | string | App name |
| `entered_top[].developer` | string | Developer name |
| `entered_top[].category_id` | string | App store category (e.g. `entertainment`) |
| `entered_top[].store_rank` | integer | Rank in the app store chart |
| `entered_top[].store_rank_change` | integer | Places moved in the store rank; an app that was not ranked before has its rank as a negative number |
| `entered_top[].usage_rank` | integer | Similarweb usage rank |
| `entered_top[].usage_rank_change` | integer | Places moved in the usage rank; positive is up |
| `entered_top[].icon_url` | string | App icon URL |
| `left_top` | array | Apps that left the top of the chart |
| `left_top[].app_id` | string | Google Play package name or App Store ID |
| `left_top[].title` | string | App name |
| `left_top[].developer` | string | Developer name |
| `left_top[].category_id` | string | App store category (e.g. `entertainment`) |
| `left_top[].store_rank` | integer | Rank in the app store chart |
| `left_top[].store_rank_change` | integer | Places moved in the store rank; positive is up |
| `left_top[].usage_rank` | integer | Similarweb usage rank |
| `left_top[].usage_rank_change` | integer | Places moved in the usage rank; positive is up |
| `left_top[].icon_url` | string | App icon URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/trending-apps?store=apple" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/trending-apps",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"store": "apple"}
)
print(response.json())
```

## Example Response

```json
{
  "snapshot_date": "2026-12-27",
  "rising": [
    {
      "app_id": "338137227",
      "title": "Walmart: Shopping & Savings",
      "developer": "Walmart",
      "category_id": "shopping",
      "store_rank": 38,
      "store_rank_change": 22,
      "usage_rank": null,
      "usage_rank_change": 0,
      "icon_url": "https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/84/23/80/842380a0-b7da-8a5f-2865-b1a2248df91c/AppIconHolidays-0-0-1x_U007epad-0-1-0-85-220.png/175x175bb.jpg"
    },
    {
      "app_id": "6504849169",
      "title": "NetShort - Popular Dramas & TV",
      "developer": "NETSTORY PTE. LTD.",
      "category_id": "entertainment",
      "store_rank": 44,
      "store_rank_change": 29,
      "usage_rank": null,
      "usage_rank_change": 0,
      "icon_url": "https://is1-ssl.mzstatic.com/image/thumb/Purple221/v4/ef/05/fb/ef05fb26-ef18-f377-cedd-fa895c282997/AppIcon-0-0-1x_U007epad-0-1-0-85-220.png/175x175bb.jpg"
    }
  ],
  "falling": [
    {
      "app_id": "1412039719",
      "title": "Yoto: Music, Stories, Sleep",
      "developer": "Yoto Limited",
      "category_id": "entertainment",
      "store_rank": 60,
      "store_rank_change": -37,
      "usage_rank": null,
      "usage_rank_change": 0,
      "icon_url": "https://is1-ssl.mzstatic.com/image/thumb/Purple221/v4/e6/2a/1e/e62a1eee-2e85-e5e2-b33e-310d37c65251/Yoto-0-0-1x_U007epad-0-1-0-0-sRGB-85-220.png/175x175bb.jpg"
    },
    {
      "app_id": "1168502924",
      "title": "Sony | Sound Connect",
      "developer": "Sony Corporation",
      "category_id": "utilities",
      "store_rank": 63,
      "store_rank_change": -33,
      "usage_rank": null,
      "usage_rank_change": 0,
      "icon_url": "https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/fb/07/76/fb0776fd-afc5-61b5-a31a-3b6db2cd2667/AppIcon-0-0-1x_U007emarketing-0-3-0-GLES2_U002c0-85-220.png/175x175bb.jpg"
    }
  ],
  "entered_top": [
    {
      "app_id": "544007664",
      "title": "YouTube",
      "developer": "Google LLC",
      "category_id": "photo-video",
      "store_rank": 14,
      "store_rank_change": -14,
      "usage_rank": null,
      "usage_rank_change": 0,
      "icon_url": "https://is1-ssl.mzstatic.com/image/thumb/Purple221/v4/cf/ba/d3/cfbad38b-4063-8c53-7905-955799cb51fa/logo_youtube_2024_q4_color-0-0-1x_U007emarketing-0-0-0-7-0-0-0-85-220.png/175x175bb.jpg"
    },
    {
      "app_id": "835599320",
      "title": "TikTok - Videos, Shop & LIVE",
      "developer": "TIKTOK PTE. LTD.",
      "category_id": "entertainment",
      "store_rank": 18,
      "store_rank_change": -18,
      "usage_rank": null,
      "usage_rank_change": 0,
      "icon_url": "https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/6f/68/66/6f686648-0461-6a4b-03dc-aefd10ff85e1/TikTok_AppIcon26-0-0-1x_U007epad-0-1-0-85-220.png/175x175bb.jpg"
    }
  ],
  "left_top": [
    {
      "app_id": "1520530067",
      "title": "Boxbollen / Footbollen",
      "developer": "Eriksson Bros AB",
      "category_id": "health-fitness",
      "store_rank": 115,
      "store_rank_change": -60,
      "usage_rank": null,
      "usage_rank_change": 0,
      "icon_url": "https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/98/26/a8/9826a8a9-5817-e1c0-0aa1-89d0c6d47ffb/AppIcon-0-0-1x_U007emarketing-0-8-0-85-220.png/175x175bb.jpg"
    },
    {
      "app_id": "1516248105",
      "title": "VeryFit",
      "developer": "Shenzhen DO Intelligent Technology Co., Ltd.",
      "category_id": "health-fitness",
      "store_rank": 132,
      "store_rank_change": -63,
      "usage_rank": null,
      "usage_rank_change": 0,
      "icon_url": "https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/af/a1/10/afa110d0-0572-c219-4881-3c191bb3d3e4/AppIcon-1x_U007emarketing-0-6-0-85-220-0.png/175x175bb.jpg"
    }
  ]
}
```
