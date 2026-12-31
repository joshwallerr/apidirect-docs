# Airbnb Listing Search

Search Airbnb listings by location. Returns price, rating, review count, coordinates, badges, images and room details for each listing. Filters by dates, guests, price per night, room and property type, bedrooms, beds, bathrooms, amenities, instant book, Superhost, free cancellation and pets.

## Endpoint

```
GET /v1/airbnb/listings
```

**Price:** $0.005 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | Yes | City, region or area to search (e.g. `Lisbon, Portugal`) |
| `check_in` | No | Check-in date, as `YYYY-MM-DD` |
| `check_out` | No | Check-out date, as `YYYY-MM-DD` |
| `adults` | No | Number of adults (default: 1) |
| `children` | No | Number of children aged 2 to 12 |
| `infants` | No | Number of infants under 2 |
| `min_price` | No | Lowest price per night to include, in the currency set by `currency` |
| `max_price` | No | Highest price per night to include, in the currency set by `currency` |
| `room_type` | No | Room types to include, comma-separated: entire_home, private_room, shared_room, hotel_room |
| `property_type` | No | Property types to include, comma-separated: house, apartment, guesthouse, hotel |
| `min_bedrooms` | No | Minimum number of bedrooms, 0-8 |
| `min_beds` | No | Minimum number of beds, 1-8 |
| `min_bathrooms` | No | Minimum number of bathrooms, 1-8 |
| `amenities` | No | Amenities the listing must have, comma-separated: wifi, kitchen, washer, dryer, air_conditioning, heating, pool, hot_tub, free_parking, ev_charger, tv, self_check_in, pets_allowed, gym, breakfast, dedicated_workspace, elevator, smoke_alarm, fireplace, bbq_grill, waterfront, beachfront |
| `instant_book` | No | Set to true to return only listings that can be booked instantly |
| `superhost` | No | Set to true to return only Superhost listings |
| `free_cancellation` | No | Set to true to return only listings with free cancellation |
| `pets_allowed` | No | Set to true to return only listings that allow pets |
| `currency` | No | Currency of the prices, as a 3-letter code (e.g. `USD`) (default: EUR) |
| `language` | No | Language of the returned text, as a 2-letter code (e.g. `es`) (default: en) |
| `pages` | No | Number of pages to fetch, 1-14 (default: 1). Each page returns up to 30 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `listings` | array | Array of matching listings |
| `listings[].listing_id` | string | Airbnb listing ID |
| `listings[].url` | string | Listing page URL |
| `listings[].headline` | string | Property type and area (e.g. `Apartment in Lisbon`), or the name of a hotel |
| `listings[].title` | string | Listing title, or property type and area for a hotel (e.g. `Hotel in Lisbon`) |
| `listings[].price` | number | Price of the stay |
| `listings[].original_price` | number | Price before the discount |
| `listings[].currency` | string | Currency code of the prices |
| `listings[].price_qualifier` | string | What the price covers (e.g. `total` for the whole stay) |
| `listings[].price_text` | string | Price as displayed |
| `listings[].rating` | number | Average rating out of 5 |
| `listings[].review_count` | integer | Number of reviews |
| `listings[].rating_text` | string | Rating and review count as displayed (e.g. `4.7 (528)`) |
| `listings[].latitude` | number | Latitude of the listing |
| `listings[].longitude` | number | Longitude of the listing |
| `listings[].badges` | array | Badges shown on the result (e.g. `Guest favorite`, `Superhost`) |
| `listings[].images` | array | Image URLs |
| `listings[].room_details` | array | Bedrooms, beds and baths (e.g. `1 bedroom`, `1 bath`) |
| `listings[].perks` | array | Offers shown on the result (e.g. `Free cancellation`) |
| `listings[].neighborhood` | string | Neighborhood or city the listing is in |
| `listings[].alternative_check_in` | string | Check-in date the price is for, when it differs from the date searched |
| `listings[].alternative_check_out` | string | Check-out date the price is for, when it differs from the date searched |
| `has_next_page` | boolean | Whether more results are available |
| `query` | string | Location text searched |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/airbnb/listings?query=Lisbon%2C%20Portugal&check_in=2027-02-10&check_out=2027-02-14&adults=2" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/airbnb/listings",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "Lisbon, Portugal", "check_in": "2027-02-10", "check_out": "2027-02-14", "adults": "2"}
)
print(response.json())
```

## Example Response

```json
{
  "listings": [
    {
      "listing_id": "1770359666994360992",
      "url": "https://www.airbnb.com/rooms/1770359666994360992",
      "headline": "Apartment in Lisbon",
      "title": "BrandNew Designer Sunlit 1BR Home - Príncipe Real",
      "price": 310.0,
      "original_price": 472.0,
      "currency": "EUR",
      "price_qualifier": "total",
      "price_text": "€310 total, originally €472",
      "rating": 5.0,
      "review_count": 6,
      "rating_text": "5.0 (6)",
      "latitude": 38.7141,
      "longitude": -9.1469,
      "badges": [
        "Guest favorite"
      ],
      "images": [
        "https://a0.muscache.com/im/pictures/hosting/Hosting-1770359666994360992/original/cf2dd57a-734c-4bfc-950a-59bb310770f4.png",
        "https://a0.muscache.com/im/pictures/hosting/Hosting-1770359666994360992/original/005d64ac-f0a0-497e-be38-32b519512196.png",
        "https://a0.muscache.com/im/pictures/hosting/Hosting-1770359666994360992/original/f4c11390-973c-462c-bd8c-f2f8e6e94d42.jpeg"
      ],
      "room_details": [
        "1 bedroom",
        "1 double bed",
        "1 bath"
      ],
      "perks": [
        "Pay €0 today",
        "Free cancellation"
      ],
      "neighborhood": "Lisbon",
      "alternative_check_in": null,
      "alternative_check_out": null
    }
  ],
  "has_next_page": true,
  "query": "Lisbon, Portugal",
  "pages": 1,
  "count": 30
}
```
