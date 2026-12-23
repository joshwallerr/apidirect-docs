# Glassdoor Company Salaries

Get salaries at a Glassdoor company by company ID, one row per job title. Returns the number of salaries reported, median base and total pay, and base and total pay at the 10th to 90th percentiles, as annual or hourly figures.

## Endpoint

```
GET /v1/glassdoor/company/salaries
```

**Price:** $0.004 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.004 |
| 10,001 to 50,000 | $0.003 |
| 50,001 to 250,000 | $0.002 |
| 250,001 to 1,000,000 | $0.0015 |
| Over 1,000,000 | $0.001 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `company_id` | Yes | Numeric Glassdoor company ID (e.g. 9079), as returned by Company Search |
| `pay_period` | No | Pay period of the figures: annual (default), hourly |
| `pages` | No | Number of pages to fetch, 1-10 (default: 1). Each page returns up to 10 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `salaries` | array | Array of job titles with their pay |
| `salaries[].job_title` | string | Job title |
| `salaries[].job_title_id` | integer | Glassdoor ID of the job title |
| `salaries[].salary_count` | integer | Number of salaries reported for the job title |
| `salaries[].currency` | string | Currency code (e.g. `USD`) |
| `salaries[].most_recent` | string | Date of the most recent salary reported (YYYY-MM-DD) |
| `salaries[].median_base_pay` | number | Median base pay |
| `salaries[].median_total_pay` | number | Median total pay |
| `salaries[].base_pay` | object | Base pay percentiles |
| `salaries[].base_pay.p10` | number | 10th percentile |
| `salaries[].base_pay.p25` | number | 25th percentile |
| `salaries[].base_pay.p50` | number | 50th percentile |
| `salaries[].base_pay.p75` | number | 75th percentile |
| `salaries[].base_pay.p90` | number | 90th percentile |
| `salaries[].base_pay.median` | number | Median base pay |
| `salaries[].total_pay` | object | Total pay percentiles |
| `salaries[].total_pay.p10` | number | 10th percentile |
| `salaries[].total_pay.p25` | number | 25th percentile |
| `salaries[].total_pay.p50` | number | 50th percentile |
| `salaries[].total_pay.p75` | number | 75th percentile |
| `salaries[].total_pay.p90` | number | 90th percentile |
| `salaries[].total_pay.median` | number | Median total pay |
| `summary` | object | What the figures cover |
| `summary.pay_period` | string | Pay period of the figures: `ANNUAL` or `HOURLY` |
| `summary.location` | object | Place the figures are for |
| `summary.location.name` | string | Place name (e.g. `United States`) |
| `number_of_pages` | integer | Total number of pages |
| `job_title_count` | integer | Number of job titles with salaries at the company |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/glassdoor/company/salaries?company_id=1651" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/glassdoor/company/salaries",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company_id": "1651"}
)
print(response.json())
```

## Example Response

```json
{
  "salaries": [
    {
      "job_title": "Software Engineer",
      "job_title_id": 4279,
      "salary_count": 44877,
      "currency": "USD",
      "most_recent": "2026-12-18",
      "median_base_pay": 174722.12,
      "median_total_pay": 232934.71,
      "base_pay": {
        "p10": 138058.75,
        "p25": 154345.24,
        "p50": 174722.12,
        "p75": 197789.19,
        "p90": 221121.95,
        "median": 174722.12
      },
      "total_pay": {
        "p10": 171822.05,
        "p25": 198004.68,
        "p50": 232934.71,
        "p75": 279286.82,
        "p90": 327650.99,
        "median": 232934.71
      }
    },
    {
      "job_title": "Program Manager",
      "job_title_id": 61502,
      "salary_count": 7449,
      "currency": "USD",
      "most_recent": "2026-11-13",
      "median_base_pay": 159162.11,
      "median_total_pay": 201791.05,
      "base_pay": {
        "p10": 126479.92,
        "p25": 141020.86,
        "p50": 159162.11,
        "p75": 179637.09,
        "p90": 200289.32,
        "median": 159162.11
      },
      "total_pay": {
        "p10": 151204.71,
        "p25": 172992.57,
        "p50": 201791.05,
        "p75": 239317.61,
        "p90": 278300.28,
        "median": 201791.05
      }
    }
  ],
  "summary": {
    "pay_period": "ANNUAL",
    "location": {
      "name": "United States"
    }
  },
  "number_of_pages": 774,
  "job_title_count": 7718,
  "pages": 1,
  "count": 10
}
```
