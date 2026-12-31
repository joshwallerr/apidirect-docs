# Tripadvisor Location Reviews

Get traveler reviews of a Tripadvisor location by page URL or location ID. Returns each review's rating, title, text, date, month of visit, trip type, helpful votes, reviewer and owner response. Filter by language, rating, trip type and keyword, and sort by newest or most detailed.

## Endpoint

```
GET /v1/tripadvisor/location/reviews
```

**Price:** $0.012 per page
**Free tier:** 20 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.012 |
| 10,001 to 50,000 | $0.011 |
| 50,001 to 250,000 | $0.009 |
| 250,001 to 1,000,000 | $0.0075 |
| Over 1,000,000 | $0.005 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `url` | Yes | Tripadvisor page URL or location ID (e.g. `13402042`) |
| `language` | No | Language to return the reviews in, as a code (e.g. `fr`), or `all` for reviews in every language (default: en) |
| `rating` | No | Ratings to include, comma-separated: 1, 2, 3, 4, 5 |
| `trip_type` | No | Trip types to include, comma-separated: family, couples, solo, business, friends |
| `query` | No | Keyword to find in the reviews |
| `sort_by` | No | Sort order: newest (default), detailed |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 20 results |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `reviews` | array | Array of reviews |
| `reviews[].review_id` | string | Review ID |
| `reviews[].title` | string | Review title |
| `reviews[].review_text` | string | Review text |
| `reviews[].rating` | number | Rating the reviewer gave, 1 to 5 |
| `reviews[].review_date` | string | Date the review was published |
| `reviews[].review_datetime_utc` | string | Date and time the review was published (UTC) |
| `reviews[].review_language` | string | Language code of the returned review text (e.g. `en`) |
| `reviews[].original_language` | string | Language code the review was written in (e.g. `pt`) |
| `reviews[].travel_date` | string | Month of the visit, as `YYYY-MM` |
| `reviews[].trip_type` | string | Type of trip: `family`, `couples`, `solo`, `business` or `friends` |
| `reviews[].like_count` | integer | Number of helpful votes |
| `reviews[].photo_count` | integer | Number of photos attached to the review |
| `reviews[].review_link` | string | Review URL |
| `reviews[].author_id` | string | Reviewer's ID |
| `reviews[].author_name` | string | Reviewer's display name |
| `reviews[].author` | string | Reviewer's username |
| `reviews[].author_link` | string | Reviewer's profile URL |
| `reviews[].author_avatar` | string | Reviewer's profile picture URL |
| `reviews[].author_location` | string | Location shown on the reviewer's profile |
| `reviews[].author_contributions` | integer | Number of contributions the reviewer has made on Tripadvisor |
| `reviews[].owner_response` | object | Response to the review from the location's owner or management |
| `reviews[].owner_response.text` | string | Response text |
| `reviews[].owner_response.date` | string | Date of the response |
| `reviews[].owner_response.author_name` | string | Name of the person who responded |
| `reviews[].location_id` | string | Tripadvisor ID of the reviewed location |
| `reviews[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `query` | string | Keyword the reviews were filtered by |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tripadvisor/location/reviews?url=13402042" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tripadvisor/location/reviews",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "13402042"}
)
print(response.json())
```

## Example Response

```json
{
  "reviews": [
    {
      "review_id": "1089653302",
      "title": "This is the best hotel in Lisbon",
      "review_text": "Everything is the best of this hotel. From the location to the reception. From the service to the food. From the people to the heart",
      "rating": 5,
      "review_date": "2026-12-22",
      "review_datetime_utc": "2026-12-22T13:50:03Z",
      "review_language": "en",
      "original_language": "en",
      "travel_date": "2026-12",
      "trip_type": "friends",
      "like_count": 0,
      "photo_count": 6,
      "review_link": "https://www.tripadvisor.com/ShowUserReviews-g189158-d13402042-r1089653302-Hotel_Da_Baixa-Lisbon_Lisbon_District_Central_Portugal.html",
      "author_id": "5DAFE190ABCB05523CC94D6864703A38",
      "author_name": "Susie H",
      "author": "sufang68",
      "author_link": "https://www.tripadvisor.com/Profile/sufang68",
      "author_avatar": "https://dynamic-media-cdn.tripadvisor.com/media/photo-o/1a/f6/f0/d5/default-avatar-2020-17.jpg?w=200&h=200&s=1",
      "author_location": "Morehead City, North Carolina",
      "author_contributions": 14,
      "owner_response": {
        "text": "Dear Susie, What a lovely review! Thank you so much for your beautiful words. They really touched my heart! It was such a joy having you with us, not only on our walking tour but throughout your stay. I truly loved our little chats and getting to know you. These are the moments that make what I do so special, and it's always lovely when guests leave feeling more like friends than visitors. And remember, you promised! I'm already looking forward to welcoming you back, this time with your family.…",
        "date": "2026-12-23",
        "author_name": "Pedro Caetano"
      },
      "location_id": "13402042"
    }
  ],
  "query": null,
  "sort_by": "newest",
  "pages": 1,
  "count": 20
}
```
