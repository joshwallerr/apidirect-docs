# Booking.com Hotel Reviews

Get guest reviews of a Booking.com hotel by URL. Returns each review's rating, title, what the guest liked and disliked, stay dates, room, traveler type and the hotel's reply, plus ratings by category and review counts by language, score and traveler type.

## Endpoint

```
GET /v1/booking/hotel/reviews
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
| `url` | Yes | Booking.com hotel URL (e.g. `https://www.booking.com/hotel/tr/celine-taxim.html`) |
| `pages` | No | Number of pages to fetch, 1-10 (default: 1). Each page returns up to 50 results |
| `sort_by` | No | Sort order: relevance (default), newest, oldest, highest_rated, lowest_rated |
| `query` | No | Words to find in the review text |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `reviews` | array | Array of reviews |
| `reviews[].review_id` | string | Review ID |
| `reviews[].rating` | number | Rating the guest gave, out of 10 |
| `reviews[].review_timestamp` | integer | Unix timestamp of the review, in seconds |
| `reviews[].review_date` | string | Date of the review |
| `reviews[].review_language` | string | Language code of the review |
| `reviews[].title` | string | Review title |
| `reviews[].pros` | string | What the guest liked |
| `reviews[].cons` | string | What the guest disliked |
| `reviews[].owner_response` | object | The hotel's reply |
| `reviews[].owner_response.text` | string | Reply text |
| `reviews[].author_location` | string | Country the guest is from |
| `reviews[].author_country_code` | string | Two-letter code of the guest's country |
| `reviews[].traveler_type` | string | Traveler type (e.g. `Couple`, `Solo traveler`) |
| `reviews[].room_type` | string | Name of the room the guest booked |
| `reviews[].stay` | object | The guest's stay |
| `reviews[].stay.check_in` | string | Check-in date |
| `reviews[].stay.check_out` | string | Check-out date |
| `reviews[].stay.nights` | integer | Number of nights |
| `reviews[].stay.status` | string | Stay status (e.g. `stayed`) |
| `reviews[].like_count` | integer | Number of helpful votes |
| `reviews[].author_name` | string | Guest's display name |
| `reviews[].author_avatar` | string | Guest's avatar URL |
| `reviews[].author_is_anonymous` | boolean | Whether the guest posted anonymously |
| `reviews[].review_photos` | array | Photos attached to the review |
| `reviews[].review_photos[].photo_id` | integer | Photo ID |
| `reviews[].review_photos[].url` | string | Photo URL |
| `reviews[].review_photos[].thumbnail` | string | Thumbnail URL |
| `reviews[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `rating_breakdown` | array | The hotel's ratings by category |
| `rating_breakdown[].category` | string | Category key (e.g. `hotel_staff`) |
| `rating_breakdown[].label` | string | Category name (e.g. `Staff`) |
| `rating_breakdown[].rating` | number | Rating for the category, out of 10 |
| `rating_breakdown[].area_rating_low` | number | Low end of the category's ratings among hotels in the area |
| `rating_breakdown[].area_rating_high` | number | High end of the category's ratings among hotels in the area |
| `languages` | array | The hotel's reviews by language |
| `languages[].code` | string | Language code |
| `languages[].label` | string | Language and its number of reviews (e.g. `English (333)`) |
| `languages[].review_count` | integer | Number of reviews in the language |
| `score_groups` | array | The hotel's reviews by score range |
| `score_groups[].value` | string | Score range key (e.g. `REVIEW_ADJ_SUPERB`) |
| `score_groups[].label` | string | Score range and its number of reviews (e.g. `Wonderful: 9+ (572)`) |
| `score_groups[].review_count` | integer | Number of reviews in the score range |
| `traveler_types` | array | The hotel's reviews by traveler type |
| `traveler_types[].value` | string | Traveler type key (e.g. `COUPLES`) |
| `traveler_types[].label` | string | Traveler type and its number of reviews (e.g. `Couples (408)`) |
| `traveler_types[].review_count` | integer | Number of reviews from the traveler type |
| `seasons` | array | Seasons the hotel's reviews are grouped into |
| `seasons[].value` | string | Season key, as start and end month (e.g. `_03_05`) |
| `seasons[].label` | string | Months of the season, as displayed |
| `topics` | array | Review topics |
| `topics[].topic_id` | integer | Topic ID |
| `topics[].name` | string | Topic name (e.g. `Location`) |
| `total` | integer | Total number of matching reviews |
| `query` | string | Search query used |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/booking/hotel/reviews?url=https%3A%2F%2Fwww.booking.com%2Fhotel%2Ftr%2Fceline-taxim.html" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/booking/hotel/reviews",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.booking.com/hotel/tr/celine-taxim.html"}
)
print(response.json())
```

