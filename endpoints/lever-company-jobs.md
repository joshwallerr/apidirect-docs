# Lever Company Jobs

Get a company's open jobs on Lever by company slug or job board URL. Returns each job's title, department, team, locations, employment type, workplace type, posting date, salary range, full description and apply link.

## Endpoint

```
GET /v1/lever/company/jobs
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
| `company` | Yes | Lever job board URL or company slug, the name after jobs.lever.co/ (e.g. `matchgroup`) |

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
| `jobs[].job_type` | string | Employment type (e.g. `full_time`, `part_time`, `contract`, `internship`) |
| `jobs[].is_remote` | boolean | Whether the job is remote |
| `jobs[].workplace_type` | string | Workplace type: `remote`, `hybrid` or `onsite` |
| `jobs[].date` | string | Date and time posted (UTC) |
| `jobs[].apply_url` | string | Application form URL |
| `jobs[].description_html` | string | Full job description, as HTML |
| `jobs[].description` | string | Full job description, as plain text |
| `jobs[].is_new` | boolean | Whether the job was posted in the last 15 days |
| `jobs[].salary_min` | number | Lower end of the salary range, in `salary_currency` |
| `jobs[].salary_max` | number | Upper end of the salary range, in `salary_currency` |
| `jobs[].salary_currency` | string | Currency code of the salary (e.g. `USD`) |
| `jobs[].salary_source` | string | Part of the posting that states the salary (e.g. `description`) |
| `total` | integer | Total number of open jobs at the company |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/lever/company/jobs?company=matchgroup" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/lever/company/jobs",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "matchgroup"}
)
print(response.json())
```

## Example Response

```json
{
  "jobs": [
    {
      "job_id": "eed7e4b0-43b7-47fa-9d3f-5824404c7e4d",
      "title": "Sr. Product Manager, Revenue",
      "url": "https://jobs.lever.co/matchgroup/eed7e4b0-43b7-47fa-9d3f-5824404c7e4d",
      "company": "matchgroup",
      "location": "Los Angeles, California",
      "locations": [
        "Los Angeles, California",
        "San Francisco, California",
        "Palo Alto, California"
      ],
      "department": "Tinder",
      "team": "Product Management",
      "job_type": "full_time",
      "is_remote": false,
      "workplace_type": "hybrid",
      "date": "2026-11-25 22:04:32",
      "apply_url": "https://jobs.lever.co/matchgroup/eed7e4b0-43b7-47fa-9d3f-5824404c7e4d/apply",
      "description_html": "<h3><strong>Our Mission</strong></h3>\n<p>As humans, there are few things more exciting than meeting someone new. At Tinder, we’re inspired by the challenge of keeping the magic of human connection alive. With tens of millions of users, hundreds of millions of downloads, 2+ billion swipes per day, 20+ million matches per day, and a presence in 190+ countries, our reach is expansive—and rapidly growing.&nbsp;</p>\n<p>We work together to solve complex problems. Behind the simplicity of every match,…",
      "description": "Our Mission\nAs humans, there are few things more exciting than meeting someone new. At Tinder, we’re inspired by the challenge of keeping the magic of human connection alive. With tens of millions of users, hundreds of millions of downloads, 2+ billion swipes per day, 20+ million matches per day, and a presence in 190+ countries, our reach is expansive—and rapidly growing. \nWe work together to solve complex problems. Behind the simplicity of every match, we think deeply about human relationships…",
      "is_new": false,
      "salary_min": null,
      "salary_max": null,
      "salary_currency": null,
      "salary_source": null
    }
  ],
  "total": 64,
  "count": 64
}
```
