# Indeed Job Search

Search Indeed job postings by keyword and location. Returns each job's title, company, location, salary, posting date, description, apply link, skills and benefits. Filters cover employment type, remote and hybrid work, seniority level, posting age and distance.

## Endpoint

```
GET /v1/indeed/jobs
```

**Price:** $0.004 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.004 |
| 10,001 to 50,000 | $0.003 |
| 50,001 to 250,000 | $0.002 |
| 250,001 to 1,000,000 | $0.0015 |
| Over 1,000,000 | $0.001 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | Yes | Job title, skill or other keyword |
| `country` | No | Two-letter code of the Indeed country site, such as uk, de or ca (default: us) |
| `location` | No | Place to search in: a city, region or postal code |
| `pages` | No | Number of pages to fetch, 1-40 (default: 1). Each page returns up to 25 results |
| `sort_by` | No | Sort order: relevance (default), newest |
| `job_type` | No | Employment type: fulltime, parttime, contract, internship, temporary, permanent, seasonal |
| `remote` | No | Set to true to return only remote jobs |
| `hybrid` | No | Set to true to return only hybrid jobs |
| `level` | No | Seniority level: entry_level, mid_level, senior_level |
| `posted_ago` | No | How recently the job was posted: 1d, 3d, 7d, 14d |
| `radius` | No | Distance from location, in miles |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `jobs` | array | Array of matching jobs |
| `jobs[].job_id` | string | Indeed job key |
| `jobs[].url` | string | Job URL |
| `jobs[].title` | string | Job title |
| `jobs[].normalized_title` | string | Standard form of the job title |
| `jobs[].company` | string | Company name |
| `jobs[].company_rating` | number | Company rating out of 5 |
| `jobs[].company_review_count` | integer | Number of company reviews |
| `jobs[].company_logo` | string | Company logo URL |
| `jobs[].company_url` | string | Company's Indeed profile URL |
| `jobs[].company_industry` | string | Company industry |
| `jobs[].company_employees` | string | Number of employees as a range (e.g. `201 to 500`) |
| `jobs[].company_revenue` | string | Annual revenue range |
| `jobs[].company_description` | string | Company description |
| `jobs[].company_website` | string | Company website |
| `jobs[].formatted_location` | string | Location as displayed (e.g. `New York, NY`) |
| `jobs[].city` | string | City |
| `jobs[].state` | string | State or region code (e.g. `NY`) |
| `jobs[].postal_code` | string | Postal code |
| `jobs[].country` | string | Country code (e.g. `US`) |
| `jobs[].is_remote` | boolean | Whether the job is remote |
| `jobs[].salary_text` | string | Salary as displayed |
| `jobs[].salary_min` | number | Minimum salary, per `salary_period` |
| `jobs[].salary_max` | number | Maximum salary, per `salary_period` |
| `jobs[].salary_period` | string | Pay period (e.g. `YEARLY`, `MONTHLY`, `HOURLY`) |
| `jobs[].salary_currency` | string | Currency code (e.g. `USD`) |
| `jobs[].salary_source` | string | Salary source: `EMPLOYER` or `EXTRACTION` |
| `jobs[].salary_yearly_min` | number | Minimum salary as a yearly amount |
| `jobs[].salary_yearly_max` | number | Maximum salary as a yearly amount |
| `jobs[].posted_relative` | string | Time since posting as displayed (e.g. `5 days ago`) |
| `jobs[].posted_iso` | string | Date posted (`YYYY-MM-DD`) |
| `jobs[].posted_epoch_ms` | integer | Time posted as Unix time in milliseconds |
| `jobs[].sponsored` | boolean | Whether the job is a sponsored listing |
| `jobs[].urgently_hiring` | boolean | Whether the employer is marked as urgently hiring |
| `jobs[].new_job` | boolean | Whether the job is marked as new |
| `jobs[].expired` | boolean | Whether the job has expired |
| `jobs[].indeed_apply` | boolean | Whether the job takes applications through Indeed Apply |
| `jobs[].apply_url` | string | Application URL |
| `jobs[].external_apply_url` | string | External application URL |
| `jobs[].description_html` | string | Job description in HTML |
| `jobs[].description_text` | string | Job description as plain text |
| `jobs[].indeed_skills` | array | Skills tagged on the job (e.g. `Elasticsearch`) |
| `jobs[].benefits` | array | Benefits listed (e.g. `Health insurance`) |
| `jobs[].employment_types` | array | Employment types (e.g. `Full-time`, `Contract`) |
| `jobs[].job_level` | string | Seniority level: `Entry level`, `Mid-level` or `Senior level` |
| `jobs[].work_schedule` | string | Work schedule (e.g. `Day`) |
| `query` | string | Echo of the search query |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/indeed/jobs?query=python%20developer&pages=1" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/indeed/jobs",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "python developer", "pages": "1"}
)
print(response.json())
```

## Example Response

```json
{
  "jobs": [
    {
      "job_id": "3b41f852e1837b46",
      "url": "https://www.indeed.com/viewjob?jk=3b41f852e1837b46",
      "title": "Full-Stack Application Engineer – AI & Modern Application Development",
      "normalized_title": null,
      "company": "Levi, Ray & Shoup, Inc.",
      "company_rating": null,
      "company_review_count": null,
      "company_logo": "https://d2q79iu7y748jz.cloudfront.net/s/_squarelogo/256x256/653856dc0ee7c4ecfd846594299e5afc",
      "company_url": "https://www.indeed.com/cmp/Levi,-Ray-&-Shoup,-Inc.-1",
      "company_industry": "Internet And Software",
      "company_employees": "501 to 1,000",
      "company_revenue": "$100M to $500M (USD)",
      "company_description": null,
      "company_website": "http://www.lrs.com",
      "formatted_location": "Remote",
      "city": "Remote",
      "state": null,
      "postal_code": null,
      "country": "US",
      "is_remote": true,
      "salary_text": null,
      "salary_min": 60.0,
      "salary_max": 70.0,
      "salary_period": "HOURLY",
      "salary_currency": "USD",
      "salary_source": "EMPLOYER",
      "salary_yearly_min": 124800.0,
      "salary_yearly_max": 145600.0,
      "posted_relative": null,
      "posted_iso": "2026-12-22",
      "posted_epoch_ms": 1797977951181,
      "sponsored": false,
      "urgently_hiring": false,
      "new_job": false,
      "expired": false,
      "indeed_apply": false,
      "apply_url": "http://www.indeed.com/job/full-stack-application-engineer-ai-modern-application-development-3b41f852e1837b46",
      "external_apply_url": "http://www.indeed.com/job/full-stack-application-engineer-ai-modern-application-development-3b41f852e1837b46",
      "description_html": "<p><b>Job Overview</b></p><p>Nationally recognized public Academic Medical Institution located in the midwest is searching for a full-stack developer to assist with the middle/API layer work on a VR (Virtual Reality) product that will assist students in replicating an ER setting.</p><p>The emphasis is on developing the application infrastructure that supports the VR medical product This particular opportunity involves hands-on application development using a modern technology stack, including Re…",
      "description_text": "Job Overview Nationally recognized public Academic Medical Institution located in the midwest is searching for a full-stack developer to assist with the middle/API layer work on a VR (Virtual Reality) product that will assist students in replicating an ER setting. The emphasis is on developing the application infrastructure that supports the VR medical product This particular opportunity involves hands-on application development using a modern technology stack, including React, TypeScript, Node.…",
      "indeed_skills": [
        "Containerization systems",
        "Performance tuning",
        "Systems integration"
      ],
      "benefits": [
        "Health insurance",
        "Dental insurance",
        "Cloud computing in healthcare IT"
      ],
      "employment_types": [
        "Contract"
      ],
      "job_level": "Mid-level",
      "work_schedule": null
    }
  ],
  "query": "python developer",
  "sort_by": "relevance",
  "pages": 1,
  "count": 25
}
```
