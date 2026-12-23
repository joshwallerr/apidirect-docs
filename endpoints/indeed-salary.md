# Indeed Salary Estimate

Get the estimated salary for a job title, nationally or in a US city or state. Returns the median, mean, range, sample size and average cash bonus, plus top-paid cities, top-paying companies, related titles and the average salary in each US state.

## Endpoint

```
GET /v1/indeed/salary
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
| `job_title` | Yes | Job title (e.g. software engineer) |
| `location` | No | US city or state (e.g. San Jose, CA) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `job_title` | string | Job title the estimate is for |
| `location` | string | Location the estimate is for (e.g. `United States`) |
| `currency` | string | Currency code (e.g. `USD`) |
| `local_estimate` | object | Estimate for the location requested |
| `local_estimate.median` | integer | Median salary |
| `local_estimate.min` | integer | Low end of the salary range |
| `local_estimate.max` | integer | High end of the salary range |
| `local_estimate.mean` | integer | Average salary |
| `local_estimate.std` | integer | Standard deviation of salaries |
| `local_estimate.sample_size` | integer | Number of salaries the estimate is based on |
| `local_estimate.period` | string | Pay period (e.g. `YEARLY`) |
| `local_estimate.inferred` | boolean | Whether the estimate is inferred |
| `local_estimate.currency` | string | Currency code (e.g. `USD`) |
| `local_estimate.cash_bonus_mean` | integer | Average cash bonus |
| `national_estimate` | object | Estimate for the whole United States |
| `national_estimate.median` | integer | Median salary |
| `national_estimate.min` | integer | Low end of the salary range |
| `national_estimate.max` | integer | High end of the salary range |
| `national_estimate.mean` | integer | Average salary |
| `national_estimate.std` | integer | Standard deviation of salaries |
| `national_estimate.sample_size` | integer | Number of salaries the estimate is based on |
| `national_estimate.period` | string | Pay period (e.g. `YEARLY`) |
| `national_estimate.inferred` | boolean | Whether the estimate is inferred |
| `national_estimate.currency` | string | Currency code (e.g. `USD`) |
| `national_estimate.cash_bonus_mean` | integer | Average cash bonus |
| `top_paying_companies` | array | Companies paying the most for the job title |
| `top_paying_companies[].name` | string | Company name |
| `top_paying_companies[].review_count` | integer | Number of company reviews |
| `top_paying_companies[].salary_mean` | number | Average salary at the company |
| `top_paying_companies[].salary_period` | string | Pay period (e.g. `YEARLY`, `MONTHLY`, `HOURLY`) |
| `top_paying_companies[].salary_count` | integer | Number of salaries reported at the company |
| `top_paid_cities` | array | Cities paying the most for the job title |
| `top_paid_cities[].city` | object | The city |
| `top_paid_cities[].city.display_name` | string | City name (e.g. `San Jose, CA`) |
| `top_paid_cities[].city.location_url_segment` | string | City as written in Indeed URLs (e.g. `San-Jose--CA`) |
| `related_titles` | array | Related job titles |
| `avg_salary_by_us_state` | object | Average salary by US state, keyed by state code |
| `source_url` | string | URL of the Indeed salary page for the job title |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/indeed/salary?job_title=software%20engineer" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/indeed/salary",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"job_title": "software engineer"}
)
print(response.json())
```

## Example Response

```json
{
  "job_title": "Software Engineer",
  "location": "United States",
  "currency": "USD",
  "local_estimate": {
    "median": 136936,
    "min": 81030,
    "max": 231412,
    "mean": 148907,
    "std": 63611,
    "sample_size": 43510,
    "period": "YEARLY",
    "inferred": false,
    "currency": "USD",
    "cash_bonus_mean": 5000
  },
  "national_estimate": {
    "median": 136936,
    "min": 81030,
    "max": 231412,
    "mean": 148907,
    "std": 63611,
    "sample_size": 43510,
    "period": "YEARLY",
    "inferred": false,
    "currency": "USD",
    "cash_bonus_mean": 5000
  },
  "top_paying_companies": [
    {
      "name": "Grammarly",
      "review_count": 10,
      "salary_mean": 247045.08823529413,
      "salary_period": "YEARLY",
      "salary_count": 34
    },
    {
      "name": "Mirage",
      "review_count": 42,
      "salary_mean": 229642.85714285713,
      "salary_period": "YEARLY",
      "salary_count": 77
    }
  ],
  "top_paid_cities": [
    {
      "city": {
        "display_name": "San Jose, CA",
        "location_url_segment": "San-Jose--CA"
      }
    },
    {
      "city": {
        "display_name": "San Francisco, CA",
        "location_url_segment": "San-Francisco--CA"
      }
    }
  ],
  "related_titles": [
    "entry level software engineer",
    "junior software engineer",
    "principal software engineer"
  ],
  "avg_salary_by_us_state": {
    "AL": 89384,
    "AR": 99859,
    "AZ": 98776,
    "CA": 134644,
    "CO": 111743,
    "CT": 96614,
    "DC": 119656,
    "DE": 90897,
    "FL": 91922,
    "GA": 113393,
    "HI": 90401,
    "IA": 100827,
    "ID": 75668,
    "IL": 105623,
    "IN": 86973,
    "KS": 95906,
    "KY": 75625,
    "LA": 112497,
    "MA": 115649,
    "MD": 116844,
    "ME": 70295,
    "MI": 96213,
    "MN": 100577,
    "MO": 101169,
    "MS": 79750,
    "MT": 66395,
    "NC": 98226,
    "ND": 90794,
    "NE": 83626,
    "NH": 102839,
    "NJ": 106906,
    "NM": 90178,
    "NV": 80998,
    "NY": 123480,
    "OH": 86118,
    "OK": 95077,
    "OR": 108973,
    "PA": 98273,
    "PR": 60816,
    "RI": 81937,
    "SC": 97210,
    "SD": 67267,
    "TN": 89211,
    "TX": 105239,
    "UT": 93051,
    "VA": 112573,
    "VT": 85996,
    "WA": 114226,
    "WI": 87326,
    "WV": 73199,
    "WY": 88432
  },
  "source_url": "https://www.indeed.com/career/software-engineer/salaries"
}
```
