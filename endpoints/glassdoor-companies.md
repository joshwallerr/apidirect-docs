# Glassdoor Company Search

Search Glassdoor companies by name. Returns each result's company ID, name, type and logo, for use with the company details, reviews and jobs endpoints.

## Endpoint

```
GET /v1/glassdoor/companies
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
| `query` | Yes | Company name to search for (e.g. Google) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `companies` | array | Array of matching companies |
| `companies[].company_id` | integer | Glassdoor company ID |
| `companies[].name` | string | Result name (e.g. `Google`) |
| `companies[].category` | string | Result type: `company` or `multicat` |
| `companies[].logo_url` | string | Company logo URL |
| `query` | string | Echo of the search query |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/glassdoor/companies?query=Google" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/glassdoor/companies",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "Google"}
)
print(response.json())
```

## Example Response

```json
{
  "companies": [
    {
      "company_id": 9079,
      "name": "Google",
      "category": "company",
      "logo_url": "https://media.glassdoor.com/sqlm/9079/google-squarelogo-1441130773284.png"
    },
    {
      "company_id": 3162960,
      "name": "Google Cloud",
      "category": "company",
      "logo_url": "https://media.glassdoor.com/sqlm/3162960/google-cloud-squarelogo-1681973584703.png"
    }
  ],
  "query": "Google",
  "count": 7
}
```
