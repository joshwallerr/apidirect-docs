# Zillow Search by URL

Run a Zillow search from its URL. Pass the URL of a Zillow results page, with the location and filters it contains, and get the matching homes with price, beds, baths, size, Zestimate, rent range and coordinates.

## Endpoint

```
GET /v1/zillow/properties/by-url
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
| `url` | Yes | URL of a Zillow results page (e.g. `https://www.zillow.com/austin-tx/rentals/`) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 41 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `properties` | array | Array of matching properties |
| `properties[].zpid` | string | Zillow property ID (zpid), or a building key such as `30.38108--97.64901` when the row is an apartment building |
| `properties[].url` | string | Property page URL |
| `properties[].price` | number | Price shown on Zillow in US dollars: the asking price, the monthly rent or, for a sold home, the sale price |
| `properties[].price_text` | string | Price as displayed |
| `properties[].status` | string | Listing status (e.g. `FOR_SALE`, `FOR_RENT`, `RECENTLY_SOLD`) |
| `properties[].status_text` | string | Label on the listing (e.g. `Active`, `New construction`, `Sold`), or the building name for an apartment building |
| `properties[].home_type` | string | Home type (e.g. `SINGLE_FAMILY`, `CONDO`, `TOWNHOUSE`) |
| `properties[].bedrooms` | number | Number of bedrooms |
| `properties[].bathrooms` | number | Number of bathrooms |
| `properties[].sqft` | number | Living area in square feet |
| `properties[].lot_sqft` | number | Lot size in square feet |
| `properties[].zestimate` | integer | Zestimate, Zillow's estimate of the home's market value, in US dollars |
| `properties[].rent_zestimate` | integer | Rent Zestimate, Zillow's estimate of the monthly rent, in US dollars |
| `properties[].tax_assessed_value` | number | Tax assessed value in US dollars |
| `properties[].days_on_market` | integer | Number of days on Zillow, or days since the sale for a sold home |
| `properties[].street_address` | string | Street address |
| `properties[].city` | string | City |
| `properties[].state` | string | 2-letter state code |
| `properties[].zipcode` | string | ZIP code |
| `properties[].address` | string | Full address |
| `properties[].latitude` | number | Latitude |
| `properties[].longitude` | number | Longitude |
| `properties[].broker_name` | string | Name of the listing brokerage |
| `properties[].is_showcase` | boolean | Whether the listing is a Zillow Showcase listing |
| `properties[].images` | array | Photo URLs |
| `properties[].is_building` | boolean | Whether the row is an apartment building with several units |
| `properties[].building_id` | integer | Zillow building ID |
| `properties[].building_name` | string | Name of the apartment building |
| `properties[].units` | array | Units for rent in the building, one row per bedroom count |
| `properties[].units[].bedrooms` | integer | Number of bedrooms, `0` for a studio |
| `properties[].units[].rent_from` | integer | Lowest monthly rent for that bedroom count, in US dollars |
| `properties[].units[].rent_text` | string | Lowest monthly rent as displayed |
| `properties[].units[].is_room_share` | boolean | Whether the rent is for a room in a shared unit |
| `properties[].units_available` | integer | Number of units available in the building |
| `properties[].rent_min` | number | Lowest monthly rent in the building, in US dollars |
| `properties[].rent_max` | number | Highest monthly rent in the building, in US dollars |
| `properties[].bedrooms_min` | integer | Fewest bedrooms in the building's units, `0` for a studio |
| `properties[].bedrooms_max` | integer | Most bedrooms in the building's units |
| `properties[].sold_price` | number | Sale price in US dollars |
| `properties[].sold_date` | string | Date the home was sold |
| `map_pins` | array | Array of map pins for the matching properties |
| `map_pins[].zpid` | string | Zillow property ID (zpid) of the pin |
| `map_pins[].latitude` | number | Latitude |
| `map_pins[].longitude` | number | Longitude |
| `map_pins[].price_text` | string | Price as displayed |
| `total` | integer | Total number of matching properties |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/zillow/properties/by-url?url=https%3A%2F%2Fwww.zillow.com%2Faustin-tx%2Frentals%2F" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/zillow/properties/by-url",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.zillow.com/austin-tx/rentals/"}
)
print(response.json())
```

## Example Response

```json
{
  "properties": [
    {
      "zpid": "30.450678--97.74993",
      "url": "https://www.zillow.com/apartments/austin-tx/oakville-apartments/5Xhst6/",
      "price": null,
      "price_text": null,
      "status": "FOR_RENT",
      "status_text": "Oakville Apartments",
      "home_type": null,
      "bedrooms": null,
      "bathrooms": null,
      "sqft": null,
      "lot_sqft": null,
      "zestimate": null,
      "rent_zestimate": null,
      "tax_assessed_value": null,
      "days_on_market": null,
      "street_address": "7011 W  Parmer Ln   Apt 1626",
      "city": "Austin",
      "state": "TX",
      "zipcode": "78729",
      "address": "7011 W Parmer Ln, Austin, TX",
      "latitude": 30.450678,
      "longitude": -97.74993,
      "broker_name": null,
      "is_showcase": false,
      "images": [
        "https://photos.zillowstatic.com/fp/469e4fbe557b64dae30a6a7351a27f33-p_e.jpg"
      ],
      "is_building": true,
      "building_id": 1001413592,
      "building_name": "Oakville Apartments",
      "units": [
        {
          "bedrooms": 1,
          "rent_from": 1142,
          "rent_text": "$1,142+",
          "is_room_share": false
        },
        {
          "bedrooms": 2,
          "rent_from": 1408,
          "rent_text": "$1,408+",
          "is_room_share": false
        }
      ],
      "units_available": 43,
      "rent_min": 984.0,
      "rent_max": 2350.0,
      "bedrooms_min": 1,
      "bedrooms_max": 4,
      "sold_price": null,
      "sold_date": null
    }
  ],
  "map_pins": [
    {
      "zpid": "2081452247",
      "latitude": 30.334148,
      "longitude": -97.71414,
      "price_text": "$895/mo"
    },
    {
      "zpid": "454102799",
      "latitude": 30.281162,
      "longitude": -97.75551,
      "price_text": "$1,359/mo"
    }
  ],
  "total": 23470,
  "pages": 1,
  "count": 41
}
```
