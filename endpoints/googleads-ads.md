# Google Ads Transparency Advertiser Ads

Get the ads an advertiser runs on Google, or the ads that point to a domain, most recently shown first. Returns each ad's format, first and last shown dates, days shown and preview. Filters by country, format, platform and date range.

## Endpoint

```
GET /v1/googleads/ads
```

**Price:** $0.005 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `advertiser_id` | One required | Ads Transparency Center advertiser URL or advertiser ID (e.g. `AR16735076323512287233`) |
| `domain` | One required | Website domain the ads point to (e.g. `nike.com`) |
| `country` | No | Country the ads were shown in, as a 2-letter code (e.g. `US`) |
| `format` | No | Ad format: text, image, video |
| `platform` | No | Google platform the ads were shown on: search, youtube, shopping, maps, play |
| `start_date` | No | Start of the period the ads were shown in, as `YYYY-MM-DD` |
| `end_date` | No | End of the period the ads were shown in, as `YYYY-MM-DD` |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 100 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `ads` | array | Array of ads, most recently shown first |
| `ads[].creative_id` | string | Creative ID of the ad (e.g. `CR04967699671523786753`) |
| `ads[].advertiser_id` | string | Advertiser ID (e.g. `AR16735076323512287233`) |
| `ads[].advertiser_name` | string | Advertiser name |
| `ads[].format` | string | Ad format: `text`, `image` or `video` |
| `ads[].first_shown` | string | Date and time the ad was first shown (UTC) |
| `ads[].last_shown` | string | Date and time the ad was last shown (UTC) |
| `ads[].days_shown` | integer | Number of days the ad was shown |
| `ads[].preview_type` | string | Type of preview: `image` for a picture of the ad, `html` for a script that renders it |
| `ads[].image_url` | string | Preview image URL |
| `ads[].width` | integer | Preview image width in pixels |
| `ads[].height` | integer | Preview image height in pixels |
| `ads[].preview_url` | string | URL of the script that renders the ad's preview |
| `ads[].google_creative_id` | string | Google's numeric ID of the creative, as used in `preview_url` |
| `ads[].google_customer_id` | string | Google's obfuscated ID of the customer account, as used in `preview_url` |
| `ads[].ad_group_id` | string | Ad group ID, as used in `preview_url` |
| `ads[].ad_url` | string | URL of the ad in the Ads Transparency Center |
| `ads[].advertiser_url` | string | URL of the advertiser's page in the Ads Transparency Center |
| `total_min` | integer | Low end of the approximate number of matching ads |
| `total_max` | integer | High end of the approximate number of matching ads |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googleads/ads?advertiser_id=AR16735076323512287233" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googleads/ads",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"advertiser_id": "AR16735076323512287233"}
)
print(response.json())
```

## Example Response

```json
{
  "ads": [
    {
      "creative_id": "CR02210690517031714817",
      "advertiser_id": "AR16735076323512287233",
      "advertiser_name": "Nike, Inc.",
      "format": "text",
      "first_shown": "2022-11-30T14:53:12Z",
      "last_shown": "2026-12-30T01:26:41Z",
      "days_shown": 1440,
      "preview_type": "image",
      "image_url": "https://tpc.googlesyndication.com/archive/simgad/119300740298775022",
      "width": 348,
      "height": 164,
      "preview_url": null,
      "google_creative_id": null,
      "google_customer_id": null,
      "ad_group_id": null,
      "ad_url": "https://adstransparency.google.com/advertiser/AR16735076323512287233/creative/CR02210690517031714817",
      "advertiser_url": "https://adstransparency.google.com/advertiser/AR16735076323512287233"
    },
    {
      "creative_id": "CR13166284986770259969",
      "advertiser_id": "AR16735076323512287233",
      "advertiser_name": "Nike, Inc.",
      "format": "text",
      "first_shown": "2023-04-27T15:21:05Z",
      "last_shown": "2026-12-30T01:23:54Z",
      "days_shown": 1153,
      "preview_type": "image",
      "image_url": "https://tpc.googlesyndication.com/archive/simgad/7127141409638199175",
      "width": 348,
      "height": 386,
      "preview_url": null,
      "google_creative_id": null,
      "google_customer_id": null,
      "ad_group_id": null,
      "ad_url": "https://adstransparency.google.com/advertiser/AR16735076323512287233/creative/CR13166284986770259969",
      "advertiser_url": "https://adstransparency.google.com/advertiser/AR16735076323512287233"
    }
  ],
  "total_min": 8000,
  "total_max": 9000,
  "has_next_page": true,
  "pages": 1,
  "count": 100
}
```
