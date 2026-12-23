# Facebook Ad Variations

Get every version of a Meta Ad Library ad that shares the same creative and text, by its collation_id. Returns each version's ID, text, link, media, dates, platforms and status.

## Endpoint

```
GET /v1/facebook/ad/variations
```

**Price:** $0.004 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.004 |
| 10,001 to 50,000 | $0.003 |
| 50,001 to 250,000 | $0.002 |
| 250,001 to 1,000,000 | $0.0015 |
| Over 1,000,000 | $0.001 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `collation_id` | Yes | collation_id of an ad from Ad Library Search |
| `country` | No | Country where the versions were delivered, as a 2-letter code (e.g. US) or ALL (default: ALL) |
| `active_status` | No | Whether the versions are still running: active, inactive, all (default) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `ads` | array | Array of the ad's versions |
| `ads[].ad_archive_id` | string | Ad Library ID of the ad |
| `ads[].page_id` | string | Advertiser's page ID |
| `ads[].snapshot` | object | The ad's creative |
| `ads[].snapshot.page_id` | string | ID of the page shown on the ad |
| `ads[].snapshot.page_is_deleted` | boolean | Whether the page shown on the ad is deleted |
| `ads[].snapshot.page_profile_url` | string | URL of the page shown on the ad |
| `ads[].snapshot.byline` | string | Paid-for-by text shown on the ad |
| `ads[].snapshot.disclaimer_label` | string | Label of the byline (e.g. `PAID_FOR_BY`) |
| `ads[].snapshot.page_name` | string | Name of the page shown on the ad |
| `ads[].snapshot.page_profile_picture_url` | string | Profile picture URL of the page shown on the ad |
| `ads[].snapshot.caption` | string | Link caption, usually a domain |
| `ads[].snapshot.cta_text` | string | Call-to-action button text |
| `ads[].snapshot.body` | object | Main text block |
| `ads[].snapshot.body.text` | string | Ad text |
| `ads[].snapshot.cta_type` | string | Call-to-action type (e.g. `SHOP_NOW`, `LEARN_MORE`, `DOWNLOAD`) |
| `ads[].snapshot.display_format` | string | Ad format (e.g. `IMAGE`, `VIDEO`, `CAROUSEL`, `DPA`, `DCO`) |
| `ads[].snapshot.link_description` | string | Link description |
| `ads[].snapshot.link_url` | string | Destination URL |
| `ads[].snapshot.page_categories` | array | Categories of the page shown on the ad |
| `ads[].snapshot.page_like_count` | integer | Number of likes on the page shown on the ad |
| `ads[].snapshot.title` | string | Headline |
| `ads[].snapshot.videos` | array | Array of videos |
| `ads[].snapshot.videos[].video_hd_url` | string | HD video URL |
| `ads[].snapshot.videos[].video_preview_image_url` | string | Video preview image URL |
| `ads[].snapshot.videos[].video_sd_url` | string | SD video URL |
| `ads[].snapshot.is_reshared` | boolean | Whether the ad is a reshared post |
| `ads[].snapshot.extra_links` | array | Additional links in the ad |
| `ads[].snapshot.country_iso_code` | string | Country of the paid-for-by disclaimer (2-letter code) |
| `ads[].is_active` | boolean | Whether the ad is running |
| `ads[].page_is_deleted` | boolean | Whether the advertiser's page is deleted |
| `ads[].page_name` | string | Advertiser's page name |
| `ads[].categories` | array | Ad categories (e.g. `POLITICAL`, `CREDIT`, or `UNKNOWN` for none) |
| `ads[].is_aaa_eligible` | boolean | Whether the ad has EU transparency details |
| `ads[].contains_digital_created_media` | boolean | Whether the ad is labelled as digitally created or altered media |
| `ads[].reach_estimate` | string | Estimated reach as displayed (e.g. `10K - 50K`) |
| `ads[].currency` | string | Currency of the spend figures (e.g. `USD`) |
| `ads[].spend` | string | Amount spent as displayed (a range) |
| `ads[].end_date` | string | Date and time the ad last ran (UTC) |
| `ads[].publisher_platform` | array | Platforms the ad appears on: `FACEBOOK`, `INSTAGRAM`, `MESSENGER`, `AUDIENCE_NETWORK`, `THREADS`, `WHATSAPP` |
| `ads[].start_date` | string | Date and time the ad started running (UTC) |
| `ads[].contains_sensitive_content` | boolean | Whether the ad is marked as containing sensitive content |
| `ads[].regional_regulation_data` | object | Flags under regional ad regulations |
| `ads[].regional_regulation_data.finserv` | object | Financial services rules |
| `ads[].regional_regulation_data.finserv.is_deemed_finserv` | boolean | Whether the ad counts as a financial services ad |
| `ads[].regional_regulation_data.finserv.is_limited_delivery` | boolean | Whether delivery is restricted under financial services rules |
| `ads[].regional_regulation_data.tw_anti_scam` | object | Taiwan anti-scam rules |
| `ads[].regional_regulation_data.tw_anti_scam.is_limited_delivery` | boolean | Whether delivery is restricted under Taiwan anti-scam rules |
| `ads[].hide_data_status` | string | Hidden-data status of the ad (e.g. `NONE`) |
| `ads[].collation_id` | string | ID of the group of ad versions that share the same creative and text |
| `ads[].collation_count` | integer | Number of versions in the group |
| `ads[].ad_library_url` | string | Ad Library URL of the ad |
| `ads[].start_date_iso` | string | Date and time the ad started running (ISO 8601, UTC) |
| `ads[].end_date_iso` | string | Date and time the ad last ran (ISO 8601, UTC) |
| `ads[].body_text` | string | Ad text |
| `ads[].title` | string | Headline |
| `ads[].link_url` | string | Destination URL |
| `ads[].link_description` | string | Link description |
| `ads[].caption` | string | Link caption, usually a domain |
| `ads[].cta_text` | string | Call-to-action button text |
| `ads[].cta_type` | string | Call-to-action type (e.g. `SHOP_NOW`, `LEARN_MORE`, `DOWNLOAD`) |
| `ads[].display_format` | string | Ad format (e.g. `IMAGE`, `VIDEO`, `CAROUSEL`, `DPA`, `DCO`) |
| `ads[].paid_for_by` | string | Name in the ad's paid-for-by disclaimer |
| `ads[].page_profile_url` | string | Advertiser's page URL |
| `ads[].page_like_count` | integer | Number of likes on the advertiser's page |
| `ads[].page_categories` | array | Advertiser's page categories |
| `ads[].is_branded_content` | boolean | Whether it is a branded content (paid partnership) ad |
| `ads[].impressions_text` | string | Impressions as displayed (e.g. `700K - 800K`) |
| `ads[].spend_min` | integer | Lower bound of the spend range |
| `ads[].spend_max` | integer | Upper bound of the spend range |
| `ads[].impressions_min` | integer | Lower bound of the impressions range |
| `ads[].impressions_max` | integer | Upper bound of the impressions range |
| `ads[].reach_min` | integer | Lower bound of the reach range |
| `ads[].reach_max` | integer | Upper bound of the reach range |
| `ads[].image_urls` | array | Full-size image URLs |
| `ads[].video_urls` | array | Video URLs |
| `ads[].resized_image_urls` | array | Resized image URLs |
| `ads[].video_preview_image_urls` | array | Video preview image URLs |
| `ads[].media_expires_at` | string | Date and time the media URLs expire (UTC) |
| `ads[].cards_count` | integer | Number of cards |
| `collation_id` | string | ID of the group of ad versions that share the same creative and text |
| `total` | integer | Number of versions in the group |
| `is_complete` | boolean | Whether every version was returned |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/facebook/ad/variations?collation_id=1304647241132349" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/facebook/ad/variations",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"collation_id": "1304647241132349"}
)
print(response.json())
```

## Example Response

```json
{
  "ads": [
    {
      "ad_archive_id": "1064811766650517",
      "page_id": "112727500143177",
      "snapshot": {
        "page_id": "112727500143177",
        "page_is_deleted": false,
        "page_profile_url": "https://facebook.com/RealWhatnot",
        "byline": "",
        "disclaimer_label": null,
        "page_name": "Whatnot",
        "page_profile_picture_url": "https://scontent-iad3-2.xx.fbcdn.net/v/t39.35426-6/980891932_3693846007457824_2031307406546345868_n.jpg?stp=dst-jpg_s60x60_tt6&_nc_cat=108&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=c53f8f&_nc_ohc=Y_ZPsh5p3f4Q7kNvwEtqhoq&_nc_oc=AdoLTbz0mr-zA7yKO4Ykdesgxjb3H3LLBo0I7onb1Pk3_S04-214hPTFbOt2EQck0eM&_nc_zt=14&_nc_ht=scontent-iad3-2.xx&_nc_gid=38jUg0WOSGP2K6gu-n3CMw&_nc_ss=79389&oh=00_AQWqqrJ5DL-PXRSdhJxGeuROemybsD7jsM9BnqRRezfQ1Q&oe=6B317B6D",
        "caption": "whatnot.onelink.me",
        "cta_text": "Shop now",
        "body": {
          "text": "Take your sneaker game to the next level with incredible deals on the hottest styles⚡Live on Whatnot"
        },
        "cta_type": "SHOP_NOW",
        "display_format": "VIDEO",
        "link_description": null,
        "link_url": "https://whatnot.onelink.me/56MH/g4wdgig0",
        "page_categories": [
          "Shopping"
        ],
        "page_like_count": 327819,
        "title": "Whatnot: Shop, Sell, Connect",
        "videos": [
          {
            "video_hd_url": "https://video-iad3-2.xx.fbcdn.net/o1/v/t2/f2/m366/AQNh8ggi9I1k29Vt1jYm3w-uh1L3C_i3ZZNPtBLtZsf4KZex2_n4a3JXf6NnbqUpGukJn7nF6bp_q5L-hnCNquqw4tS4OYeaLzN7kpxFTX_BrA.mp4?_nc_cat=105&_nc_sid=b66105&_nc_ht=video-iad3-2.xx.fbcdn.net&_nc_ohc=UFQiH27aAkEQ7kNvwGpUAYf&efg=eyJ2ZW5jb2RlX3RhZyI6Inhwdl9wcm9ncmVzc2l2ZS5WSV9VU0VDQVNFX1BST0RVQ1RfVFlQRS4uQzMuNzIwLmRhc2hfaDI2NC1iYXNpYy1nZW4yXzcyMHAiLCJ4cHZfYXNzZXRfaWQiOjg0MjU4NTQ0ODM2ODk4NCwiYXNzZXRfYWdlX2RheXMiOjIyMywidmlfdXNlY2FzZV9pZCI6MTAxMzksImR1cmF0aW9uX3MiOjU3LCJ1cmxnZW5fc291cmNlIjoid3d3In0%3D&ccb=17-1&vs=aec7f9283d9d2a34&_nc_vs=HBksFQIYRWZiX2VwaGVtZXJhbC8yOTRCQjNFNDM2OEQwNzM0QUE0RTE5NjFEMjkwOTU4OF9tdF8xX3ZpZGVvX2Rhc2hpbml0Lm1wNBUAAsgBEgAVAhhAZmJfcGVybWFuZW50LzQ3NDgzRUFGMTcxQ0VCMzJCNUQ2MDI5ODY5MjU5Qjk2X2F1ZGlvX2Rhc2hpbml0Lm1wNBUCAsgBEgAoABgAGwOIB3VzZV9vaWwBMRJwcm9ncmVzc2l2ZV9yZWNpcGUBMRJjb3B5X3NhbXBsZV9ncm91cHMBMRUAACawrb7l9pT_AhUCKAJDMywXQEziDEm6XjUYGWRhc2hfaDI2NC1iYXNpYy1nZW4yXzcyMHARAHUAZbaeAQA&_nc_gid=38jUg0WOSGP2K6gu-n3CMw&_nc_map=urlgen_bucketless&_nc_zt=28&_nc_enc=UxfLiXAFDdtD-pWikDHL9CNhhXybLrgEmo5MiL2cLE2udIpaJ_qy0HYyxlFxaOWaSuTacMEzolhRfUFvH0ezssIyZ-zEplKRz0Hz2elGXHMa4aDAfUPbdXwyRAU&oh=00_AQXoANDglnfe9wcByNY1jKs-i-r7UUvMuxK_hBnZtvxT-w&oe=6B315C1F",
            "video_preview_image_url": "https://scontent-iad6-1.xx.fbcdn.net/v/t39.35426-6/979458492_2358984274668879_4810802384931423953_n.jpg?_nc_cat=109&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=c53f8f&_nc_ohc=Zs_DY6lISVcQ7kNvwEQDBv_&_nc_oc=AdokWTFv-IsX7NkYNTu50wWxIPUaaVH3uTyqGZsKwnI8VfXEZMg7oTzbhcZrGEQSIdY&_nc_zt=14&_nc_ht=scontent-iad6-1.xx&_nc_gid=38jUg0WOSGP2K6gu-n3CMw&_nc_ss=79389&oh=00_AQW5bb8J5_C7hUYUyucuKezxXPJQSaw6fGgiT0CyBseuUw&oe=6B316F05",
            "video_sd_url": "https://video-iad3-2.xx.fbcdn.net/o1/v/t2/f2/m412/AQMcbAZTj9Njbia_dStpjMKx4uDMTga3iQrwb3RSR5XSRcasCsY_Ny3W7Mwz9zzeVAg5ZuL_E3_b6GZ9pWg-zuAKJWMT3vFd6IG42uKf3A.mp4?_nc_cat=111&_nc_sid=ef5aa3&_nc_ht=video-iad3-2.xx.fbcdn.net&_nc_ohc=XwGiOfy2dD8Q7kNvwGUx4Ga&efg=eyJ2ZW5jb2RlX3RhZyI6Inhwdl9wcm9ncmVzc2l2ZS5WSV9VU0VDQVNFX1BST0RVQ1RfVFlQRS4uQzMuMzYwLnN2ZV9zZCIsInhwdl9hc3NldF9pZCI6ODQyNTg1NDQ4MzY4OTg0LCJhc3NldF9hZ2VfZGF5cyI6MjIzLCJ2aV91c2VjYXNlX2lkIjoxMDEzOSwiZHVyYXRpb25fcyI6NTcsInVybGdlbl9zb3VyY2UiOiJ3d3cifQ%3D%3D&ccb=17-1&_nc_gid=38jUg0WOSGP2K6gu-n3CMw&_nc_map=urlgen_bucketless&_nc_zt=28&_nc_ct=FQI1CiwcFQYAAAA&_nc_enc=U14DK_l-UtiJHK5sO30yK3o7NvGOtGNYbqZMMfrivBEStQpLwZiXsf6ho3unjJinhh-PfHt9SI-i059zmTBxNRa4mbnrv-vqLjmj73Wpz26cCR2UnLdlJvO-Iik&oh=00_AQWr_tPmuBedTLB6KOF8aM4ma6O-I4AgGkNG5b8_rfMlkw&oe=6B317C7B"
          }
        ],
        "is_reshared": false,
        "extra_links": [],
        "country_iso_code": null
      },
      "is_active": true,
      "page_is_deleted": false,
      "page_name": "Whatnot",
      "categories": [
        "UNKNOWN"
      ],
      "is_aaa_eligible": false,
      "contains_digital_created_media": false,
      "reach_estimate": null,
      "currency": "",
      "spend": null,
      "end_date": "2026-12-23 08:00:00",
      "publisher_platform": [
        "FACEBOOK",
        "INSTAGRAM",
        "WHATSAPP"
      ],
      "start_date": "2026-12-22 08:00:00",
      "contains_sensitive_content": false,
      "regional_regulation_data": {
        "finserv": {
          "is_deemed_finserv": false,
          "is_limited_delivery": false
        },
        "tw_anti_scam": {
          "is_limited_delivery": false
        }
      },
      "hide_data_status": "NONE",
      "collation_id": "1304647241132349",
      "collation_count": null,
      "ad_library_url": "https://www.facebook.com/ads/library/?id=1064811766650517",
      "start_date_iso": "2026-12-22T08:00:00Z",
      "end_date_iso": "2026-12-23T08:00:00Z",
      "body_text": "Take your sneaker game to the next level with incredible deals on the hottest styles⚡Live on Whatnot",
      "title": "Whatnot: Shop, Sell, Connect",
      "link_url": "https://whatnot.onelink.me/56MH/g4wdgig0",
      "link_description": null,
      "caption": "whatnot.onelink.me",
      "cta_text": "Shop now",
      "cta_type": "SHOP_NOW",
      "display_format": "VIDEO",
      "paid_for_by": null,
      "page_profile_url": "https://facebook.com/RealWhatnot",
      "page_like_count": 327819,
      "page_categories": [
        "Shopping"
      ],
      "is_branded_content": false,
      "impressions_text": null,
      "spend_min": null,
      "spend_max": null,
      "impressions_min": null,
      "impressions_max": null,
      "reach_min": null,
      "reach_max": null,
      "image_urls": [],
      "video_urls": [
        "https://video-iad3-2.xx.fbcdn.net/o1/v/t2/f2/m366/AQNh8ggi9I1k29Vt1jYm3w-uh1L3C_i3ZZNPtBLtZsf4KZex2_n4a3JXf6NnbqUpGukJn7nF6bp_q5L-hnCNquqw4tS4OYeaLzN7kpxFTX_BrA.mp4?_nc_cat=105&_nc_sid=b66105&_nc_ht=video-iad3-2.xx.fbcdn.net&_nc_ohc=UFQiH27aAkEQ7kNvwGpUAYf&efg=eyJ2ZW5jb2RlX3RhZyI6Inhwdl9wcm9ncmVzc2l2ZS5WSV9VU0VDQVNFX1BST0RVQ1RfVFlQRS4uQzMuNzIwLmRhc2hfaDI2NC1iYXNpYy1nZW4yXzcyMHAiLCJ4cHZfYXNzZXRfaWQiOjg0MjU4NTQ0ODM2ODk4NCwiYXNzZXRfYWdlX2RheXMiOjIyMywidmlfdXNlY2FzZV9pZCI6MTAxMzksImR1cmF0aW9uX3MiOjU3LCJ1cmxnZW5fc291cmNlIjoid3d3In0%3D&ccb=17-1&vs=aec7f9283d9d2a34&_nc_vs=HBksFQIYRWZiX2VwaGVtZXJhbC8yOTRCQjNFNDM2OEQwNzM0QUE0RTE5NjFEMjkwOTU4OF9tdF8xX3ZpZGVvX2Rhc2hpbml0Lm1wNBUAAsgBEgAVAhhAZmJfcGVybWFuZW50LzQ3NDgzRUFGMTcxQ0VCMzJCNUQ2MDI5ODY5MjU5Qjk2X2F1ZGlvX2Rhc2hpbml0Lm1wNBUCAsgBEgAoABgAGwOIB3VzZV9vaWwBMRJwcm9ncmVzc2l2ZV9yZWNpcGUBMRJjb3B5X3NhbXBsZV9ncm91cHMBMRUAACawrb7l9pT_AhUCKAJDMywXQEziDEm6XjUYGWRhc2hfaDI2NC1iYXNpYy1nZW4yXzcyMHARAHUAZbaeAQA&_nc_gid=38jUg0WOSGP2K6gu-n3CMw&_nc_map=urlgen_bucketless&_nc_zt=28&_nc_enc=UxfLiXAFDdtD-pWikDHL9CNhhXybLrgEmo5MiL2cLE2udIpaJ_qy0HYyxlFxaOWaSuTacMEzolhRfUFvH0ezssIyZ-zEplKRz0Hz2elGXHMa4aDAfUPbdXwyRAU&oh=00_AQXoANDglnfe9wcByNY1jKs-i-r7UUvMuxK_hBnZtvxT-w&oe=6B315C1F"
      ],
      "resized_image_urls": [],
      "video_preview_image_urls": [
        "https://scontent-iad6-1.xx.fbcdn.net/v/t39.35426-6/979458492_2358984274668879_4810802384931423953_n.jpg?_nc_cat=109&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=c53f8f&_nc_ohc=Zs_DY6lISVcQ7kNvwEQDBv_&_nc_oc=AdokWTFv-IsX7NkYNTu50wWxIPUaaVH3uTyqGZsKwnI8VfXEZMg7oTzbhcZrGEQSIdY&_nc_zt=14&_nc_ht=scontent-iad6-1.xx&_nc_gid=38jUg0WOSGP2K6gu-n3CMw&_nc_ss=79389&oh=00_AQW5bb8J5_C7hUYUyucuKezxXPJQSaw6fGgiT0CyBseuUw&oe=6B316F05"
      ],
      "media_expires_at": "2026-12-27 18:42:39",
      "cards_count": 0
    }
  ],
  "collation_id": "1304647241132349",
  "total": 5,
  "is_complete": true,
  "has_next_page": false,
  "pages": 1,
  "count": 5
}
```
