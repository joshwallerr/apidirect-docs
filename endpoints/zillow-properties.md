# Zillow Property Search

Search Zillow homes for sale, for rent or recently sold by city, ZIP code, neighborhood, county or street address. Returns price, beds, baths, size, Zestimate, days on Zillow and brokerage. Filters by price, beds, baths, home type, size, lot size, year built, HOA fee and keywords.

## Endpoint

```
GET /v1/zillow/properties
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
| `location` | Yes | City, ZIP code, neighborhood, county or street address (e.g. `Austin, TX`) |
| `status` | No | Listing status to search: for_sale (default), for_rent, sold |
| `min_price` | No | Lowest price to include, in US dollars |
| `max_price` | No | Highest price to include, in US dollars |
| `min_bedrooms` | No | Minimum number of bedrooms |
| `min_bathrooms` | No | Minimum number of bathrooms |
| `home_type` | No | Home types to include, comma-separated: house, condo, townhouse, multi_family, land, manufactured, apartment |
| `min_sqft` | No | Minimum living area in square feet |
| `max_sqft` | No | Maximum living area in square feet |
| `min_lot_sqft` | No | Minimum lot size in square feet |
| `max_lot_sqft` | No | Maximum lot size in square feet |
| `min_year_built` | No | Earliest year built (e.g. `2010`) |
| `max_year_built` | No | Latest year built (e.g. `2024`) |
| `max_hoa_fee` | No | Highest HOA fee to include, in US dollars a month |
| `max_days_on_market` | No | Maximum number of days on Zillow (e.g. `7`) |
| `keywords` | No | Words to look for in the listing (e.g. `pool`) |
| `sort_by` | No | Sort order: relevance (default), highest_price, lowest_price, highest_zestimate, lowest_zestimate |
| `sold_within` | No | How far back to look for sold homes, used with `status=sold`: 6m, 12m (default), 24m, 36m |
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
| `properties[].price_unavailable_reason` | string | Reason code when a sold home has no price (e.g. `non_disclosure_state`) |
| `map_pins` | array | Array of map pins for the matching properties |
| `map_pins[].zpid` | string | Zillow property ID (zpid) of the pin |
| `map_pins[].latitude` | number | Latitude |
| `map_pins[].longitude` | number | Longitude |
| `map_pins[].price_text` | string | Price as displayed |
| `address_match` | object | The home matched when `location` is a street address |
| `address_match.zpid` | string | Zillow property ID (zpid) |
| `address_match.address` | string | Full address |
| `address_match.address_type` | string | Type of address matched (e.g. `forsale_address`) |
| `address_match.latitude` | number | Latitude |
| `address_match.longitude` | number | Longitude |
| `address_match.search_box` | object | Map area searched around the matched home |
| `address_match.search_box.west` | number | Longitude of the western edge |
| `address_match.search_box.east` | number | Longitude of the eastern edge |
| `address_match.search_box.south` | number | Latitude of the southern edge |
| `address_match.search_box.north` | number | Latitude of the northern edge |
| `total` | integer | Total number of matching properties |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/zillow/properties?location=Austin%2C%20TX" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/zillow/properties",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"location": "Austin, TX"}
)
print(response.json())
```

## Example Response

```json
{
  "properties": [
    {
      "zpid": "29434579",
      "url": "https://www.zillow.com/homedetails/1101-Silverton-Ct-Austin-TX-78753/29434579_zpid/",
      "price": 299000.0,
      "price_text": "$299,000",
      "status": "FOR_SALE",
      "status_text": "Active",
      "home_type": "SINGLE_FAMILY",
      "bedrooms": 3.0,
      "bathrooms": 3.0,
      "sqft": 1328.0,
      "lot_sqft": 7840.8,
      "zestimate": 296000,
      "rent_zestimate": 2121,
      "tax_assessed_value": 278253.0,
      "days_on_market": 109,
      "street_address": "1101 Silverton Ct",
      "city": "Austin",
      "state": "TX",
      "zipcode": "78753",
      "address": "1101 Silverton Ct, Austin, TX 78753",
      "latitude": 30.384905,
      "longitude": -97.66158,
      "broker_name": "Sprout Realty",
      "is_showcase": true,
      "images": [
        "https://photos.zillowstatic.com/fp/8c39775c61383a44fe29c4878a34efbf-p_e.jpg"
      ],
      "is_building": false,
      "building_id": null,
      "building_name": null,
      "units": [],
      "units_available": null,
      "rent_min": null,
      "rent_max": null,
      "bedrooms_min": null,
      "bedrooms_max": null,
      "sold_price": null,
      "sold_date": null,
      "price_unavailable_reason": null
    }
  ],
  "map_pins": [
    {
      "zpid": "29430368",
      "latitude": 30.368814,
      "longitude": -97.68911,
      "price_text": "$195,000"
    },
    {
      "zpid": "29403239",
      "latitude": 30.306969,
      "longitude": -97.73291,
      "price_text": "$465,000"
    }
  ],
  "address_match": null,
  "total": 4294,
  "sort_by": "relevance",
  "pages": 1,
  "count": 41
}
```
