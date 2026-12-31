# Tripadvisor Location Search

Search Tripadvisor by keyword for cities and regions, hotels, restaurants, attractions and tours. Returns each location's ID, type, rating, review count, parent area, description, image and page URL. Filter by location type.

## Endpoint

```
GET /v1/tripadvisor/locations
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
| `query` | Yes | Search keyword, such as the name of a city, hotel, restaurant or attraction |
| `type` | No | Type of location to return, where geo is a place such as a city or region: all (default), geo, hotel, restaurant, attraction, tour |
| `page` | No | Page number, 1-101 (default: 1). Each page returns up to 10 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `locations` | array | Array of matching locations |
| `locations[].location_id` | string | Tripadvisor location ID |
| `locations[].name` | string | Location name |
| `locations[].type` | string | Location type: `geo` (a place such as a city or region), `hotel`, `restaurant`, `attraction` or `tour` |
| `locations[].rating` | number | Average rating out of 5 |
| `locations[].review_count` | integer | Number of reviews |
| `locations[].parent_name` | string | Name of the area the location is in (e.g. `Lisbon, Portugal`) |
| `locations[].description` | string | Description of the location |
| `locations[].image_url` | string | Main image URL |
| `locations[].url` | string | Tripadvisor page URL |
| `query` | string | Search keyword |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tripadvisor/locations?query=lisbon" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tripadvisor/locations",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "lisbon"}
)
print(response.json())
```

## Example Response

```json
{
  "locations": [
    {
      "location_id": "17590955",
      "name": "True Private Tuk Tuk Tour: Discover Lisbon with a Local!",
      "type": "tour",
      "rating": 5,
      "review_count": 8542,
      "parent_name": "Lisbon, Portugal",
      "description": "Go beyond traditional sightseeing tours and fall in love with Lisbon's charm on this private electric TukTuk tour. In just a few hours, cover the historic center of Lisbon and the historic Belem district without breaking a sweat. Immerse yourself in the city's rich history as your local guide takes you past top landmarks like the Senhora do Monte viewpoint, Jerónimos Monastery, and much more on a tour that combines authentic connection with a bit of adventure.",
      "image_url": "https://dynamic-media-cdn.tripadvisor.com/media/photo-o/32/99/63/33/caption.jpg?w=720&h=480&s=1",
      "url": "https://www.tripadvisor.com/AttractionProductReview-g189158-d17590955-True_Private_Tuk_Tuk_Tour_Discover_Lisbon_with_a_Local-Lisbon_Lisbon_District_Cent.html"
    }
  ],
  "query": "lisbon",
  "page": 1,
  "count": 10
}
```
