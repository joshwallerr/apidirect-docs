# Google Ads Transparency Political Ads

Get the political ads shown on Google in a country, most recently shown first. Returns each ad's advertiser, format, dates shown, preview, impressions range and amount spent range. Filters by advertiser, format and date range.

## Endpoint

```
GET /v1/googleads/ads/political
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
| `country` | Yes | Country to get political ads for, as a 2-letter code (e.g. `US`) |
| `advertiser_id` | No | Ads Transparency Center advertiser URL or advertiser ID (e.g. `AR16735076323512287233`) |
| `format` | No | Ad format: text, image, video |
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
| `ads[].impressions_min` | integer | Low end of the impressions range in the requested country |
| `ads[].impressions_max` | integer | High end of the impressions range in the requested country |
| `ads[].spend_currency` | string | Currency code of the amount spent |
| `ads[].spend_min` | integer | Low end of the amount spent in the requested country, in `spend_currency` |
| `ads[].spend_max` | integer | High end of the amount spent in the requested country, in `spend_currency` |
| `ads[].shown_in` | array | Countries and territories the political ad was shown in, as 2-letter codes |
| `total` | integer | Number of matching ads |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googleads/ads/political?country=US" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googleads/ads/political",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"country": "US"}
)
print(response.json())
```

## Example Response

```json
{
  "ads": [
    {
      "creative_id": "CR04503287469147422721",
      "advertiser_id": "AR03722269089666695169",
      "advertiser_name": "Heat Media Inc",
      "format": "text",
      "first_shown": "2024-02-14T20:58:15Z",
      "last_shown": "2026-12-30T01:15:02Z",
      "days_shown": 1045,
      "preview_type": "image",
      "image_url": "https://tpc.googlesyndication.com/archive/simgad/6847964979608250254",
      "width": 348,
      "height": 235,
      "preview_url": null,
      "google_creative_id": null,
      "google_customer_id": null,
      "ad_group_id": null,
      "ad_url": "https://adstransparency.google.com/advertiser/AR03722269089666695169/creative/CR04503287469147422721?region=US",
      "advertiser_url": "https://adstransparency.google.com/advertiser/AR03722269089666695169",
      "impressions_min": 7000000,
      "impressions_max": 8000000,
      "spend_currency": "USD",
      "spend_min": 175000,
      "spend_max": 200000,
      "shown_in": [
        "US",
        "GB",
        "IL"
      ]
    },
    {
      "creative_id": "CR03128651480614043649",
      "advertiser_id": "AR03860774809935806465",
      "advertiser_name": "Runaway Media Inc.",
      "format": "text",
      "first_shown": "2026-09-15T04:04:31Z",
      "last_shown": "2026-12-30T01:11:20Z",
      "days_shown": 107,
      "preview_type": "image",
      "image_url": "https://tpc.googlesyndication.com/archive/simgad/5900529728838493038",
      "width": 348,
      "height": 248,
      "preview_url": null,
      "google_creative_id": null,
      "google_customer_id": null,
      "ad_group_id": null,
      "ad_url": "https://adstransparency.google.com/advertiser/AR03860774809935806465/creative/CR03128651480614043649?region=US",
      "advertiser_url": "https://adstransparency.google.com/advertiser/AR03860774809935806465",
      "impressions_min": 450000,
      "impressions_max": 500000,
      "spend_currency": "USD",
      "spend_min": 30000,
      "spend_max": 35000,
      "shown_in": [
        "US",
        "AR",
        "IL"
      ]
    }
  ],
  "total": 963643,
  "has_next_page": true,
  "pages": 1,
  "count": 100
}
```
