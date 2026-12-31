# Lever Job Details

Get a Lever job by its URL, or by company slug and job ID. Returns the title, department, team, locations, employment type, workplace type, posting date, salary range, full description and apply link.

## Endpoint

```
GET /v1/lever/job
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
| `url` | One required | Job page URL on jobs.lever.co (e.g. `https://jobs.lever.co/matchgroup/cb977666-1e41-4098-ad9c-6ab387e56a7a`) |
| `company` | One required | Company slug, the name after jobs.lever.co/ (e.g. `matchgroup`), used with `job_id` |
| `job_id` | One required | Job ID (e.g. `cb977666-1e41-4098-ad9c-6ab387e56a7a`), used with `company` |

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
| `job.job_type` | string | Employment type (e.g. `full_time`, `part_time`, `contract`, `internship`) |
| `job.is_remote` | boolean | Whether the job is remote |
| `job.workplace_type` | string | Workplace type: `remote`, `hybrid` or `onsite` |
| `job.date` | string | Date and time posted (UTC) |
| `job.apply_url` | string | Application form URL |
| `job.description_html` | string | Full job description, as HTML |
| `job.description` | string | Full job description, as plain text |
| `job.is_new` | boolean | Whether the job was posted in the last 15 days |
| `job.salary_min` | number | Lower end of the salary range, in `salary_currency` |
| `job.salary_max` | number | Upper end of the salary range, in `salary_currency` |
| `job.salary_currency` | string | Currency code of the salary (e.g. `USD`) |
| `job.salary_source` | string | Part of the posting that states the salary (e.g. `description`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/lever/job?company=matchgroup&job_id=cb977666-1e41-4098-ad9c-6ab387e56a7a" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/lever/job",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "matchgroup", "job_id": "cb977666-1e41-4098-ad9c-6ab387e56a7a"}
)
print(response.json())
```

## Example Response

```json
{
  "job": {
    "job_id": "cb977666-1e41-4098-ad9c-6ab387e56a7a",
    "title": "Android Engineer III",
    "url": "https://jobs.lever.co/matchgroup/cb977666-1e41-4098-ad9c-6ab387e56a7a",
    "company": "matchgroup",
    "location": "New York, New York",
    "locations": [
      "New York, New York"
    ],
    "department": "Hinge",
    "team": "Engineering",
    "job_type": "full_time",
    "is_remote": false,
    "workplace_type": "hybrid",
    "date": "2026-08-21 19:01:52",
    "apply_url": "https://jobs.lever.co/matchgroup/cb977666-1e41-4098-ad9c-6ab387e56a7a/apply",
    "description_html": "<div><b style=\"font-size: 24px\">Hinge is the dating app designed to be deleted</b></div><div><br></div><div><span style=\"font-size: 11pt\">In today's digital world, finding genuine relationships is tougher than ever. At Hinge, we’re on a mission to inspire intimate connection to create a less lonely world. We’re obsessed with understanding our users’ behaviors to help them find love, and our success is defined by one simple metric– setting up great dates. With millions of users across the globe,…",
    "description": "Hinge is the dating app designed to be deleted\n\nIn today's digital world, finding genuine relationships is tougher than ever. At Hinge, we’re on a mission to inspire intimate connection to create a less lonely world. We’re obsessed with understanding our users’ behaviors to help them find love, and our success is defined by one simple metric– setting up great dates. With millions of users across the globe, we’ve become the most trusted way to find a relationship, for all.\n\n\nAbout the Role\n \nAs a…",
    "is_new": false,
    "salary_min": null,
    "salary_max": null,
    "salary_currency": null,
    "salary_source": null
  }
}
```
