# LinkedIn Ad Details

Get one ad from the LinkedIn Ad Library by its URL. Returns the text, headline, format, images, videos, advertiser, paid-for-by name, dates, impressions range, impressions by country and targeting.

## Endpoint

```
GET /v1/linkedin/ad
```

**Price:** $0.0075 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.0075 |
| 10,001 to 50,000 | $0.0065 |
| 50,001 to 250,000 | $0.0055 |
| 250,001 to 1,000,000 | $0.0045 |
| Over 1,000,000 | $0.003 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `url` | Yes | LinkedIn Ad Library URL of the ad (e.g. `https://www.linkedin.com/ad-library/detail/1746171496`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `ad` | object | The ad |
| `ad.ad_id` | string | Ad Library ID of the ad |
| `ad.text` | string | Ad text |
| `ad.title` | string | Headline |
| `ad.poster_name` | string | Name of the member or page the ad is posted by |
| `ad.poster_title` | string | Line shown under the poster's name: a member's headline, or `Promoted` |
| `ad.promoted_by` | string | Promotion label shown on the ad (e.g. `Promoted`, `Promoted by HubSpot`) |
| `ad.paid_for_by` | string | Name in the ad's paid-for-by disclaimer |
| `ad.targeting` | object | Language and location targeting |
| `ad.targeting.language` | string | Languages targeted, as displayed (e.g. `Targeting includes English`) |
| `ad.targeting.location` | string | Locations targeted, as displayed (e.g. `Targeting includes Germany`) |
| `ad.targeting_table` | array | Array of targeting categories, with how the ad uses each |
| `ad.targeting_table[].parameter` | string | Targeting category: `Audience`, `Demographic`, `Company`, `Education`, `Job` or `Member Interests and Traits` |
| `ad.targeting_table[].is_targeted` | boolean | Whether the ad includes people by this category |
| `ad.targeting_table[].is_excluded` | boolean | Whether the ad excludes people by this category |
| `ad.image_url` | string | Image URL |
| `ad.video_url` | string | Video URL |
| `ad.organic_video_url` | string | Video URL of the sponsored post |
| `ad.url` | string | Ad Library URL of the ad |
| `ad.format` | string | Ad format (e.g. `Single Image Ad`, `Video Ad`, `Carousel Ad`, `Document Ad`, `Message Ad`) |
| `ad.creative_type` | string | Creative type code (e.g. `SPONSORED_STATUS_UPDATE`, `SPONSORED_VIDEO`) |
| `ad.advertiser` | string | Advertiser's name |
| `ad.advertiser_url` | string | URL of the advertiser's LinkedIn company page or profile |
| `ad.advertiser_logo` | string | URL of the advertiser's logo or profile picture |
| `ad.cta` | string | Call-to-action button text |
| `ad.duration_text` | string | Dates the ad ran, as displayed (e.g. `Ran from Dec 23, 2026 to Dec 25, 2026`) |
| `ad.start_date` | string | Date and time the ad started running (UTC) |
| `ad.end_date` | string | Date and time the ad last ran (UTC) |
| `ad.impressions_text` | string | Impressions as displayed (e.g. `50k-100k`) |
| `ad.impressions_by_country` | array | Share of the ad's impressions in each country |
| `ad.impressions_by_country[].country` | string | Country name |
| `ad.impressions_by_country[].share_text` | string | Share of impressions in the country, as displayed (e.g. `41%`, `less than 1%`) |
| `ad.image_sources` | array | Image URLs of the ad's creative |
| `ad.thumbnail_sources` | array | Video thumbnail URLs |
| `ad.video_sources` | array | Array of the video's files, one per bitrate |
| `ad.video_sources[].url` | string | Video file URL |
| `ad.video_sources[].type` | string | Video file type (e.g. `video/mp4`) |
| `ad.video_sources[].bitrate` | integer | Bitrate in bits per second |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/linkedin/ad?url=https%3A%2F%2Fwww.linkedin.com%2Fad-library%2Fdetail%2F1746171496" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/linkedin/ad",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.linkedin.com/ad-library/detail/1746171496"}
)
print(response.json())
```

## Example Response

```json
{
  "ad": {
    "ad_id": "1746171496",
    "text": "AI is changing what's possible in engineering, and today we're seeing that transformation first-hand.  TinMan Systems has brought AI-assisted discovery together with the extraordinary multichannel inspection capabilities of our Mobile Conveyor Inspection System (MCIS).\n\nWe're taking years of engineering innovation to an entirely new level, helping engineers uncover meaningful events and investigate them through synchronized video, thermal, vibration, and acoustic evidence.\n\nProud of our team in…",
    "title": null,
    "poster_name": "Karl Hirsch",
    "poster_title": "President and CEO @ TinMan Systems | Machine Vision, AI",
    "promoted_by": "Promoted",
    "paid_for_by": "KARL MARKETING, INC.",
    "targeting": {
      "language": "Targeting includes English",
      "location": "Targeting includes Germany, Netherlands and\n      \n        4 others\n      \n      United States, France, Canada, United Kingdom"
    },
    "targeting_table": [
      {
        "parameter": "Company",
        "is_targeted": true,
        "is_excluded": false
      },
      {
        "parameter": "Job",
        "is_targeted": true,
        "is_excluded": false
      }
    ],
    "image_url": "https://media.licdn.com/dms/image/v2/D5612AQHYklOQCKE_6A/article-cover_image-shrink_720_1280/B56aKkriTdJoAQ-/0/1798059206164?e=2147483647&v=beta&t=O_BCyoSvvb3m8w8DYP2i-U1M5n7pZhjVK3nayyxYYxg",
    "video_url": null,
    "organic_video_url": null,
    "url": "https://www.linkedin.com/ad-library/detail/1746171496",
    "format": "LinkedIn Article Ad",
    "creative_type": "SPONSORED_UPDATE_LINKEDIN_ARTICLE",
    "advertiser": "Karl Hirsch",
    "advertiser_url": "https://www.linkedin.com/in/karlhirsch",
    "advertiser_logo": "https://media.licdn.com/dms/image/v2/C4E03AQGcWTGuffR12g/profile-displayphoto-shrink_100_100/profile-displayphoto-shrink_100_100/0/1516241588370?e=1800489600&v=beta&t=CO6ICuodIiLKpyY93FyBj41nwN1qDliikkhhZYDHA9A",
    "cta": null,
    "duration_text": "Ran from Dec 23, 2026 to Dec 27, 2026",
    "start_date": "2026-12-23 00:00:00",
    "end_date": "2026-12-27 00:00:00",
    "impressions_text": "30k-50k",
    "impressions_by_country": [
      {
        "country": "France",
        "share_text": "47%"
      },
      {
        "country": "Canada",
        "share_text": "27%"
      }
    ],
    "image_sources": [
      "https://media.licdn.com/dms/image/v2/D5612AQHYklOQCKE_6A/article-cover_image-shrink_720_1280/B56aKkriTdJoAQ-/0/1798059206164?e=2147483647&v=beta&t=O_BCyoSvvb3m8w8DYP2i-U1M5n7pZhjVK3nayyxYYxg"
    ],
    "thumbnail_sources": [],
    "video_sources": []
  }
}
```
