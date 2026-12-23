# App Store App Reviews

Get an App Store app's reviews, newest first, by app ID and storefront country. Returns each review's rating, title, text, date, author, app version, helpfulness votes and developer reply, plus the app's details.

## Endpoint

```
GET /v1/appstore/app/reviews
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
| `app_id` | Yes | App Store app ID, the number after `id` in the app's URL (e.g. `324684580`) |
| `country` | No | App Store storefront country, as a 2-letter code (e.g. `gb`) (default: us) |
| `pages` | No | Number of pages to fetch, 1-10 (default: 1). Each page returns up to 50 results |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `app` | object | The app |
| `app.store` | string | Store (`apple`) |
| `app.app_id` | string | App Store app ID |
| `app.bundle_id` | string | Bundle ID (e.g. `com.spotify.client`) |
| `app.title` | string | App title |
| `app.developer` | string | Developer name |
| `app.developer_email` | string | Developer contact email |
| `app.developer_website` | string | Developer's website |
| `app.rating` | number | Average star rating, 1 to 5 |
| `app.rating_count` | integer | Number of star ratings |
| `app.histogram` | object | Number of star ratings at each star level |
| `app.histogram.5` | integer | Number of 5-star ratings |
| `app.histogram.4` | integer | Number of 4-star ratings |
| `app.histogram.3` | integer | Number of 3-star ratings |
| `app.histogram.2` | integer | Number of 2-star ratings |
| `app.histogram.1` | integer | Number of 1-star ratings |
| `app.histogram.total` | integer | Total star ratings in the histogram |
| `app.current_version_score` | number | Average star rating for the current version |
| `app.current_version_rating_count` | integer | Number of star ratings for the current version |
| `app.price` | number | Price in `currency` |
| `app.currency` | string | Currency code (e.g. `USD`) |
| `app.is_free` | boolean | Whether the app is free |
| `app.content_rating` | string | Age rating (e.g. `12+`) |
| `app.description` | string | App description |
| `app.release_notes` | string | Release notes for the current version |
| `app.released` | string | Date and time first released (UTC) |
| `app.updated` | string | Date and time of the latest update (UTC) |
| `app.version` | string | Current version |
| `app.size_bytes` | integer | App size in bytes |
| `app.min_os` | string | Minimum OS version required |
| `app.languages` | array | Supported languages, as 2-letter codes (e.g. `EN`) |
| `app.screenshots` | array | Screenshot URLs |
| `app.icon_url` | string | App icon URL |
| `app.url` | string | App Store URL of the app |
| `app.categories` | array | Category names (e.g. `Music`) |
| `app.developer_store_url` | string | URL of the developer's App Store page |
| `reviews` | array | Array of reviews, newest first |
| `reviews[].store` | string | Store (`apple`) |
| `reviews[].review_id` | string | Review ID |
| `reviews[].app_id` | string | App Store app ID |
| `reviews[].app_name` | string | Title of the app reviewed |
| `reviews[].country` | string | Storefront country code (e.g. `us`) |
| `reviews[].rating` | integer | Star rating, 1 to 5 |
| `reviews[].score_text` | string | Star rating as text (e.g. `4`) |
| `reviews[].title` | string | Review title |
| `reviews[].review_text` | string | Review text |
| `reviews[].review_datetime_utc` | string | Date and time posted (UTC) |
| `reviews[].app_version` | string | App version the review was written for |
| `reviews[].vote_sum` | integer | Sum of helpfulness votes |
| `reviews[].vote_count` | integer | Number of helpfulness votes |
| `reviews[].author_name` | string | Reviewer's display name |
| `reviews[].author_link` | string | Reviewer's profile URL |
| `reviews[].owner_response` | object | The developer's reply |
| `reviews[].owner_response.text` | string | Reply text |
| `reviews[].owner_response.datetime_utc` | string | Date and time of the reply (UTC) |
| `reviews[].review_link` | string | URL of the app's reviews page |
| `reviews[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `countries` | array | Storefront country codes of the reviews |
| `store` | string | Store (`apple`) |
| `app_id` | string | App Store app ID |
| `query` | string | Echo of the app ID |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/appstore/app/reviews?app_id=310633997&pages=1" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/appstore/app/reviews",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"app_id": "310633997", "pages": "1"}
)
print(response.json())
```

## Example Response

```json
{
  "app": {
    "store": "apple",
    "app_id": "310633997",
    "bundle_id": "net.whatsapp.WhatsApp",
    "title": "WhatsApp",
    "developer": "WhatsApp Inc.",
    "developer_email": null,
    "developer_website": "http://www.whatsapp.com/",
    "rating": 4.68175,
    "rating_count": 19181827,
    "histogram": {
      "5": 16191033,
      "4": 1483662,
      "3": 580827,
      "2": 262551,
      "1": 668318,
      "total": 19186391
    },
    "current_version_score": 4.68175,
    "current_version_rating_count": 19181827,
    "price": 0.0,
    "currency": "USD",
    "is_free": true,
    "content_rating": "12+",
    "description": "Bring your group together on WhatsApp.\nWhatsApp from Meta is a free messaging and calling app for the people and groups in your life. Bring your best friends, parent group, study group, or neighborhood together to chat, make plans, and share moments.\n\nGet everyone into the conversation\nInvite people with a link or QR code. Names and profile photos help you know who's who, and shared message history helps new members catch up.\n\nMake plans together\nCreate events and track RSVPs. Use polls to choos…",
    "release_notes": "We update the app regularly to fix bugs, optimize performance and improve the experience. Thanks for using WhatsApp!",
    "released": "2009-05-04 02:43:49",
    "updated": "2026-12-17 17:50:41",
    "version": "26.49.75",
    "size_bytes": 464516096,
    "min_os": "15.5",
    "languages": [
      "AR",
      "BN",
      "CA"
    ],
    "screenshots": [
      "https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/59/68/07/59680746-33d1-542e-5c43-1845813e74e2/6.9__Display_1-en_US.png/320x480bb.jpg",
      "https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/19/02/fb/1902fbb6-44b3-937d-f4f2-279af6a7f68c/6.9__Display_2-en_US.png/320x480bb.jpg",
      "https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/a5/70/66/a57066d2-6b29-1805-524f-1d2133ab2398/6.9__Display_3-en_US.png/320x480bb.jpg"
    ],
    "icon_url": "https://is1-ssl.mzstatic.com/image/thumb/Purple221/v4/23/2f/43/232f435a-134a-6d3c-19c4-89b50bf25852/AppIcon-0-0-1x_U007epad-0-0-0-1-0-0-sRGB-0-85-220.png/512x512bb.jpg",
    "url": "https://apps.apple.com/us/app/whatsapp/id310633997?uo=4",
    "categories": [
      "Social Networking",
      "Utilities"
    ],
    "developer_store_url": null
  },
  "reviews": [
    {
      "store": "apple",
      "review_id": "14941418152",
      "app_id": "310633997",
      "app_name": "WhatsApp",
      "country": "us",
      "rating": 4,
      "score_text": "4",
      "title": "Typing are is see through",
      "review_text": "Why is the typing area see-through? If you have a background it makes it difficult to read the message you are typing, especially if your vision is not 20/20. How can I make it plain solid white?",
      "review_datetime_utc": "2026-12-21T16:17:26Z",
      "app_version": "26.49.75",
      "vote_sum": 0,
      "vote_count": 0,
      "author_name": "veeluccia",
      "author_link": "https://itunes.apple.com/us/reviews/id553775369",
      "owner_response": null,
      "review_link": "https://itunes.apple.com/us/review?id=310633997&type=Purple%20Software"
    },
    {
      "store": "apple",
      "review_id": "14941316123",
      "app_id": "310633997",
      "app_name": "WhatsApp",
      "country": "us",
      "rating": 5,
      "score_text": "5",
      "title": "Amazing app!",
      "review_text": "Changed our lives… for good.",
      "review_datetime_utc": "2026-12-21T15:49:18Z",
      "app_version": "26.49.75",
      "vote_sum": 0,
      "vote_count": 0,
      "author_name": "mgarras",
      "author_link": "https://itunes.apple.com/us/reviews/id10927387",
      "owner_response": null,
      "review_link": "https://itunes.apple.com/us/review?id=310633997&type=Purple%20Software"
    }
  ],
  "countries": [
    "us"
  ],
  "store": "apple",
  "app_id": "310633997",
  "query": "310633997",
  "pages": 1,
  "count": 50
}
```
