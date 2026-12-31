# Google Ads Transparency Advertiser Search

Search advertisers in Google's Ads Transparency Center by name. Returns each advertiser's ID, name, verified legal name, country and verification status, plus registration details for political advertisers.

## Endpoint

```
GET /v1/googleads/advertisers
```

**Price:** $0.004 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.004 |
| 10,001 to 50,000 | $0.003 |
| 50,001 to 250,000 | $0.002 |
| 250,001 to 1,000,000 | $0.0015 |
| Over 1,000,000 | $0.001 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | Yes | Advertiser name, in full or in part |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 100 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `advertisers` | array | Array of matching advertisers |
| `advertisers[].advertiser_id` | string | Advertiser ID (e.g. `AR16735076323512287233`) |
| `advertisers[].name` | string | Advertiser name |
| `advertisers[].legal_name` | string | Verified legal name of the advertiser |
| `advertisers[].country` | string | Country the advertiser is based in, as a 2-letter code |
| `advertisers[].is_verified` | boolean | Whether the advertiser's identity is verified |
| `advertisers[].advertiser_url` | string | URL of the advertiser's page in the Ads Transparency Center |
| `advertisers[].political` | object | Registration and regions of a political advertiser |
| `advertisers[].political.registration_ids` | array | Registrations of the political advertiser |
| `advertisers[].political.registration_ids[].registration_id` | string | Registration ID (e.g. the US FEC committee ID `C00752584`) |
| `advertisers[].political.registration_ids[].country` | string | Country of the registration, as a 2-letter code |
| `advertisers[].political.country` | string | Country of the political ads verification, as a 2-letter code |
| `advertisers[].political.regions` | array | Countries and territories the advertiser is verified to run political ads in, as 2-letter codes |
| `total` | integer | Approximate number of matching advertisers |
| `has_next_page` | boolean | Whether more results are available |
| `query` | string | Text searched for |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googleads/advertisers?query=nike" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googleads/advertisers",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "nike"}
)
print(response.json())
```

## Example Response

```json
{
  "advertisers": [
    {
      "advertiser_id": "AR13536189912721653761",
      "name": "nikey",
      "legal_name": "nikey",
      "country": "BG",
      "is_verified": true,
      "advertiser_url": "https://adstransparency.google.com/advertiser/AR13536189912721653761",
      "political": null
    },
    {
      "advertiser_id": "AR00337221161131704321",
      "name": "Nikena",
      "legal_name": "Nikena",
      "country": "BG",
      "is_verified": true,
      "advertiser_url": "https://adstransparency.google.com/advertiser/AR00337221161131704321",
      "political": null
    }
  ],
  "total": 170,
  "has_next_page": true,
  "query": "nike",
  "pages": 1,
  "count": 100
}
```
