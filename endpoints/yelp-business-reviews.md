# Yelp Business Reviews

Get a Yelp business's reviews by business ID. Returns rating, text, date, photos, reactions and author details for each review, plus the business's profile and number of reviews at each star rating. Sort by date, rating, relevance or Elite authors, and filter by star rating and language.

## Endpoint

```
GET /v1/yelp/business/reviews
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
| `business_id` | Yes | Yelp business ID (e.g. `mSMZJj2pFvttWLpcDmgrEA`) |
| `pages` | No | Number of pages to fetch, 1-10 (default: 1). Each page returns up to 20 results |
| `sort_by` | No | Order of reviews: newest (default), oldest, highest_rated, lowest_rated, relevance, elites |
| `rating` | No | Star ratings to include, comma-separated (e.g. `1,2`): 1, 2, 3, 4, 5 |
| `language` | No | Language of the reviews, as a two-letter code (e.g. `es`) (default: en) |
| `include_not_recommended` | No | Set to true to include Yelp's not recommended reviews |
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/page) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `business` | object | The business |
| `business.business_id` | string | Yelp business ID |
| `business.name` | string | Business name |
| `business.slug` | string | Business's Yelp slug, the part of its URL after /biz/ |
| `business.url` | string | Yelp page URL |
| `business.rating` | number | Average star rating, 1 to 5 |
| `business.review_count` | integer | Number of reviews |
| `business.categories` | array | Category names |
| `business.phone_number` | string | Phone number as displayed |
| `business.address` | string | Street address |
| `business.city` | string | City |
| `business.state` | string | State or region code (e.g. `CA`) |
| `business.zipcode` | string | Postal code |
| `business.neighborhoods` | array | Neighborhoods the business is in |
| `business.latitude` | number | Latitude |
| `business.longitude` | number | Longitude |
| `business.amenities` | array | Amenities and attributes listed for the business |
| `business.amenities[].name` | string | Amenity name (e.g. `OutdoorSeating`) |
| `business.amenities[].value` | boolean | Whether the amenity applies |
| `business.hours` | array | Regular opening hours |
| `business.hours[].days` | array | Regular hours for each day of the week |
| `business.hours[].days[].day_of_week_short` | string | Day of the week, short (e.g. `Mon`) |
| `business.hours[].days[].day_of_week` | string | Day of the week (e.g. `Monday`) |
| `business.hours[].days[].regular_hours` | array | Regular opening hours that day |
| `business.primary_photo_url` | string | Main photo URL |
| `reviews` | array | Array of reviews |
| `reviews[].review_id` | string | Review ID |
| `reviews[].rating` | integer | Star rating given, 1 to 5 |
| `reviews[].review_text` | string | Review text |
| `reviews[].review_language` | string | Language code of the review (e.g. `en`) |
| `reviews[].review_date` | string | Date posted (YYYY-MM-DD) |
| `reviews[].review_datetime_utc` | string | Date and time posted (UTC) |
| `reviews[].useful_count` | integer | Number of people who marked the review useful |
| `reviews[].reactions` | object | Reactions by type |
| `reviews[].reactions.HELPFUL` | integer | Number of Helpful reactions |
| `reviews[].reactions.THANKS` | integer | Number of Thanks reactions |
| `reviews[].reactions.LOVE_THIS` | integer | Number of Love this reactions |
| `reviews[].reactions.OH_NO` | integer | Number of Oh no reactions |
| `reviews[].has_owner_reply` | boolean | Whether the owner replied |
| `reviews[].review_photos` | array | URLs of photos attached to the review |
| `reviews[].is_not_recommended` | boolean | Whether it is one of Yelp's not recommended reviews |
| `reviews[].author_id` | string | Author's Yelp user ID |
| `reviews[].author_name` | string | Author's display name (e.g. `Delilah M.`) |
| `reviews[].author_location` | string | Author's location as listed (e.g. `Staten Island, NY`) |
| `reviews[].author_friend_count` | integer | Number of friends the author has |
| `reviews[].author_review_count` | integer | Number of reviews the author has written |
| `reviews[].author_photo_count` | integer | Number of photos the author has posted |
| `reviews[].author_is_elite` | boolean | Whether the author is a Yelp Elite member |
| `reviews[].author_elite_year` | string | Elite year, last two digits (e.g. `26` for 2026) |
| `reviews[].author_avatar` | string | Author's photo URL |
| `reviews[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `reviews_per_rating` | object | Number of reviews at each star rating |
| `reviews_per_rating.5` | integer | Number of 5-star reviews |
| `reviews_per_rating.4` | integer | Number of 4-star reviews |
| `reviews_per_rating.3` | integer | Number of 3-star reviews |
| `reviews_per_rating.2` | integer | Number of 2-star reviews |
| `reviews_per_rating.1` | integer | Number of 1-star reviews |
| `not_recommended_count` | integer | Number of Yelp's not recommended reviews, when include_not_recommended is set |
| `claimed_review_count` | integer | Number of reviews stated on the business's profile |
| `sort_by` | string | Order the results are in |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/yelp/business/reviews?business_id=gZz9A8k8ORC_xl0aHxtY4w" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/yelp/business/reviews",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"business_id": "gZz9A8k8ORC_xl0aHxtY4w"}
)
print(response.json())
```

## Example Response

```json
{
  "business": {
    "business_id": "gZz9A8k8ORC_xl0aHxtY4w",
    "name": "Monkey Bar",
    "slug": "monkey-bar-new-york-4",
    "url": "https://www.yelp.com/biz/monkey-bar-new-york-4",
    "rating": 4.3,
    "review_count": 595,
    "categories": [
      "American",
      "Bars"
    ],
    "phone_number": "(212) 404-0365",
    "address": "60 E 54th St",
    "city": "New York",
    "state": "NY",
    "zipcode": "10022",
    "neighborhoods": [
      "Midtown East"
    ],
    "latitude": 40.7598899,
    "longitude": -73.9732086,
    "amenities": [
      {
        "name": "GenderNeutralRestrooms",
        "value": true
      },
      {
        "name": "BusinessAcceptsCreditCards",
        "value": true
      }
    ],
    "hours": [
      {
        "days": [
          {
            "day_of_week_short": "Mon",
            "day_of_week": "Monday",
            "regular_hours": [
              "7:00 AM - 10:30 PM"
            ]
          },
          {
            "day_of_week_short": "Tue",
            "day_of_week": "Tuesday",
            "regular_hours": [
              "7:00 AM - 11:00 PM"
            ]
          }
        ]
      }
    ],
    "primary_photo_url": "https://s3-media0.fl.yelpcdn.com/bphoto/im09tWGUi4jzVCaKa0uriw/l.jpg"
  },
  "reviews": [
    {
      "review_id": "3vOjkkoW_9kTbH7gBesomw",
      "rating": 5,
      "review_text": "Heard of the place for its infamous hard to obtain reservations but never was able to get one. Heard through social media of its 7am breakfast option so I got up on a random Wednesday morning to be one of the first on line without a reservation. Highly recommend making a reservation even at that time. Didnt think it would be packed. Lucky enough we got a bar seat which is full service. \n\nFood: fluffy pancakes were good nothing too special but good enough to be satisfied. The main character here…",
      "review_language": "en",
      "review_date": "2026-12-17",
      "review_datetime_utc": "2026-12-17T22:46:54Z",
      "useful_count": 1,
      "reactions": {
        "HELPFUL": 1,
        "THANKS": 1,
        "LOVE_THIS": 1,
        "OH_NO": 1
      },
      "has_owner_reply": false,
      "review_photos": [
        "https://s3-media0.fl.yelpcdn.com/bphoto/wwVuuh3yWzz0XoPNQjQwXg/o.jpg",
        "https://s3-media0.fl.yelpcdn.com/bphoto/Q7CJ6U3NXXMMEUXvIUA6yg/o.jpg",
        "https://s3-media0.fl.yelpcdn.com/bphoto/cz3VV1sw7Kwz1ybSBqdRTA/o.jpg"
      ],
      "is_not_recommended": false,
      "author_id": "kj_-bgXx10cYECpufKraMA",
      "author_name": "Stefany V.",
      "author_location": "Manhattan, NY",
      "author_friend_count": 221,
      "author_review_count": 94,
      "author_photo_count": 705,
      "author_is_elite": true,
      "author_elite_year": "26",
      "author_avatar": "https://s3-media0.fl.yelpcdn.com/photo/IYmxRycUqtbmQNvNjCnvkw/30s.jpg"
    }
  ],
  "reviews_per_rating": {
    "5": 361,
    "4": 140,
    "3": 45,
    "2": 27,
    "1": 22
  },
  "not_recommended_count": 0,
  "claimed_review_count": 595,
  "sort_by": "newest",
  "pages": 1,
  "count": 20
}
```
