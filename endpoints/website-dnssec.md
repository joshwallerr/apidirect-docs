# Website DNSSEC Status

Check whether a domain is signed with DNSSEC. Returns its signing and validation status, its DS records and the number of DNSKEY records.

## Endpoint

```
GET /v1/website/dnssec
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
| `domain` | Yes | Domain, URL or email address (e.g. `github.com`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `domain` | string | Domain that was looked up |
| `is_signed` | boolean | Whether the domain is signed with DNSSEC |
| `is_validated` | boolean | Whether the domain's DNSSEC signatures passed validation |
| `has_ds_record` | boolean | Whether the domain has a DS record in its parent zone |
| `ds_records` | array | DS records, each with key tag, algorithm, digest type and digest |
| `has_dnskey` | boolean | Whether the domain has DNSKEY records |
| `dnskey_count` | integer | Number of DNSKEY records |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/website/dnssec?domain=cloudflare.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/website/dnssec",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "cloudflare.com"}
)
print(response.json())
```

## Example Response

```json
{
  "domain": "cloudflare.com",
  "is_signed": true,
  "is_validated": true,
  "has_ds_record": true,
  "ds_records": [
    "2371 13 2 32996839a6d808afe3eb4a795a0e6a7a39a76fc52ff228b22b76f6d63826f2b9"
  ],
  "has_dnskey": true,
  "dnskey_count": 2
}
```
