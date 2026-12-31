# Website Hosting Details

Find out where a domain is hosted. Returns the IPv4 and IPv6 addresses it resolves to, with the network, ASN, IP range, country, regional registry and hostname of each address.

## Endpoint

```
GET /v1/website/hosting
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
| `ipv4` | array | IPv4 addresses the domain resolves to |
| `ipv6` | array | IPv6 addresses the domain resolves to |
| `hosts` | array | Array of the domain's IP addresses with their network details |
| `hosts[].ip` | string | IP address |
| `hosts[].asn` | integer | Number of the network (ASN) that announces the address |
| `hosts[].origin_asns` | array | All network numbers (ASNs) that announce the IP range |
| `hosts[].prefix` | string | IP range that contains the address, in CIDR notation (e.g. `23.227.38.0/23`) |
| `hosts[].country` | string | Two-letter code of the country the IP range is registered in |
| `hosts[].rir` | string | Regional internet registry of the IP range (e.g. `arin`, `ripencc`) |
| `hosts[].allocated_at` | string | Date the IP range was allocated |
| `hosts[].asn_name` | string | Name of the network's operator (e.g. `CLOUDFLARENET - Cloudflare, Inc., US`) |
| `hosts[].hostname` | string | Hostname the IP address resolves back to |
| `asns` | array | Array of the networks the domain is hosted on |
| `asns[].asn` | integer | Network number (ASN) |
| `asns[].asn_name` | string | Name of the network's operator (e.g. `CLOUDFLARENET - Cloudflare, Inc., US`) |
| `asns[].country` | string | Two-letter code of the country the network's IP range is registered in |
| `asns[].rir` | string | Regional internet registry of the IP range (e.g. `arin`, `ripencc`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/website/hosting?domain=shopify.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/website/hosting",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "shopify.com"}
)
print(response.json())
```

## Example Response

```json
{
  "domain": "shopify.com",
  "ipv4": [
    "23.227.38.33"
  ],
  "ipv6": [],
  "hosts": [
    {
      "ip": "23.227.38.33",
      "asn": 13335,
      "origin_asns": [
        13335
      ],
      "prefix": "23.227.38.0/23",
      "country": "CA",
      "rir": "arin",
      "allocated_at": "2013-09-19",
      "asn_name": "CLOUDFLARENET - Cloudflare, Inc., US",
      "hostname": "checkout.shopify.com"
    }
  ],
  "asns": [
    {
      "asn": 13335,
      "asn_name": "CLOUDFLARENET - Cloudflare, Inc., US",
      "country": "CA",
      "rir": "arin"
    }
  ]
}
```
