# Workday Company Jobs

Get the open jobs on a company's Workday career site. Returns title, requisition ID, location, workplace type, posting age and link for each job. Filter by keyword, location, country, region, category, time type, job type, remote type, posting age and hiring company.

## Endpoint

```
GET /v1/workday/company/jobs
```

**Price:** $0.005 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `company` | Yes | Career site URL, tenant and site ID (e.g. `nvidia/NVIDIAExternalCareerSite`), or the tenant alone for the company's first career site (e.g. `nvidia`) |
| `query` | No | Search keywords (e.g. `engineer`) |
| `location` | No | Locations as the career site names them, or part of a name (e.g. `Dublin`). Separate several with `\|` |
| `country` | No | Countries as ISO codes, names or Workday country IDs, comma-separated (e.g. `US,CA`) |
| `region` | No | States or regions as the career site names them (e.g. `New South Wales`). Separate several with `\|` |
| `category` | No | Job categories as the career site names them (e.g. `Software Engineering`). Separate several with `\|` |
| `time_type` | No | Time types as the career site names them (e.g. `Full time`). Separate several with `\|` |
| `job_type` | No | Job types as the career site names them (e.g. `Regular\|Intern`). Separate several with `\|` |
| `remote_type` | No | Remote types as the career site names them (e.g. `Remote`), matched against `workplace_type` in the results. Separate several with `\|` |
| `posted_within` | No | Posting ages as the career site names them (e.g. `1 Week`). Separate several with `\|` |
| `hiring_company` | No | Hiring companies as the career site names them (e.g. `Commonwealth Bank of Australia`). Separate several with `\|` |
| `language` | No | Language of the results, as a locale code (e.g. `de-DE`) |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 20 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `site` | object | The career site |
| `site.tenant` | string | Workday tenant, the company's ID on Workday (e.g. `nvidia`) |
| `site.data_center` | string | Workday data center the career site is on (e.g. `wd5`) |
| `site.host` | string | Hostname of the career site |
| `site.site_id` | string | Career site ID (e.g. `NVIDIAExternalCareerSite`) |
| `site.url` | string | Career site URL |
| `site.career_sites` | array | IDs of all the company's career sites, returned when `company` is a tenant on its own |
| `jobs` | array | Array of open jobs |
| `jobs[].job_id` | string | Job ID, the last part of the job URL (e.g. `CAD-Engineer_JR2014480-1`) |
| `jobs[].requisition_id` | string | Requisition ID, the employer's reference for the job (e.g. `JR2018162`) |
| `jobs[].title` | string | Job title |
| `jobs[].url` | string | Job page URL |
| `jobs[].location` | string | Job location, or the number of locations when there are several (e.g. `2 Locations`) |
| `jobs[].location_count` | integer | Number of locations |
| `jobs[].time_type` | string | Time type as the career site names it (e.g. `Full time`) |
| `jobs[].workplace_type` | string | Workplace type as the career site names it (e.g. `Remote`, `Hybrid`) |
| `jobs[].posted_relative` | string | Posting age as displayed (e.g. `Posted 16 Days Ago`) |
| `jobs[].posted_days_ago` | integer | Number of days since the job was posted (`30` can mean 30 or more) |
| `jobs[].is_posted_days_ago_open_ended` | boolean | Whether `posted_days_ago` is a minimum, as in `Posted 30+ Days Ago` |
| `jobs[].posted_date_estimate` | string | Date the job was posted, estimated from `posted_days_ago` |
| `total` | integer | Number of matching jobs the career site reports, which stops at 2,000 |
| `total_estimate` | integer | Number of matching jobs, estimated from the career site's filter counts |
| `has_next_page` | boolean | Whether more results are available |
| `query` | string | Search text |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/workday/company/jobs?company=nvidia%2FNVIDIAExternalCareerSite&query=engineer" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/workday/company/jobs",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "nvidia/NVIDIAExternalCareerSite", "query": "engineer"}
)
print(response.json())
```

## Example Response

```json
{
  "site": {
    "tenant": "nvidia",
    "data_center": "wd5",
    "host": "nvidia.wd5.myworkdayjobs.com",
    "site_id": "NVIDIAExternalCareerSite",
    "url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite",
    "career_sites": null
  },
  "jobs": [
    {
      "job_id": "Senior-Software-Engineer--Agentic-Engineering_JR2018162",
      "requisition_id": "JR2018162",
      "title": "Senior Software Engineer, Agentic Engineering",
      "url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Agentic-Engineering_JR2018162",
      "location": "2 Locations",
      "location_count": 2,
      "time_type": null,
      "workplace_type": null,
      "posted_relative": "Posted 21 Days Ago",
      "posted_days_ago": 21,
      "is_posted_days_ago_open_ended": false,
      "posted_date_estimate": "2026-12-09"
    },
    {
      "job_id": "Senior-System-Engineer--Solution-Engineering_JR2026094",
      "requisition_id": "JR2026094",
      "title": "Senior System Engineer, Solution Engineering",
      "url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Poland-Remote/Senior-System-Engineer--Solution-Engineering_JR2026094",
      "location": "3 Locations",
      "location_count": 3,
      "time_type": null,
      "workplace_type": null,
      "posted_relative": "Posted 30+ Days Ago",
      "posted_days_ago": 30,
      "is_posted_days_ago_open_ended": true,
      "posted_date_estimate": null
    }
  ],
  "total": 2000,
  "total_estimate": 2360,
  "has_next_page": true,
  "query": "engineer",
  "pages": 1,
  "count": 20
}
```
