# Greenhouse Company Jobs

Get a company's open jobs on Greenhouse by board token or job board URL. Returns each job's title, department, locations, workplace type, posting and update dates, requisition ID, salary range, full description and apply link.

## Endpoint

```
GET /v1/greenhouse/company/jobs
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
| `company` | Yes | Greenhouse job board URL or board token, the name after greenhouse.io/ (e.g. `wikimedia`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `jobs` | array | Array of open jobs |
| `jobs[].job_id` | string | Job ID |
| `jobs[].title` | string | Job title |
| `jobs[].url` | string | Job page URL |
| `jobs[].company` | string | Company name |
| `jobs[].location` | string | Location of the job |
| `jobs[].locations` | array | Offices or regions the job is listed under |
| `jobs[].department` | string | Department the job is in |
| `jobs[].is_remote` | boolean | Whether the job is remote |
| `jobs[].workplace_type` | string | Workplace type (e.g. `remote`) |
| `jobs[].date` | string | Date and time posted (UTC) |
| `jobs[].updated_at` | string | Date and time last updated (UTC) |
| `jobs[].requisition_id` | string | Requisition ID set by the company |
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
curl "https://apidirect.io/v1/greenhouse/company/jobs?company=wikimedia" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/greenhouse/company/jobs",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "wikimedia"}
)
print(response.json())
```

## Example Response

```json
{
  "jobs": [
    {
      "job_id": "8501766",
      "title": "Committee Support Specialist, Affiliations Committee (Contract)",
      "url": "https://job-boards.greenhouse.io/wikimedia/jobs/8501766",
      "company": "Wikimedia Foundation",
      "location": "Remote",
      "locations": [
        "Remote"
      ],
      "department": "Advancement",
      "is_remote": true,
      "workplace_type": "remote",
      "date": "2026-12-22 20:03:49",
      "updated_at": "2026-12-22 20:03:49",
      "requisition_id": "n/a",
      "apply_url": "https://job-boards.greenhouse.io/wikimedia/jobs/8501766#app",
      "description_html": "<p><strong>Summary</strong></p>\n<p>The Wikimedia movement aims to ensure everyone, everywhere has access to free knowledge. In order to better support the growth of a thriving, inclusive free knowledge movement, the Wikimedia Foundation is focused on building strong and diverse communities of knowledge contributors around the world. Our goal of ‘knowledge equity’ includes a particular emphasis on traditionally excluded groups (e.g., women, people of color, minority or marginalized groups, ‘the g…",
      "description": "Summary\n\nThe Wikimedia movement aims to ensure everyone, everywhere has access to free knowledge. In order to better support the growth of a thriving, inclusive free knowledge movement, the Wikimedia Foundation is focused on building strong and diverse communities of knowledge contributors around the world. Our goal of ‘knowledge equity’ includes a particular emphasis on traditionally excluded groups (e.g., women, people of color, minority or marginalized groups, ‘the global south,’ indigenous c…",
      "is_new": true,
      "salary_min": null,
      "salary_max": null,
      "salary_currency": null,
      "salary_source": null
    }
  ],
  "total": 17,
  "count": 17
}
```
