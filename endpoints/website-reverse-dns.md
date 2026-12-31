# Website Reverse DNS

Get the hostname an IP address resolves back to, or the hostname of every IP address a domain resolves to.

## Endpoint

```
GET /v1/website/reverse-dns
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
| `domain` | Yes | Domain or IP address (e.g. `github.com` or `8.8.8.8`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `records` | array | Array of IP addresses with their hostnames |
| `records[].ip` | string | IP address |
| `records[].hostname` | string | Hostname the IP address resolves back to |
| `domain` | string | Domain that was looked up |
| `count` | integer | Number of entries in `records` |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/website/reverse-dns?domain=github.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/website/reverse-dns",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "github.com"}
)
print(response.json())
```

## Example Response

```json
{
  "records": [
    {
      "ip": "140.82.121.4",
      "hostname": "lb-140-82-121-4-fra.github.com"
    }
  ],
  "domain": "github.com",
  "count": 1
}
```
