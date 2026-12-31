# Website SSL Certificates

Get the SSL certificates issued for a domain and its subdomains, newest first. Returns each certificate's issuer, common name, the domain names it covers, validity dates, serial number and whether it has expired.

## Endpoint

```
GET /v1/website/ssl-certificates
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
| `deep` | No | Set to true to search the domain's full certificate history, expired certificates included |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `certificates` | array | Array of SSL certificates issued for the domain and its subdomains, newest first |
| `certificates[].issuer` | string | Full name of the issuer (e.g. `C=US, O=Amazon, CN=Amazon RSA 2048 M01`) |
| `certificates[].issuer_name` | string | Name of the certificate authority (e.g. `Amazon Trust Services`) |
| `certificates[].common_name` | string | Common name on the certificate |
| `certificates[].alt_names` | array | Domain names the certificate covers |
| `certificates[].issued_at` | string | Date and time the certificate becomes valid (UTC) |
| `certificates[].expires_at` | string | Date and time the certificate expires (UTC) |
| `certificates[].serial_number` | string | Serial number of the certificate, in hexadecimal |
| `certificates[].certificate_id` | string | ID of the certificate in public certificate logs |
| `certificates[].is_expired` | boolean | Whether the certificate has expired |
| `domain` | string | Domain that was looked up |
| `active_count` | integer | Number of returned certificates that have not expired |
| `log_entry_count` | integer | Number of certificate log entries found for the domain, before duplicates are merged |
| `history` | string | Certificates read: `current` (not expired) or `full` (the whole history) |
| `is_current_complete` | boolean | Whether every certificate that has not expired was read |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/website/ssl-certificates?domain=nike.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/website/ssl-certificates",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "nike.com"}
)
print(response.json())
```

## Example Response

```json
{
  "certificates": [
    {
      "issuer": "C=US, O=Amazon, CN=Amazon RSA 2048 M04",
      "issuer_name": "Amazon Trust Services",
      "common_name": "gcl.qa.nsp.nike.com",
      "alt_names": [
        "gcl.qa.nsp.nike.com",
        "int.schema-reg.gcl.us-west-2.qa.nsp.nike.com",
        "nke-nsp-qa-bro-gcl.us-west-2.qa.nsp.nike.com"
      ],
      "issued_at": "2026-02-04 00:00:00",
      "expires_at": "2027-03-05 23:59:59",
      "serial_number": null,
      "certificate_id": "13679086600",
      "is_expired": false
    },
    {
      "issuer": "C=US, O=Amazon, CN=Amazon RSA 2048 M04",
      "issuer_name": "Amazon Trust Services",
      "common_name": "*.feelyourall-la.nike.com",
      "alt_names": [
        "*.feelyourall-la.nike.com",
        "*.nike.com",
        "feelyourall-la.nike.com",
        "nike.com"
      ],
      "issued_at": "2026-02-03 00:00:00",
      "expires_at": "2027-03-04 23:59:59",
      "serial_number": null,
      "certificate_id": "13659940945",
      "is_expired": false
    }
  ],
  "domain": "nike.com",
  "active_count": 200,
  "log_entry_count": 200,
  "history": "current",
  "is_current_complete": false,
  "count": 200
}
```
