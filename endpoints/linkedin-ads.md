# LinkedIn Ad Library Search

Search the LinkedIn Ad Library by keyword, advertiser name or company ID, filtered by country and date. Returns each ad's text, headline, format, images, videos, advertiser, dates, impressions range, impressions by country and targeting.

## Endpoint

```
GET /v1/linkedin/ads
```

**Price:** $0.0075 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.0075 |
| 10,001 to 50,000 | $0.0065 |
| 50,001 to 250,000 | $0.0055 |
| 250,001 to 1,000,000 | $0.0045 |
| Over 1,000,000 | $0.003 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | One required | Search keyword |
| `company` | One required | Advertiser name (e.g. `HubSpot`) |
| `company_id` | One required | LinkedIn company ID of the advertiser (e.g. `3205573`), from /v1/linkedin/companies |
| `country` | No | Countries where the ads were delivered, as comma-separated 2-letter codes (e.g. `DE,FR`) |
| `start_date` | No | Start of the delivery date range (YYYY-MM-DD), within the last year. Use with end_date |
| `end_date` | No | End of the delivery date range (YYYY-MM-DD), before today. Use with start_date |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 24 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `ads` | array | Array of matching ads |
| `ads[].ad_id` | string | Ad Library ID of the ad |
| `ads[].text` | string | Ad text |
| `ads[].title` | string | Headline |
| `ads[].poster_name` | string | Name of the member or page the ad is posted by |
| `ads[].poster_title` | string | Line shown under the poster's name: a member's headline, or `Promoted` |
| `ads[].promoted_by` | string | Promotion label shown on the ad (e.g. `Promoted`, `Promoted by HubSpot`) |
| `ads[].image_url` | string | Image URL |
| `ads[].paid_for_by` | string | Name in the ad's paid-for-by disclaimer |
| `ads[].video_url` | string | Video URL |
| `ads[].organic_video_url` | string | Video URL of the sponsored post |
| `ads[].images` | array | Preview image URLs of a document ad's pages |
| `ads[].url` | string | Ad Library URL of the ad |
| `ads[].format` | string | Ad format (e.g. `Single Image Ad`, `Video Ad`, `Carousel Ad`, `Document Ad`, `Message Ad`) |
| `ads[].creative_type` | string | Creative type code (e.g. `SPONSORED_STATUS_UPDATE`, `SPONSORED_VIDEO`) |
| `ads[].advertiser` | string | Advertiser's name |
| `ads[].advertiser_url` | string | URL of the advertiser's LinkedIn company page or profile |
| `ads[].advertiser_logo` | string | URL of the advertiser's logo or profile picture |
| `ads[].cta` | string | Call-to-action button text |
| `ads[].sponsored_message_sender` | string | Name of the sender of a message ad |
| `ads[].sponsored_message_sender_avatar` | string | Profile picture URL of the sender of a message ad |
| `ads[].destination_url` | string | Destination URL |
| `ads[].landing_page_url` | string | Landing page URL |
| `ads[].duration_text` | string | Dates the ad ran, as displayed (e.g. `Ran from Dec 23, 2026 to Dec 25, 2026`) |
| `ads[].start_date` | string | Date and time the ad started running (UTC) |
| `ads[].end_date` | string | Date and time the ad last ran (UTC) |
| `ads[].impressions_text` | string | Impressions as displayed (e.g. `50k-100k`) |
| `ads[].image_sources` | array | Image URLs of the ad's creative |
| `ads[].video_sources` | array | Array of the video's files, one per bitrate |
| `ads[].video_sources[].url` | string | Video file URL |
| `ads[].video_sources[].type` | string | Video file type (e.g. `video/mp4`) |
| `ads[].video_sources[].bitrate` | integer | Bitrate in bits per second |
| `ads[].thumbnail_sources` | array | Video thumbnail URLs |
| `ads[].targeting` | object | Language and location targeting |
| `ads[].targeting.language` | string | Languages targeted, as displayed (e.g. `Targeting includes English`) |
| `ads[].targeting.location` | string | Locations targeted, as displayed (e.g. `Targeting includes Germany`) |
| `ads[].targeting_table` | array | Array of targeting categories, with how the ad uses each |
| `ads[].targeting_table[].parameter` | string | Targeting category: `Audience`, `Demographic`, `Company`, `Education`, `Job` or `Member Interests and Traits` |
| `ads[].targeting_table[].is_targeted` | boolean | Whether the ad includes people by this category |
| `ads[].targeting_table[].is_excluded` | boolean | Whether the ad excludes people by this category |
| `ads[].impressions_by_country` | array | Share of the ad's impressions in each country |
| `ads[].impressions_by_country[].country` | string | Country name |
| `ads[].impressions_by_country[].share_text` | string | Share of impressions in the country, as displayed (e.g. `41%`, `less than 1%`) |
| `ads[].sponsored_message_buttons` | array | Buttons in a message ad |
| `ads[].sponsored_message_buttons[].text` | string | Button text |
| `ads[].sponsored_message_buttons[].type` | string | What the button does, as displayed (e.g. `This button opens an external landing page`) |
| `is_last_page` | boolean | Whether the last page of results was reached |
| `total` | integer | Total number of matching ads |
| `query` | string | Echo of the search query |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/linkedin/ads?query=crm" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/linkedin/ads",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "crm"}
)
print(response.json())
```

## Example Response

```json
{
  "ads": [
    {
      "ad_id": "1680364503",
      "text": "In October we said we'd share more about the organisations we work with. Here's what we've done, and are doing at the moment, with each of them across ice hockey, football, handball and golf. 🏒 ⚽ 🤾 🏌♂️ \n\n𝐃𝐞𝐯𝐞𝐥𝐨𝐩𝐦𝐞𝐧𝐭 𝐢𝐧 𝐩𝐫𝐨𝐠𝐫𝐞𝐬𝐬\n\nSvensk Elithandboll\nWe began with an analysis of the Swedish handball league's digital infrastructure, led procurements of an interaction platform and a collaboration platform, and rolled out the latter for the league and its clubs. We now lead two new procurements, a CR…",
      "title": null,
      "poster_name": "Stratigo Sports Business",
      "poster_title": "Promoted",
      "promoted_by": null,
      "image_url": null,
      "paid_for_by": "Sports Business Group Europe AB",
      "video_url": "https://dms.licdn.com/playlist/vid/v2/D4D05AQFUrOyGGyK5fg/mp4-640p-30fp-crf28/B4DaIzjdbpHYB0-/0/1796161266707?e=2147483647&v=beta&t=krVEHCXw49bfWghWyoOFGcv8RVqnmX6Xf-k5LfpAfNk",
      "organic_video_url": "https://dms.licdn.com/playlist/vid/v2/D4D05AQFUrOyGGyK5fg/mp4-640p-30fp-crf28/B4DaIzjdbpHYB0-/0/1796161266707?e=2147483647&v=beta&t=krVEHCXw49bfWghWyoOFGcv8RVqnmX6Xf-k5LfpAfNk",
      "images": [],
      "url": "https://www.linkedin.com/ad-library/detail/1680364503",
      "format": "Video Ad",
      "creative_type": "SPONSORED_VIDEO",
      "advertiser": "Stratigo Sports Business",
      "advertiser_url": "https://www.linkedin.com/company/108846030",
      "advertiser_logo": "https://media.licdn.com/dms/image/v2/D4D0BAQHwoOeqdeCzWA/company-logo_100_100/B4DZmCYm7XJQAQ-/0/1758829113452/stratigo_sports_business_logo?e=1800489600&v=beta&t=FgV3EKvMY4Zb392fUgkNktCaYyINpU916FMZr-MSBTI",
      "cta": null,
      "sponsored_message_sender": null,
      "sponsored_message_sender_avatar": null,
      "destination_url": null,
      "landing_page_url": null,
      "duration_text": "Ran from Dec 28, 2026 to Dec 30, 2026",
      "start_date": "2026-12-28 00:00:00",
      "end_date": "2026-12-30 00:00:00",
      "impressions_text": "30k-50k",
      "image_sources": [],
      "video_sources": [
        {
          "url": "https://dms.licdn.com/playlist/vid/v2/D4D05AQFUrOyGGyK5fg/mp4-640p-30fp-crf28/B4DaIzjdbpHYB0-/0/1796161266707?e=2147483647&v=beta&t=krVEHCXw49bfWghWyoOFGcv8RVqnmX6Xf-k5LfpAfNk",
          "type": "video/mp4",
          "bitrate": 326588
        },
        {
          "url": "https://dms.licdn.com/playlist/vid/v2/D4D05AQFUrOyGGyK5fg/mp4-720p-30fp-crf28/B4DaIzjdbpHYB4-/0/1796161266939?e=2147483647&v=beta&t=FuXzboKj3WLo-9DgMETSWdfAWwyGxyktuFbslxEZe40",
          "type": "video/mp4",
          "bitrate": 427985
        }
      ],
      "thumbnail_sources": [
        "https://media.licdn.com/dms/image/v2/D4D05AQFUrOyGGyK5fg/videocover-high/B4DaIzjdbpHYBI-/0/1798500471355?e=2147483647&v=beta&t=yzPDoonJEsSNXnoTP4v67uM9YAHl1YgaC7GseR-vQUQ"
      ],
      "targeting": {
        "language": "Targeting includes English",
        "location": "Targeting includes Europe"
      },
      "targeting_table": [
        {
          "parameter": "Demographic",
          "is_targeted": true,
          "is_excluded": false
        },
        {
          "parameter": "Job",
          "is_targeted": true,
          "is_excluded": true
        }
      ],
      "impressions_by_country": [],
      "sponsored_message_buttons": []
    }
  ],
  "is_last_page": false,
  "total": 193482,
  "query": "crm",
  "pages": 1,
  "count": 24
}
```
