# Website Top-Level Domains

Get the list of all top-level domains, or only those that contain a given text. Covers generic, country-code and internationalized TLDs.

## Endpoint

```
GET /v1/website/tlds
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
| `query` | No | Text the TLD contains (e.g. `shop`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `tlds` | array | Array of top-level domains, without the leading dot |
| `total` | integer | Total number of matching top-level domains |
| `query` | string | Value passed as `query` |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/website/tlds" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/website/tlds",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "tlds": [
    "aaa",
    "aarp",
    "abb",
    "abbott",
    "abbvie",
    "abc",
    "able",
    "abogado",
    "abudhabi",
    "ac",
    "academy",
    "accenture"
  ],
  "total": 1435,
  "query": null,
  "count": 1435
}
```
