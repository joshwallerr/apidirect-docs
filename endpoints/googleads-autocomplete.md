# Google Ads Transparency Advertiser Autocomplete

Look up advertisers and domains in Google's Ads Transparency Center from a full or partial name. Returns matching advertisers with their ID, country, verification status and approximate number of ads, plus matching domains.

## Endpoint

```
GET /v1/googleads/autocomplete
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
| `query` | Yes | Advertiser name or domain, in full or in part |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `advertisers` | array | Array of matching advertisers |
| `advertisers[].advertiser_id` | string | Advertiser ID (e.g. `AR16735076323512287233`) |
| `advertisers[].name` | string | Advertiser name |
| `advertisers[].country` | string | Country the advertiser is based in, as a 2-letter code |
| `advertisers[].ads_count_min` | integer | Low end of the advertiser's approximate number of ads |
| `advertisers[].ads_count_max` | integer | High end of the advertiser's approximate number of ads |
| `advertisers[].is_verified` | boolean | Whether the advertiser's identity is verified |
| `advertisers[].advertiser_url` | string | URL of the advertiser's page in the Ads Transparency Center |
| `domains` | array | Array of matching domains |
| `domains[].domain` | string | Domain name (e.g. `nike.com`) |
| `query` | string | Text searched for |
| `count` | integer | Number of advertisers returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googleads/autocomplete?query=nike" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googleads/autocomplete",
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
      "country": "BG",
      "ads_count_min": 10,
      "ads_count_max": 10,
      "is_verified": true,
      "advertiser_url": "https://adstransparency.google.com/advertiser/AR13536189912721653761"
    },
    {
      "advertiser_id": "AR00337221161131704321",
      "name": "Nikena",
      "country": "BG",
      "ads_count_min": 21,
      "ads_count_max": 21,
      "is_verified": true,
      "advertiser_url": "https://adstransparency.google.com/advertiser/AR00337221161131704321"
    }
  ],
  "domains": [
    {
      "domain": "nike.cl"
    },
    {
      "domain": "nike.sk"
    }
  ],
  "query": "nike",
  "count": 50
}
```
