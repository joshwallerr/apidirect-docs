# Workable Job Details

Get a Workable job by its URL, or by account subdomain and job ID. Returns the title, department, locations, employment type, workplace type, posting date, requisition ID, salary range, full description and apply link.

## Endpoint

```
GET /v1/workable/job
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
| `url` | One required | Job page URL on apply.workable.com (e.g. `https://apply.workable.com/huggingface/j/DB4D7C0EC8/`) |
| `company` | One required | Account subdomain, the name after apply.workable.com/ (e.g. `huggingface`), used with `job_id` |
| `job_id` | One required | Job ID (e.g. `DB4D7C0EC8`), used with `company` |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `job` | object | The job |
| `job.job_id` | string | Job ID |
| `job.title` | string | Job title |
| `job.url` | string | Job page URL |
| `job.company` | string | Account subdomain of the company |
| `job.location` | string | Main location of the job |
| `job.locations` | array | All locations of the job |
| `job.department` | string | Department the job is in |
| `job.job_type` | string | Employment type (e.g. `full_time`, `part_time`, `contract`, `temporary`) |
| `job.is_remote` | boolean | Whether the job is remote |
| `job.workplace_type` | string | Workplace type: `remote`, `hybrid` or `onsite` |
| `job.date` | string | Date and time posted (UTC) |
| `job.requisition_id` | string | Requisition ID set by the company |
| `job.apply_url` | string | Application form URL |
| `job.description_html` | string | Full job description, as HTML |
| `job.description` | string | Full job description, as plain text |
| `job.is_new` | boolean | Whether the job was posted in the last 15 days |
| `job.salary_min` | number | Lower end of the salary range, in `salary_currency` |
| `job.salary_max` | number | Upper end of the salary range, in `salary_currency` |
| `job.salary_currency` | string | Currency code of the salary (e.g. `USD`) |
| `job.salary_source` | string | Part of the posting the salary was read from (e.g. `description`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/workable/job?company=huggingface&job_id=DB4D7C0EC8" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/workable/job",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "huggingface", "job_id": "DB4D7C0EC8"}
)
print(response.json())
```

## Example Response

```json
{
  "job": {
    "job_id": "DB4D7C0EC8",
    "title": "Senior Open-Source Python Engineer, ML Developer Tools - EMEA Remote",
    "url": "https://apply.workable.com/huggingface/j/DB4D7C0EC8/",
    "company": "huggingface",
    "location": "France",
    "locations": [
      "France"
    ],
    "department": "Product",
    "job_type": "full_time",
    "is_remote": true,
    "workplace_type": "remote",
    "date": "2026-09-21 00:00:00",
    "requisition_id": "",
    "apply_url": "https://apply.workable.com/huggingface/j/DB4D7C0EC8/apply/",
    "description_html": "<p>At Hugging Face, we're on a journey to democratize good AI. We are building the fastest growing platform for AI builders with over 20 million users who collectively shared over 3 million models, 1 million datasets &amp; 1.5 million apps. Our open-source libraries have more than 750,000 stars on GitHub.</p><p></p><p><strong>About the Role</strong></p><p>Roles at Hugging Face are very fluid and dynamic — we are looking for someone who is comfortable taking on different challenges that will evol…",
    "description": "At Hugging Face, we're on a journey to democratize good AI. We are building the fastest growing platform for AI builders with over 20 million users who collectively shared over 3 million models, 1 million datasets & 1.5 million apps. Our open-source libraries have more than 750,000 stars on GitHub.\n\nAbout the Role\nRoles at Hugging Face are very fluid and dynamic — we are looking for someone who is comfortable taking on different challenges that will evolve over time.\nYou'll join the Applications…",
    "is_new": false,
    "salary_min": null,
    "salary_max": null,
    "salary_currency": null,
    "salary_source": null
  }
}
```
