# Zillow New Listings

Get the latest new and changed Zillow listings in the US and Canada, newest first. Returns the property ID, URL, address, state, ZIP code, country and change time. Filters by listing category, country, state, ZIP code and start date.

## Endpoint

```
GET /v1/zillow/properties/new
```

**Price:** $0.01 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.01 |
| 10,001 to 50,000 | $0.0085 |
| 50,001 to 250,000 | $0.0075 |
| 250,001 to 1,000,000 | $0.006 |
| Over 1,000,000 | $0.004 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `category` | No | Listing category: for_sale (default), sold, for_rent, new_construction, for_sale_by_owner, auction, pending, other |
| `country` | No | Country of the listings: us, ca |
| `state` | No | 2-letter state or province code (e.g. `TX`) |
| `zipcode` | No | ZIP code or its first digits (e.g. `787`) |
| `start_date` | No | Only return listings changed after this time, as `YYYY-MM-DD` or an ISO 8601 time |
| `page` | No | Page number, 1-50 (default: 1). Each page returns up to 1000 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `properties` | array | Array of listings, newest first |
| `properties[].zpid` | string | Zillow property ID (zpid) |
| `properties[].url` | string | Property page URL |
| `properties[].address` | string | Full address |
| `properties[].state` | string | 2-letter state or province code |
| `properties[].zipcode` | string | ZIP code or Canadian postal code |
| `properties[].country` | string | Country code (`US` or `CA`) |
| `properties[].changed_at` | string | Date and time the listing last changed (UTC) |
| `window` | object | Time span covered by the listings in the category |
| `window.oldest` | string | Date and time of the oldest listing change covered (UTC) |
| `window.newest` | string | Date and time of the newest listing change covered (UTC) |
| `window.is_recent_window` | boolean | Whether the category covers recent changes only, `false` when it covers every listing in the category |
| `total` | integer | Total number of matching listings |
| `has_next_page` | boolean | Whether there are more pages |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/zillow/properties/new?category=for_sale" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/zillow/properties/new",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"category": "for_sale"}
)
print(response.json())
```

## Example Response

```json
{
  "properties": [
    {
      "zpid": "467302371",
      "url": "https://www.zillow.com/homedetails/150-West-St-13-Soledad-CA-93960/467302371_zpid/",
      "address": "150 West St 13 Soledad CA 93960",
      "state": "CA",
      "zipcode": "93960",
      "country": "US",
      "changed_at": "2026-12-29 07:57:00"
    },
    {
      "zpid": "441171935",
      "url": "https://www.zillow.com/homedetails/608-Southview-Ln-Summerville-SC-29486/441171935_zpid/",
      "address": "608 Southview Ln Summerville SC 29486",
      "state": "SC",
      "zipcode": "29486",
      "country": "US",
      "changed_at": "2026-12-29 07:52:00"
    }
  ],
  "window": {
    "oldest": "2026-12-18 20:58:00",
    "newest": "2026-12-29 07:57:00",
    "is_recent_window": true
  },
  "total": 49980,
  "has_next_page": true,
  "page": 1,
  "count": 1000
}
```
