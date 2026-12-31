# Workday Company Directory

List companies that have Workday career sites, or search them by name or tenant. Returns each company's tenant, host and career sites, with the number of open jobs on each site.

## Endpoint

```
GET /v1/workday/companies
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
| `query` | No | Part of a company name or Workday tenant (e.g. `bank`) |
| `page` | No | Page number, 1-2 (default: 1). Each page returns up to 200 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `companies` | array | Array of matching companies |
| `companies[].name` | string | Company name |
| `companies[].tenant` | string | Workday tenant, the company's ID on Workday (e.g. `nvidia`) |
| `companies[].data_center` | string | Workday data center the career site is on (e.g. `wd5`) |
| `companies[].host` | string | Hostname of the career site |
| `companies[].career_sites` | array | The company's career sites |
| `companies[].career_sites[].site_id` | string | Career site ID (e.g. `NVIDIAExternalCareerSite`) |
| `companies[].career_sites[].url` | string | Career site URL |
| `companies[].career_sites[].job_count` | integer | Number of open jobs on the career site |
| `total` | integer | Total number of matching companies |
| `has_next_page` | boolean | Whether more results are available |
| `measured_at` | string | Date of the job counts |
| `query` | string | Search text |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/workday/companies?query=bank" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/workday/companies",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "bank"}
)
print(response.json())
```

## Example Response

```json
{
  "companies": [
    {
      "name": "Commonwealth Bank",
      "tenant": "cba",
      "data_center": "wd3",
      "host": "cba.wd3.myworkdayjobs.com",
      "career_sites": [
        {
          "site_id": "CommBank_Careers",
          "url": "https://cba.wd3.myworkdayjobs.com/CommBank_Careers",
          "job_count": 216
        },
        {
          "site_id": "Bankwest_Careers",
          "url": "https://cba.wd3.myworkdayjobs.com/Bankwest_Careers",
          "job_count": 3
        }
      ]
    },
    {
      "name": "Deutsche Bank",
      "tenant": "db",
      "data_center": "wd3",
      "host": "db.wd3.myworkdayjobs.com",
      "career_sites": [
        {
          "site_id": "DBWebsite",
          "url": "https://db.wd3.myworkdayjobs.com/DBWebsite",
          "job_count": 1181
        },
        {
          "site_id": "PBWebsite",
          "url": "https://db.wd3.myworkdayjobs.com/PBWebsite",
          "job_count": 134
        }
      ]
    }
  ],
  "total": 4,
  "has_next_page": false,
  "measured_at": "2026-11-15",
  "query": "bank",
  "page": 1,
  "count": 4
}
```
