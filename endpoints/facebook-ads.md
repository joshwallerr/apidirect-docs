# Facebook Ad Library Search

Search the Meta Ad Library for ads by keyword or advertiser, filtered by country, ad category, status, media type, platform, language and date. Returns each ad's text, links, images, videos, dates and platforms, plus spend, impressions and reach for political and issue ads.

## Endpoint

```
GET /v1/facebook/ads
```

**Price:** $0.007 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.007 |
| 10,001 to 50,000 | $0.0065 |
| 50,001 to 250,000 | $0.0055 |
| 250,001 to 1,000,000 | $0.0045 |
| Over 1,000,000 | $0.003 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | No | Words to find in the ad text |
| `page_id` | No | Advertiser's numeric page ID, to return only that advertiser's ads (from Advertiser Search or any ad's page_id) |
| `country` | No | Country where the ads were delivered, as a 2-letter code (e.g. US) or ALL (default: ALL) |
| `ad_type` | No | Ad category: all (default), political_and_issue_ads, housing_ads, employment_ads, financial_products_and_services_ads |
| `active_status` | No | Whether the ads are still running: active (default), inactive, all |
| `media_type` | No | Media in the ad: all (default), image, video, meme, image_and_meme, none |
| `search_type` | No | How the query words are matched: keyword_unordered (default), keyword_exact_phrase |
| `platforms` | No | Platforms the ads appear on, comma-separated: facebook, instagram, messenger, audience_network, threads, whatsapp |
| `languages` | No | Languages of the ads, as comma-separated 2-letter codes (e.g. en,es) |
| `start_date` | No | Start of the delivery date range (YYYY-MM-DD) |
| `end_date` | No | End of the delivery date range (YYYY-MM-DD) |
| `sort_by` | No | Order of the results: relevance (default), newest, impressions_asc |
| `started_from` | No | Earliest date the ads started running (YYYY-MM-DD). Use with sort_by newest |
| `started_to` | No | Latest date the ads started running (YYYY-MM-DD). Use with sort_by newest |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). The first page returns up to 30 ads and each further page up to 10 |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `ads` | array | Array of matching ads |
| `ads[].ad_archive_id` | string | Ad Library ID of the ad |
| `ads[].collation_count` | integer | Number of versions in the group |
| `ads[].collation_id` | string | ID of the group of ad versions that share the same creative and text |
| `ads[].is_active` | boolean | Whether the ad is running |
| `ads[].page_id` | string | Advertiser's page ID |
| `ads[].page_is_deleted` | boolean | Whether the advertiser's page is deleted |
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
| `ads[].snapshot.cards` | array | Array of the ad's cards, one per carousel or product item |
| `ads[].snapshot.cards[].body` | string | Card text |
| `ads[].snapshot.cards[].cta_type` | string | Call-to-action type (e.g. `SHOP_NOW`, `LEARN_MORE`, `DOWNLOAD`) |
| `ads[].snapshot.cards[].caption` | string | Link caption, usually a domain |
| `ads[].snapshot.cards[].link_description` | string | Link description |
| `ads[].snapshot.cards[].link_url` | string | Destination URL |
| `ads[].snapshot.cards[].title` | string | Headline |
| `ads[].snapshot.cards[].cta_text` | string | Call-to-action button text |
| `ads[].snapshot.cards[].video_hd_url` | string | HD video URL |
| `ads[].snapshot.cards[].video_preview_image_url` | string | Video preview image URL |
| `ads[].snapshot.cards[].video_sd_url` | string | SD video URL |
| `ads[].snapshot.cards[].original_image_url` | string | Full-size image URL |
| `ads[].snapshot.cards[].resized_image_url` | string | Resized image URL |
| `ads[].snapshot.body` | object | Main text block |
| `ads[].snapshot.body.text` | string | Ad text |
| `ads[].snapshot.cta_type` | string | Call-to-action type (e.g. `SHOP_NOW`, `LEARN_MORE`, `DOWNLOAD`) |
| `ads[].snapshot.display_format` | string | Ad format (e.g. `IMAGE`, `VIDEO`, `CAROUSEL`, `DPA`, `DCO`) |
| `ads[].snapshot.link_description` | string | Link description |
| `ads[].snapshot.link_url` | string | Destination URL |
| `ads[].snapshot.page_categories` | array | Categories of the page shown on the ad |
| `ads[].snapshot.page_like_count` | integer | Number of likes on the page shown on the ad |
| `ads[].snapshot.title` | string | Headline |
| `ads[].snapshot.is_reshared` | boolean | Whether the ad is a reshared post |
| `ads[].snapshot.extra_links` | array | Additional links in the ad |
| `ads[].snapshot.country_iso_code` | string | Country of the paid-for-by disclaimer (2-letter code) |
| `ads[].page_name` | string | Advertiser's page name |
| `ads[].impressions_with_index` | object | Impressions range and its index |
| `ads[].impressions_with_index.impressions_text` | string | Impressions as displayed (e.g. `700K - 800K`) |
| `ads[].impressions_with_index.impressions_index` | integer | Index of the impressions range (`-1` when there is none) |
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
| `ads[].snapshot.branded_content` | object | Brand page on a branded content ad |
| `ads[].snapshot.branded_content.page_id` | string | Brand's page ID |
| `ads[].snapshot.branded_content.page_is_deleted` | boolean | Whether the brand's page is deleted |
| `ads[].snapshot.branded_content.page_profile_url` | string | Brand's page URL |
| `ads[].snapshot.branded_content.page_name` | string | Brand's page name |
| `ads[].snapshot.videos` | array | Array of videos |
| `ads[].snapshot.videos[].video_hd_url` | string | HD video URL |
| `ads[].snapshot.videos[].video_preview_image_url` | string | Video preview image URL |
| `ads[].snapshot.videos[].video_sd_url` | string | SD video URL |
| `ads[].creator_page` | object | Creator page on a branded content ad |
| `ads[].creator_page.page_id` | string | Creator's page ID |
| `ads[].creator_page.page_name` | string | Creator's page name |
| `ads[].creator_page.page_like_count` | integer | Number of likes on the creator's page |
| `ads[].creator_page.page_profile_url` | string | Creator's page URL |
| `ads[].creator_page.page_categories` | array | Creator's page categories |
| `ads[].creator_page.page_is_deleted` | boolean | Whether the creator's page is deleted |
| `ads[].creator_page.source` | string | `snapshot_page` when the ad is shown from the creator's page, `branded_content` when the creator is the partner on the brand's ad |
| `ads[].snapshot.images` | array | Array of images |
| `ads[].snapshot.images[].original_image_url` | string | Full-size image URL |
| `ads[].snapshot.images[].resized_image_url` | string | Resized image URL |
| `ads[].fev_info` | object | Verified details of the entity that paid for the ad |
| `ads[].fev_info.authorized_entity_text` | string | How the payer's details were confirmed |
| `ads[].fev_info.submitted_on` | string | When the details were submitted, as displayed (e.g. `Submitted Oct 27, 2026`) |
| `ads[].fev_info.phone` | string | Payer's phone number |
| `ads[].fev_info.email` | string | Payer's email address |
| `ads[].fev_info.website` | string | Payer's website |
| `ads[].fev_info.address` | string | Payer's address |
| `ads[].fev_info.free_form_additional_info` | object | Additional registration details |
| `ads[].fev_info.free_form_additional_info.committee_id` | string | Election committee ID |
| `ads[].fev_info.free_form_additional_info.director_name` | string | Director's name |
| `ads[].fev_info.learn_more_content` | object | Help Center link about these details |
| `ads[].fev_info.learn_more_content.help_center_text` | string | Help Center link text |
| `ads[].fev_info.learn_more_content.help_center_url` | string | Help Center URL |
| `ads[].snapshot.extra_texts` | array | Array of additional text blocks in the ad |
| `ads[].snapshot.extra_texts[].text` | string | Text |
| `total` | integer | Estimated number of matching ads |
| `total_is_exact` | boolean | Whether `total` is an exact figure |
| `has_next_page` | boolean | Whether more results are available |
| `first_page_total_count` | integer | Estimated number of matching ads, as given on the first page |
| `query` | string | Echo of the search query |
| `sort_by` | string | Echo of the sort order |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/facebook/ads?query=running%20shoes&country=US" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/facebook/ads",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "running shoes", "country": "US"}
)
print(response.json())
```

## Example Response

```json
{
  "ads": [
    {
      "ad_archive_id": "2006525676682560",
      "collation_count": 1,
      "collation_id": "1740185238109475",
      "is_active": true,
      "page_id": "119256268114069",
      "page_is_deleted": false,
      "snapshot": {
        "page_id": "119256268114069",
        "page_is_deleted": false,
        "page_profile_url": "https://facebook.com/altrarunning",
        "byline": null,
        "disclaimer_label": null,
        "page_name": "Altra Running",
        "page_profile_picture_url": "https://scontent-ams2-1.xx.fbcdn.net/v/t39.35426-6/896054558_1162971619743867_7082906091527447419_n.jpg?stp=dst-jpg_s60x60_tt6&_nc_cat=110&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=c53f8f&_nc_ohc=uhc3URTNuPwQ7kNvwGNorL2&_nc_oc=AdoIyphAM-3qTrUln0uCQy-I9ZZAsdzr-x6jH_PJLlYIfWIeUH3qP9wLpYVqwWXpuO8&_nc_zt=14&_nc_ht=scontent-ams2-1.xx&_nc_gid=V-3ifOxO_xTW738bH3g1og&_nc_ss=79389&oh=00_AQVnVXyCunRukZ-ENfXybfNSK7RuPiGCDGLoil7Q6npIFw&oe=6B30E3B7",
        "caption": "https://www.altrarunning.com",
        "cta_text": "Shop now",
        "cards": [
          {
            "body": "With room for your toes, Altra shoes give your feet space to perform. So you can crush your run, not your toes.",
            "cta_type": "SHOP_NOW",
            "caption": "https://www.altrarunning.com",
            "link_description": " ",
            "link_url": "https://www.altrarunning.com/en-us/why-altra.html",
            "title": "It Just Fits Different",
            "cta_text": "Shop Now",
            "video_hd_url": "https://video-ams2-1.xx.fbcdn.net/o1/v/t2/f2/m366/AQMlAz-TJymSVDZ8MCS5jikrMw4PzI6z-7XJ3Ak9ZS63HuHJuoetlDTZOT9vEktBI1mtzWhTur4mJgICriG_46u6h2MeX6qGTX71_XCCwatWng.mp4?_nc_cat=100&_nc_sid=b66105&_nc_ht=video-ams2-1.xx.fbcdn.net&_nc_ohc=A6rDdMHgnIIQ7kNvwG5W2OX&efg=eyJ2ZW5jb2RlX3RhZyI6Inhwdl9wcm9ncmVzc2l2ZS5WSV9VU0VDQVNFX1BST0RVQ1RfVFlQRS4uQzMuNzIwLmRhc2hfaDI2NC1iYXNpYy1nZW4yXzcyMHAiLCJ4cHZfYXNzZXRfaWQiOjE2MDQxMjkyNDEzOTc4ODksImFzc2V0X2FnZV9kYXlzIjozOSwidmlfdXNlY2FzZV9pZCI6MTA3OTksImR1cmF0aW9uX3MiOjgsInVybGdlbl9zb3VyY2UiOiJ3d3cifQ%3D%3D&ccb=17-1&vs=e8d6a7a1aeb2794d&_nc_vs=HBksFQIYRWZiX2VwaGVtZXJhbC8zQzk5QUQyNzk0NzU0MzIwOENDOTVGNEIxQjc2MjM3M19tdF8xX3ZpZGVvX2Rhc2hpbml0Lm1wNBUAAsgBEgAVAhhAZmJfcGVybWFuZW50L0E5NEEzMzUyRTg2OTQ4MDU4MDQ4NjdFNUFGNkMxRkREX2F1ZGlvX2Rhc2hpbml0Lm1wNBUCAsgBEgAoABgAGwOIB3VzZV9vaWwBMRJwcm9ncmVzc2l2ZV9yZWNpcGUBMRJjb3B5X3NhbXBsZV9ncm91cHMBMRUAACaC6tuZzrzZBRUCKAJDMywXQCAl41P3ztkYGWRhc2hfaDI2NC1iYXNpYy1nZW4yXzcyMHARAHUAZd6oAQA&_nc_gid=V-3ifOxO_xTW738bH3g1og&_nc_map=urlgen_bucketless&_nc_zt=28&_nc_enc=U-npvUjo1NnqqJ3WN7OumU5XxN_dP4cbs-_ddbDI9iaosxfR6PdVWFn3u309aYnoVTjwXs_ok9aVj8ovK6TPVo29kvOx8zbq5tBym59e2c3Y_tkJ5QgAgc-T2m4&oh=00_AQUaUF7ZXW30kHlP1VvCtbxErvMXWNAUIYxPa5fKQBTybQ&oe=6B30C4F8",
            "video_preview_image_url": "https://scontent-ams4-1.xx.fbcdn.net/v/t39.35426-6/906861460_1123036940331251_8682813518809458962_n.jpg?_nc_cat=104&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=c53f8f&_nc_ohc=uNAhsxrqj-AQ7kNvwE0Re5c&_nc_oc=Adp5t3SpOe7Z3YIwM3EU7UsELT_3doTWpwO8xc2g0wO2xXwiFJjao32kQuUw2VBxzYE&_nc_zt=14&_nc_ht=scontent-ams4-1.xx&_nc_gid=V-3ifOxO_xTW738bH3g1og&_nc_ss=79389&oh=00_AQWJ3NLZj4OM61NeAld7WNa3eDJP1Y-4saZaiw-x35zd9g&oe=6B30C6A4",
            "video_sd_url": "https://video-ams2-1.xx.fbcdn.net/o1/v/t2/f2/m412/AQNaR5N4oy6jNg1_7aw8ZKbWwsLwSaviYbREj03bvMlu_haL6X2rD5SScPTZUOmF653wPHbdrUuJggKVlmVJNaT5fG6FQ2DRC1KXggn1dg.mp4?_nc_cat=109&_nc_sid=ef5aa3&_nc_ht=video-ams2-1.xx.fbcdn.net&_nc_ohc=rnoAeizwUPcQ7kNvwGNAsyi&efg=eyJ2ZW5jb2RlX3RhZyI6Inhwdl9wcm9ncmVzc2l2ZS5WSV9VU0VDQVNFX1BST0RVQ1RfVFlQRS4uQzMuMzYwLnN2ZV9zZCIsInhwdl9hc3NldF9pZCI6MTYwNDEyOTI0MTM5Nzg4OSwiYXNzZXRfYWdlX2RheXMiOjM5LCJ2aV91c2VjYXNlX2lkIjoxMDc5OSwiZHVyYXRpb25fcyI6OCwidXJsZ2VuX3NvdXJjZSI6Ind3dyJ9&ccb=17-1&_nc_gid=V-3ifOxO_xTW738bH3g1og&_nc_map=urlgen_bucketless&_nc_zt=28&_nc_ct=FQI1CiwcFQYAAAA&_nc_enc=Ux-GyoqzHWadDnXtRO8rrxKeHzQAgv2tIjAHN4M4RNApfeEeTC9qq6sSYCtdeJVCgHjnr2Pfp2sIsda0DlgLO-sdMBy6b674LuGGY8nTfYxtM24qaTUYbvfF58o&oh=00_AQUGzcfPWDI-Xb9fqsjbeLJmLBpRsePEusoXX7WM6MGQRg&oe=6B30D5B5",
            "original_image_url": null,
            "resized_image_url": null
          }
        ],
        "body": {
          "text": "With room for your toes, Altra shoes give your feet space to perform. So you can crush your run, not your toes."
        },
        "cta_type": "SHOP_NOW",
        "display_format": "DCO",
        "link_description": null,
        "link_url": "https://www.altrarunning.com/en-us/why-altra.html",
        "page_categories": [
          "Outdoor & Sporting Goods Company"
        ],
        "page_like_count": 442383,
        "title": "It Just Fits Different",
        "is_reshared": false,
        "extra_links": [],
        "country_iso_code": null,
        "branded_content": null,
        "videos": [],
        "images": [],
        "extra_texts": []
      },
      "page_name": "Altra Running",
      "impressions_with_index": {
        "impressions_text": null,
        "impressions_index": -1
      },
      "categories": [
        "UNKNOWN"
      ],
      "is_aaa_eligible": false,
      "contains_digital_created_media": false,
      "reach_estimate": null,
      "currency": "",
      "spend": null,
      "end_date": "2026-12-22 08:00:00",
      "publisher_platform": [
        "FACEBOOK",
        "INSTAGRAM",
        "THREADS"
      ],
      "start_date": "2026-11-20 08:00:00",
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
      "ad_library_url": "https://www.facebook.com/ads/library/?id=2006525676682560",
      "start_date_iso": "2026-11-20T08:00:00Z",
      "end_date_iso": "2026-12-22T08:00:00Z",
      "body_text": "With room for your toes, Altra shoes give your feet space to perform. So you can crush your run, not your toes.",
      "title": "It Just Fits Different",
      "link_url": "https://www.altrarunning.com/en-us/why-altra.html",
      "link_description": null,
      "caption": "https://www.altrarunning.com",
      "cta_text": "Shop now",
      "cta_type": "SHOP_NOW",
      "display_format": "DCO",
      "paid_for_by": null,
      "page_profile_url": "https://facebook.com/altrarunning",
      "page_like_count": 442383,
      "page_categories": [
        "Outdoor & Sporting Goods Company"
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
        "https://video-ams2-1.xx.fbcdn.net/o1/v/t2/f2/m366/AQMlAz-TJymSVDZ8MCS5jikrMw4PzI6z-7XJ3Ak9ZS63HuHJuoetlDTZOT9vEktBI1mtzWhTur4mJgICriG_46u6h2MeX6qGTX71_XCCwatWng.mp4?_nc_cat=100&_nc_sid=b66105&_nc_ht=video-ams2-1.xx.fbcdn.net&_nc_ohc=A6rDdMHgnIIQ7kNvwG5W2OX&efg=eyJ2ZW5jb2RlX3RhZyI6Inhwdl9wcm9ncmVzc2l2ZS5WSV9VU0VDQVNFX1BST0RVQ1RfVFlQRS4uQzMuNzIwLmRhc2hfaDI2NC1iYXNpYy1nZW4yXzcyMHAiLCJ4cHZfYXNzZXRfaWQiOjE2MDQxMjkyNDEzOTc4ODksImFzc2V0X2FnZV9kYXlzIjozOSwidmlfdXNlY2FzZV9pZCI6MTA3OTksImR1cmF0aW9uX3MiOjgsInVybGdlbl9zb3VyY2UiOiJ3d3cifQ%3D%3D&ccb=17-1&vs=e8d6a7a1aeb2794d&_nc_vs=HBksFQIYRWZiX2VwaGVtZXJhbC8zQzk5QUQyNzk0NzU0MzIwOENDOTVGNEIxQjc2MjM3M19tdF8xX3ZpZGVvX2Rhc2hpbml0Lm1wNBUAAsgBEgAVAhhAZmJfcGVybWFuZW50L0E5NEEzMzUyRTg2OTQ4MDU4MDQ4NjdFNUFGNkMxRkREX2F1ZGlvX2Rhc2hpbml0Lm1wNBUCAsgBEgAoABgAGwOIB3VzZV9vaWwBMRJwcm9ncmVzc2l2ZV9yZWNpcGUBMRJjb3B5X3NhbXBsZV9ncm91cHMBMRUAACaC6tuZzrzZBRUCKAJDMywXQCAl41P3ztkYGWRhc2hfaDI2NC1iYXNpYy1nZW4yXzcyMHARAHUAZd6oAQA&_nc_gid=V-3ifOxO_xTW738bH3g1og&_nc_map=urlgen_bucketless&_nc_zt=28&_nc_enc=U-npvUjo1NnqqJ3WN7OumU5XxN_dP4cbs-_ddbDI9iaosxfR6PdVWFn3u309aYnoVTjwXs_ok9aVj8ovK6TPVo29kvOx8zbq5tBym59e2c3Y_tkJ5QgAgc-T2m4&oh=00_AQUaUF7ZXW30kHlP1VvCtbxErvMXWNAUIYxPa5fKQBTybQ&oe=6B30C4F8",
        "https://video-ams2-1.xx.fbcdn.net/o1/v/t2/f2/m366/AQNJ-i94R3N5eKSKfQaSu2rMhHj0gf2V-Bj27VfkK0VPhGHDbkf4Ng7I5GcX5OoPWPO0rj0oS5P372YwaCF5VcoZ0wlQE8KcwQV_L2a73DOgyA.mp4?_nc_cat=109&_nc_sid=b66105&_nc_ht=video-ams2-1.xx.fbcdn.net&_nc_ohc=mirpxARFOGkQ7kNvwGkpvO3&efg=eyJ2ZW5jb2RlX3RhZyI6Inhwdl9wcm9ncmVzc2l2ZS5WSV9VU0VDQVNFX1BST0RVQ1RfVFlQRS4uQzMuNzIwLmRhc2hfaDI2NC1iYXNpYy1nZW4yXzcyMHAiLCJ4cHZfYXNzZXRfaWQiOjIxNTY0NzEzMjgyNzcwOTEsImFzc2V0X2FnZV9kYXlzIjozOSwidmlfdXNlY2FzZV9pZCI6MTA3OTksImR1cmF0aW9uX3MiOjgsInVybGdlbl9zb3VyY2UiOiJ3d3cifQ%3D%3D&ccb=17-1&vs=df3dc6af24022dc1&_nc_vs=HBksFQIYRWZiX2VwaGVtZXJhbC81REJCQjVEMzY3MTQ0MERFQjdGMTdGODQyQTQzREMxOF9tdF8xX3ZpZGVvX2Rhc2hpbml0Lm1wNBUAAsgBEgAVAhhAZmJfcGVybWFuZW50LzcxODc2QTI5MTRCNjQ3RTU4Q0Q5NjZBOUYzQ0Q2MDMzX2F1ZGlvX2Rhc2hpbml0Lm1wNBUCAsgBEgAoABgAGwOIB3VzZV9vaWwBMRJwcm9ncmVzc2l2ZV9yZWNpcGUBMRJjb3B5X3NhbXBsZV9ncm91cHMBMRUAACbGiey3k9PUBxUCKAJDMywXQCAl41P3ztkYGWRhc2hfaDI2NC1iYXNpYy1nZW4yXzcyMHARAHUAZd6oAQA&_nc_gid=V-3ifOxO_xTW738bH3g1og&_nc_map=urlgen_bucketless&_nc_zt=28&_nc_enc=UzdfB_me62U3ea6nZELzX-e_VPN0Q7sXTgmhdqpZWCZvaR7lnllX8Ifbg9ZDC2sUOHFLbP9dHMJ8BNLokJ1cYtTP6iciPILxQiGIXLyha0Sapu4k-oZjGOVmmb4&oh=00_AQVeDMB7Fp51CdQJTHkLxhRrG_UCAb4LZPNWDqNUFM_KWA&oe=6B30CC7F",
        "https://video-ams2-1.xx.fbcdn.net/o1/v/t2/f2/m366/AQOCfj0jUlLuLCBnZjT0SQBnMxV13SzXNY1tHoxrsah74N-lW7sGIlqnyuYgncms1kEMdVlQH35mOqRvxvu2a8MIxnicuB8zsEgmNBAImAVmAg.mp4?_nc_cat=111&_nc_sid=b66105&_nc_ht=video-ams2-1.xx.fbcdn.net&_nc_ohc=z9LM0uEr778Q7kNvwHqYSgP&efg=eyJ2ZW5jb2RlX3RhZyI6Inhwdl9wcm9ncmVzc2l2ZS5WSV9VU0VDQVNFX1BST0RVQ1RfVFlQRS4uQzMuNzIwLmRhc2hfaDI2NC1iYXNpYy1nZW4yXzcyMHAiLCJ4cHZfYXNzZXRfaWQiOjExMTg3MjgyNDc1MzM2NTUsImFzc2V0X2FnZV9kYXlzIjozOSwidmlfdXNlY2FzZV9pZCI6MTA3OTksImR1cmF0aW9uX3MiOjgsInVybGdlbl9zb3VyY2UiOiJ3d3cifQ%3D%3D&ccb=17-1&vs=fe6541df07e3823f&_nc_vs=HBksFQIYRWZiX2VwaGVtZXJhbC8zQTJDMDNBNUFGRUU0MkZFOTM4Q0VDRkJFMDYxNkI3NF9tdF8xX3ZpZGVvX2Rhc2hpbml0Lm1wNBUAAsgBEgAVAhhAZmJfcGVybWFuZW50LzYzMUE4MEU1MjQ2MjRCMTc5NDgyNjM2RUE3MEJENTA1X2F1ZGlvX2Rhc2hpbml0Lm1wNBUCAsgBEgAoABgAGwOIB3VzZV9vaWwBMRJwcm9ncmVzc2l2ZV9yZWNpcGUBMRJjb3B5X3NhbXBsZV9ncm91cHMBMRUAACaugdv8xt78AxUCKAJDMywXQCAl41P3ztkYGWRhc2hfaDI2NC1iYXNpYy1nZW4yXzcyMHARAHUAZd6oAQA&_nc_gid=V-3ifOxO_xTW738bH3g1og&_nc_map=urlgen_bucketless&_nc_zt=28&_nc_enc=U7I5AoGChLw4RdjYM41qVQnJjulkqWNZ3oSYYmJ431_gSgIoI2hbKZvcrv-VczbZV__NLeSqWbHMWR1Ec-Tc054RSDVqdFpCG2aFL3E4kuNplH8k3kxnoSh7uJg&oh=00_AQV91iuHSxUoFTyUWMyo3Ncb9MRjmJlLL3bHFsChIsS6SQ&oe=6B30F185"
      ],
      "resized_image_urls": [],
      "video_preview_image_urls": [
        "https://scontent-ams4-1.xx.fbcdn.net/v/t39.35426-6/906861460_1123036940331251_8682813518809458962_n.jpg?_nc_cat=104&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=c53f8f&_nc_ohc=uNAhsxrqj-AQ7kNvwE0Re5c&_nc_oc=Adp5t3SpOe7Z3YIwM3EU7UsELT_3doTWpwO8xc2g0wO2xXwiFJjao32kQuUw2VBxzYE&_nc_zt=14&_nc_ht=scontent-ams4-1.xx&_nc_gid=V-3ifOxO_xTW738bH3g1og&_nc_ss=79389&oh=00_AQWJ3NLZj4OM61NeAld7WNa3eDJP1Y-4saZaiw-x35zd9g&oe=6B30C6A4",
        "https://scontent-ams4-1.xx.fbcdn.net/v/t39.35426-6/905825495_1144055574737960_9041136891804935918_n.jpg?_nc_cat=102&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=c53f8f&_nc_ohc=TOuAA88ejhYQ7kNvwEhzlT2&_nc_oc=AdpBlLU10Bd6l0h7H2fSO3l4IpxZHNF4XfLARmhlmwBhAmnhwll8rhXWxBzNnbu96IQ&_nc_zt=14&_nc_ht=scontent-ams4-1.xx&_nc_gid=V-3ifOxO_xTW738bH3g1og&_nc_ss=79389&oh=00_AQWnZStnxdaxkjIq8ASHaobQBGVKs90aADFFpVpZ7odMpQ&oe=6B30E327",
        "https://scontent-ams2-1.xx.fbcdn.net/v/t39.35426-6/908482661_1197756389246085_787446316084854203_n.jpg?_nc_cat=104&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=c53f8f&_nc_ohc=dDNpUrYeSdkQ7kNvwGvV1Ql&_nc_oc=AdrfclC2HTl9zeR8mwRG4Bly6OZDtuDF5uueEjr6LXGDA7R7X0icTMwI9-p5KvoTis8&_nc_zt=14&_nc_ht=scontent-ams2-1.xx&_nc_gid=V-3ifOxO_xTW738bH3g1og&_nc_ss=79389&oh=00_AQXKZn2g_M4IAN3LTecxW11llAEBWEQSk2sVSMUZg_3saA&oe=6B30F112"
      ],
      "media_expires_at": "2026-12-27 07:37:24",
      "cards_count": 5,
      "creator_page": null,
      "fev_info": null
    }
  ],
  "total": 50001,
  "total_is_exact": false,
  "has_next_page": true,
  "first_page_total_count": 50001,
  "query": "running shoes",
  "sort_by": "relevance",
  "pages": 1,
  "count": 30
}
```
