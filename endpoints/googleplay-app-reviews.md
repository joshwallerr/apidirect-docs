# Google Play App Reviews

Get a Google Play app's user reviews by app ID, sorted by newest, most relevant or highest rated. Filter by star rating, positive or critical, and device. Returns each review's rating, text, author, date, helpful votes, app version and developer reply.

## Endpoint

```
GET /v1/googleplay/app/reviews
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
| `app_id` | Yes | App ID, the package name (e.g. com.whatsapp) |
| `sort_by` | No | Order of the reviews: newest (default), most_relevant, highest_rated |
| `rating` | No | Star rating to filter by, 1 to 5, 1-5 |
| `review_type` | No | Positive (4 and 5 star) or critical (1 to 3 star) reviews only: positive, critical |
| `device` | No | Type of device the reviews were written on: phone, tablet, watch, chromebook, tv, car |
| `country` | No | Two-letter store country code (e.g. us, gb, de) (default: us) |
| `language` | No | Language code (e.g. en, de, ja) (default: en) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 100 results |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `reviews` | array | Array of reviews |
| `reviews[].review_id` | string | Review ID |
| `reviews[].review_link` | string | Review URL |
| `reviews[].rating` | integer | Star rating, 1 to 5 |
| `reviews[].title` | string | Review title |
| `reviews[].review_text` | string | Review text |
| `reviews[].author_name` | string | Reviewer's display name |
| `reviews[].author_id` | string | Reviewer's ID |
| `reviews[].author_avatar` | string | Reviewer's photo URL |
| `reviews[].review_datetime_utc` | string | Date and time posted (UTC) |
| `reviews[].like_count` | integer | Number of people who found the review helpful |
| `reviews[].app_version` | string | App version the review was written on |
| `reviews[].criteria` | array | Ratings the reviewer gave for specific aspects of the app |
| `reviews[].criteria[].criterion` | string | Aspect ID (e.g. `vaf_app_quality_performance`) |
| `reviews[].criteria[].rating` | integer | Rating given for the aspect |
| `reviews[].owner_response` | object | The developer's reply |
| `reviews[].owner_response.name` | string | Name the developer replied as |
| `reviews[].owner_response.text` | string | Reply text |
| `reviews[].owner_response.replied_at` | string | Date and time of the reply (UTC) |
| `reviews[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `app_id` | string | App ID (package name) |
| `rating` | integer | Echo of the star rating filter |
| `pages` | integer | Number of pages returned |
| `sort_by` | string | Sort order applied |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googleplay/app/reviews?app_id=com.whatsapp" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googleplay/app/reviews",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"app_id": "com.whatsapp"}
)
print(response.json())
```

## Example Response

```json
{
  "reviews": [
    {
      "review_id": "43122de9-832d-4138-8b89-41b1eade94ec",
      "review_link": "https://play.google.com/store/apps/details?id=com.whatsapp&reviewId=43122de9-832d-4138-8b89-41b1eade94ec",
      "rating": 5,
      "title": null,
      "review_text": "this app help alot",
      "author_name": "Chukwuwa Chinasa",
      "author_id": "107045080313765737598",
      "author_avatar": "https://play-lh.googleusercontent.com/a/ACg8ocLtROxpDGjs57XgDKD3-xNxjM3eUbgnLtD8Hw3-6SmtFcn5UQ=mo",
      "review_datetime_utc": "2026-12-21T22:44:34Z",
      "like_count": 0,
      "app_version": "2.26.49.97",
      "criteria": [
        {
          "criterion": "vaf_app_quality_battery_efficiency",
          "rating": 1
        },
        {
          "criterion": "vaf_phase1_file_sharing",
          "rating": 1
        }
      ],
      "owner_response": null
    },
    {
      "review_id": "a5c563a8-0b62-457d-88a2-1434ba055aa3",
      "review_link": "https://play.google.com/store/apps/details?id=com.whatsapp&reviewId=a5c563a8-0b62-457d-88a2-1434ba055aa3",
      "rating": 5,
      "title": null,
      "review_text": "Nice format 👌",
      "author_name": "Efemena Ubini",
      "author_id": "117330696363625443754",
      "author_avatar": "https://play-lh.googleusercontent.com/a-/ALV-UjVhJ4OZHH9BJvcsr4TeOGas-eZUG2Xid-ziPKvT7i9xOB06EnJq",
      "review_datetime_utc": "2026-12-21T22:35:59Z",
      "like_count": 0,
      "app_version": "2.26.48.78",
      "criteria": [
        {
          "criterion": "vaf_phase1_file_sharing",
          "rating": 1
        },
        {
          "criterion": "vaf_app_quality_battery_heat",
          "rating": 3
        }
      ],
      "owner_response": null
    }
  ],
  "app_id": "com.whatsapp",
  "rating": null,
  "pages": 1,
  "sort_by": "newest",
  "count": 100
}
```
