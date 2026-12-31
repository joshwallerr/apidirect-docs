# Workable Company Jobs

Get a company's open jobs on Workable by account subdomain or job board URL. Returns each job's title, department, locations, employment type, workplace type, posting date, requisition ID and apply link.

## Endpoint

```
GET /v1/workable/company/jobs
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
| `company` | Yes | Workable job board URL or account subdomain, the name after apply.workable.com/ (e.g. `huggingface`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `jobs` | array | Array of open jobs |
| `jobs[].job_id` | string | Job ID |
| `jobs[].title` | string | Job title |
| `jobs[].url` | string | Job page URL |
| `jobs[].company` | string | Account subdomain of the company |
| `jobs[].location` | string | Main location of the job |
| `jobs[].locations` | array | All locations of the job |
| `jobs[].department` | string | Department the job is in |
| `jobs[].job_type` | string | Employment type (e.g. `full_time`, `part_time`, `contract`, `temporary`) |
| `jobs[].is_remote` | boolean | Whether the job is remote |
| `jobs[].workplace_type` | string | Workplace type: `remote`, `hybrid` or `onsite` |
| `jobs[].date` | string | Date and time posted (UTC) |
| `jobs[].requisition_id` | string | Requisition ID set by the company |
| `jobs[].apply_url` | string | Application form URL |
| `jobs[].is_new` | boolean | Whether the job was posted in the last 15 days |
| `total` | integer | Total number of open jobs at the company |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/workable/company/jobs?company=huggingface" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/workable/company/jobs",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "huggingface"}
)
print(response.json())
```

## Example Response

```json
{
  "jobs": [
    {
      "job_id": "8BAF068A58",
      "title": "Trust & Safety Legal Operations Specialist - EMEA Remote",
      "url": "https://apply.workable.com/huggingface/j/8BAF068A58/",
      "company": "huggingface",
      "location": "Paris, Île-de-France, France",
      "locations": [
        "Paris, Île-de-France, France"
      ],
      "department": "Open Source",
      "job_type": "full_time",
      "is_remote": true,
      "workplace_type": "remote",
      "date": "2026-12-23 00:00:00",
      "requisition_id": "",
      "apply_url": "https://apply.workable.com/huggingface/j/8BAF068A58/apply/",
      "is_new": true
    },
    {
      "job_id": "B702FCB6B1",
      "title": "Trust & Safety Legal Operations Specialist - US Remote",
      "url": "https://apply.workable.com/huggingface/j/B702FCB6B1/",
      "company": "huggingface",
      "location": "New York, New York, United States",
      "locations": [
        "New York, New York, United States"
      ],
      "department": "Open Source",
      "job_type": "full_time",
      "is_remote": true,
      "workplace_type": "remote",
      "date": "2026-12-23 00:00:00",
      "requisition_id": "",
      "apply_url": "https://apply.workable.com/huggingface/j/B702FCB6B1/apply/",
      "is_new": true
    }
  ],
  "total": 7,
  "count": 7
}
```
