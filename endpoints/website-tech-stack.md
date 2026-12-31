# Website Tech Stack

Detect the technologies a website uses by domain. Returns the web server, CDN, CMS, analytics tags and other technologies found on the homepage, plus its HTTPS and SSL certificate status.

## Endpoint

```
GET /v1/website/tech-stack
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
| `status_code` | integer | HTTP status code of the response |
| `url` | string | Homepage URL that was checked |
| `has_https` | boolean | Whether the website is served over HTTPS |
| `server` | string | Value of the `Server` response header (e.g. `nginx`) |
| `powered_by` | string | Value of the `X-Powered-By` response header |
| `generator` | string | Software named in the page's generator meta tag (e.g. `WordPress 7.1.5`) |
| `cdn` | array | Content delivery networks detected (e.g. `Cloudflare`) |
| `technologies` | array | Technologies detected on the homepage (e.g. `WordPress`, `Google Tag Manager`) |
| `has_valid_certificate` | boolean | Whether the website's SSL certificate is valid |
| `via` | string | Value of the `Via` response header (e.g. `1.1 varnish`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/website/tech-stack?domain=techcrunch.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/website/tech-stack",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "techcrunch.com"}
)
print(response.json())
```

## Example Response

```json
{
  "domain": "techcrunch.com",
  "status_code": 200,
  "url": "https://techcrunch.com",
  "has_https": true,
  "server": "cloudflare",
  "powered_by": "WordPress VIP <https://wpvip.com>",
  "generator": "WordPress 7.1.5",
  "cdn": [
    "Cloudflare"
  ],
  "technologies": [
    "Cloudflare",
    "Cloudflare Turnstile",
    "Google Tag Manager",
    "WordPress",
    "reCAPTCHA"
  ],
  "has_valid_certificate": true,
  "via": null
}
```
