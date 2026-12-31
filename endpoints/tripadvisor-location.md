# Tripadvisor Location Details

Get a Tripadvisor hotel, restaurant or attraction by page URL or location ID. Returns rating, review count, ranking, description, address, coordinates, contact details, prices, amenities, cuisines, opening hours and photos.

## Endpoint

```
GET /v1/tripadvisor/location
```

**Price:** $0.012 per request
**Free tier:** 20 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.012 |
| 10,001 to 50,000 | $0.011 |
| 50,001 to 250,000 | $0.009 |
| 250,001 to 1,000,000 | $0.0075 |
| Over 1,000,000 | $0.005 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `url` | Yes | Tripadvisor page URL or location ID (e.g. `13402042`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `location` | object | The location |
| `location.location_id` | string | Tripadvisor location ID |
| `location.name` | string | Location name |
| `location.type` | string | Location type (e.g. `hotel`, `restaurant`, `attraction`) |
| `location.rating` | number | Average rating out of 5 |
| `location.review_count` | integer | Number of reviews |
| `location.ranking_text` | string | Ranking in its area as displayed (e.g. `#1 of 374 hotels in Lisbon`) |
| `location.description` | string | Description of the location |
| `location.address` | string | Full address |
| `location.city` | string | City name |
| `location.neighborhoods` | array | Names of the neighborhoods the location is in |
| `location.latitude` | number | Latitude |
| `location.longitude` | number | Longitude |
| `location.phone_number` | string | Phone number |
| `location.website` | string | Website URL |
| `location.email` | string | Email address |
| `location.price_level` | string | Price level, from one to four dollar signs |
| `location.price_min` | number | Low end of the hotel's nightly price range, in USD |
| `location.price_max` | number | High end of the hotel's nightly price range, in USD |
| `location.amenities` | array | Amenities (e.g. `Pool`, `Free Wifi`) |
| `location.open_status` | string | Opening status as displayed (e.g. `Open now`, `Closes in 34 min`) |
| `location.is_closed` | boolean | Whether the location is marked as closed |
| `location.min_ticket_price` | number | Lowest ticket price, in USD |
| `location.ticket_product_count` | integer | Number of ticket products offered for the attraction |
| `location.photo_count` | integer | Number of photos of the location |
| `location.photos` | array | Photo URLs |
| `location.url` | string | Tripadvisor page URL |
| `location.cuisines` | array | Cuisines served (e.g. `Portuguese`, `Seafood`) |
| `location.hours` | object | Opening hours for each day of the week |
| `location.hours.sun` | array | Opening periods on Sunday |
| `location.hours.sun[].open_time` | string | Opening time (e.g. `11:45 AM`) |
| `location.hours.sun[].close_time` | string | Closing time (e.g. `10:00 PM`) |
| `location.hours.mon` | array | Opening periods on Monday |
| `location.hours.mon[].open_time` | string | Opening time (e.g. `11:45 AM`) |
| `location.hours.mon[].close_time` | string | Closing time (e.g. `10:00 PM`) |
| `location.hours.tue` | array | Opening periods on Tuesday |
| `location.hours.tue[].open_time` | string | Opening time (e.g. `11:45 AM`) |
| `location.hours.tue[].close_time` | string | Closing time (e.g. `10:00 PM`) |
| `location.hours.wed` | array | Opening periods on Wednesday |
| `location.hours.wed[].open_time` | string | Opening time (e.g. `11:45 AM`) |
| `location.hours.wed[].close_time` | string | Closing time (e.g. `10:00 PM`) |
| `location.hours.thu` | array | Opening periods on Thursday |
| `location.hours.thu[].open_time` | string | Opening time (e.g. `11:45 AM`) |
| `location.hours.thu[].close_time` | string | Closing time (e.g. `10:00 PM`) |
| `location.hours.fri` | array | Opening periods on Friday |
| `location.hours.fri[].open_time` | string | Opening time (e.g. `11:45 AM`) |
| `location.hours.fri[].close_time` | string | Closing time (e.g. `10:00 PM`) |
| `location.hours.sat` | array | Opening periods on Saturday |
| `location.hours.sat[].open_time` | string | Opening time (e.g. `11:45 AM`) |
| `location.hours.sat[].close_time` | string | Closing time (e.g. `10:00 PM`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tripadvisor/location?url=13402042" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tripadvisor/location",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "13402042"}
)
print(response.json())
```

## Example Response

```json
{
  "location": {
    "location_id": "13402042",
    "name": "Hotel Da Baixa",
    "type": "hotel",
    "rating": 4.9,
    "review_count": 3594,
    "ranking_text": "#1 of 373 hotels in Lisbon",
    "description": "Located in the heart of the city of lisbon - rua da prata - between praca do comercio and praca do rossio, hotel da baixa gets its name from lisbon's most charismatic neighborhood to give you a unique local experience. This boutique hotel results from a connection between a differentiated service excellence, together with the pombalian architectural elements.",
    "address": "Rua da Prata 231, Lisbon 1100-417 Portugal",
    "city": "Lisbon",
    "neighborhoods": [
      "Baixa",
      "Baixa, Rossio & Restauradores"
    ],
    "latitude": 38.712166,
    "longitude": -9.137548,
    "phone_number": null,
    "website": null,
    "email": "geral@hoteldabaixa.com",
    "price_level": null,
    "price_min": 140,
    "price_max": 393,
    "amenities": [
      "Restaurant",
      "Bar/Lounge",
      "Air conditioning",
      "Airport transportation",
      "Family Friendly",
      "Free Wifi"
    ],
    "open_status": null,
    "is_closed": false,
    "min_ticket_price": null,
    "ticket_product_count": null,
    "photo_count": 1939,
    "photos": [
      "https://media-cdn.tripadvisor.com/media/photo-m/1280/1c/fc/df/29/hotel-da-baixa.jpg",
      "https://media-cdn.tripadvisor.com/media/photo-w/1c/fc/df/30/hotel-da-baixa.jpg",
      "https://media-cdn.tripadvisor.com/media/photo-w/1c/fc/df/24/hotel-da-baixa.jpg"
    ],
    "url": "https://www.tripadvisor.com/Hotel_Review-g189158-d13402042-Reviews-Hotel_Da_Baixa-Lisbon_Lisbon_District_Central_Portugal.html",
    "cuisines": null,
    "hours": null
  }
}
```
