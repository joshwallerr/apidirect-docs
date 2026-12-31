# Website Subdomains

Find the subdomains of a domain. Returns the hostnames in alphabetical order with a count.

## Endpoint

```
GET /v1/website/subdomains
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
| `deep` | No | Set to true to search the domain's full certificate history, which finds more subdomains |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `subdomains` | array | Subdomains found, together with the domain itself |
| `domain` | string | Domain that was looked up |
| `history` | string | Certificates read: `current` (not expired) or `full` (the whole history) |
| `is_current_complete` | boolean | Whether every certificate that has not expired was read |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/website/subdomains?domain=nike.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/website/subdomains",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "nike.com"}
)
print(response.json())
```

## Example Response

```json
{
  "subdomains": [
    "ack-test.mstachow2.euc1.nmk-test.platforms.nike.com",
    "acrobot.nike.com",
    "admin-storybook.dev.new.media-library.nike.com"
  ],
  "domain": "nike.com",
  "history": "current",
  "is_current_complete": false,
  "count": 290
}
```
