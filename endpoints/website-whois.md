# Website WHOIS

Get the WHOIS record of a domain. Returns the registrar, the registration, update and expiry dates, status codes, name servers, DNSSEC flag, abuse contact and registrant.

## Endpoint

```
GET /v1/website/whois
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
| `domain` | string | Domain name as written in the registration record |
| `unicode_domain` | string | Domain name in Unicode |
| `registry_id` | string | ID of the domain at its registry |
| `registrar` | string | Name of the registrar |
| `registrar_iana_id` | string | IANA ID of the registrar |
| `status` | array | Domain status codes (e.g. `client transfer prohibited`) |
| `created_at` | string | Date and time the domain was registered (UTC) |
| `updated_at` | string | Date and time the registration was last updated (UTC) |
| `expires_at` | string | Date and time the registration expires (UTC) |
| `transferred_at` | string | Date and time the domain was last transferred (UTC) |
| `name_servers` | array | Name servers of the domain |
| `has_dnssec` | boolean | Whether the registration has DNSSEC enabled |
| `whois_server` | string | WHOIS server of the domain's registry (e.g. `whois.denic.de`) |
| `abuse_contact` | object | Contact for reporting abuse of the domain |
| `abuse_contact.email` | string | Abuse contact's email address |
| `abuse_contact.phone_number` | string | Abuse contact's phone number |
| `registrant` | object | Person or organization the domain is registered to |
| `registrant.name` | string | Registrant's name |
| `registrant.email` | string | Registrant's email address |
| `registrant.address` | string | Registrant's postal address |
| `registrant.phone_number` | string | Registrant's phone number |
| `registrant.kind` | string | Kind of registrant (`individual` or `org`) |
| `registrant.organization` | string | Registrant's organization |
| `registrant.role` | string | Role of the contact (e.g. `registrant`) |
| `registrant.url` | string | Registrant's website |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/website/whois?domain=nike.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/website/whois",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "nike.com"}
)
print(response.json())
```

## Example Response

```json
{
  "domain": "NIKE.COM",
  "unicode_domain": null,
  "registry_id": "7258_DOMAIN_COM-VRSN",
  "registrar": "MarkMonitor Inc.",
  "registrar_iana_id": "292",
  "status": [
    "client delete prohibited",
    "client transfer prohibited",
    "client update prohibited",
    "server delete prohibited",
    "server transfer prohibited",
    "server update prohibited"
  ],
  "created_at": "1995-03-04 05:00:00",
  "updated_at": "2026-02-01 09:27:27",
  "expires_at": "2028-03-05 05:00:00",
  "transferred_at": null,
  "name_servers": [
    "NS-N1.NIKE.COM",
    "NS-N2.NIKE.COM",
    "NS-N3.NIKE.COM",
    "NS-N4.NIKE.COM"
  ],
  "has_dnssec": false,
  "whois_server": null,
  "abuse_contact": {
    "email": "abusecomplaints@markmonitor.com",
    "phone_number": "+1.2086851750"
  },
  "registrant": null
}
```
