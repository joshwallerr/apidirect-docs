# Tripadvisor Restaurant Search

Get the restaurants in a city or region on Tripadvisor by its page URL or ID. Returns each restaurant's rating, review count, ranking, price level, cuisines, opening status, address, coordinates, phone number and menu URL. Filter by cuisine and price level, and sort by featured or highest rated.

## Endpoint

```
GET /v1/tripadvisor/restaurants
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
| `cuisine_id` | No | Comma-separated Tripadvisor cuisine IDs (e.g. `4617` for Italian) |
| `price_level` | No | Price levels to include, comma-separated: cheap_eats, mid_range, fine_dining |
| `sort_by` | No | Sort order: featured (default), highest_rated |
| `page` | No | Page number, 1-333 (default: 1). Each page returns up to 30 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `restaurants` | array | Array of restaurants |
| `restaurants[].location_id` | string | Tripadvisor location ID |
| `restaurants[].name` | string | Restaurant name |
| `restaurants[].rating` | number | Average rating out of 5 |
| `restaurants[].review_count` | integer | Number of reviews |
| `restaurants[].ranking_text` | string | Ranking in its area as displayed (e.g. `#4 of 358 Coffee & Tea Spots in Lisbon`) |
| `restaurants[].price_level` | string | Price level, from one to four dollar signs |
| `restaurants[].cuisines` | array | Cuisines served (e.g. `Portuguese`, `Seafood`) |
| `restaurants[].establishment_types` | array | Types of establishment (e.g. `Restaurants`, `Bakeries`) |
| `restaurants[].open_status` | string | Opening status as displayed (e.g. `Open now`, `Closes in 34 min`) |
| `restaurants[].address` | string | Full address |
| `restaurants[].zipcode` | string | Postal code |
| `restaurants[].country` | string | Country name |
| `restaurants[].latitude` | number | Latitude |
| `restaurants[].longitude` | number | Longitude |
| `restaurants[].phone_number` | string | Phone number |
| `restaurants[].menu_url` | string | URL of the restaurant's menu |
| `restaurants[].has_delivery` | boolean | Whether the restaurant offers delivery |
| `restaurants[].has_reservation` | boolean | Whether the restaurant takes reservations |
| `restaurants[].travelers_choice_award` | string | Travelers' Choice award held (e.g. `Travelers' Choice 2026`) |
| `restaurants[].image_url` | string | Main image URL |
| `restaurants[].url` | string | Tripadvisor page URL |
| `restaurants[].position` | integer | Position in the full list of results, starting at 1 |
| `sort_by` | string | Sort order used |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tripadvisor/restaurants?geo_id=189158" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tripadvisor/restaurants",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"geo_id": "189158"}
)
print(response.json())
```

## Example Response

```json
{
  "restaurants": [
    {
      "location_id": "10165458",
      "name": "Fábrica da Nata - Praça dos Restauradores",
      "rating": 4.6,
      "review_count": 2277,
      "ranking_text": "#6 of 358 Coffee & Tea Spots in Lisbon",
      "price_level": "$",
      "cuisines": [
        "Cafe",
        "European",
        "Portuguese"
      ],
      "establishment_types": [
        "Coffee & Tea",
        "Dessert",
        "Quick Bites"
      ],
      "open_status": "Closed now",
      "address": "Praça dos Restauradores, 62-68, Lisbon 1250-110 Portugal",
      "zipcode": "1250-110",
      "country": "Portugal",
      "latitude": 38.715794,
      "longitude": -9.141104,
      "phone_number": "+351 21 132 5435",
      "menu_url": "https://fabricadanata.pt/#menu",
      "has_delivery": null,
      "has_reservation": null,
      "travelers_choice_award": "Travelers' Choice 2026",
      "image_url": "https://dynamic-media-cdn.tripadvisor.com/media/photo-o/11/5a/ea/e9/fabrica-da-nata-praca.jpg?w=1200&h=-1&s=1",
      "url": "https://www.tripadvisor.com/Restaurant_Review-g189158-d10165458-Reviews-Fabrica_da_Nata_Praca_dos_Restauradores-Lisbon_Lisbon_District_Central_Portugal.html",
      "position": 9
    }
  ],
  "sort_by": "featured",
  "page": 1,
  "count": 30
}
```
