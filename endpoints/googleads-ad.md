# Google Ads Transparency Ad Details

Get a Google ad by its Ads Transparency Center URL or creative ID. Returns its variations with previews, topic, the countries it was shown in, impressions ranges by country and platform, EU totals and audience selection, plus spend and location targeting for political ads.

## Endpoint

```
GET /v1/googleads/ad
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
| `url` | Yes | Ads Transparency Center ad URL or creative ID (e.g. `CR04967699671523786753`) |
| `advertiser_id` | No | ID of the advertiser that runs the ad, to look the ad up under that advertiser (e.g. `AR16735076323512287233`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `ad` | object | The ad |
| `ad.creative_id` | string | Creative ID of the ad (e.g. `CR04967699671523786753`) |
| `ad.advertiser_id` | string | Advertiser ID (e.g. `AR16735076323512287233`) |
| `ad.advertiser_name` | string | Advertiser name |
| `ad.format` | string | Ad format: `text`, `image` or `video` |
| `ad.is_political` | boolean | Whether the ad is a political ad |
| `ad.first_shown` | string | Date and time a political ad was first shown (UTC) |
| `ad.last_shown` | string | Date and time the ad was last shown (UTC) |
| `ad.days_shown` | integer | Number of days a political ad was shown |
| `ad.topic` | object | Topic of the ad |
| `ad.topic.topic_id` | integer | Topic ID |
| `ad.topic.name` | string | Topic name (e.g. `Apparel & Accessories`) |
| `ad.ad_url` | string | URL of the ad in the Ads Transparency Center |
| `ad.advertiser_url` | string | URL of the advertiser's page in the Ads Transparency Center |
| `ad.variation_count` | integer | Number of variations of the ad |
| `ad.variations` | array | Array of the ad's variations, each with its own preview |
| `ad.variations[].preview_type` | string | Type of preview: `image` for a picture of the ad, `html` for a script that renders it |
| `ad.variations[].image_url` | string | Preview image URL |
| `ad.variations[].width` | integer | Preview image width in pixels |
| `ad.variations[].height` | integer | Preview image height in pixels |
| `ad.variations[].preview_url` | string | URL of the script that renders the ad's preview |
| `ad.variations[].google_creative_id` | string | Google's numeric ID of the creative, as used in `preview_url` |
| `ad.variations[].google_customer_id` | string | Google's obfuscated ID of the customer account, as used in `preview_url` |
| `ad.variations[].ad_group_id` | string | Ad group ID, as used in `preview_url` |
| `ad.region_count` | integer | Number of countries and territories the ad was shown in |
| `ad.regions` | array | Countries and territories the ad was shown in |
| `ad.regions[].region_code` | string | 2-letter country or territory code |
| `ad.regions[].region_name` | string | Country or territory name |
| `ad.regions[].criterion_id` | integer | Google Ads criterion ID of the location (e.g. `2840` for the United States) |
| `ad.regions[].first_shown` | string | Date the ad was first shown in the country or territory |
| `ad.regions[].last_shown` | string | Date the ad was last shown in the country or territory |
| `ad.regions[].impressions_min` | integer | Low end of the impressions range in the country or territory |
| `ad.regions[].impressions_max` | integer | High end of the impressions range in the country or territory |
| `ad.regions[].impressions_by_platform` | array | Impressions range in the country or territory on each Google platform |
| `ad.regions[].impressions_by_platform[].platform` | string | Google platform (e.g. `google_shopping`) |
| `ad.regions[].impressions_by_platform[].impressions_min` | integer | Low end of the impressions range on the platform |
| `ad.regions[].impressions_by_platform[].impressions_max` | integer | High end of the impressions range on the platform |
| `ad.eu` | object | Dates and impressions in the EU as a whole |
| `ad.eu.first_shown` | string | Date the ad was first shown in the EU |
| `ad.eu.last_shown` | string | Date the ad was last shown in the EU |
| `ad.eu.impressions_min` | integer | Low end of the impressions range in the EU |
| `ad.eu.impressions_max` | integer | High end of the impressions range in the EU |
| `ad.eu.impressions_by_platform` | array | Impressions range in the EU on each Google platform |
| `ad.eu.impressions_by_platform[].platform` | string | Google platform (e.g. `google_shopping`) |
| `ad.eu.impressions_by_platform[].impressions_min` | integer | Low end of the impressions range on the platform |
| `ad.eu.impressions_by_platform[].impressions_max` | integer | High end of the impressions range on the platform |
| `ad.audience_selection` | object | Types of criteria the advertiser used to select the audience |
| `ad.audience_selection.demographic_info` | object | Use of demographic information |
| `ad.audience_selection.demographic_info.is_included` | boolean | Whether demographic information was used to include people |
| `ad.audience_selection.demographic_info.is_excluded` | boolean | Whether demographic information was used to exclude people |
| `ad.audience_selection.geographic_locations` | object | Use of geographic locations |
| `ad.audience_selection.geographic_locations.is_included` | boolean | Whether geographic locations were used to include people |
| `ad.audience_selection.geographic_locations.is_excluded` | boolean | Whether geographic locations were used to exclude people |
| `ad.audience_selection.contextual_signals` | object | Use of contextual signals |
| `ad.audience_selection.contextual_signals.is_included` | boolean | Whether contextual signals were used to include people |
| `ad.audience_selection.contextual_signals.is_excluded` | boolean | Whether contextual signals were used to exclude people |
| `ad.audience_selection.topics_of_interest` | object | Use of topics of interest |
| `ad.audience_selection.topics_of_interest.is_included` | boolean | Whether topics of interest were used to include people |
| `ad.audience_selection.topics_of_interest.is_excluded` | boolean | Whether topics of interest were used to exclude people |
| `ad.audience_selection.customer_lists` | object | Use of customer lists |
| `ad.audience_selection.customer_lists.is_included` | boolean | Whether customer lists were used to include people |
| `ad.audience_selection.customer_lists.is_excluded` | boolean | Whether customer lists were used to exclude people |
| `ad.shown_in` | array | Countries and territories a political ad was shown in, as 2-letter codes |
| `ad.impressions_min` | integer | Low end of a political ad's impressions range |
| `ad.impressions_max` | integer | High end of a political ad's impressions range |
| `ad.spend_currency` | string | Currency code of the amount spent |
| `ad.spend_min` | integer | Low end of the amount spent on a political ad, in `spend_currency` |
| `ad.spend_max` | integer | High end of the amount spent on a political ad, in `spend_currency` |
| `ad.targeting` | object | Location targeting of a political ad |
| `ad.targeting.locations_included` | array | Locations the ad targets |
| `ad.targeting.locations_included[].criterion_id` | integer | Google Ads criterion ID of the location (e.g. `2840` for the United States) |
| `ad.targeting.locations_included[].region_code` | string | 2-letter country or territory code |
| `ad.targeting.locations_included[].region_name` | string | Country or territory name |
| `ad.targeting.locations_excluded` | array | Locations the ad excludes |
| `ad.targeting.locations_excluded[].criterion_id` | integer | Google Ads criterion ID of the location (e.g. `2840` for the United States) |
| `ad.targeting.locations_excluded[].region_code` | string | 2-letter country or territory code |
| `ad.targeting.locations_excluded[].region_name` | string | Country or territory name |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googleads/ad?url=CR04967699671523786753" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googleads/ad",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "CR04967699671523786753"}
)
print(response.json())
```

