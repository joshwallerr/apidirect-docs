# Zillow Comparable Homes

Get homes comparable to a Zillow property by URL or property ID (zpid). Returns each home's price, beds, baths, size, Zestimate, address, brokerage and distance in miles, plus the key figures of the property itself. A radius sets how far around the property to look.

## Endpoint

```
GET /v1/zillow/property/comps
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
| `url` | Yes | Zillow property URL or property ID (e.g. `29403239`) |
| `radius_deg` | No | Search radius around the property in degrees of latitude and longitude (`0.03` is about 2 miles) (default: 0.03) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `property` | object | The property the homes are compared with |
| `property.zpid` | string | Zillow property ID (zpid) |
| `property.street_address` | string | Street address |
| `property.city` | string | City |
| `property.state` | string | 2-letter state code |
| `property.price` | number | Price shown on Zillow in US dollars: the asking price, the monthly rent or, for a sold home, the sale price |
| `property.zestimate` | integer | Zestimate, Zillow's estimate of the home's market value, in US dollars |
| `property.bedrooms` | integer | Number of bedrooms |
| `property.bathrooms` | number | Number of bathrooms |
| `property.sqft` | integer | Living area in square feet |
| `property.latitude` | number | Latitude |
| `property.longitude` | number | Longitude |
| `comps` | array | Array of comparable homes |
| `comps[].zpid` | string | Zillow property ID (zpid) |
| `comps[].url` | string | Property page URL |
| `comps[].price` | number | Price shown on Zillow in US dollars: the asking price, the monthly rent or, for a sold home, the sale price |
| `comps[].price_text` | string | Price as displayed |
| `comps[].status` | string | Listing status (e.g. `FOR_SALE`, `RECENTLY_SOLD`) |
| `comps[].status_text` | string | Label on the listing (e.g. `Active`, `House for sale`, `Sold`) |
| `comps[].home_type` | string | Home type (e.g. `SINGLE_FAMILY`, `CONDO`, `TOWNHOUSE`) |
| `comps[].bedrooms` | number | Number of bedrooms |
| `comps[].bathrooms` | number | Number of bathrooms |
| `comps[].sqft` | number | Living area in square feet |
| `comps[].lot_sqft` | number | Lot size in square feet |
| `comps[].zestimate` | integer | Zestimate, Zillow's estimate of the home's market value, in US dollars |
| `comps[].rent_zestimate` | integer | Rent Zestimate, Zillow's estimate of the monthly rent, in US dollars |
| `comps[].tax_assessed_value` | number | Tax assessed value in US dollars |
| `comps[].days_on_market` | integer | Number of days on Zillow, or days since the sale for a sold home |
| `comps[].street_address` | string | Street address |
| `comps[].city` | string | City |
| `comps[].state` | string | 2-letter state code |
| `comps[].zipcode` | string | ZIP code |
| `comps[].address` | string | Full address |
| `comps[].latitude` | number | Latitude |
| `comps[].longitude` | number | Longitude |
| `comps[].broker_name` | string | Name of the listing brokerage |
| `comps[].is_showcase` | boolean | Whether the listing is a Zillow Showcase listing |
| `comps[].images` | array | Photo URLs |
| `comps[].is_building` | boolean | Whether the row is an apartment building with several units |
| `comps[].distance_miles` | number | Distance from the home in miles |
| `comps[].sold_price` | number | Sale price in US dollars |
| `comps[].sold_date` | string | Date the home was sold |
| `status` | string | Listing status of the comparable homes (`for_sale` or `sold`) |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/zillow/property/comps?url=https%3A%2F%2Fwww.zillow.com%2Fhomedetails%2F4205-Avenue-B-Austin-TX-78751%2F29403239_zpid%2F" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/zillow/property/comps",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.zillow.com/homedetails/4205-Avenue-B-Austin-TX-78751/29403239_zpid/"}
)
print(response.json())
```

## Example Response

```json
{
  "property": {
    "zpid": "29403239",
    "street_address": "4205 Avenue B",
    "city": "Austin",
    "state": "TX",
    "price": 465000,
    "zestimate": 455000,
    "bedrooms": 3,
    "bathrooms": 3,
    "sqft": 1438,
    "latitude": 30.306969,
    "longitude": -97.73291
  },
  "comps": [
    {
      "zpid": "29406671",
      "url": "https://www.zillow.com/homedetails/5310-Bennett-Ave-Austin-TX-78751/29406671_zpid/",
      "price": 499000.0,
      "price_text": "$499,000",
      "status": "FOR_SALE",
      "status_text": "Active",
      "home_type": "SINGLE_FAMILY",
      "bedrooms": 3.0,
      "bathrooms": 1.0,
      "sqft": 1086.0,
      "lot_sqft": 7261.452,
      "zestimate": 487000,
      "rent_zestimate": 2476,
      "tax_assessed_value": 411953.0,
      "days_on_market": 7,
      "street_address": "5310 Bennett Ave",
      "city": "Austin",
      "state": "TX",
      "zipcode": "78751",
      "address": "5310 Bennett Ave, Austin, TX 78751",
      "latitude": 30.313965,
      "longitude": -97.71192,
      "broker_name": "Orchard Brokerage",
      "is_showcase": false,
      "images": [
        "https://photos.zillowstatic.com/fp/366844e93d25245c6f58496393bc6cf4-p_e.jpg"
      ],
      "is_building": false,
      "distance_miles": 1.342,
      "sold_price": null,
      "sold_date": null
    },
    {
      "zpid": "29405614",
      "url": "https://www.zillow.com/homedetails/1308-Broadmoor-Dr-Austin-TX-78723/29405614_zpid/",
      "price": 545000.0,
      "price_text": "$545,000",
      "status": "FOR_SALE",
      "status_text": "Active",
      "home_type": "SINGLE_FAMILY",
      "bedrooms": 3.0,
      "bathrooms": 2.0,
      "sqft": 1372.0,
      "lot_sqft": 7509.744,
      "zestimate": 536100,
      "rent_zestimate": 2368,
      "tax_assessed_value": 339509.0,
      "days_on_market": 238,
      "street_address": "1308 Broadmoor Dr",
      "city": "Austin",
      "state": "TX",
      "zipcode": "78723",
      "address": "1308 Broadmoor Dr, Austin, TX 78723",
      "latitude": 30.309439,
      "longitude": -97.703636,
      "broker_name": "DDFW Realty",
      "is_showcase": false,
      "images": [
        "https://photos.zillowstatic.com/fp/5ab6b7921d62ef282c2923ed74e864d5-p_e.jpg"
      ],
      "is_building": false,
      "distance_miles": 1.755,
      "sold_price": null,
      "sold_date": null
    }
  ],
  "status": "for_sale",
  "count": 81
}
```
