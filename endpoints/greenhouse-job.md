# Greenhouse Job Details

Get a Greenhouse job by its URL, or by board token and job ID. Returns the title, department, locations, workplace type, posting and update dates, requisition ID, salary range, full description and apply link.

## Endpoint

```
GET /v1/greenhouse/job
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
| `url` | One required | Job page URL on greenhouse.io (e.g. `https://job-boards.greenhouse.io/wikimedia/jobs/8506527`), or on the company's own site together with `company` |
| `company` | One required | Board token, the name after greenhouse.io/ (e.g. `wikimedia`), used with `job_id` or with a job link on the company's own site |
| `job_id` | One required | Job ID (e.g. `8506527`), used with `company` |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `job` | object | The job |
| `job.job_id` | string | Job ID |
| `job.title` | string | Job title |
| `job.url` | string | Job page URL |
| `job.company` | string | Company name |
| `job.location` | string | Location of the job |
| `job.locations` | array | Offices or regions the job is listed under |
| `job.department` | string | Department the job is in |
| `job.is_remote` | boolean | Whether the job is remote |
| `job.workplace_type` | string | Workplace type (e.g. `remote`) |
| `job.date` | string | Date and time posted (UTC) |
| `job.updated_at` | string | Date and time last updated (UTC) |
| `job.requisition_id` | string | Requisition ID set by the company |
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
curl "https://apidirect.io/v1/greenhouse/job?company=wikimedia&job_id=8506527" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/greenhouse/job",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "wikimedia", "job_id": "8506527"}
)
print(response.json())
```

## Example Response

```json
{
  "job": {
    "job_id": "8506527",
    "title": "Data Scientist II, Community Growth",
    "url": "https://job-boards.greenhouse.io/wikimedia/jobs/8506527",
    "company": "Wikimedia Foundation",
    "location": "Remote",
    "locations": [
      "Remote"
    ],
    "department": "Advancement",
    "is_remote": true,
    "workplace_type": "remote",
    "date": "2026-12-21 21:49:09",
    "updated_at": "2026-12-21 21:49:09",
    "requisition_id": "n/a",
    "apply_url": "https://job-boards.greenhouse.io/wikimedia/jobs/8506527#app",
    "description_html": "<p><strong>Duration: Contract: 6-month contract, with potential for extension or conversion</strong></p>\n<p><strong>Summary</strong></p>\n<p>The Community Growth team at the Wikimedia Foundation works to improve knowledge equity by supporting our global communities of volunteers through grantmaking, capacity development, and strategic partnership building. We are looking for a Data Scientist II to support the Community Impact &amp; Analytics team with data management and analysis related to the W…",
    "description": "Duration: Contract: 6-month contract, with potential for extension or conversion\n\nSummary\n\nThe Community Growth team at the Wikimedia Foundation works to improve knowledge equity by supporting our global communities of volunteers through grantmaking, capacity development, and strategic partnership building. We are looking for a Data Scientist II to support the Community Impact & Analytics team with data management and analysis related to the Wikimedia movement's ecosystem. The initial focus of t…",
    "is_new": true,
    "salary_min": null,
    "salary_max": null,
    "salary_currency": null,
    "salary_source": null
  }
}
```
