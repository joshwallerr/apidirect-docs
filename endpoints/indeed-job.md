# Indeed Job Details

Get a single Indeed job by its URL or job key. Returns the title, company details, location, salary, posting date, full description, apply link, skills, benefits, employment type and seniority level.

## Endpoint

```
GET /v1/indeed/job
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
| `url` | Yes | Indeed job URL or job key (e.g. c64905855731be67) |
| `country` | No | Two-letter code of the Indeed country site, such as uk, de or ca (default: us) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `job` | object | The job |
| `job.job_id` | string | Indeed job key |
| `job.url` | string | Job URL |
| `job.title` | string | Job title |
| `job.company` | string | Company name |
| `job.company_logo` | string | Company logo URL |
| `job.company_url` | string | Company's Indeed profile URL |
| `job.company_employees` | string | Number of employees as a range (e.g. `201 to 500`) |
| `job.company_revenue` | string | Annual revenue range |
| `job.company_description` | string | Company description |
| `job.company_website` | string | Company website |
| `job.formatted_location` | string | Location as displayed (e.g. `New York, NY`) |
| `job.city` | string | City |
| `job.state` | string | State or region code (e.g. `NY`) |
| `job.country` | string | Country code (e.g. `US`) |
| `job.is_remote` | boolean | Whether the job is remote |
| `job.salary_min` | number | Minimum salary, per `salary_period` |
| `job.salary_max` | number | Maximum salary, per `salary_period` |
| `job.salary_period` | string | Pay period (e.g. `YEARLY`, `MONTHLY`, `HOURLY`) |
| `job.salary_currency` | string | Currency code (e.g. `USD`) |
| `job.salary_source` | string | Salary source: `EMPLOYER` or `EXTRACTION` |
| `job.salary_yearly_min` | number | Minimum salary as a yearly amount |
| `job.salary_yearly_max` | number | Maximum salary as a yearly amount |
| `job.posted_iso` | string | Date posted (`YYYY-MM-DD`) |
| `job.posted_epoch_ms` | integer | Time posted as Unix time in milliseconds |
| `job.sponsored` | boolean | Whether the job is a sponsored listing |
| `job.urgently_hiring` | boolean | Whether the employer is marked as urgently hiring |
| `job.new_job` | boolean | Whether the job is marked as new |
| `job.expired` | boolean | Whether the job has expired |
| `job.indeed_apply` | boolean | Whether the job takes applications through Indeed Apply |
| `job.apply_url` | string | Application URL |
| `job.external_apply_url` | string | External application URL |
| `job.description_html` | string | Job description in HTML |
| `job.description_text` | string | Job description as plain text |
| `job.indeed_skills` | array | Skills tagged on the job (e.g. `Elasticsearch`) |
| `job.benefits` | array | Benefits listed (e.g. `Health insurance`) |
| `job.employment_types` | array | Employment types (e.g. `Full-time`, `Contract`) |
| `job.job_level` | string | Seniority level: `Entry level`, `Mid-level` or `Senior level` |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/indeed/job?url=c64905855731be67" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/indeed/job",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "c64905855731be67"}
)
print(response.json())
```

## Example Response

```json
{
  "job": {
    "job_id": "c64905855731be67",
    "url": "https://www.indeed.com/viewjob?jk=c64905855731be67",
    "title": "Cross Platform Software Engineer",
    "company": "D. E. Shaw & Co. - Investment Firm",
    "company_logo": "https://d2q79iu7y748jz.cloudfront.net/s/_squarelogo/256x256/4f0aa1f676ecefa026840855f66d2753",
    "company_url": "https://www.indeed.com/cmp/D.-E.-Shaw-&-Co.---Investment-Firm",
    "company_employees": "1,001 to 5,000",
    "company_revenue": "Decline to state",
    "company_description": "The D. E. Shaw group is trusted by investors across the world to manage their assets by seeking the optimal balance of risk and reward.",
    "company_website": "http://www.deshaw.com",
    "formatted_location": "New York, NY",
    "city": "New York",
    "state": "NY",
    "country": "US",
    "is_remote": false,
    "salary_min": 225000.0,
    "salary_max": 300000.0,
    "salary_period": "YEARLY",
    "salary_currency": "USD",
    "salary_source": "EMPLOYER",
    "salary_yearly_min": 225000.0,
    "salary_yearly_max": 300000.0,
    "posted_iso": "2026-06-12",
    "posted_epoch_ms": 1781240400000,
    "sponsored": false,
    "urgently_hiring": false,
    "new_job": false,
    "expired": false,
    "indeed_apply": false,
    "apply_url": "https://www.deshaw.com/careers/cross-platform-software-engineer-5850",
    "external_apply_url": "https://www.deshaw.com/careers/cross-platform-software-engineer-5850",
    "description_html": "<div><h2 class=\"jobSectionHeader\"><b>Technology\n</b><br>\n<b>New York</b></h2>\n<div>\n<p>The D. E. Shaw group seeks a skilled cross-platform software engineer to join its Systems team. This engineer will engage directly with technologists, identifying high-impact opportunities and moving quickly from experimentation to delivery, building integrations across multiple computing platforms and working at the forefront of AI-enabled productivity to meaningfully change how people work across the firm.</…",
    "description_text": "Technology\n \n New York \n \n The D. E. Shaw group seeks a skilled cross-platform software engineer to join its Systems team. This engineer will engage directly with technologists, identifying high-impact opportunities and moving quickly from experimentation to delivery, building integrations across multiple computing platforms and working at the forefront of AI-enabled productivity to meaningfully change how people work across the firm. \n \n What you’ll do day-to-day \n Design and implement cross-pl…",
    "indeed_skills": [
      "AI models",
      "Rapid prototyping",
      "Software engineering"
    ],
    "benefits": [
      "Health insurance",
      "401(k) matching",
      "Prescription drug insurance"
    ],
    "employment_types": [],
    "job_level": "Senior level"
  }
}
```
