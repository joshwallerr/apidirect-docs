# Website Domain Report

Get a full report on a domain in one request: WHOIS registration, DNS records, DNSSEC status, SSL certificates and subdomains. The website's tech stack and hosting details can be added.

## Endpoint

```
GET /v1/website/report
```

**Price:** $0.0075 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.0075 |
| 10,001 to 50,000 | $0.0065 |
| 50,001 to 250,000 | $0.0055 |
| 250,001 to 1,000,000 | $0.0045 |
| Over 1,000,000 | $0.003 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `domain` | Yes | Domain, URL or email address (e.g. `github.com`) |
| `include_tech_stack` | No | Set to true to include the website's tech stack |
| `include_hosting` | No | Set to true to include the hosting details |
| `deep` | No | Set to true to search the domain's full certificate history, which finds more subdomains and includes expired certificates |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `domain` | string | Domain that was looked up |
| `whois` | object | Registration record of the domain |
| `whois.domain` | string | Domain name as written in the registration record |
| `whois.unicode_domain` | string | Domain name in Unicode |
| `whois.registry_id` | string | ID of the domain at its registry |
| `whois.registrar` | string | Name of the registrar |
| `whois.registrar_iana_id` | string | IANA ID of the registrar |
| `whois.status` | array | Domain status codes (e.g. `client transfer prohibited`) |
| `whois.created_at` | string | Date and time the domain was registered (UTC) |
| `whois.updated_at` | string | Date and time the registration was last updated (UTC) |
| `whois.expires_at` | string | Date and time the registration expires (UTC) |
| `whois.transferred_at` | string | Date and time the domain was last transferred (UTC) |
| `whois.name_servers` | array | Name servers of the domain |
| `whois.has_dnssec` | boolean | Whether the registration has DNSSEC enabled |
| `whois.abuse_contact` | object | Contact for reporting abuse of the domain |
| `whois.abuse_contact.email` | string | Abuse contact's email address |
| `whois.abuse_contact.phone_number` | string | Abuse contact's phone number |
| `whois.registrant` | object | Person or organization the domain is registered to |
| `whois.registrant.name` | string | Registrant's name |
| `whois.registrant.kind` | string | Kind of registrant (`individual` or `org`) |
| `whois.registrant.organization` | string | Registrant's organization |
| `whois.registrant.role` | string | Role of the contact (e.g. `registrant`) |
| `whois.registrant.address` | string | Registrant's postal address |
| `whois.registrant.phone_number` | string | Registrant's phone number |
| `whois.registrant.email` | string | Registrant's email address |
| `whois.registrant.url` | string | Registrant's website |
| `dns` | object | DNS records of the domain |
| `dns.records` | object | DNS records grouped by record type |
| `dns.records.A` | array | A records: IPv4 addresses |
| `dns.records.A[].value` | string | Record value (e.g. `140.82.113.3`) |
| `dns.records.A[].ttl` | integer | Time to live in seconds |
| `dns.records.MX` | array | MX records: mail servers |
| `dns.records.MX[].value` | string | Priority and mail server hostname (e.g. `10 mxa-001b6002.gslb.pphosted.com.`) |
| `dns.records.MX[].ttl` | integer | Time to live in seconds |
| `dns.records.TXT` | array | TXT records: text entries such as SPF and site verification |
| `dns.records.TXT[].value` | string | Text of the record, in quotation marks |
| `dns.records.TXT[].ttl` | integer | Time to live in seconds |
| `dns.records.NS` | array | NS records: name servers |
| `dns.records.NS[].value` | string | Name server hostname |
| `dns.records.NS[].ttl` | integer | Time to live in seconds |
| `dns.records.SOA` | array | SOA record: the zone's main settings |
| `dns.records.SOA[].value` | string | Primary name server, contact, serial number and zone timers, separated by spaces |
| `dns.records.SOA[].ttl` | integer | Time to live in seconds |
| `dns.records.CAA` | array | CAA records: certificate authorities allowed to issue certificates for the domain |
| `dns.records.CAA[].value` | string | Flag, tag and value (e.g. `0 issue "digicert.com"`) |
| `dns.records.CAA[].ttl` | integer | Time to live in seconds |
| `dns.records.AAAA` | array | AAAA records: IPv6 addresses |
| `dns.records.AAAA[].value` | string | Record value (e.g. `2606:4700::6810:84e5`) |
| `dns.records.AAAA[].ttl` | integer | Time to live in seconds |
| `dnssec` | object | DNSSEC status of the domain |
| `dnssec.is_signed` | boolean | Whether the domain is signed with DNSSEC |
| `dnssec.is_validated` | boolean | Whether the domain's DNSSEC signatures passed validation |
| `dnssec.has_ds_record` | boolean | Whether the domain has a DS record in its parent zone |
| `dnssec.ds_records` | array | DS records, each with key tag, algorithm, digest type and digest |
| `dnssec.has_dnskey` | boolean | Whether the domain has DNSKEY records |
| `dnssec.dnskey_count` | integer | Number of DNSKEY records |
| `ssl_certificates` | array | Array of SSL certificates issued for the domain and its subdomains, newest first |
| `ssl_certificates[].issuer` | string | Full name of the issuer (e.g. `C=US, O=Amazon, CN=Amazon RSA 2048 M01`) |
| `ssl_certificates[].issuer_name` | string | Name of the certificate authority (e.g. `Amazon Trust Services`) |
| `ssl_certificates[].common_name` | string | Common name on the certificate |
| `ssl_certificates[].alt_names` | array | Domain names the certificate covers |
| `ssl_certificates[].issued_at` | string | Date and time the certificate becomes valid (UTC) |
| `ssl_certificates[].expires_at` | string | Date and time the certificate expires (UTC) |
| `ssl_certificates[].serial_number` | string | Serial number of the certificate, in hexadecimal |
| `ssl_certificates[].certificate_id` | string | ID of the certificate in public certificate logs |
| `ssl_certificates[].is_expired` | boolean | Whether the certificate has expired |
| `ssl_certificates_active_count` | integer | Number of returned certificates that have not expired |
| `ssl_certificates_log_entry_count` | integer | Number of certificate log entries found for the domain, before duplicates are merged |
| `ssl_certificates_history` | string | Certificates read: `current` (not expired) or `full` (the whole history) |
| `ssl_certificates_is_current_complete` | boolean | Whether every certificate that has not expired was read |
| `subdomains` | array | Subdomains found, together with the domain itself |
| `subdomain_count` | integer | Number of entries in `subdomains` |
| `subdomain_history` | string | Certificates the subdomains were read from: `current` (not expired) or `full` (the whole history) |
| `subdomain_is_current_complete` | boolean | Whether every certificate that has not expired was read for the subdomains |
| `tech_stack` | object | Technologies the website uses (when `include_tech_stack=true`) |
| `tech_stack.status_code` | integer | HTTP status code of the response |
| `tech_stack.url` | string | Homepage URL that was checked |
| `tech_stack.has_https` | boolean | Whether the website is served over HTTPS |
| `tech_stack.server` | string | Value of the `Server` response header (e.g. `nginx`) |
| `tech_stack.cdn` | array | Content delivery networks detected (e.g. `Cloudflare`) |
| `tech_stack.technologies` | array | Technologies detected on the homepage (e.g. `WordPress`, `Google Tag Manager`) |
| `tech_stack.has_valid_certificate` | boolean | Whether the website's SSL certificate is valid |
| `hosting` | object | Where the domain is hosted (when `include_hosting=true`) |
| `hosting.ipv4` | array | IPv4 addresses the domain resolves to |
| `hosting.ipv6` | array | IPv6 addresses the domain resolves to |
| `hosting.hosts` | array | Array of the domain's IP addresses with their network details |
| `hosting.hosts[].ip` | string | IP address |
| `hosting.hosts[].asn` | integer | Number of the network (ASN) that announces the address |
| `hosting.hosts[].origin_asns` | array | All network numbers (ASNs) that announce the IP range |
| `hosting.hosts[].prefix` | string | IP range that contains the address, in CIDR notation (e.g. `23.227.38.0/23`) |
| `hosting.hosts[].country` | string | Two-letter code of the country the IP range is registered in |
| `hosting.hosts[].rir` | string | Regional internet registry of the IP range (e.g. `arin`, `ripencc`) |
| `hosting.hosts[].allocated_at` | string | Date the IP range was allocated |
| `hosting.hosts[].asn_name` | string | Name of the network's operator (e.g. `CLOUDFLARENET - Cloudflare, Inc., US`) |
| `hosting.hosts[].hostname` | string | Hostname the IP address resolves back to |
| `hosting.asns` | array | Array of the networks the domain is hosted on |
| `hosting.asns[].asn` | integer | Network number (ASN) |
| `hosting.asns[].asn_name` | string | Name of the network's operator (e.g. `CLOUDFLARENET - Cloudflare, Inc., US`) |
| `hosting.asns[].country` | string | Two-letter code of the country the network's IP range is registered in |
| `hosting.asns[].rir` | string | Regional internet registry of the IP range (e.g. `arin`, `ripencc`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/website/report?domain=nike.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/website/report",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "nike.com"}
)
print(response.json())
```

## Example Response

```json
{
  "domain": "nike.com",
  "whois": {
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
    "abuse_contact": {
      "email": "abusecomplaints@markmonitor.com",
      "phone_number": "+1.2086851750"
    },
    "registrant": null
  },
  "dns": {
    "records": {
      "A": [
        {
          "value": "18.160.18.105",
          "ttl": 60
        },
        {
          "value": "18.160.18.126",
          "ttl": 60
        }
      ],
      "MX": [
        {
          "value": "10 mxa-001b6002.gslb.pphosted.com.",
          "ttl": 10800
        },
        {
          "value": "10 mxb-001b6002.gslb.pphosted.com.",
          "ttl": 10800
        }
      ],
      "TXT": [
        {
          "value": "\"4784qfgb1p5cygmgsszmv4bnfqmk7kct\"",
          "ttl": 300
        },
        {
          "value": "\"52b0ba4a752984fe5aadf8307d978aaad69cc5e0dc654a2f6f011c210bc3d0f8\"",
          "ttl": 300
        }
      ],
      "NS": [
        {
          "value": "ns-n1.nike.com.",
          "ttl": 3600
        },
        {
          "value": "ns-n2.nike.com.",
          "ttl": 3600
        }
      ],
      "SOA": [
        {
          "value": "ns-n1.nike.com. hostmaster.nike.com. 2020101501 10800 3600 1814400 900",
          "ttl": 3600
        }
      ],
      "CAA": [],
      "AAAA": []
    }
  },
  "dnssec": {
    "is_signed": false,
    "is_validated": false,
    "has_ds_record": false,
    "ds_records": [],
    "has_dnskey": false,
    "dnskey_count": 0
  },
  "ssl_certificates": [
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
  "ssl_certificates_active_count": 50,
  "ssl_certificates_log_entry_count": 200,
  "ssl_certificates_history": "current",
  "ssl_certificates_is_current_complete": false,
  "subdomains": [
    "ack-test.mstachow2.euc1.nmk-test.platforms.nike.com",
    "acrobot.nike.com",
    "admin-storybook.dev.new.media-library.nike.com"
  ],
  "subdomain_count": 290,
  "subdomain_history": "current",
  "subdomain_is_current_complete": false,
  "tech_stack": null,
  "hosting": null
}
```
