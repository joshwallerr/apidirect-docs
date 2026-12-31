# Workday Similar Jobs

Get the jobs a Workday career site recommends next to a job posting, by job URL, job ID or requisition ID. Returns up to 5 jobs with title, location, time type, posting date and link.

## Endpoint

```
GET /v1/workday/job/similar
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

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `job` | object | The job the results are similar to |
| `job.job_id` | string | Job ID, the last part of the job URL (e.g. `CAD-Engineer_JR2014480-1`) |
| `job.requisition_id` | string | Requisition ID, the employer's reference for the job (e.g. `JR2018162`) |
| `job.title` | string | Job title |
| `job.url` | string | Job page URL |
| `site` | object | The career site |
| `site.tenant` | string | Workday tenant, the company's ID on Workday (e.g. `nvidia`) |
| `site.data_center` | string | Workday data center the career site is on (e.g. `wd5`) |
| `site.host` | string | Hostname of the career site |
| `site.site_id` | string | Career site ID (e.g. `NVIDIAExternalCareerSite`) |
| `site.url` | string | Career site URL |
| `jobs` | array | Array of similar jobs |
| `jobs[].job_id` | string | Job ID, the last part of the job URL (e.g. `CAD-Engineer_JR2014480-1`) |
| `jobs[].title` | string | Job title |
| `jobs[].url` | string | Job page URL |
| `jobs[].location` | string | Job location, or the number of locations when there are several (e.g. `2 Locations`) |
| `jobs[].location_count` | integer | Number of locations |
| `jobs[].time_type` | string | Time type as the career site names it (e.g. `Full time`) |
| `jobs[].posted_relative` | string | Posting age as displayed (e.g. `Posted 16 Days Ago`) |
| `jobs[].posted_days_ago` | integer | Number of days since the job was posted (`30` can mean 30 or more) |
| `jobs[].is_posted_days_ago_open_ended` | boolean | Whether `posted_days_ago` is a minimum, as in `Posted 30+ Days Ago` |
| `jobs[].posted_date_estimate` | string | Date the job was posted, estimated from `posted_days_ago` |
| `jobs[].date` | string | Date the job was posted |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/workday/job/similar?url=Senior-Systems-Software-Engineer--Workload-Systems-Engineering_JR2028215&company=nvidia%2FNVIDIAExternalCareerSite" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/workday/job/similar",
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
    "title": "Senior Systems Software Engineer, Workload Systems Engineering",
    "url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Software-Engineer--Workload-Systems-Engineering_JR2028215"
  },
  "site": {
    "tenant": "nvidia",
    "data_center": "wd5",
    "host": "nvidia.wd5.myworkdayjobs.com",
    "site_id": "NVIDIAExternalCareerSite",
    "url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite"
  },
  "jobs": [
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
  ],
  "count": 5
}
```
