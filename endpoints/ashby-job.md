# Ashby Job Details

Get an Ashby job by its URL, or by company slug and job ID. Returns the title, department, team, locations, employment type, workplace type, posting date, salary range, compensation tiers, full description and apply link.

## Endpoint

```
GET /v1/ashby/job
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
| `url` | One required | Job page URL on jobs.ashbyhq.com (e.g. `https://jobs.ashbyhq.com/linear/12f8f208-0b9c-4569-bb3d-41c8a197029e`) |
| `company` | One required | Company slug, the name after jobs.ashbyhq.com/ (e.g. `linear`), used with `job_id` |
| `job_id` | One required | Job ID (e.g. `12f8f208-0b9c-4569-bb3d-41c8a197029e`), used with `company` |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `job` | object | The job |
| `job.job_id` | string | Job ID |
| `job.title` | string | Job title |
| `job.url` | string | Job page URL |
| `job.company` | string | Company slug |
| `job.location` | string | Main location of the job |
| `job.locations` | array | All locations of the job |
| `job.department` | string | Department the job is in |
| `job.team` | string | Team the job is in |
| `job.job_type` | string | Employment type (e.g. `full_time`, `contract`, `internship`) |
| `job.is_remote` | boolean | Whether the job allows remote work, fully or in part |
| `job.workplace_type` | string | Workplace type: `remote`, `hybrid` or `onsite` |
| `job.date` | string | Date and time posted (UTC) |
| `job.apply_url` | string | Application form URL |
| `job.compensation_text` | string | Compensation as displayed, including equity and other pay |
| `job.salary_text` | string | Salary range as displayed |
| `job.compensation_tiers` | array | Compensation tiers, such as one per location |
| `job.compensation_tiers[].summary` | string | Compensation of the tier as displayed |
| `job.compensation_tiers[].title` | string | Tier name (e.g. `US Remote`) |
| `job.compensation_tiers[].components` | array | Parts that make up the tier's compensation |
| `job.compensation_tiers[].components[].summary` | string | Compensation of the component as displayed |
| `job.compensation_tiers[].components[].compensation_type` | string | Component type (e.g. `Salary`, `EquityCashValue`, `Commission`, `Bonus`) |
| `job.compensation_tiers[].components[].interval` | string | Period the amounts cover (e.g. `1 YEAR`, `1 HOUR`) |
| `job.compensation_tiers[].components[].currency` | string | Currency code of the amounts (e.g. `USD`) |
| `job.compensation_tiers[].components[].min_value` | integer | Lower end of the component's range, in `currency` |
| `job.compensation_tiers[].components[].max_value` | integer | Upper end of the component's range, in `currency` |
| `job.description_html` | string | Full job description, as HTML |
| `job.description` | string | Full job description, as plain text |
| `job.salary_min` | number | Lower end of the salary range, in `salary_currency` |
| `job.salary_max` | number | Upper end of the salary range, in `salary_currency` |
| `job.salary_currency` | string | Currency code of the salary (e.g. `USD`) |
| `job.salary_source` | string | Part of the posting the salary was read from: `structured` (compensation fields) or `description` (job description) |
| `job.is_new` | boolean | Whether the job was posted in the last 15 days |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/ashby/job?company=linear&job_id=12f8f208-0b9c-4569-bb3d-41c8a197029e" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/ashby/job",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "linear", "job_id": "12f8f208-0b9c-4569-bb3d-41c8a197029e"}
)
print(response.json())
```

## Example Response

```json
{
  "job": {
    "job_id": "12f8f208-0b9c-4569-bb3d-41c8a197029e",
    "title": "Senior / Staff Product Engineer",
    "url": "https://jobs.ashbyhq.com/linear/12f8f208-0b9c-4569-bb3d-41c8a197029e",
    "company": "linear",
    "location": "North America",
    "locations": [
      "North America"
    ],
    "department": "Product",
    "team": "Engineering",
    "job_type": "full_time",
    "is_remote": true,
    "workplace_type": "remote",
    "date": "2026-03-04 02:08:44",
    "apply_url": "https://jobs.ashbyhq.com/linear/12f8f208-0b9c-4569-bb3d-41c8a197029e/application",
    "compensation_text": "$240K – $320K • Offers Equity",
    "salary_text": "$240K - $320K",
    "compensation_tiers": [
      {
        "summary": "$240K – $320K • Offers Equity",
        "title": "US Remote",
        "components": [
          {
            "summary": "Offers Equity",
            "compensation_type": "EquityCashValue",
            "interval": "1 YEAR",
            "currency": "USD",
            "min_value": null,
            "max_value": null
          },
          {
            "summary": "$240K – $320K",
            "compensation_type": "Salary",
            "interval": "1 YEAR",
            "currency": "USD",
            "min_value": 240000,
            "max_value": 320000
          }
        ]
      }
    ],
    "description_html": "<p style=\"min-height:1.5em\">At Linear, we're building the product development system for teams and agents. AI is fundamentally changing how software gets built, and we’re shaping the tools this new era requires.</p><p style=\"min-height:1.5em\">Founded in 2019, Linear has become the platform of choice for more than 50,000 companies (including OpenAI, Coinbase, and Ramp) to plan, build, and ship their products. Today, our team is distributed across North America, Europe, and Australia, and we’re co…",
    "description": "At Linear, we're building the product development system for teams and agents. AI is fundamentally changing how software gets built, and we’re shaping the tools this new era requires.\n\nFounded in 2019, Linear has become the platform of choice for more than 50,000 companies (including OpenAI, Coinbase, and Ramp) to plan, build, and ship their products. Today, our team is distributed across North America, Europe, and Australia, and we’re continuing to grow internationally. What unites us is relent…",
    "salary_min": 240000,
    "salary_max": 320000,
    "salary_currency": "USD",
    "salary_source": "structured",
    "is_new": false
  }
}
```
