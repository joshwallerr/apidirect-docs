# Booking.com Destination Search

Search Booking.com destinations by name: cities, regions, districts, landmarks, airports and hotels. Returns each match's destination ID and type, full name, country, coordinates and image.

## Endpoint

```
GET /v1/booking/destinations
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
| `query` | Yes | Name of the place to look up (e.g. `Lisbon`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `destinations` | array | Array of matching destinations |
| `destinations[].destination_id` | string | Booking.com destination ID |
| `destinations[].destination_type` | string | Destination type: `city`, `region`, `district`, `landmark`, `airport`, `hotel` or `country` |
| `destinations[].label` | string | Full destination name (e.g. `Lisbon, Lisbon Region, Portugal`) |
| `destinations[].name` | string | Destination name |
| `destinations[].region` | string | Wider area the destination is in (e.g. `Lisbon Region, Portugal`) |
| `destinations[].country_code` | string | Two-letter country code |
| `destinations[].latitude` | number | Latitude |
| `destinations[].longitude` | number | Longitude |
| `destinations[].image_url` | string | Image URL |
| `query` | string | Search query used |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/booking/destinations?query=Lisbon" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/booking/destinations",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "Lisbon"}
)
print(response.json())
```

## Example Response

```json
{
  "destinations": [
    {
      "destination_id": "-2167973",
      "destination_type": "city",
      "label": "Lisbon, Lisbon Region, Portugal",
      "name": "Lisbon",
      "region": "Lisbon Region, Portugal",
      "country_code": "pt",
      "latitude": 38.7138328552246,
      "longitude": -9.13931465148926,
      "image_url": "https://cf.bstatic.com/xdata/images/city/square150/999857.jpg?k=babc01f3f5b6b5cc2eea9ecf742e21356d230b18b24aa6e036e63ab496a4cd6d&o="
    },
    {
      "destination_id": "989",
      "destination_type": "district",
      "label": "Lisbon City Centre, Lisbon, Lisbon Region, Portugal",
      "name": "Lisbon City Centre",
      "region": "Lisbon, Lisbon Region, Portugal",
      "country_code": "pt",
      "latitude": 38.7245788574219,
      "longitude": -9.14363288879395,
      "image_url": "https://cf.bstatic.com/xdata/images/district/square150/59982.jpg?k=176d602222cd1d359957c549f138a8cc1046d5147e4ed8830d58284654d503f0&o="
    }
  ],
  "query": "Lisbon",
  "count": 20
}
```
