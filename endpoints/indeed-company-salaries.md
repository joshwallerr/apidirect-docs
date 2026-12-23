# Indeed Company Salaries

Get a company's average pay by job title on Indeed, by company name or slug. Returns each job title's average pay, pay period, currency and number of salaries reported.

## Endpoint

```
GET /v1/indeed/company/salaries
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
| `company` | Yes | Company name or Indeed company slug (e.g. Microsoft) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `salaries` | array | Array of job titles with their average pay |
| `salaries[].job_title` | string | Job title |
| `salaries[].average_pay` | integer | Average pay, per `period` |
| `salaries[].period` | string | Pay period (e.g. `year`, `hour`) |
| `salaries[].currency` | string | Currency code (e.g. `USD`) |
| `salaries[].salaries_reported` | integer | Number of salaries reported |
| `salaries[].url` | string | URL of the job title's salary page |
| `company` | string | Company the salaries are for |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/indeed/company/salaries?company=Microsoft" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/indeed/company/salaries",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "Microsoft"}
)
print(response.json())
```

## Example Response

```json
{
  "salaries": [
    {
      "job_title": "Senior Software Engineer",
      "average_pay": 129916,
      "period": "year",
      "currency": "USD",
      "salaries_reported": 660,
      "url": "https://www.indeed.com/cmp/Microsoft/salaries/Senior-Software-Engineer"
    },
    {
      "job_title": "Senior Program Manager",
      "average_pay": 120704,
      "period": "year",
      "currency": "USD",
      "salaries_reported": 44,
      "url": "https://www.indeed.com/cmp/Microsoft/salaries/Senior-Program-Manager"
    }
  ],
  "company": "Microsoft",
  "count": 100
}
```
