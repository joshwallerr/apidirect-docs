# Workday Career Site Lookup

Find a company's Workday career sites from its name, domain, Workday tenant, Workday link or careers page URL. Returns the company's tenant, host and data center, with the ID, URL and sitemap URL of each career site.

## Endpoint

```
GET /v1/workday/company/lookup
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
| `company` | Yes | Company name, domain, Workday tenant, Workday link or careers page URL (e.g. `Capital One`, `salesforce.com`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `companies` | array | Array of matching companies |
| `companies[].tenant` | string | Workday tenant, the company's ID on Workday (e.g. `nvidia`) |
| `companies[].data_center` | string | Workday data center the career site is on (e.g. `wd5`) |
| `companies[].host` | string | Hostname of the career site |
| `companies[].name` | string | Company name |
| `companies[].career_sites` | array | The company's career sites |
| `companies[].career_sites[].site_id` | string | Career site ID (e.g. `NVIDIAExternalCareerSite`) |
| `companies[].career_sites[].url` | string | Career site URL |
| `companies[].career_sites[].sitemap_url` | string | URL of the career site's sitemap |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/workday/company/lookup?company=Capital%20One" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/workday/company/lookup",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "Capital One"}
)
print(response.json())
```

## Example Response

```json
{
  "companies": [
    {
      "tenant": "capitalone",
      "data_center": "wd12",
      "host": "capitalone.wd12.myworkdayjobs.com",
      "name": "Capital One",
      "career_sites": [
        {
          "site_id": "Capital_One",
          "url": "https://capitalone.wd12.myworkdayjobs.com/Capital_One",
          "sitemap_url": "https://capitalone.wd12.myworkdayjobs.com/Capital_One/siteMap.xml"
        }
      ]
    }
  ],
  "count": 1
}
```
