# Airbnb Location Autocomplete

Get Airbnb location suggestions for a partial place name. Returns each place's name, search text, kind, country code, place ID and bounding box.

## Endpoint

```
GET /v1/airbnb/autocomplete
```

**Price:** $0.004 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.004 |
| 10,001 to 50,000 | $0.003 |
| 50,001 to 250,000 | $0.002 |
| 250,001 to 1,000,000 | $0.0015 |
| Over 1,000,000 | $0.001 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | Yes | Place name or the start of one (e.g. `Lisb`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `suggestions` | array | Array of suggested places |
| `suggestions[].name` | string | Place name as displayed (e.g. `Lisbon, Portugal`) |
| `suggestions[].search_query` | string | Full place name to use as `query` in a listing search |
| `suggestions[].subtitle` | string | Kind of place as displayed (e.g. `Neighborhood`) |
| `suggestions[].type` | string | Suggestion type (e.g. `LOCATION`) |
| `suggestions[].place_id` | string | Place ID (e.g. `ChIJO_PkYRozGQ0R0DaQ5L3rAAQ`) |
| `suggestions[].country_code` | string | Two-letter country code (e.g. `PT`) |
| `suggestions[].place_types` | array | Place categories (e.g. `locality`, `neighborhood`) |
| `suggestions[].bounding_box` | object | Map area the place covers |
| `suggestions[].bounding_box.south` | number | Latitude of the southern edge |
| `suggestions[].bounding_box.west` | number | Longitude of the western edge |
| `suggestions[].bounding_box.north` | number | Latitude of the northern edge |
| `suggestions[].bounding_box.east` | number | Longitude of the eastern edge |
| `query` | string | Location text searched |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/airbnb/autocomplete?query=Lisb" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/airbnb/autocomplete",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "Lisb"}
)
print(response.json())
```

## Example Response

```json
{
  "suggestions": [
    {
      "name": "Alfama",
      "search_query": "Alfama, Lisbon, Portugal",
      "subtitle": "Neighborhood",
      "type": "LOCATION",
      "place_id": "ChIJtUPuE3Y0GQ0R6INbXk-WNww",
      "country_code": "PT",
      "place_types": [
        "neighborhood",
        "political"
      ],
      "bounding_box": {
        "south": 38.7087114,
        "west": -9.13584,
        "north": 38.7148325,
        "east": -9.1274909
      }
    },
    {
      "name": "Lisbon Baixa",
      "search_query": "Lisbon Baixa, Portugal",
      "subtitle": "Neighborhood",
      "type": "LOCATION",
      "place_id": "ChIJFZeBqXo0GQ0R0XyiA7Fii7U",
      "country_code": "PT",
      "place_types": [
        "neighborhood",
        "political"
      ],
      "bounding_box": {
        "south": 38.7110153197085,
        "west": -9.139691780291503,
        "north": 38.7137132802915,
        "east": -9.136993819708499
      }
    }
  ],
  "query": "Lisb",
  "count": 10
}
```
