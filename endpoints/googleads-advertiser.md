# Google Ads Transparency Advertiser Details

Get an advertiser from Google's Ads Transparency Center by URL or advertiser ID. Returns its name, verified legal name, country, verification status and the types of ads it runs.

## Endpoint

```
GET /v1/googleads/advertiser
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
| `url` | Yes | Ads Transparency Center advertiser URL or advertiser ID (e.g. `AR16735076323512287233`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `advertiser` | object | The advertiser |
| `advertiser.advertiser_id` | string | Advertiser ID (e.g. `AR16735076323512287233`) |
| `advertiser.name` | string | Advertiser name |
| `advertiser.legal_name` | string | Verified legal name of the advertiser |
| `advertiser.country` | string | Country the advertiser is based in, as a 2-letter code |
| `advertiser.is_verified` | boolean | Whether the advertiser's identity is verified |
| `advertiser.advertiser_url` | string | URL of the advertiser's page in the Ads Transparency Center |
| `advertiser.verticals` | array | Types of ads the advertiser runs: `commercial`, `political` |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googleads/advertiser?url=AR16735076323512287233" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googleads/advertiser",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "AR16735076323512287233"}
)
print(response.json())
```

## Example Response

```json
{
  "advertiser": {
    "advertiser_id": "AR16735076323512287233",
    "name": "Nike, Inc.",
    "legal_name": "Nike, Inc.",
    "country": "US",
    "is_verified": true,
    "advertiser_url": "https://adstransparency.google.com/advertiser/AR16735076323512287233",
    "verticals": [
      "commercial"
    ]
  }
}
```
