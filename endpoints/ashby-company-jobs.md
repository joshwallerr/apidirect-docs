# Ashby Company Jobs

Get a company's open jobs on Ashby by company slug or job board URL. Returns each job's title, department, team, locations, employment type, workplace type, posting date, salary range, compensation tiers, full description and apply link.

## Endpoint

```
GET /v1/ashby/company/jobs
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
| `company` | Yes | Ashby job board URL or company slug, the name after jobs.ashbyhq.com/ (e.g. `linear`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `jobs` | array | Array of open jobs |
| `jobs[].job_id` | string | Job ID |
| `jobs[].title` | string | Job title |
| `jobs[].url` | string | Job page URL |
| `jobs[].company` | string | Company slug |
| `jobs[].location` | string | Main location of the job |
| `jobs[].locations` | array | All locations of the job |
| `jobs[].department` | string | Department the job is in |
| `jobs[].team` | string | Team the job is in |
| `jobs[].job_type` | string | Employment type (e.g. `full_time`, `contract`, `internship`) |
| `jobs[].is_remote` | boolean | Whether the job allows remote work, fully or in part |
| `jobs[].workplace_type` | string | Workplace type: `remote`, `hybrid` or `onsite` |
| `jobs[].date` | string | Date and time posted (UTC) |
| `jobs[].apply_url` | string | Application form URL |
| `jobs[].description_html` | string | Full job description, as HTML |
| `jobs[].description` | string | Full job description, as plain text |
| `jobs[].is_new` | boolean | Whether the job was posted in the last 15 days |
| `jobs[].compensation_text` | string | Compensation as displayed, including equity and other pay |
| `jobs[].salary_text` | string | Salary range as displayed |
| `jobs[].compensation_tiers` | array | Compensation tiers, such as one per location |
| `jobs[].compensation_tiers[].summary` | string | Compensation of the tier as displayed |
| `jobs[].compensation_tiers[].title` | string | Tier name (e.g. `US Remote`) |
| `jobs[].compensation_tiers[].additional_information` | string | Extra details about the tier (e.g. `70/30 split`) |
| `jobs[].compensation_tiers[].components` | array | Parts that make up the tier's compensation |
| `jobs[].compensation_tiers[].components[].summary` | string | Compensation of the component as displayed |
| `jobs[].compensation_tiers[].components[].compensation_type` | string | Component type (e.g. `Salary`, `EquityCashValue`, `Commission`, `Bonus`) |
| `jobs[].compensation_tiers[].components[].interval` | string | Period the amounts cover (e.g. `1 YEAR`, `1 HOUR`) |
| `jobs[].compensation_tiers[].components[].currency` | string | Currency code of the amounts (e.g. `USD`) |
| `jobs[].compensation_tiers[].components[].min_value` | number | Lower end of the component's range, in `currency` |
| `jobs[].compensation_tiers[].components[].max_value` | number | Upper end of the component's range, in `currency` |
| `jobs[].salary_min` | number | Lower end of the salary range, in `salary_currency` |
| `jobs[].salary_max` | number | Upper end of the salary range, in `salary_currency` |
| `jobs[].salary_currency` | string | Currency code of the salary (e.g. `USD`) |
| `jobs[].salary_source` | string | Part of the posting the salary was read from: `structured` (compensation fields) or `description` (job description) |
| `total` | integer | Total number of open jobs at the company |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/ashby/company/jobs?company=linear" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/ashby/company/jobs",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "linear"}
)
print(response.json())
```

## Example Response

```json
{
  "jobs": [
    {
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
      "description_html": "<p style=\"min-height:1.5em\">At Linear, we're building the product development system for teams and agents. AI is fundamentally changing how software gets built, and we’re shaping the tools this new era requires.</p><p style=\"min-height:1.5em\">Founded in 2019, Linear has become the platform of choice for more than 50,000 companies (including OpenAI, Coinbase, and Ramp) to plan, build, and ship their products. Today, our team is distributed across North America, Europe, and Australia, and we’re co…",
      "description": "At Linear, we're building the product development system for teams and agents. AI is fundamentally changing how software gets built, and we’re shaping the tools this new era requires.\n\nFounded in 2019, Linear has become the platform of choice for more than 50,000 companies (including OpenAI, Coinbase, and Ramp) to plan, build, and ship their products. Today, our team is distributed across North America, Europe, and Australia, and we’re continuing to grow internationally. What unites us is relent…",
      "is_new": false,
      "compensation_text": "$240K – $320K • Offers Equity",
      "salary_text": "$240K - $320K",
      "compensation_tiers": [
        {
          "summary": "$240K – $320K • Offers Equity",
          "title": "US Remote",
          "additional_information": null,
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
      "salary_min": 240000,
      "salary_max": 320000,
      "salary_currency": "USD",
      "salary_source": "structured"
    }
  ],
  "total": 31,
  "count": 31
}
```
