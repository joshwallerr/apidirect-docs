# Booking.com Hotel Details

Get a Booking.com hotel by URL. Returns the address, stars, rating, price for your dates, room types with beds, size, facilities and photos, nearby places and attractions, and questions and answers about the hotel.

## Endpoint

```
GET /v1/booking/hotel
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
| `url` | Yes | Booking.com hotel URL (e.g. `https://www.booking.com/hotel/tr/celine-taxim.html`) |
| `check_in` | Yes | Check-in date as `YYYY-MM-DD` |
| `check_out` | Yes | Check-out date as `YYYY-MM-DD` |
| `adults` | No | Number of adult guests (default: 2) |
| `rooms` | No | Number of rooms (default: 1) |
| `currency` | No | Currency of the prices, as a 3-letter code (default: EUR) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `hotel` | object | The hotel |
| `hotel.hotel_id` | integer | Booking.com hotel ID |
| `hotel.name` | string | Hotel name |
| `hotel.url` | string | Hotel page URL |
| `hotel.address` | string | Street address |
| `hotel.star_rating` | number | Star rating, 1 to 5 |
| `hotel.rating` | number | Guest rating out of 10 |
| `hotel.review_count` | integer | Number of guest reviews |
| `hotel.rating_label` | string | Guest rating in words (e.g. `Excellent`) |
| `hotel.location_rating` | number | Location rating out of 10 |
| `hotel.image_url` | string | Main photo URL |
| `hotel.slug` | string | Hotel slug, as used in its URL |
| `hotel.city` | string | City |
| `hotel.country_code` | string | Two-letter country code |
| `hotel.area` | string | Area as displayed (e.g. `Santo Antonio, Lisbon`) |
| `hotel.distance_from_center_text` | string | Distance from the city center as displayed (e.g. `0.6 km from downtown`) |
| `hotel.price` | number | Total price for the stay |
| `hotel.currency` | string | Currency code of the price |
| `hotel.original_price` | number | Price for the stay before discounts |
| `hotel.property_type_id` | integer | Property type ID (e.g. `204` for hotels, `201` for apartments) |
| `hotel.has_free_cancellation` | boolean | Whether the hotel can be booked with free cancellation |
| `hotel.has_no_prepayment` | boolean | Whether the hotel can be booked with no prepayment |
| `hotel.badges` | array | Deal badges on the hotel |
| `hotel.badges[].description` | string | Badge description |
| `hotel.badges[].name` | string | Badge name (e.g. `Limited-time Deal`) |
| `hotel.rating_breakdown` | array | Guest ratings by category |
| `hotel.rating_breakdown[].category` | string | Category key (e.g. `bed_comfort`) |
| `hotel.rating_breakdown[].rating` | number | Rating for the category, out of 10 |
| `hotel.rating_breakdown[].review_count` | integer | Number of reviews that rate the category |
| `hotel.rooms` | array | Room types at the hotel |
| `hotel.rooms[].room_id` | string | Room ID |
| `hotel.rooms[].name` | string | Room name (e.g. `Economy Double Room`) |
| `hotel.rooms[].description` | string | Room description |
| `hotel.rooms[].bathrooms` | number | Number of bathrooms |
| `hotel.rooms[].size_m2` | number | Room size in square meters |
| `hotel.rooms[].max_persons` | integer | Standard occupancy of the room |
| `hotel.rooms[].max_children` | integer | Maximum number of children |
| `hotel.rooms[].max_guests` | integer | Maximum occupancy of the room |
| `hotel.rooms[].bed_options` | array | Bed setups the room can have |
| `hotel.rooms[].bed_options[].beds` | array | Beds in the setup |
| `hotel.rooms[].bed_options[].beds[].count` | integer | Number of beds of the type |
| `hotel.rooms[].bed_options[].beds[].type` | string | Bed type (e.g. `SINGLE_BED`) |
| `hotel.rooms[].photos` | array | Room photos |
| `hotel.rooms[].photos[].thumbnail` | string | Thumbnail URL |
| `hotel.rooms[].photos[].photo_id` | integer | Photo ID |
| `hotel.rooms[].photos[].url` | string | Photo URL |
| `hotel.rooms[].highlights` | array | Room highlights |
| `hotel.rooms[].highlights[].name` | string | Highlight name (e.g. `City view`) |
| `hotel.rooms[].facilities` | array | Room facilities by category |
| `hotel.rooms[].facilities[].category` | string | Facility category (e.g. `BATHROOM_PRIVATE`) |
| `hotel.rooms[].facilities[].items` | array | Facilities in the category |
| `hotel.rooms[].facilities[].items[].name` | string | Facility name (e.g. `Free toiletries`) |
| `hotel.surroundings` | object | Places around the hotel |
| `hotel.surroundings.nearby` | array | Places near the hotel |
| `hotel.surroundings.nearby[].distance_km` | number | Straight-line distance from the hotel in kilometers |
| `hotel.surroundings.nearby[].commute_distance_meters` | integer | Travel distance using `commute_mode`, in meters |
| `hotel.surroundings.nearby[].commute_time` | string | Travel time using `commute_mode` (e.g. `3 min`) |
| `hotel.surroundings.nearby[].commute_mode` | string | Suggested way to travel from the hotel (e.g. `ByFoot`) |
| `hotel.surroundings.nearby[].longitude` | number | Longitude |
| `hotel.surroundings.nearby[].name` | string | Place name |
| `hotel.surroundings.nearby[].latitude` | number | Latitude |
| `hotel.surroundings.nearby[].category` | string | Place category (e.g. `Squares`) |
| `hotel.surroundings.nearby[].place_id` | string | Place ID |
| `hotel.surroundings.nearby[].walking_time` | string | Walking time from the hotel (e.g. `3 min`) |
| `hotel.surroundings.nearby[].driving_time` | string | Driving time from the hotel (e.g. `2 min`) |
| `hotel.surroundings.nearby[].is_isolated` | boolean | Whether Booking.com marks the place as isolated |
| `hotel.surroundings.nearby[].walking_distance_meters` | integer | Walking distance from the hotel in meters |
| `hotel.surroundings.nearby[].driving_distance_meters` | integer | Driving distance from the hotel in meters |
| `hotel.surroundings.top` | array | Top attractions |
| `hotel.surroundings.top[].distance_km` | number | Straight-line distance from the hotel in kilometers |
| `hotel.surroundings.top[].commute_distance_meters` | integer | Travel distance using `commute_mode`, in meters |
| `hotel.surroundings.top[].commute_time` | string | Travel time using `commute_mode` (e.g. `3 min`) |
| `hotel.surroundings.top[].commute_mode` | string | Suggested way to travel from the hotel (e.g. `ByFoot`) |
| `hotel.surroundings.top[].longitude` | number | Longitude |
| `hotel.surroundings.top[].name` | string | Attraction name |
| `hotel.surroundings.top[].category` | string | Attraction category (e.g. `Squares`) |
| `hotel.surroundings.top[].latitude` | number | Latitude |
| `hotel.surroundings.top[].place_id` | string | Place ID |
| `hotel.surroundings.top[].is_isolated` | boolean | Whether Booking.com marks the place as isolated |
| `hotel.surroundings.top[].walking_distance_meters` | integer | Walking distance from the hotel in meters |
| `hotel.surroundings.top[].driving_distance_meters` | integer | Driving distance from the hotel in meters |
| `hotel.surroundings.top[].driving_time` | string | Driving time from the hotel (e.g. `2 min`) |
| `hotel.surroundings.top[].walking_time` | string | Walking time from the hotel (e.g. `3 min`) |
| `hotel.faq` | array | Questions and answers about the hotel |
| `hotel.faq[].question` | string | Question |
| `hotel.faq[].answer` | string | Answer, with lists between `[ITEM_LIST]` and `[/ITEM_LIST]` |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/booking/hotel?url=https%3A%2F%2Fwww.booking.com%2Fhotel%2Ftr%2Fceline-taxim.html&check_in=2027-02-10&check_out=2027-02-14" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/booking/hotel",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.booking.com/hotel/tr/celine-taxim.html", "check_in": "2027-02-10", "check_out": "2027-02-14"}
)
print(response.json())
```

## Example Response

```json
{
  "hotel": {
    "hotel_id": 7833434,
    "name": "Celine Hotel Taxim",
    "url": "https://www.booking.com/hotel/tr/celine-taxim.html",
    "address": "kocatepe mahalesi dolapdere taksim caddesi No:25",
    "star_rating": 4.0,
    "rating": 9.2,
    "review_count": 804,
    "rating_label": "Wonderful",
    "location_rating": 9.6,
    "image_url": "https://cf.bstatic.com/xdata/images/hotel/square600/895433042.jpg?k=611d892feb8b8f0e7aa4fb5655b77e56d5994472486b79e163ca75643f465150&o=",
    "slug": "celine-taxim",
    "city": "Beyoğlu",
    "country_code": "tr",
    "area": "Beyoglu, Istanbul",
    "distance_from_center_text": "3.5 km from downtown",
    "price": 257.09,
    "currency": "EUR",
    "original_price": 865.8,
    "property_type_id": 204,
    "has_free_cancellation": false,
    "has_no_prepayment": false,
    "badges": [
      {
        "description": "You’re getting a reduced rate because this property has a limited-time deal running. These deals only last up to 48 hours.",
        "name": "Limited-time Deal"
      }
    ],
    "rating_breakdown": [
      {
        "category": "bed_comfort",
        "rating": 8.70438766479492,
        "review_count": 171
      }
    ],
    "rooms": [
      {
        "room_id": "783343403",
        "name": "Twin Room with Balcony",
        "description": "This twin room has a French balcony, mini-bar and tea/coffee maker.",
        "bathrooms": 0,
        "size_m2": 18.0,
        "max_persons": 2,
        "max_children": 1,
        "max_guests": 3,
        "bed_options": [
          {
            "beds": [
              {
                "count": 2,
                "type": "SINGLE_BED"
              }
            ]
          }
        ],
        "photos": [
          {
            "thumbnail": "https://cf.bstatic.com/xdata/images/hotel/square60/895436451.jpg?k=4a97abcad8b2bd6b404d13e3b8650b6802b74b4df7e9b8cf0fac76e591860c36&o=",
            "photo_id": 895436451,
            "url": "https://cf.bstatic.com/xdata/images/hotel/max1024x768/895436451.jpg?k=4a97abcad8b2bd6b404d13e3b8650b6802b74b4df7e9b8cf0fac76e591860c36&o="
          },
          {
            "thumbnail": "https://cf.bstatic.com/xdata/images/hotel/square60/895436400.jpg?k=0f41f838a67817d4d8060eca0a5783e50abea9c6969051b5c08ac280e39dd7f8&o=",
            "photo_id": 895436400,
            "url": "https://cf.bstatic.com/xdata/images/hotel/max1024x768/895436400.jpg?k=0f41f838a67817d4d8060eca0a5783e50abea9c6969051b5c08ac280e39dd7f8&o="
          }
        ],
        "highlights": [
          {
            "name": "Balcony"
          },
          {
            "name": "Landmark view"
          }
        ],
        "facilities": [
          {
            "category": "BATHROOM_PRIVATE",
            "items": [
              {
                "name": "Free toiletries"
              },
              {
                "name": "Toilet"
              }
            ]
          },
          {
            "category": "OTHER",
            "items": [
              {
                "name": "Balcony"
              },
              {
                "name": "Air conditioning"
              }
            ]
          }
        ]
      }
    ],
    "surroundings": {
      "nearby": [
        {
          "distance_km": 0.235,
          "commute_distance_meters": 282,
          "commute_time": "3 min",
          "commute_mode": "ByFoot",
          "longitude": 28.985131,
          "name": "Taksim Square",
          "latitude": 41.036976,
          "category": "Squares",
          "place_id": "133197",
          "walking_time": "3 min",
          "driving_time": "2 min",
          "is_isolated": false,
          "walking_distance_meters": 282,
          "driving_distance_meters": 1756
        },
        {
          "distance_km": 0.659,
          "commute_distance_meters": 773,
          "commute_time": "9 min",
          "commute_mode": "ByFoot",
          "longitude": 28.9871000000001,
          "name": "Cihangir Çocuk Parkı",
          "latitude": 41.0334100000001,
          "category": "Urban Parks",
          "place_id": "11183261",
          "walking_time": "9 min",
          "driving_time": "2 min",
          "is_isolated": false,
          "walking_distance_meters": 773,
          "driving_distance_meters": 1944
        }
      ],
      "top": [
        {
          "distance_km": 1.37,
          "commute_distance_meters": 1657,
          "commute_time": "19 min",
          "commute_mode": "ByFoot",
          "longitude": 28.974227,
          "name": "Tunnel Square",
          "category": "Squares",
          "latitude": 41.02851,
          "place_id": "133734",
          "is_isolated": false,
          "walking_distance_meters": 1657,
          "driving_distance_meters": 2022,
          "driving_time": "2 min",
          "walking_time": "19 min"
        },
        {
          "distance_km": 1.132,
          "commute_distance_meters": 1724,
          "commute_time": "20 min",
          "commute_mode": "ByFoot",
          "longitude": 28.9968900000001,
          "name": "Dolmabahce Clock Tower",
          "category": "Monuments and Memorials",
          "latitude": 41.0379300000001,
          "place_id": "105501",
          "is_isolated": false,
          "walking_distance_meters": 1724,
          "driving_distance_meters": 2753,
          "driving_time": "3 min",
          "walking_time": "20 min"
        }
      ]
    },
    "faq": [
      {
        "question": "What type of room can I book at Celine Hotel Taxim?",
        "answer": "Room options at Celine Hotel Taxim include: [ITEM_LIST]Twin/Double;Double;Twin[/ITEM_LIST]"
      },
      {
        "question": "What are the check-in and check-out times at Celine Hotel Taxim?",
        "answer": "Check-in at Celine Hotel Taxim is from 14:00, and check-out is until 12:00."
      }
    ]
  }
}
```
