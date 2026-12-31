# Workday Job Details

Get a Workday job posting by URL, job ID or requisition ID. Returns the full description, locations, workplace type, time type, hiring company, pay ranges, posting date and apply link, plus the similar jobs the career site recommends.

## Endpoint

```
GET /v1/workday/job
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
| `url` | Yes | Workday job URL, job ID or requisition ID (e.g. `JR2028215`) |
| `company` | No | Career site the job is on: career site URL, tenant and site ID (e.g. `nvidia/NVIDIAExternalCareerSite`), or the tenant alone for the company's first career site (e.g. `nvidia`). Required when `url` is an ID |
| `language` | No | Language of the results, as a locale code (e.g. `de-DE`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `job` | object | The job posting |
| `job.job_id` | string | Job ID, the last part of the job URL (e.g. `CAD-Engineer_JR2014480-1`) |
| `job.requisition_id` | string | Requisition ID, the employer's reference for the job (e.g. `JR2018162`) |
| `job.workday_id` | string | Workday's own ID for the job posting |
| `job.title` | string | Job title |
| `job.url` | string | Job page URL |
| `job.apply_url` | string | URL of the application page |
| `job.location` | string | Primary location |
| `job.additional_locations` | array | Other locations the job is open in |
| `job.location_count` | integer | Number of locations |
| `job.requisition_location` | string | Location on the requisition (e.g. `US, CA, Santa Clara`) |
| `job.country` | string | Country the job is in |
| `job.country_code` | string | ISO country code (e.g. `US`) |
| `job.country_id` | string | Workday country ID, accepted by the `country` filter |
| `job.workplace_type` | string | Workplace type as the career site names it (e.g. `Remote`, `Hybrid`) |
| `job.time_type` | string | Time type as the career site names it (e.g. `Full time`) |
| `job.date` | string | Date the job was posted |
| `job.posted_relative` | string | Posting age as displayed (e.g. `Posted 16 Days Ago`) |
| `job.posted_days_ago` | integer | Number of days since the job was posted (`30` can mean 30 or more) |
| `job.is_accepting_applications` | boolean | Whether the job accepts applications |
| `job.is_posted` | boolean | Whether the job is posted on the career site |
| `job.has_resume_parsing` | boolean | Whether the application form can be filled in from a resume |
| `job.hiring_company` | string | Legal entity that is hiring (e.g. `NVIDIA USA`) |
| `job.pay_ranges` | array | Pay ranges stated in the job description |
| `job.pay_ranges[].salary_min` | number | Lowest pay in the range |
| `job.pay_ranges[].salary_max` | number | Highest pay in the range |
| `job.pay_ranges[].salary_currency` | string | Currency code of the range |
| `job.pay_ranges[].label` | string | What the range applies to (e.g. `Level 4`) |
| `job.pay_text` | array | Passages of the job description that state the pay |
| `job.emails` | array | Email addresses in the job description |
| `job.description` | string | Job description, as plain text |
| `job.description_html` | string | Job description, as HTML |
| `job.similar_jobs` | array | Jobs the career site recommends next to this one |
| `job.similar_jobs[].job_id` | string | Job ID, the last part of the job URL (e.g. `CAD-Engineer_JR2014480-1`) |
| `job.similar_jobs[].title` | string | Job title |
| `job.similar_jobs[].url` | string | Job page URL |
| `job.similar_jobs[].location` | string | Job location, or the number of locations when there are several (e.g. `2 Locations`) |
| `job.similar_jobs[].location_count` | integer | Number of locations |
| `job.similar_jobs[].time_type` | string | Time type as the career site names it (e.g. `Full time`) |
| `job.similar_jobs[].posted_relative` | string | Posting age as displayed (e.g. `Posted 16 Days Ago`) |
| `job.similar_jobs[].posted_days_ago` | integer | Number of days since the job was posted (`30` can mean 30 or more) |
| `job.similar_jobs[].is_posted_days_ago_open_ended` | boolean | Whether `posted_days_ago` is a minimum, as in `Posted 30+ Days Ago` |
| `job.similar_jobs[].posted_date_estimate` | string | Date the job was posted, estimated from `posted_days_ago` |
| `job.similar_jobs[].date` | string | Date the job was posted |
| `site` | object | The career site |
| `site.tenant` | string | Workday tenant, the company's ID on Workday (e.g. `nvidia`) |
| `site.data_center` | string | Workday data center the career site is on (e.g. `wd5`) |
| `site.host` | string | Hostname of the career site |
| `site.site_id` | string | Career site ID (e.g. `NVIDIAExternalCareerSite`) |
| `site.url` | string | Career site URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/workday/job?url=Senior-Systems-Software-Engineer--Workload-Systems-Engineering_JR2028215&company=nvidia%2FNVIDIAExternalCareerSite" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/workday/job",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "Senior-Systems-Software-Engineer--Workload-Systems-Engineering_JR2028215", "company": "nvidia/NVIDIAExternalCareerSite"}
)
print(response.json())
```

