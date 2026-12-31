# Airbnb Listing Reviews

Get guest reviews of an Airbnb listing by URL or listing ID. Returns each review's rating, text, translation, date, reviewer, length of stay and the host's reply. Sorts by newest, highest rated, lowest rated or relevance.

## Endpoint

```
GET /v1/airbnb/listing/reviews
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
| `url` | Yes | Airbnb listing URL or listing ID (e.g. `29587529`) |
| `language` | No | Language of the returned text, as a 2-letter code (e.g. `es`) (default: en) |
| `sort_by` | No | Sort order: newest (default), highest_rated, lowest_rated, relevance |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 50 results |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `reviews` | array | Array of reviews |
| `reviews[].review_text` | string | Review text in its original language, with line breaks as `<br/>` |
| `reviews[].review_id` | string | Review ID |
| `reviews[].review_language` | string | Language code of the original text (e.g. `en`) |
| `reviews[].review_datetime_utc` | string | Date and time posted (UTC) |
| `reviews[].author_name` | string | Reviewer's display name |
| `reviews[].author_id` | string | Numeric reviewer ID |
| `reviews[].author_avatar` | string | Reviewer's profile photo URL |
| `reviews[].author_link` | string | URL of the reviewer's profile page |
| `reviews[].trip_details` | string | Length of the stay as displayed (e.g. `Stayed a few nights`) |
| `reviews[].trip_details_type` | string | What `trip_details` describes (e.g. `LENGTH_OF_STAY`) |
| `reviews[].review_date` | string | When the review was posted, as displayed (e.g. `1 week ago`) |
| `reviews[].owner_response` | object | The host's reply |
| `reviews[].owner_response.date` | string | When the host replied, as displayed (e.g. `December 2018`) |
| `reviews[].owner_response.text` | string | Reply text |
| `reviews[].author_location` | string | Reviewer's location or time on Airbnb, as displayed (e.g. `10 months on Airbnb`) |
| `reviews[].rating` | number | Star rating, 1 to 5 |
| `reviews[].room_listing_id` | string | Listing ID of the room the guest stayed in |
| `reviews[].review_text_translated` | string | Review text translated into the requested language, with line breaks as `<br/>` |
| `reviews[].room_listing_title` | string | Name of the room the guest stayed in |
| `reviews[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/airbnb/listing/reviews?url=29587529" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/airbnb/listing/reviews",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "29587529"}
)
print(response.json())
```

## Example Response

```json
{
  "reviews": [
    {
      "review_text": "Super séjour dans cet appartement. <br/>Nous avons bien aimé l’ensemble du logement. <br/>Nous recommandons cet airbnb. <br/>Encore merci !",
      "review_id": "1832548805710531927",
      "review_language": "fr",
      "review_datetime_utc": "2026-12-03T10:27:21Z",
      "author_name": "Anne",
      "author_id": "246982104",
      "author_avatar": "https://a0.muscache.com/im/pictures/user/User/original/c071a5a7-feb9-4e86-9404-092cae7add1c.jpeg",
      "author_link": "https://www.airbnb.com/users/profile/1478971590466794316",
      "trip_details": "Stayed a few nights",
      "trip_details_type": "LENGTH_OF_STAY",
      "review_date": "3 weeks ago",
      "owner_response": null,
      "author_location": "8 years on Airbnb",
      "rating": 5,
      "room_listing_id": null,
      "review_text_translated": "Great stay in this apartment. <br/>We really liked the entire accommodation. <br/>We recommend this Airbnb. <br/>Thanks again!",
      "room_listing_title": null
    }
  ],
  "sort_by": "newest",
  "pages": 1,
  "count": 50
}
```
