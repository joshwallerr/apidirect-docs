# Tripadvisor Attraction Search

Get the attractions in a city or region on Tripadvisor by its page URL or ID. Returns each attraction's rating, review count, categories, description, lowest ticket price, opening status and Travelers' Choice award. Filter by category, rating and award, and sort by traveler favorites or traveler ranking.

## Endpoint

```
GET /v1/tripadvisor/attractions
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
| `category_id` | No | Comma-separated Tripadvisor attraction category IDs (e.g. `49` for museums) |
| `min_rating` | No | Lowest average rating to include, 2-5 |
| `travelers_choice` | No | Set to true to return only Travelers' Choice award winners |
| `sort_by` | No | Sort order: traveler_favorites (default), traveler_ranked |
| `page` | No | Page number, 1-100 (default: 1). Each page returns up to 30 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `attractions` | array | Array of attractions |
| `attractions[].location_id` | string | Tripadvisor location ID |
| `attractions[].name` | string | Attraction name |
| `attractions[].rating` | number | Average rating out of 5 |
| `attractions[].review_count` | integer | Number of reviews |
| `attractions[].categories` | array | Attraction categories (e.g. `Art Museums`, `Bridges`) |
| `attractions[].description` | string | Description of the attraction |
| `attractions[].min_ticket_price` | number | Lowest ticket price, in USD |
| `attractions[].open_status` | string | Opening status as displayed (e.g. `Open now`, `Closes in 34 min`) |
| `attractions[].travelers_choice_award` | string | Travelers' Choice award held (e.g. `Travelers' Choice 2026`) |
| `attractions[].image_url` | string | Main image URL |
| `attractions[].url` | string | Tripadvisor page URL |
| `attractions[].position` | integer | Position in the full list of results, starting at 1 |
| `sort_by` | string | Sort order used |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tripadvisor/attractions?geo_id=189158" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tripadvisor/attractions",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"geo_id": "189158"}
)
print(response.json())
```

## Example Response

```json
{
  "attractions": [
    {
      "location_id": "195649",
      "name": "Alfama",
      "rating": 4.5,
      "review_count": 21498,
      "categories": [
        "Neighborhoods"
      ],
      "description": "Wonderful sights delight walkers at every turn in this culturally rich and charming part of Lisbon, which through its architecture reminds visitors of its Visigothic roots, Arabic influence and fishing port heritage.",
      "min_ticket_price": 33.47,
      "open_status": null,
      "travelers_choice_award": "Travelers' Choice Best of the Best 2026",
      "image_url": "https://dynamic-media-cdn.tripadvisor.com/media/photo-o/1b/4b/64/07/miradouro-de-santa-luzia.jpg?w=1200&h=-1&s=1",
      "url": "https://www.tripadvisor.com/Attraction_Review-g189158-d195649-Reviews-Alfama-Lisbon_Lisbon_District_Central_Portugal.html",
      "position": 1
    },
    {
      "location_id": "195318",
      "name": "Jerónimos Monastery",
      "rating": 4.5,
      "review_count": 33214,
      "categories": [
        "Historic Sites",
        "Architectural Buildings"
      ],
      "description": "No expense was spared when they built this masterpiece of Manueline and Gothic architecture in 1502, which was inspired by Vasco da Gama who is buried here with other great navigators of the past.",
      "min_ticket_price": 32.36,
      "open_status": null,
      "travelers_choice_award": null,
      "image_url": "https://dynamic-media-cdn.tripadvisor.com/media/photo-o/0f/f5/2d/55/mosteiro-dos-jeronimos.jpg?w=1200&h=-1&s=1",
      "url": "https://www.tripadvisor.com/Attraction_Review-g189158-d195318-Reviews-Jeronimos_Monastery-Lisbon_Lisbon_District_Central_Portugal.html",
      "position": 3
    }
  ],
  "sort_by": "traveler_favorites",
  "page": 1,
  "count": 30
}
```