## Example Response

```json
{
  "ad": {
    "creative_id": "CR04967699671523786753",
    "advertiser_id": "AR16735076323512287233",
    "advertiser_name": "Nike, Inc.",
    "format": "image",
    "is_political": false,
    "first_shown": null,
    "last_shown": "2026-12-29T18:28:46Z",
    "days_shown": null,
    "topic": {
      "topic_id": 166,
      "name": "Apparel & Accessories"
    },
    "ad_url": "https://adstransparency.google.com/advertiser/AR16735076323512287233/creative/CR04967699671523786753",
    "advertiser_url": "https://adstransparency.google.com/advertiser/AR16735076323512287233",
    "variation_count": 5,
    "variations": [
      {
        "preview_type": "html",
        "image_url": null,
        "width": null,
        "height": null,
        "preview_url": "https://displayads-formats.googleusercontent.com/ads/preview/content.js?client=ads-integrity-transparency&obfuscatedCustomerId=1472908606&creativeId=467092555405&uiFeatures=12&adGroupId=113198265281&itemIds=701555696935443174&sig=ACiVB_xVKoCoI9kCfUZvQoVe9D2tUqg6YA&htmlParentId=fletch-render-15383098292107025173&responseCallback=fletchCallback15383098292107025173",
        "google_creative_id": "467092555405",
        "google_customer_id": "1472908606",
        "ad_group_id": "113198265281"
      },
      {
        "preview_type": "html",
        "image_url": null,
        "width": null,
        "height": null,
        "preview_url": "https://displayads-formats.googleusercontent.com/ads/preview/content.js?client=ads-integrity-transparency&obfuscatedCustomerId=1472908606&creativeId=467092555405&uiFeatures=12&adGroupId=113198265281&itemIds=1961499442243833156&sig=ACiVB_xBphvCbVdiVsGDePH_yjoUytqx5w&htmlParentId=fletch-render-6601740506357518010&responseCallback=fletchCallback6601740506357518010",
        "google_creative_id": "467092555405",
        "google_customer_id": "1472908606",
        "ad_group_id": "113198265281"
      }
    ],
    "region_count": 27,
    "regions": [
      {
        "region_code": "AT",
        "region_name": "Austria",
        "criterion_id": 2040,
        "first_shown": "2023-03-27",
        "last_shown": "2024-08-01",
        "impressions_min": 0,
        "impressions_max": 1000,
        "impressions_by_platform": [
          {
            "platform": "google_shopping",
            "impressions_min": 0,
            "impressions_max": 1000
          }
        ]
      },
      {
        "region_code": "BR",
        "region_name": "Brazil",
        "criterion_id": 2076,
        "first_shown": "2023-03-03",
        "last_shown": "2026-02-25",
        "impressions_min": 1000,
        "impressions_max": 2000,
        "impressions_by_platform": [
          {
            "platform": "google_shopping",
            "impressions_min": 1000,
            "impressions_max": 2000
          }
        ]
      }
    ],
    "eu": {
      "first_shown": "2023-03-02",
      "last_shown": "2024-08-27",
      "impressions_min": 1000,
      "impressions_max": 2000,
      "impressions_by_platform": [
        {
          "platform": "google_shopping",
          "impressions_min": 1000,
          "impressions_max": 2000
        }
      ]
    },
    "audience_selection": {
      "demographic_info": {
        "is_included": true,
        "is_excluded": false
      },
      "geographic_locations": {
        "is_included": true,
        "is_excluded": false
      },
      "contextual_signals": {
        "is_included": false,
        "is_excluded": false
      },
      "topics_of_interest": {
        "is_included": false,
        "is_excluded": false
      },
      "customer_lists": {
        "is_included": false,
        "is_excluded": false
      }
    },
    "shown_in": null,
    "impressions_min": null,
    "impressions_max": null,
    "spend_currency": null,
    "spend_min": null,
    "spend_max": null,
    "targeting": null
  }
}
```
