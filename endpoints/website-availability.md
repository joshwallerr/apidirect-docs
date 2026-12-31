# Website Domain Availability

Check whether a domain name is available to register. Returns whether it is available or registered, a best estimate with a confidence level, and the domain's DNS status.

## Endpoint

```
GET /v1/website/availability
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
| `is_available` | boolean | Whether the domain is available to register |
| `is_registered` | boolean | Whether the domain is registered |
| `is_likely_available` | boolean | Whether the domain looks available when the registry gives no clear answer |
| `confidence` | string | Confidence in the answer: `high`, `medium` or `low` |
| `dns` | object | DNS status of the domain |
| `dns.is_delegated` | boolean | Whether the domain has name servers in DNS |
| `dns.is_nxdomain` | boolean | Whether DNS answers that no such domain name exists (NXDOMAIN) |
| `dns.name_servers` | array | Name servers of the domain |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/website/availability?domain=github.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/website/availability",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "github.com"}
)
print(response.json())
```

## Example Response

```json
{
  "domain": "github.com",
  "is_available": false,
  "is_registered": true,
  "is_likely_available": false,
  "confidence": "high",
  "dns": null
}
```
