# Booking.com Hotel Availability

Check whether a Booking.com hotel is available for given dates and guests, by URL or hotel ID. Returns the price of the stay, the price before discounts, the discounts applied, and the rate's room, meal plan and free cancellation deadline.

## Endpoint

```
GET /v1/booking/hotel/availability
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
| `url` | Yes | Booking.com hotel URL or hotel ID (e.g. `5976188`) |
| `check_in` | Yes | Check-in date as `YYYY-MM-DD` |
| `check_out` | Yes | Check-out date as `YYYY-MM-DD` |
| `adults` | No | Number of adult guests (default: 2) |
| `rooms` | No | Number of rooms (default: 1) |
| `children_ages` | No | Ages of the children, 0-17, comma-separated (e.g. `5,9`) |
| `currency` | No | Currency of the prices, as a 3-letter code (default: EUR) |
| `free_cancellation` | No | Set to true to get a rate with free cancellation |
| `breakfast_included` | No | Set to true to get a rate with breakfast included |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `hotel_id` | integer | Booking.com hotel ID |
| `name` | string | Hotel name |
| `check_in` | string | Check-in date the prices are for |
| `check_out` | string | Check-out date the prices are for |
| `is_available` | boolean | Whether the hotel is available for the dates |
| `is_sold_out` | boolean | Whether the hotel is sold out for the dates |
| `sold_out_message` | string | Message shown when the hotel is sold out for the dates |
| `rates` | array | Rates that make up `price` |
| `rates[].room_id` | string | ID of the room the rate is for |
| `rates[].occupancy` | integer | Number of guests the rate is for |
| `rates[].price` | number | Price of the rate for the stay |
| `rates[].currency` | string | Currency code of the rate's `price` |
| `rates[].free_cancellation_until` | string | Date and time until which cancellation is free (UTC) |
| `rates[].availability_message` | string | Rooms left at the price, as displayed (e.g. `We have 1 left at this price`) |
| `rates[].meal_plan` | string | Meal plan as displayed (e.g. `Breakfast included`) |
| `rates[].is_breakfast_included` | boolean | Whether breakfast is included in the price |
| `price` | number | Total price for the stay |
| `currency` | string | Currency code of the price |
| `meal_plan` | string | Meal plan as displayed (e.g. `Breakfast included`) |
| `is_breakfast_included` | boolean | Whether breakfast is included in the price |
| `charges_info` | string | Note on taxes and fees shown with the price (e.g. `Includes taxes and fees`) |
| `original_price` | number | Price for the stay before discounts |
| `discounts` | array | Discounts applied to the price |
| `discounts[].description` | string | Discount description |
| `discounts[].amount` | number | Amount taken off the price of the stay |
| `discounts[].name` | string | Discount name (e.g. `Genius discount`) |
| `discounts[].discount_id` | string | Discount ID (e.g. `genius_discount_10`) |
| `price_conditions` | array | Conditions of the price: `genius_sign_in` (Genius member rate), `pay_online` (paid online) |
| `price_without_genius` | number | Price for the stay without the Genius discount |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/booking/hotel/availability?url=5976188&check_in=2027-02-10&check_out=2027-02-14" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/booking/hotel/availability",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "5976188", "check_in": "2027-02-10", "check_out": "2027-02-14"}
)
print(response.json())
```

## Example Response

```json
{
  "hotel_id": 5976188,
  "name": "Select Liberdade",
  "check_in": "2027-02-10",
  "check_out": "2027-02-14",
  "is_available": true,
  "is_sold_out": false,
  "sold_out_message": null,
  "rates": [
    {
      "room_id": "597618805",
      "occupancy": 2,
      "price": 322.56,
      "currency": "EUR",
      "free_cancellation_until": null,
      "availability_message": "We have 3 left at this price",
      "meal_plan": null,
      "is_breakfast_included": false
    }
  ],
  "price": 322.56,
  "currency": "EUR",
  "meal_plan": null,
  "is_breakfast_included": false,
  "charges_info": "Includes taxes and fees",
  "original_price": 390.71,
  "discounts": [
    {
      "description": "Get this Genius member rate if you sign in or join Genius for free.",
      "amount": 35.8700000000001,
      "name": "Genius discount",
      "discount_id": "genius_discount_10"
    },
    {
      "description": "You’re getting a reduced rate because this property is offering a discount.",
      "amount": 32.2800000000001,
      "name": "Bonus savings",
      "discount_id": "basic-deal"
    }
  ],
  "price_conditions": [
    "genius_sign_in"
  ],
  "price_without_genius": 358.43
}
```