## Example Response

```json
{
  "reviews": [
    {
      "review_id": "3b133ca279af862b",
      "rating": 10.0,
      "review_timestamp": 1792756893,
      "review_date": "2026-10-23",
      "review_language": "en",
      "title": "A reasonable, budget-friendly base in central Istanbul if you prioritize cleanliness and practical essentials over luxur",
      "pros": "The central location is incredibly convenient, the room was spacious with practical amenities, and the daily housekeeping was a great touch alongside the delicious included breakfast. ",
      "cons": "The breakfast menu lacked rotation and the bed sheets were unfortunately not changed during our entire stay.",
      "owner_response": {
        "text": "Dear Rabiya\nThank you for your feedback. We sincerely apologize for the shortcomings you experienced, specifically regarding the lack of variety in the breakfast menu and the fact that your bed linens were not changed during your stay.\nWe have immediately addressed these matters with our housekeeping and kitchen teams to ensure our standards of hygiene and service quality are maintained. Please know that your constructive criticism is highly valued, as it helps us improve the quality of our serv…"
      },
      "author_location": "Hong Kong",
      "author_country_code": "hk",
      "traveler_type": "Couple",
      "room_type": "Standard Double or Twin Room",
      "stay": {
        "check_in": "2026-10-19",
        "check_out": "2026-10-23",
        "nights": 4,
        "status": "stayed"
      },
      "like_count": 1,
      "author_name": "Rabiya",
      "author_avatar": "https://lh3.googleusercontent.com/a/ACg8ocJzCSjaB6E-DeNteTaj_PNKPNUAyECs9wgdT-_EhyyO6mH6aQ=s96-c",
      "author_is_anonymous": false,
      "review_photos": [
        {
          "photo_id": 760065863,
          "url": "https://r-xx.bstatic.com/xdata/images/xphoto/max1280x900/760065863.jpg?k=4bfc57254691ed81307c503b0ff1a2f5af34a5b5015eeb5f9096dd6952805832&o=",
          "thumbnail": "https://r-xx.bstatic.com/xdata/images/xphoto/square80/760065863.jpg?k=4bfc57254691ed81307c503b0ff1a2f5af34a5b5015eeb5f9096dd6952805832&o="
        },
        {
          "photo_id": 760065864,
          "url": "https://q-xx.bstatic.com/xdata/images/xphoto/max1280x900/760065864.jpg?k=62d2c6bef73c0a68400959f28c1de3162e1e592bc63bba3e9d362a864ff835dd&o=",
          "thumbnail": "https://q-xx.bstatic.com/xdata/images/xphoto/square80/760065864.jpg?k=62d2c6bef73c0a68400959f28c1de3162e1e592bc63bba3e9d362a864ff835dd&o="
        }
      ]
    }
  ],
  "rating_breakdown": [
    {
      "category": "hotel_staff",
      "label": "Staff",
      "rating": 9.49676895141602,
      "area_rating_low": 8.17362499237061,
      "area_rating_high": 9.71112537384033
    },
    {
      "category": "hotel_services",
      "label": "Facilities",
      "rating": 9.0992259979248,
      "area_rating_low": 7.24229955673218,
      "area_rating_high": 9.10812568664551
    }
  ],
  "languages": [
    {
      "code": "de",
      "label": "German (37)",
      "review_count": 37
    },
    {
      "code": "en",
      "label": "English (333)",
      "review_count": 333
    }
  ],
  "score_groups": [
    {
      "value": "ALL",
      "label": "All (804)",
      "review_count": 804
    },
    {
      "value": "REVIEW_ADJ_SUPERB",
      "label": "Wonderful: 9+ (572)",
      "review_count": 572
    }
  ],
  "traveler_types": [
    {
      "value": "ALL",
      "label": "All (804)",
      "review_count": 804
    },
    {
      "value": "FAMILIES",
      "label": "Families (101)",
      "review_count": 101
    }
  ],
  "seasons": [
    {
      "value": "ALL",
      "label": "All (804)"
    },
    {
      "value": "_03_05",
      "label": "Mar–May"
    }
  ],
  "topics": [
    {
      "topic_id": 249,
      "name": "Location"
    },
    {
      "topic_id": 245,
      "name": "Breakfast"
    }
  ],
  "total": 804,
  "query": null,
  "sort_by": "relevance",
  "pages": 1,
  "count": 50
}
```
