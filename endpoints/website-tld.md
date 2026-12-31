# Website TLD Details

Get the details of a top-level domain. Returns whether it is a generic or country-code TLD, and the RDAP servers that answer registration lookups for it.

## Endpoint

```
GET /v1/website/tld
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
| `tld` | Yes | Top-level domain (e.g. `com`, `io` or `uk`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `tld` | string | Top-level domain |
| `type` | string | Type of TLD: `gTLD` for generic or `ccTLD` for country code |
| `has_rdap` | boolean | Whether the TLD has a Registration Data Access Protocol (RDAP) server |
| `rdap_servers` | array | URLs of the TLD's RDAP servers |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/website/tld?tld=com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/website/tld",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"tld": "com"}
)
print(response.json())
```

## Example Response

```json
{
  "tld": "com",
  "type": "gTLD",
  "has_rdap": true,
  "rdap_servers": [
    "https://rdap.verisign.com/com/v1/"
  ]
}
```
