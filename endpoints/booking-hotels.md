# Booking.com Hotel Search

Search Booking.com hotels in a city, region or landmark for given dates and guests. Returns the price of the stay, discounts, rating, stars, location, room and cancellation terms for each hotel. Filters by price, rating, stars, free cancellation, breakfast and Booking.com's own filters.

## Endpoint

```
GET /v1/booking/hotels
```

**Price:** $0.005 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `check_in` | Yes | Check-in date as `YYYY-MM-DD` |
| `check_out` | Yes | Check-out date as `YYYY-MM-DD` |
| `query` | One required | City, region or landmark to search in |
| `destination_id` | One required | Booking.com destination ID from Destination Search (e.g. `-2167973`). Use with `destination_type` |
| `destination_type` | No | Type of the destination in `destination_id`, from Destination Search: city, region, district, landmark, airport, hotel, country |
| `adults` | No | Number of adult guests (default: 2) |
| `rooms` | No | Number of rooms (default: 1) |
| `children_ages` | No | Ages of the children, 0-17, comma-separated (e.g. `5,9`) |
| `currency` | No | Currency of the prices, as a 3-letter code (default: EUR) |
| `sort_by` | No | Sort order: relevance (default), lowest_price, highest_price, highest_rated, best_value, highest_stars, lowest_stars, distance |
| `min_price` | No | Lowest price per night to include, in `currency` |
| `max_price` | No | Highest price per night to include, in `currency` |
| `min_rating` | No | Lowest guest rating to include, 1-10 |
| `stars` | No | Star ratings to include, comma-separated: 1, 2, 3, 4, 5 |
| `free_cancellation` | No | Set to true to only include hotels with free cancellation |
| `breakfast_included` | No | Set to true to only include hotels with breakfast included |
| `filters` | No | Filter IDs from `available_filters`, comma-separated (e.g. `ht_id-204,hotelfacility-2`) |
| `include_filters` | No | Set to true to also return `available_filters` |
| `page` | No | Page number, 1-41 (default: 1). Each page returns up to 25 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `hotels` | array | Array of matching hotels |
| `hotels[].hotel_id` | integer | Booking.com hotel ID |
| `hotels[].slug` | string | Hotel slug, as used in its URL |
| `hotels[].name` | string | Hotel name |
| `hotels[].url` | string | Hotel page URL |
| `hotels[].address` | string | Street address |
| `hotels[].city` | string | City |
| `hotels[].country_code` | string | Two-letter country code |
| `hotels[].area` | string | Area as displayed (e.g. `Santo Antonio, Lisbon`) |
| `hotels[].distance_from_center_text` | string | Distance from the city center as displayed (e.g. `0.6 km from downtown`) |
| `hotels[].price` | number | Total price for the stay |
| `hotels[].currency` | string | Currency code of the price |
| `hotels[].original_price` | number | Price for the stay before discounts |
| `hotels[].charges_info` | string | Note on taxes and fees shown with the price (e.g. `Includes taxes and fees`) |
| `hotels[].excluded_charges` | number | Taxes and charges for the stay on top of `price` |
| `hotels[].price_conditions` | array | Conditions of the price: `genius_sign_in` (Genius member rate), `pay_online` (paid online) |
| `hotels[].meal_plan` | string | Meal plan as displayed (e.g. `Breakfast included`) |
| `hotels[].is_breakfast_included` | boolean | Whether breakfast is included in the price |
| `hotels[].rating` | number | Guest rating out of 10 |
| `hotels[].review_count` | integer | Number of guest reviews |
| `hotels[].rating_label` | string | Guest rating in words (e.g. `Excellent`) |
| `hotels[].location_rating` | number | Location rating out of 10 |
| `hotels[].star_rating` | number | Star rating, 1 to 5 |
| `hotels[].property_type_id` | integer | Property type ID (e.g. `204` for hotels, `201` for apartments) |
| `hotels[].image_url` | string | Main photo URL |
| `hotels[].rooms` | array | Rooms the price is for |
| `hotels[].rooms[].units` | integer | Number of units of the room |
| `hotels[].rooms[].kitchens` | integer | Number of kitchens |
| `hotels[].rooms[].name` | string | Room name (e.g. `Economy Double Room`) |
| `hotels[].rooms[].bedrooms` | integer | Number of bedrooms |
| `hotels[].rooms[].living_rooms` | integer | Number of living rooms |
| `hotels[].rooms[].beds` | integer | Number of beds |
| `hotels[].rooms[].room_id` | string | Room ID |
| `hotels[].rooms[].bathrooms` | number | Number of bathrooms |
| `hotels[].rooms[].unit_type` | string | Kind of unit as displayed (e.g. `Entire apartment`) |
| `hotels[].rooms[].size_unit` | string | Unit of `size` (e.g. `m²`, `ft²`) |
| `hotels[].rooms[].size` | integer | Size of the unit, in `size_unit` |
| `hotels[].rates` | array | Rates that make up `price` |
| `hotels[].rates[].room_id` | string | ID of the room the rate is for |
| `hotels[].rates[].occupancy` | integer | Number of guests the rate is for |
| `hotels[].rates[].price` | number | Price of the rate for the stay |
| `hotels[].rates[].currency` | string | Currency code of the rate's `price` |
| `hotels[].rates[].free_cancellation_until` | string | Date and time until which cancellation is free (UTC) |
| `hotels[].rates[].availability_message` | string | Rooms left at the price, as displayed (e.g. `We have 1 left at this price`) |
| `hotels[].rates[].meal_plan` | string | Meal plan as displayed (e.g. `Breakfast included`) |
| `hotels[].rates[].is_breakfast_included` | boolean | Whether breakfast is included in the price |
| `hotels[].is_sold_out` | boolean | Whether the hotel is sold out for the dates |
| `hotels[].has_no_prepayment` | boolean | Whether the hotel can be booked with no prepayment |
| `hotels[].has_free_cancellation` | boolean | Whether the hotel can be booked with free cancellation |
| `hotels[].discounts` | array | Discounts applied to the price |
| `hotels[].discounts[].name` | string | Discount name (e.g. `Genius discount`) |
| `hotels[].discounts[].discount_id` | string | Discount ID (e.g. `genius_discount_10`) |
| `hotels[].discounts[].description` | string | Discount description |
| `hotels[].discounts[].amount` | number | Amount taken off the price of the stay |
| `hotels[].badges` | array | Deal badges on the hotel |
| `hotels[].badges[].description` | string | Badge description |
| `hotels[].badges[].name` | string | Badge name (e.g. `Limited-time Deal`) |
| `hotels[].price_without_genius` | number | Price for the stay without the Genius discount |
| `hotels[].excluded_charge_items` | array | The taxes and charges of the stay, each marked as included in `price` or paid on top |
| `hotels[].excluded_charge_items[].inclusion` | string | Whether the charge is in the price already (`INCLUDED`) or paid on top (`EXCLUDED`) |
| `hotels[].excluded_charge_items[].type_id` | integer | Charge type ID |
| `hotels[].excluded_charge_items[].currency` | string | Currency code of the charge |
| `hotels[].excluded_charge_items[].amount` | number | Charge amount for the stay |
| `hotels[].excluded_charge_items[].mode` | string | How the charge is calculated (e.g. `PERCENTAGE`, `PER_PERSON_PER_NIGHT`) |
| `available_filters` | array | Filters that can be applied to the search (when `include_filters=true`) |
| `available_filters[].group` | string | Filter group (e.g. `facilities`) |
| `available_filters[].options` | array | Filters in the group |
| `available_filters[].options[].filter_id` | string | Filter ID to pass in `filters` (e.g. `fc-2`) |
| `available_filters[].options[].label` | string | Filter name (e.g. `Free cancellation`) |
| `available_filters[].options[].hotel_count` | integer | Number of hotels that match the filter |
| `available_filters[].options[].is_selected` | boolean | Whether the filter is applied to this search |
| `total` | integer | Total number of matching hotels |
| `destination` | string | Full name of the destination searched (e.g. `Lisbon, Lisbon Region, Portugal`) |
| `destination_id` | string | ID of the destination searched |
| `destination_type` | string | Type of the destination searched (e.g. `city`) |
| `query` | string | Search query used |
| `sort_by` | string | Sort order used |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/booking/hotels?query=Lisbon&check_in=2027-02-10&check_out=2027-02-14" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/booking/hotels",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "Lisbon", "check_in": "2027-02-10", "check_out": "2027-02-14"}
)
print(response.json())
```

## Example Response

```json
{
  "hotels": [
    {
      "hotel_id": 14405973,
      "slug": "casa-alfama-lisboa2",
      "name": "Casa Alfama Apartment",
      "url": "https://www.booking.com/hotel/pt/casa-alfama-lisboa2.html",
      "address": "Rua de São Miguel 40",
      "city": "Lisboa",
      "country_code": "pt",
      "area": "Santa Maria Maior, Lisbon",
      "distance_from_center_text": "0.9 km from downtown",
      "price": 424.92,
      "currency": "EUR",
      "original_price": 882,
      "charges_info": "Includes taxes and fees",
      "excluded_charges": 0.0,
      "price_conditions": [
        "pay_online"
      ],
      "meal_plan": null,
      "is_breakfast_included": false,
      "rating": 9.1,
      "review_count": 57,
      "rating_label": "Wonderful",
      "location_rating": 9.3,
      "star_rating": 3.0,
      "property_type_id": 201,
      "image_url": "https://cf.bstatic.com/xdata/images/hotel/square600/945785242.jpg?k=d089fb84ed4559e20978fff9251c6ddde12960d91050296862c6b034c22cc294&o=",
      "rooms": [
        {
          "units": 1,
          "kitchens": 1,
          "name": "One-Bedroom Apartment",
          "bedrooms": 1,
          "living_rooms": 1,
          "beds": 2,
          "room_id": "1440597301",
          "bathrooms": 1,
          "unit_type": "Entire apartment",
          "size_unit": "m²",
          "size": 40
        }
      ],
      "rates": [
        {
          "room_id": "1440597301",
          "occupancy": 2,
          "price": 424.92,
          "currency": "EUR",
          "free_cancellation_until": null,
          "availability_message": null,
          "meal_plan": null,
          "is_breakfast_included": false
        }
      ],
      "is_sold_out": false,
      "has_no_prepayment": false,
      "has_free_cancellation": false,
      "discounts": [
        {
          "name": "Limited-time Deal",
          "discount_id": "limited-time-deal",
          "description": "You're getting a discount because—for a limited time only—this property is offering reduced rates on rooms that match your search.",
          "amount": 425
        },
        {
          "name": "Booking.com pays",
          "discount_id": "BSD",
          "description": "You’ll get a reduced rate when you pay online because Booking.com will pay part of the price.",
          "amount": 32.0800000000001
        }
      ],
      "badges": [
        {
          "description": "You’re getting a reduced rate because this property has a limited-time deal running. These deals only last up to 48 hours.",
          "name": "Limited-time Deal"
        }
      ],
      "price_without_genius": null,
      "excluded_charge_items": []
    }
  ],
  "available_filters": [],
  "total": 4519,
  "destination": "Lisbon, Lisbon Region, Portugal",
  "destination_id": "-2167973",
  "destination_type": "city",
  "query": "Lisbon",
  "sort_by": "relevance",
  "page": 1,
  "count": 25
}
```
