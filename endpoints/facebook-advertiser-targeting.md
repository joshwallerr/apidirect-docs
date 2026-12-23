# Facebook Advertiser Targeting

Get how a page targets its political and issue ads over the last 7, 30 or 90 days. Returns total spend and number of ads, and the share of spend by location, age, gender, language and custom audience.

## Endpoint

```
GET /v1/facebook/advertiser/targeting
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
| `page_id` | Yes | Advertiser's numeric page ID (from Advertiser Search or any ad's page_id) |
| `days` | No | Reporting period in days: 7, 30 (default), 90 |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `page_id` | string | Advertiser's page ID |
| `page_name` | string | Advertiser's page name |
| `days` | integer | Reporting period in days |
| `has_political_ads` | boolean | Whether the page has political or issue ads in the period |
| `page_has_any_political_ads` | boolean | Whether the page has any political or issue ads |
| `summary` | object | Totals for the period |
| `summary.detailed_spend` | array | Spend by targeting option |
| `summary.date` | string | Date the figures run to (YYYY-MM-DD) |
| `summary.main_currency` | string | Currency of the spend (e.g. `USD`) |
| `summary.total_num_ads` | integer | Number of ads in the period |
| `summary.total_spend_formatted` | string | Total spend as displayed |
| `summary.is_30_day_available` | boolean | Whether 30-day figures are available |
| `summary.is_90_day_available` | boolean | Whether 90-day figures are available |
| `by_location` | array | Array of targeted and excluded locations |
| `by_location[].value` | string | Location (e.g. `New York, United States`) |
| `by_location[].num_ads` | integer | Number of ads that target or exclude it |
| `by_location[].total_spend_pct` | number | Share of the page's spend on ads that target it, from 0 to 1 |
| `by_location[].location_type` | string | Location type (e.g. `countries`, `regions`) |
| `by_location[].num_obfuscated` | integer | Number of obfuscated ads for the location |
| `by_location[].is_exclusion` | boolean | Whether it is excluded rather than targeted |
| `by_age` | array | Array of targeted ages |
| `by_age[].value` | string | Age, from `13` to `65+` |
| `by_age[].num_ads` | integer | Number of ads that target or exclude it |
| `by_age[].total_spend_pct` | number | Share of the page's spend on ads that target it, from 0 to 1 |
| `by_gender` | array | Array of targeted genders |
| `by_gender[].value` | string | `All`, `Women` or `Men` |
| `by_gender[].num_ads` | integer | Number of ads that target or exclude it |
| `by_gender[].total_spend_pct` | number | Share of the page's spend on ads that target it, from 0 to 1 |
| `by_language` | array | Array of targeted languages |
| `by_language[].value` | string | Language (e.g. `English (US)`) |
| `by_language[].num_ads` | integer | Number of ads that target or exclude it |
| `by_language[].total_spend_pct` | number | Share of the page's spend on ads that target it, from 0 to 1 |
| `detailed_targeting` | array | Detailed targeting options used |
| `custom_audiences` | array | Array of custom audience use |
| `custom_audiences[].value` | string | Audience name (e.g. `Customer list custom audience`) |
| `custom_audiences[].custom_audience_type` | string | `HAS_CA_INCLUSION`, `HAS_CA_EXCLUSION`, `HAS_DFCA_INCLUSION` or `HAS_DFCA_EXCLUSION` |
| `custom_audiences[].num_ads` | integer | Number of ads that target or exclude it |
| `custom_audiences[].total_spend_pct` | number | Share of the page's spend on ads that target it, from 0 to 1 |
| `custom_audiences[].is_exclusion` | boolean | Whether it is excluded rather than targeted |
| `lookalike_audiences` | array | Lookalike audiences used |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/facebook/advertiser/targeting?page_id=108107432370909" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/facebook/advertiser/targeting",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"page_id": "108107432370909"}
)
print(response.json())
```

## Example Response

```json
{
  "page_id": "108107432370909",
  "page_name": "Kalshi - Trade the Headlines",
  "days": 30,
  "has_political_ads": true,
  "page_has_any_political_ads": true,
  "summary": {
    "detailed_spend": [],
    "date": "2026-12-21",
    "main_currency": "USD",
    "total_num_ads": 30,
    "total_spend_formatted": "$1,558,650",
    "is_30_day_available": true,
    "is_90_day_available": true
  },
  "by_location": [
    {
      "value": "Michigan, United States",
      "num_ads": 3,
      "total_spend_pct": 0.04750765175109,
      "location_type": "regions",
      "num_obfuscated": 0,
      "is_exclusion": true
    },
    {
      "value": "Washington, United States",
      "num_ads": 3,
      "total_spend_pct": 0.04750765175109,
      "location_type": "regions",
      "num_obfuscated": 0,
      "is_exclusion": true
    }
  ],
  "by_age": [
    {
      "value": "18",
      "num_ads": 29,
      "total_spend_pct": 0.99984724599066
    },
    {
      "value": "19",
      "num_ads": 29,
      "total_spend_pct": 0.99984724599066
    }
  ],
  "by_gender": [
    {
      "value": "All",
      "num_ads": 30,
      "total_spend_pct": 1
    },
    {
      "value": "Women",
      "num_ads": 0,
      "total_spend_pct": 0
    }
  ],
  "by_language": [
    {
      "value": "English (US)",
      "num_ads": 2,
      "total_spend_pct": 0.042582690289575
    }
  ],
  "detailed_targeting": [],
  "custom_audiences": [
    {
      "value": "Custom audience",
      "custom_audience_type": "HAS_CA_EXCLUSION",
      "num_ads": 30,
      "total_spend_pct": 1,
      "is_exclusion": true
    },
    {
      "value": "Customer list custom audience",
      "custom_audience_type": "HAS_DFCA_EXCLUSION",
      "num_ads": 30,
      "total_spend_pct": 1,
      "is_exclusion": true
    }
  ],
  "lookalike_audiences": []
}
```
