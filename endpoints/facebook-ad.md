# Facebook Ad Details

Get one ad from the Meta Ad Library by its Ad Library URL or ID. Returns the creative, dates, platforms and categories, plus the advertiser's page details, likes, verification and Instagram account.

## Endpoint

```
GET /v1/facebook/ad
```

**Price:** $0.007 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.007 |
| 10,001 to 50,000 | $0.0065 |
| 50,001 to 250,000 | $0.0055 |
| 250,001 to 1,000,000 | $0.0045 |
| Over 1,000,000 | $0.003 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `url` | Yes | Ad Library URL or ad ID (ad_archive_id) |
| `country` | No | Country for the ad's details, as a 2-letter code (e.g. US) or ALL (default: ALL) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `ad` | object | The ad |
| `ad.ad_archive_id` | string | Ad Library ID of the ad |
| `ad.collation_id` | string | ID of the group of ad versions that share the same creative and text |
| `ad.collation_count` | integer | Number of versions in the group |
| `ad.page_id` | string | Advertiser's page ID |
| `ad.snapshot` | object | The ad's creative |
| `ad.snapshot.branded_content` | object | Brand page on a branded content ad |
| `ad.snapshot.page_id` | string | ID of the page shown on the ad |
| `ad.snapshot.page_is_deleted` | boolean | Whether the page shown on the ad is deleted |
| `ad.snapshot.page_profile_url` | string | URL of the page shown on the ad |
| `ad.snapshot.root_reshared_post` | object | The post the ad reshares |
| `ad.snapshot.byline` | string | Paid-for-by text shown on the ad |
| `ad.snapshot.disclaimer_label` | string | Label of the byline (e.g. `PAID_FOR_BY`) |
| `ad.snapshot.page_name` | string | Name of the page shown on the ad |
| `ad.snapshot.page_profile_picture_url` | string | Profile picture URL of the page shown on the ad |
| `ad.snapshot.event` | object | The event the ad promotes |
| `ad.snapshot.caption` | string | Link caption, usually a domain |
| `ad.snapshot.cta_text` | string | Call-to-action button text |
| `ad.snapshot.cards` | array | Array of the ad's cards, one per carousel or product item |
| `ad.snapshot.cards[].body` | string | Card text |
| `ad.snapshot.cards[].cta_type` | string | Call-to-action type (e.g. `SHOP_NOW`, `LEARN_MORE`, `DOWNLOAD`) |
| `ad.snapshot.cards[].caption` | string | Link caption, usually a domain |
| `ad.snapshot.cards[].link_description` | string | Link description |
| `ad.snapshot.cards[].link_url` | string | Destination URL |
| `ad.snapshot.cards[].title` | string | Headline |
| `ad.snapshot.cards[].cta_text` | string | Call-to-action button text |
| `ad.snapshot.cards[].video_hd_url` | string | HD video URL |
| `ad.snapshot.cards[].video_preview_image_url` | string | Video preview image URL |
| `ad.snapshot.cards[].video_sd_url` | string | SD video URL |
| `ad.snapshot.cards[].watermarked_video_hd_url` | string | Watermarked HD video URL |
| `ad.snapshot.cards[].watermarked_video_sd_url` | string | Watermarked SD video URL |
| `ad.snapshot.cards[].image_crops` | array | Image crops |
| `ad.snapshot.cards[].original_image_url` | string | Full-size image URL |
| `ad.snapshot.cards[].resized_image_url` | string | Resized image URL |
| `ad.snapshot.cards[].watermarked_resized_image_url` | string | Watermarked resized image URL |
| `ad.snapshot.body` | object | Main text block |
| `ad.snapshot.body.text` | string | Ad text |
| `ad.snapshot.cta_type` | string | Call-to-action type (e.g. `SHOP_NOW`, `LEARN_MORE`, `DOWNLOAD`) |
| `ad.snapshot.display_format` | string | Ad format (e.g. `IMAGE`, `VIDEO`, `CAROUSEL`, `DPA`, `DCO`) |
| `ad.snapshot.link_description` | string | Link description |
| `ad.snapshot.link_url` | string | Destination URL |
| `ad.snapshot.images` | array | Array of images |
| `ad.snapshot.page_categories` | array | Categories of the page shown on the ad |
| `ad.snapshot.page_like_count` | integer | Number of likes on the page shown on the ad |
| `ad.snapshot.title` | string | Headline |
| `ad.snapshot.videos` | array | Array of videos |
| `ad.snapshot.is_reshared` | boolean | Whether the ad is a reshared post |
| `ad.snapshot.extra_links` | array | Additional links in the ad |
| `ad.snapshot.extra_texts` | array | Array of additional text blocks in the ad |
| `ad.snapshot.extra_images` | array | Additional images |
| `ad.snapshot.extra_videos` | array | Additional videos |
| `ad.snapshot.country_iso_code` | string | Country of the paid-for-by disclaimer (2-letter code) |
| `ad.snapshot.brazil_tax_id` | string | Advertiser's Brazilian tax ID |
| `ad.snapshot.additional_info` | object | Additional information shown with the ad |
| `ad.snapshot.ec_certificates` | array | EU certificates shown with the ad |
| `ad.is_active` | boolean | Whether the ad is running |
| `ad.report_count` | integer | Number of reports |
| `ad.menu_items` | array | Menu items shown on the ad |
| `ad.state_media_run_label` | string | State-controlled media label |
| `ad.page_is_deleted` | boolean | Whether the advertiser's page is deleted |
| `ad.page_name` | string | Advertiser's page name |
| `ad.impressions_with_index` | object | Impressions range and its index |
| `ad.impressions_with_index.impressions_text` | string | Impressions as displayed (e.g. `700K - 800K`) |
| `ad.categories` | array | Ad categories (e.g. `POLITICAL`, `CREDIT`, or `UNKNOWN` for none) |
| `ad.is_aaa_eligible` | boolean | Whether the ad has EU transparency details |
| `ad.contains_digital_created_media` | boolean | Whether the ad is labelled as digitally created or altered media |
| `ad.reach_estimate` | string | Estimated reach as displayed (e.g. `10K - 50K`) |
| `ad.currency` | string | Currency of the spend figures (e.g. `USD`) |
| `ad.spend` | string | Amount spent as displayed (a range) |
| `ad.end_date` | string | Date and time the ad last ran (UTC) |
| `ad.publisher_platform` | array | Platforms the ad appears on: `FACEBOOK`, `INSTAGRAM`, `MESSENGER`, `AUDIENCE_NETWORK`, `THREADS`, `WHATSAPP` |
| `ad.start_date` | string | Date and time the ad started running (UTC) |
| `ad.contains_sensitive_content` | boolean | Whether the ad is marked as containing sensitive content |
| `ad.total_active_time` | integer | Time the ad has been active, in seconds |
| `ad.regional_regulation_data` | object | Flags under regional ad regulations |
| `ad.regional_regulation_data.finserv` | object | Financial services rules |
| `ad.regional_regulation_data.finserv.is_deemed_finserv` | boolean | Whether the ad counts as a financial services ad |
| `ad.regional_regulation_data.finserv.is_limited_delivery` | boolean | Whether delivery is restricted under financial services rules |
| `ad.regional_regulation_data.tw_anti_scam` | object | Taiwan anti-scam rules |
| `ad.regional_regulation_data.tw_anti_scam.is_limited_delivery` | boolean | Whether delivery is restricted under Taiwan anti-scam rules |
| `ad.hide_data_status` | string | Hidden-data status of the ad (e.g. `NONE`) |
| `ad.fev_info` | object | Verified details of the entity that paid for the ad |
| `ad.ad_library_url` | string | Ad Library URL of the ad |
| `ad.start_date_iso` | string | Date and time the ad started running (ISO 8601, UTC) |
| `ad.end_date_iso` | string | Date and time the ad last ran (ISO 8601, UTC) |
| `ad.body_text` | string | Ad text |
| `ad.title` | string | Headline |
| `ad.link_url` | string | Destination URL |
| `ad.link_description` | string | Link description |
| `ad.caption` | string | Link caption, usually a domain |
| `ad.cta_text` | string | Call-to-action button text |
| `ad.cta_type` | string | Call-to-action type (e.g. `SHOP_NOW`, `LEARN_MORE`, `DOWNLOAD`) |
| `ad.display_format` | string | Ad format (e.g. `IMAGE`, `VIDEO`, `CAROUSEL`, `DPA`, `DCO`) |
| `ad.paid_for_by` | string | Name in the ad's paid-for-by disclaimer |
| `ad.page_profile_url` | string | Advertiser's page URL |
| `ad.page_like_count` | integer | Number of likes on the advertiser's page |
| `ad.page_categories` | array | Advertiser's page categories |
| `ad.is_branded_content` | boolean | Whether it is a branded content (paid partnership) ad |
| `ad.creator_page` | object | Creator page on a branded content ad |
| `ad.impressions_text` | string | Impressions as displayed (e.g. `700K - 800K`) |
| `ad.spend_min` | integer | Lower bound of the spend range |
| `ad.spend_max` | integer | Upper bound of the spend range |
| `ad.impressions_min` | integer | Lower bound of the impressions range |
| `ad.impressions_max` | integer | Upper bound of the impressions range |
| `ad.reach_min` | integer | Lower bound of the reach range |
| `ad.reach_max` | integer | Upper bound of the reach range |
| `ad.image_urls` | array | Full-size image URLs |
| `ad.video_urls` | array | Video URLs |
| `ad.resized_image_urls` | array | Resized image URLs |
| `ad.video_preview_image_urls` | array | Video preview image URLs |
| `ad.media_expires_at` | string | Date and time the media URLs expire (UTC) |
| `ad.cards_count` | integer | Number of cards |
| `details` | object | Advertiser and transparency details |
| `details.advertiser` | object | The advertiser |
| `details.advertiser.page` | object | The advertiser's page |
| `details.advertiser.page.about` | object | About section of the page |
| `details.advertiser.page.about.text` | string | About text of the page |
| `details.advertiser.page.is_delegate_page_with_linked_primary_profile` | boolean | Whether the page is a delegate page linked to a primary profile |
| `details.advertiser.page.id` | string | Advertiser's page ID |
| `details.advertiser.ad_library_page_info` | object | Advertiser's Ad Library profile |
| `details.advertiser.ad_library_page_info.page_spend` | object | Page spend information |
| `details.advertiser.ad_library_page_info.page_spend.current_week` | string | The page's ad spend in the current week |
| `details.advertiser.ad_library_page_info.page_spend.lifetime_by_disclaimer` | array | The page's lifetime ad spend, one entry per disclaimer |
| `details.advertiser.ad_library_page_info.page_spend.weekly_by_disclaimer` | array | The page's weekly ad spend, one entry per disclaimer |
| `details.advertiser.ad_library_page_info.page_spend.is_political_page` | boolean | Whether the page is marked as a political advertiser |
| `details.advertiser.ad_library_page_info.page_info` | object | Advertiser's page details |
| `details.advertiser.ad_library_page_info.page_info.entity_type` | string | Account type (e.g. `PERSON_PROFILE`) |
| `details.advertiser.ad_library_page_info.page_info.instagram_followers` | integer | Number of Instagram followers |
| `details.advertiser.ad_library_page_info.page_info.instagram_username` | string | Instagram username |
| `details.advertiser.ad_library_page_info.page_info.instagram_verified` | boolean | Whether the Instagram account is verified |
| `details.advertiser.ad_library_page_info.page_info.likes` | integer | Number of page likes |
| `details.advertiser.ad_library_page_info.page_info.page_alias` | string | Page username |
| `details.advertiser.ad_library_page_info.page_info.page_category` | string | Page category |
| `details.advertiser.ad_library_page_info.page_info.page_cover_photo` | string | Cover photo URL |
| `details.advertiser.ad_library_page_info.page_info.page_id` | string | Advertiser's page ID |
| `details.advertiser.ad_library_page_info.page_info.page_is_deleted` | boolean | Whether the advertiser's page is deleted |
| `details.advertiser.ad_library_page_info.page_info.page_is_restricted` | boolean | Whether the page is restricted |
| `details.advertiser.ad_library_page_info.page_info.page_name` | string | Advertiser's page name |
| `details.advertiser.ad_library_page_info.page_info.page_profile_url` | string | Advertiser's page URL |
| `details.advertiser.ad_library_page_info.page_info.page_verification` | string | Verification badge (e.g. `BLUE_VERIFIED`, `NOT_VERIFIED`) |
| `details.advertiser.ad_library_page_info.page_info.profile_photo` | string | Profile photo URL |
| `details.advertiser.ad_library_page_info.page_info.is_profile_page` | boolean | Whether the advertiser is a profile rather than a page |
| `details.violation_types` | array | Policy violations recorded for the ad |
| `details.verified_voice_context` | object | Verified voice details |
| `details.transparency_by_location` | object | Transparency details by region |
| `details.transparency_by_location.br_transparency` | object | Brazil transparency details |
| `details.transparency_by_location.eu_transparency` | object | EU transparency details, such as reach by age, gender and country |
| `details.transparency_by_location.uk_transparency` | object | UK transparency details |
| `details.is_siep_advertiser_eligible_for_ai_disclosure` | boolean | Whether the advertiser is eligible for AI disclosure labels on social issue, electoral or political ads |
| `details.is_violating_eu_siep` | boolean | Whether the ad breaches EU rules on social issue, electoral or political ads |
| `creator_details` | object | Creator of a branded content ad |
| `details.insights` | object | Audience insights for political and issue ads: age and gender shares and reach by region |
| `details.aaa_info` | object | Details of ads about social issues, elections or politics |
| `country` | string | Country the details are for (2-letter code or `ALL`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/facebook/ad?url=3976964025794051" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/facebook/ad",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "3976964025794051"}
)
print(response.json())
```

## Example Response

```json
{
  "ad": {
    "ad_archive_id": "3976964025794051",
    "collation_id": null,
    "collation_count": null,
    "page_id": "103032366405927",
    "snapshot": {
      "branded_content": null,
      "page_id": "103032366405927",
      "page_is_deleted": false,
      "page_profile_url": "https://facebook.com/hoka",
      "root_reshared_post": null,
      "byline": null,
      "disclaimer_label": null,
      "page_name": "HOKA",
      "page_profile_picture_url": "https://scontent-iad3-1.xx.fbcdn.net/v/t39.35426-6/825336657_1802038180922585_3226938628028054472_n.jpg?stp=dst-jpg_s60x60_tt6&_nc_cat=104&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=c53f8f&_nc_ohc=8b4WTHcC66IQ7kNvwF2m2lw&_nc_oc=AdqCSYZ4zf6eHKdtO8OVAJSnR9WM90Vx_RCE3pQX2YkSXEIW7SZb0eFkUjjbAEr9oVY&_nc_zt=14&_nc_ht=scontent-iad3-1.xx&_nc_gid=V8R6-uxhbr4mHZumoP03nw&_nc_ss=79389&oh=00_AQUbeClOrSTYsBMrPCP7J0H_5a_DwF5RC7GjTckWySIG0Q&oe=6B30E7C6",
      "event": null,
      "caption": "HOKA.COM",
      "cta_text": "Shop now",
      "cards": [
        {
          "body": "You were so close to your new favorite pair of shoes.",
          "cta_type": "SHOP_NOW",
          "caption": "hoka.com",
          "link_description": "Join the HOKA® membership program for free shipping, 60 day free returns, and priority access to events. Sign up for free to enjoy all the exclusive perks.",
          "link_url": "https://www.hoka.com/en/us/mens-recovery-comfort-shoes/bondi-sr/192410928385.html",
          "title": "HOKA",
          "cta_text": "Shop Now",
          "video_hd_url": null,
          "video_preview_image_url": null,
          "video_sd_url": null,
          "watermarked_video_hd_url": null,
          "watermarked_video_sd_url": null,
          "image_crops": [],
          "original_image_url": "https://scontent-iad6-1.xx.fbcdn.net/v/t39.35426-6/825336432_1817739835900583_3011346027421833621_n.jpg?_nc_cat=103&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=c53f8f&_nc_ohc=CTFeif7BViAQ7kNvwEr4MzT&_nc_oc=AdoCmK5dfXzmwULrPR1KPinIehVeqxS8RLWCtsrCEjfN-z5hGztn4GFM6GDRiT2Jn-w&_nc_zt=14&_nc_ht=scontent-iad6-1.xx&_nc_gid=V8R6-uxhbr4mHZumoP03nw&_nc_ss=79389&oh=00_AQWNz4nU207RwALRAJ34QmnQJOtG7vbeEmV-RN-InWcvlQ&oe=6B30E20F",
          "resized_image_url": "https://scontent-iad6-1.xx.fbcdn.net/v/t39.35426-6/825336432_1817739835900583_3011346027421833621_n.jpg?stp=dst-jpg_s600x600_tt6&_nc_cat=103&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=c53f8f&_nc_ohc=CTFeif7BViAQ7kNvwEr4MzT&_nc_oc=AdoCmK5dfXzmwULrPR1KPinIehVeqxS8RLWCtsrCEjfN-z5hGztn4GFM6GDRiT2Jn-w&_nc_zt=14&_nc_ht=scontent-iad6-1.xx&_nc_gid=V8R6-uxhbr4mHZumoP03nw&_nc_ss=79389&oh=00_AQVOh3QmSaiYpP96BYJlQsC7R72umn6-Qs4G6mL9Oy6cNA&oe=6B30E20F",
          "watermarked_resized_image_url": ""
        }
      ],
      "body": {
        "text": "You were so close to your new favorite pair of shoes."
      },
      "cta_type": "SHOP_NOW",
      "display_format": "DPA",
      "link_description": null,
      "link_url": "https://www.hoka.com/en/us/membership/?utm_source=facebookinstagram&utm_medium=psm&utm_campaign=_ASC&utm_term=Retargeting",
      "images": [],
      "page_categories": [
        "Outdoor & Sporting Goods Company"
      ],
      "page_like_count": 1238660,
      "title": "HOKA",
      "videos": [],
      "is_reshared": false,
      "extra_links": [],
      "extra_texts": [],
      "extra_images": [],
      "extra_videos": [],
      "country_iso_code": null,
      "brazil_tax_id": null,
      "additional_info": null,
      "ec_certificates": []
    },
    "is_active": true,
    "report_count": null,
    "menu_items": [],
    "state_media_run_label": null,
    "page_is_deleted": false,
    "page_name": "HOKA",
    "impressions_with_index": null,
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
      "AUDIENCE_NETWORK"
    ],
    "start_date": "2026-09-25 07:00:00",
    "contains_sensitive_content": false,
    "total_active_time": null,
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
    "fev_info": null,
    "ad_library_url": "https://www.facebook.com/ads/library/?id=3976964025794051",
    "start_date_iso": "2026-09-25T07:00:00Z",
    "end_date_iso": "2026-12-22T08:00:00Z",
    "body_text": "You were so close to your new favorite pair of shoes.",
    "title": "HOKA",
    "link_url": "https://www.hoka.com/en/us/membership/?utm_source=facebookinstagram&utm_medium=psm&utm_campaign=_ASC&utm_term=Retargeting",
    "link_description": null,
    "caption": "HOKA.COM",
    "cta_text": "Shop now",
    "cta_type": "SHOP_NOW",
    "display_format": "DPA",
    "paid_for_by": null,
    "page_profile_url": "https://facebook.com/hoka",
    "page_like_count": 1238660,
    "page_categories": [
      "Outdoor & Sporting Goods Company"
    ],
    "is_branded_content": false,
    "creator_page": null,
    "impressions_text": null,
    "spend_min": null,
    "spend_max": null,
    "impressions_min": null,
    "impressions_max": null,
    "reach_min": null,
    "reach_max": null,
    "image_urls": [
      "https://scontent-iad6-1.xx.fbcdn.net/v/t39.35426-6/825336432_1817739835900583_3011346027421833621_n.jpg?_nc_cat=103&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=c53f8f&_nc_ohc=CTFeif7BViAQ7kNvwEr4MzT&_nc_oc=AdoCmK5dfXzmwULrPR1KPinIehVeqxS8RLWCtsrCEjfN-z5hGztn4GFM6GDRiT2Jn-w&_nc_zt=14&_nc_ht=scontent-iad6-1.xx&_nc_gid=V8R6-uxhbr4mHZumoP03nw&_nc_ss=79389&oh=00_AQWNz4nU207RwALRAJ34QmnQJOtG7vbeEmV-RN-InWcvlQ&oe=6B30E20F",
      "https://scontent-iad3-2.xx.fbcdn.net/v/t39.35426-6/825336518_1123750613414981_3478615646487678813_n.jpg?_nc_cat=105&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=c53f8f&_nc_ohc=5Ch62WukVl0Q7kNvwHTbaQL&_nc_oc=AdrvJAXAIck-44DW1aMBuPsVYdz__60_am2Hx38XA2QSDgPGqqW4nHzXGADNgHbvJX8&_nc_zt=14&_nc_ht=scontent-iad3-2.xx&_nc_gid=V8R6-uxhbr4mHZumoP03nw&_nc_ss=79389&oh=00_AQWpferlHDFE7GFDktLO02tbj13li6vx5AzVK0npaqp3RA&oe=6B30ECD2",
      "https://scontent-iad3-1.xx.fbcdn.net/v/t39.35426-6/825336393_1071629659119298_3830432761710413317_n.jpg?_nc_cat=106&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=c53f8f&_nc_ohc=AkfEyYEKh8wQ7kNvwHYQPy5&_nc_oc=Adp6ltUF9S6a3CPTu7tHUqTpGyQYWwAXLko1pFqzg0UKrn5kNWnHyGhpq-sFbFC5s80&_nc_zt=14&_nc_ht=scontent-iad3-1.xx&_nc_gid=V8R6-uxhbr4mHZumoP03nw&_nc_ss=79389&oh=00_AQXBtM2n8PLMoWKwo80r8Kg6rw9urU8yQXE9sEry-mpe2A&oe=6B30C04F"
    ],
    "video_urls": [],
    "resized_image_urls": [
      "https://scontent-iad6-1.xx.fbcdn.net/v/t39.35426-6/825336432_1817739835900583_3011346027421833621_n.jpg?stp=dst-jpg_s600x600_tt6&_nc_cat=103&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=c53f8f&_nc_ohc=CTFeif7BViAQ7kNvwEr4MzT&_nc_oc=AdoCmK5dfXzmwULrPR1KPinIehVeqxS8RLWCtsrCEjfN-z5hGztn4GFM6GDRiT2Jn-w&_nc_zt=14&_nc_ht=scontent-iad6-1.xx&_nc_gid=V8R6-uxhbr4mHZumoP03nw&_nc_ss=79389&oh=00_AQVOh3QmSaiYpP96BYJlQsC7R72umn6-Qs4G6mL9Oy6cNA&oe=6B30E20F",
      "https://scontent-iad3-2.xx.fbcdn.net/v/t39.35426-6/825336518_1123750613414981_3478615646487678813_n.jpg?stp=dst-jpg_s600x600_tt6&_nc_cat=105&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=c53f8f&_nc_ohc=5Ch62WukVl0Q7kNvwHTbaQL&_nc_oc=AdrvJAXAIck-44DW1aMBuPsVYdz__60_am2Hx38XA2QSDgPGqqW4nHzXGADNgHbvJX8&_nc_zt=14&_nc_ht=scontent-iad3-2.xx&_nc_gid=V8R6-uxhbr4mHZumoP03nw&_nc_ss=79389&oh=00_AQV9gmFH-Cc0QlYo4ofAi00vCphGRxt92gN6_elFplTisg&oe=6B30ECD2",
      "https://scontent-iad3-1.xx.fbcdn.net/v/t39.35426-6/825336393_1071629659119298_3830432761710413317_n.jpg?stp=dst-jpg_s600x600_tt6&_nc_cat=106&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=c53f8f&_nc_ohc=AkfEyYEKh8wQ7kNvwHYQPy5&_nc_oc=Adp6ltUF9S6a3CPTu7tHUqTpGyQYWwAXLko1pFqzg0UKrn5kNWnHyGhpq-sFbFC5s80&_nc_zt=14&_nc_ht=scontent-iad3-1.xx&_nc_gid=V8R6-uxhbr4mHZumoP03nw&_nc_ss=79389&oh=00_AQWVmsTnS6A37tJZeoPXyiTFnFvpSTnJqENoFG6Ltnwj9A&oe=6B30C04F"
    ],
    "video_preview_image_urls": [],
    "media_expires_at": "2026-12-27 07:36:15",
    "cards_count": 6
  },
  "details": {
    "advertiser": {
      "page": {
        "about": {
          "text": "Empowering everyone to feel like they can fly.\nA bold approach to performance footwear and apparel. \n#FlyHumanFly"
        },
        "is_delegate_page_with_linked_primary_profile": false,
        "id": "103032366405927"
      },
      "ad_library_page_info": {
        "page_spend": {
          "current_week": null,
          "lifetime_by_disclaimer": [],
          "weekly_by_disclaimer": [],
          "is_political_page": false
        },
        "page_info": {
          "entity_type": "PERSON_PROFILE",
          "instagram_followers": 1548754,
          "instagram_username": "hoka",
          "instagram_verified": true,
          "likes": 1238660,
          "page_alias": "hoka",
          "page_category": "Outdoor & Sporting Goods Company",
          "page_cover_photo": "https://scontent-iad3-2.xx.fbcdn.net/v/t39.30808-6/516773802_1185707720264441_3712677476142375780_n.jpg?_nc_cat=101&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=957871&_nc_ohc=oX-sDmJZXN0Q7kNvwGPEeF5&_nc_oc=Ado6fNcD1mYkW4q_LvO4bdkK2Nvo2OUYv7zWpV6-fpNIZXNyaUwTlvq0flLhUEYumm0&_nc_zt=23&_nc_ht=scontent-iad3-2.xx&_nc_gid=-iVyM4YSZg3RKeeSq-4veQ&_nc_ss=79389&oh=00_AQW8XAK7axhtmAiFmQ1dd0Ga0ID-fgkf5XbuR7w8qzkerg&oe=6B30E8DF",
          "page_id": "103032366405927",
          "page_is_deleted": false,
          "page_is_restricted": false,
          "page_name": "HOKA",
          "page_profile_url": "https://facebook.com/hoka",
          "page_verification": "BLUE_VERIFIED",
          "profile_photo": "https://scontent-iad6-1.xx.fbcdn.net/v/t39.30808-1/910026215_1633428485492360_7485518379007849423_n.avif?stp=dst-jpg_s148x148_tt6&_nc_cat=101&_nc_map=urlgen_bucketless&ccb=1-7&_nc_sid=418b77&_nc_ohc=R7INWYQfXCIQ7kNvwFM3DQQ&_nc_oc=Adqp6D9GkwIu5fXSo0bLZUTQhvv8ldH4-9nVubGjJk7s4OUKyNaC1brsVXK5t9G-KIU&_nc_zt=24&_nc_ht=scontent-iad6-1.xx&_nc_gid=-iVyM4YSZg3RKeeSq-4veQ&_nc_ss=79389&oh=00_AQVpSINE85kBg8fjzBm_yAIP2-UqeLZ4GKUz4wjoFD8dBg&oe=6B30CDAB",
          "is_profile_page": false
        }
      }
    },
    "violation_types": [],
    "verified_voice_context": null,
    "transparency_by_location": null,
    "is_siep_advertiser_eligible_for_ai_disclosure": true,
    "is_violating_eu_siep": false,
    "insights": null,
    "aaa_info": null
  },
  "creator_details": null,
  "country": "ALL"
}
```
