# Website DNS Records

Get the DNS records of a domain or subdomain. Returns the value and TTL of each A, AAAA, MX, TXT, NS, CNAME, SOA and CAA record, with PTR, SRV, DS, DNSKEY and TLSA records on request.

## Endpoint

```
GET /v1/website/dns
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
| `domain` | Yes | Domain, subdomain, URL or email address (e.g. `github.com` or `docs.github.com`) |
| `types` | No | DNS record types to return, comma-separated: A, AAAA, MX, TXT, NS, CNAME, SOA, CAA, PTR, SRV, DS, DNSKEY, TLSA (default: A,AAAA,MX,TXT,NS,CNAME,SOA,CAA) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `domain` | string | Domain that was looked up |
| `records` | object | DNS records grouped by record type |
| `records.A` | array | A records: IPv4 addresses |
| `records.A[].value` | string | Record value (e.g. `140.82.113.3`) |
| `records.A[].ttl` | integer | Time to live in seconds |
| `records.MX` | array | MX records: mail servers |
| `records.MX[].value` | string | Priority and mail server hostname (e.g. `10 mxa-001b6002.gslb.pphosted.com.`) |
| `records.MX[].ttl` | integer | Time to live in seconds |
| `records.TXT` | array | TXT records: text entries such as SPF and site verification |
| `records.TXT[].value` | string | Text of the record, in quotation marks |
| `records.TXT[].ttl` | integer | Time to live in seconds |
| `records.NS` | array | NS records: name servers |
| `records.NS[].value` | string | Name server hostname |
| `records.NS[].ttl` | integer | Time to live in seconds |
| `records.SOA` | array | SOA record: the zone's main settings |
| `records.SOA[].value` | string | Primary name server, contact, serial number and zone timers, separated by spaces |
| `records.SOA[].ttl` | integer | Time to live in seconds |
| `records.CAA` | array | CAA records: certificate authorities allowed to issue certificates for the domain |
| `records.CAA[].value` | string | Flag, tag and value (e.g. `0 issue "digicert.com"`) |
| `records.CAA[].ttl` | integer | Time to live in seconds |
| `records.AAAA` | array | AAAA records: IPv6 addresses |
| `records.AAAA[].value` | string | Record value (e.g. `2606:4700::6810:84e5`) |
| `records.AAAA[].ttl` | integer | Time to live in seconds |
| `records.DS` | array | DS records: DNSSEC key digests in the parent zone |
| `records.DS[].value` | string | Key tag, algorithm, digest type and digest, separated by spaces |
| `records.DS[].ttl` | integer | Time to live in seconds |
| `records.DNSKEY` | array | DNSKEY records: DNSSEC public keys |
| `records.DNSKEY[].value` | string | Flags, protocol, algorithm and public key, separated by spaces |
| `records.DNSKEY[].ttl` | integer | Time to live in seconds |
| `records.SRV` | array | SRV records: hosts and ports of services |
| `records.SRV[].value` | string | Priority, weight, port and target hostname, separated by spaces |
| `records.SRV[].ttl` | integer | Time to live in seconds |
| `records.CNAME` | array | CNAME records: aliases |
| `records.CNAME[].value` | string | Hostname the name is an alias of |
| `records.CNAME[].ttl` | integer | Time to live in seconds |
| `records.TLSA` | array | TLSA records: certificates tied to a service |
| `records.TLSA[].value` | string | Certificate usage, selector, matching type and certificate data, separated by spaces |
| `records.TLSA[].ttl` | integer | Time to live in seconds |
| `records.PTR` | array | PTR records: hostnames of an IP address |
| `records.PTR[].value` | string | Hostname the address points to |
| `records.PTR[].ttl` | integer | Time to live in seconds |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/website/dns?domain=github.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/website/dns",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "github.com"}
)
print(response.json())
```

## Example Response

```json
{
  "domain": "github.com",
  "records": {
    "A": [
      {
        "value": "140.82.121.4",
        "ttl": 55
      }
    ],
    "MX": [
      {
        "value": "0 github-com.mail.protection.outlook.com.",
        "ttl": 5
      }
    ],
    "TXT": [
      {
        "value": "\"00Dd0000000hHE0=1TBKg000000TN2r\"",
        "ttl": 66
      },
      {
        "value": "\"MS=6BF03E6AF5CB689E315FB6199603BABF2C88D805\"",
        "ttl": 66
      }
    ],
    "NS": [
      {
        "value": "dns1.p08.nsone.net.",
        "ttl": 494
      },
      {
        "value": "dns2.p08.nsone.net.",
        "ttl": 494
      }
    ],
    "SOA": [
      {
        "value": "dns1.p08.nsone.net. hostmaster.nsone.net. 1656468023 43200 7200 1209600 3600",
        "ttl": 1490
      }
    ],
    "CAA": [
      {
        "value": "0 issue \"digicert.com\"",
        "ttl": 3600
      },
      {
        "value": "0 issue \"globalsign.com\"",
        "ttl": 3600
      }
    ],
    "AAAA": [],
    "DS": [],
    "DNSKEY": [],
    "SRV": [],
    "CNAME": [],
    "TLSA": [],
    "PTR": []
  }
}
```
