# Zillow Market Trends

Get Zillow housing market figures for a city, ZIP code, neighborhood or county. Returns the typical home value and rent, median sale and list prices, homes for sale, days to pending and the share sold above list price.

## Endpoint

```
GET /v1/zillow/market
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
| `location` | Yes | City, ZIP code, neighborhood or county (e.g. `Austin, TX`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `market` | object | Market figures for the location |
| `market.zhvi` | integer | Zillow Home Value Index (ZHVI), the typical home value, in US dollars |
| `market.zhvi_as_of` | string | Date of the `zhvi` figure |
| `market.zhvi_yoy_change` | number | Change in `zhvi` over the past year, as a fraction (`-0.03` is a 3 percent fall) |
| `market.median_sale_price` | number | Median sale price in US dollars |
| `market.median_list_price` | number | Median list price in US dollars |
| `market.for_sale_inventory` | integer | Number of homes for sale |
| `market.days_to_pending` | integer | Typical number of days from listing to pending sale |
| `market.sold_above_list_share` | number | Share of homes sold above their list price, as a fraction from 0 to 1 |
| `market.zori` | integer | Zillow Observed Rent Index (ZORI), the typical monthly rent, in US dollars |
| `market.zori_as_of` | string | Date of the `zori` figure |
| `region_id` | integer | Zillow region ID of the location |
| `region_type` | string | Location type (e.g. `city`, `zipcode`, `borough`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/zillow/market?location=Austin%2C%20TX" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/zillow/market",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"location": "Austin, TX"}
)
print(response.json())
```

## Example Response

```json
{
  "market": {
    "zhvi": 483245,
    "zhvi_as_of": "2026-11-30",
    "zhvi_yoy_change": -0.02801030454557696,
    "median_sale_price": 563333,
    "median_list_price": 518333,
    "for_sale_inventory": 4706,
    "days_to_pending": 67,
    "sold_above_list_share": 0.10080190289077055,
    "zori": 1549,
    "zori_as_of": "2026-11-30"
  },
  "region_id": 10221,
  "region_type": "city"
}
```
