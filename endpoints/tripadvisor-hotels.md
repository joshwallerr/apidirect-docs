# Tripadvisor Hotel Search

Get the hotels in a city or region on Tripadvisor by its page URL or ID. Returns each hotel's rating, review count, ranking, nightly price, address, coordinates, phone number and amenities. Filter by rating, nightly price and Travelers' Choice award, and sort by traveler ranking, value, price or distance.

## Endpoint

```
GET /v1/tripadvisor/hotels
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
| `geo_id` | Yes | Tripadvisor city page URL, or city or region ID (e.g. `189158`) |
| `min_rating` | No | Lowest average rating to include, 1-5 |
| `min_price` | No | Lowest nightly price to include, in USD |
| `max_price` | No | Highest nightly price to include, in USD |
| `travelers_choice` | No | Set to true to return only Travelers' Choice award winners |
| `sort_by` | No | Sort order: traveler_ranked (default), best_value, lowest_price, distance |
| `page` | No | Page number, 1-100 (default: 1). Each page returns up to 30 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `hotels` | array | Array of hotels |
| `hotels[].location_id` | string | Tripadvisor location ID |
| `hotels[].name` | string | Hotel name |
| `hotels[].rating` | number | Average rating out of 5 |
| `hotels[].review_count` | integer | Number of reviews |
| `hotels[].ranking_text` | string | Ranking in its area as displayed (e.g. `#1 of 374 hotels in Lisbon`) |
| `hotels[].ranking_position` | integer | Position number in the area's hotel ranking |
| `hotels[].price_text` | string | Nightly price as displayed, in USD |
| `hotels[].price_from_usd` | number | Low end of the hotel's nightly price range, in USD |
| `hotels[].accommodation_type` | string | Type of accommodation (e.g. `Hotel`, `Boutique Hotel`) |
| `hotels[].address` | string | Full address |
| `hotels[].city` | string | City name |
| `hotels[].neighborhood` | string | Neighborhood name |
| `hotels[].latitude` | number | Latitude |
| `hotels[].longitude` | number | Longitude |
| `hotels[].phone_number` | string | Phone number |
| `hotels[].amenities` | array | Amenities (e.g. `Pool`, `Free Wifi`) |
| `hotels[].description` | string | Short description of the hotel |
| `hotels[].image_url` | string | Main image URL |
| `hotels[].url` | string | Tripadvisor page URL |
| `sort_by` | string | Sort order used |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tripadvisor/hotels?geo_id=189158" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tripadvisor/hotels",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"geo_id": "189158"}
)
print(response.json())
```

## Example Response

```json
{
  "hotels": [
    {
      "location_id": "13402042",
      "name": "Hotel Da Baixa",
      "rating": 4.9,
      "review_count": 3594,
      "ranking_text": "#1 of 373 hotels in Lisbon",
      "ranking_position": 1,
      "price_text": "$121",
      "price_from_usd": 140,
      "accommodation_type": "Hotel",
      "address": "Rua da Prata 231, Lisbon 1100-417 Portugal",
      "city": "Lisbon",
      "neighborhood": "Baixa",
      "latitude": 38.712166,
      "longitude": -9.137548,
      "phone_number": "+351 21 012 7450",
      "amenities": [
        "Restaurant",
        "Bar/Lounge",
        "Air conditioning",
        "Airport transportation"
      ],
      "description": "Centrally located near landmarks, shopping, dining, and vibrant city life, this hotel offers exceptional service, comfortable rooms, and a standout complimentary walking tour with local insights and history. Warm hospitality and an on-site restaurant make it a top choice for exploring the city.",
      "image_url": "https://media-cdn.tripadvisor.com/media/photo-m/1280/1c/fc/df/29/hotel-da-baixa.jpg",
      "url": "https://www.tripadvisor.com/Hotel_Review-g189158-d13402042-Reviews-Hotel_Da_Baixa-Lisbon_Lisbon_District_Central_Portugal.html"
    }
  ],
  "sort_by": "traveler_ranked",
  "page": 1,
  "count": 30
}
```