## Example Response

```json
{
  "job": {
    "job_id": "Senior-Systems-Software-Engineer--Workload-Systems-Engineering_JR2028215",
    "requisition_id": "JR2028215",
    "workday_id": "d78cc46938e010389d5dbc32ad9a0000",
    "title": "Senior Systems Software Engineer, Workload Systems Engineering",
    "url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Software-Engineer--Workload-Systems-Engineering_JR2028215",
    "apply_url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Software-Engineer--Workload-Systems-Engineering_JR2028215/apply",
    "location": "US, CA, Santa Clara",
    "additional_locations": [],
    "location_count": 1,
    "requisition_location": "US, CA, Santa Clara",
    "country": "United States of America",
    "country_code": "US",
    "country_id": "bc33aa3152ec42d4995f4791a106ed09",
    "workplace_type": null,
    "time_type": "Full time",
    "date": "2026-11-25",
    "posted_relative": "Posted 30+ Days Ago",
    "posted_days_ago": 30,
    "is_accepting_applications": true,
    "is_posted": true,
    "has_resume_parsing": true,
    "hiring_company": "NVIDIA USA",
    "pay_ranges": [
      {
        "salary_min": 187500,
        "salary_max": 364000,
        "salary_currency": "USD",
        "label": "Level 4"
      },
      {
        "salary_min": 232500,
        "salary_max": 442000,
        "salary_currency": "USD",
        "label": "Level 5"
      }
    ],
    "pay_text": [
      "187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5."
    ],
    "emails": [],
    "description": "NVIDIA is seeking a senior systems software engineer to help engineering teams run demanding build, simulation, and validation workloads efficiently and reliably. Our Workload Systems Engineering team connects customer workflows with the infrastructure that performs them. We develop self-service mechanisms and clear diagnostics, investigate performance and reliability across system boundaries, and deliver measured infrastructure improvements with the teams that own the underlying components.\n\nYo…",
    "description_html": "<p>NVIDIA is seeking a senior systems software engineer to help engineering teams run demanding build, simulation, and validation workloads efficiently and reliably. Our Workload Systems Engineering team connects customer workflows with the infrastructure that performs them. We develop self-service mechanisms and clear diagnostics, investigate performance and reliability across system boundaries, and deliver measured infrastructure improvements with the teams that own the underlying components.<…",
    "similar_jobs": [
      {
        "job_id": "Senior-Systems-Software-Engineer--Containers-and-Kubernetes_JR2024616-1",
        "title": "Senior Systems Software Engineer, Containers and Kubernetes",
        "url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Software-Engineer--Containers-and-Kubernetes_JR2024616-1",
        "location": "4 Locations",
        "location_count": 4,
        "time_type": "Full time",
        "posted_relative": "Posted 30+ Days Ago",
        "posted_days_ago": 30,
        "is_posted_days_ago_open_ended": true,
        "posted_date_estimate": null,
        "date": "2026-11-25"
      },
      {
        "job_id": "Senior-Systems-Software-Engineer--Accelerated-Kubernetes-Performance-and-Scale---DGX-Cloud_JR2020019",
        "title": "Senior Systems Software Engineer, Accelerated Kubernetes Performance and Scale - DGX Cloud",
        "url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Software-Engineer--Accelerated-Kubernetes-Performance-and-Scale---DGX-Cloud_JR2020019",
        "location": "2 Locations",
        "location_count": 2,
        "time_type": "Full time",
        "posted_relative": "Posted 30+ Days Ago",
        "posted_days_ago": 30,
        "is_posted_days_ago_open_ended": true,
        "posted_date_estimate": null,
        "date": "2026-11-25"
      }
    ]
  },
  "site": {
    "tenant": "nvidia",
    "data_center": "wd5",
    "host": "nvidia.wd5.myworkdayjobs.com",
    "site_id": "NVIDIAExternalCareerSite",
    "url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite"
  }
}
```
