# Indeed Company Details

Get an Indeed company profile by name or slug. Returns the industry, description, founded year, headquarters, website, size, revenue, rating, CEO approval, review count and the jobs the company has open.

## Endpoint

```
GET /v1/indeed/company
```

**Price:** $0.005 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `company` | Yes | Company name or Indeed company slug (e.g. Microsoft) |
| `country` | No | Two-letter code of the Indeed country site, such as uk, de or ca (default: us) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `company` | object | The company |
| `company.company_slug` | string | Indeed company slug (e.g. `Microsoft`) |
| `company.company_url` | string | Company's Indeed profile URL |
| `company.name` | string | Company name |
| `company.industry` | string | Industry |
| `company.sectors` | array | Industry sectors |
| `company.description` | string | Company description |
| `company.founded_year` | integer | Year founded |
| `company.headquarters` | string | Headquarters address |
| `company.website` | string | Company website |
| `company.revenue_range` | string | Annual revenue range |
| `company.revenue_code` | string | Revenue range code (e.g. `RRv1_OVER_10B`) |
| `company.employee_range` | string | Number of employees as a range (e.g. `10,000+`) |
| `company.employee_code` | string | Employee range code (e.g. `ERv1_10000_PLUS`) |
| `company.rating` | number | Overall company rating out of 5 |
| `company.review_count` | integer | Number of company reviews |
| `company.ceo_approval_pct` | integer | Percentage of reviewers who approve of the CEO |
| `company.logo_url` | string | Company logo URL |
| `company.jobs_url` | string | URL of the company's jobs page |
| `company.job_count_hint` | integer | Job count shown for the company |
| `company.is_claimed` | boolean | Whether the company has claimed its Indeed profile |
| `jobs` | array | Array of open jobs at the company |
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
| `jobs[].location` | object | Job location |
| `jobs[].location.formatted` | string | Location as displayed (e.g. `New York, NY`) |
| `jobs[].location.city` | string | City |
| `jobs[].location.state` | string | State or region code (e.g. `NY`) |
| `jobs[].location.country` | string | Country code (e.g. `US`) |
| `jobs[].location.is_remote` | boolean | Whether the job is remote |
| `jobs[].salary_text` | string | Salary as displayed |
| `jobs[].salary_min` | number | Minimum salary, per `salary_period` |
| `jobs[].salary_max` | number | Maximum salary, per `salary_period` |
| `jobs[].salary_period` | string | Pay period (e.g. `YEARLY`, `MONTHLY`, `HOURLY`) |
| `jobs[].salary_currency` | string | Currency code (e.g. `USD`) |
| `jobs[].salary_source` | string | Salary source: `EMPLOYER` or `EXTRACTION` |
| `jobs[].salary_yearly_min` | number | Minimum salary as a yearly amount |
| `jobs[].salary_yearly_max` | number | Maximum salary as a yearly amount |
| `jobs[].salary_range` | object | Salary range |
| `jobs[].salary_range.text` | string | Salary as displayed |
| `jobs[].salary_range.min_value` | number | Minimum salary, per `period` |
| `jobs[].salary_range.max_value` | number | Maximum salary, per `period` |
| `jobs[].salary_range.period` | string | Pay period (e.g. `YEARLY`, `MONTHLY`, `HOURLY`) |
| `jobs[].salary_range.currency` | string | Currency code (e.g. `USD`) |
| `jobs[].salary_range.source` | string | Salary source: `EMPLOYER` or `EXTRACTION` |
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

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/indeed/company?company=Microsoft" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/indeed/company",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "Microsoft"}
)
print(response.json())
```

## Example Response

```json
{
  "company": {
    "company_slug": "Microsoft",
    "company_url": "https://www.indeed.com/cmp/Microsoft",
    "name": "Microsoft",
    "industry": "Information Technology",
    "sectors": [
      "Information Technology"
    ],
    "description": "There’s work, and then there’s your life’s work. The kind of work that gets you up in the morning. Work that’s not just a job, but a calling. At Microsoft you can find that calling and live your purpose every day. With our scale and reach, your personal impact becomes part of a collective force for global progress. \n\nBecause impact matters. \n\nJoin us at careers.microsoft.com",
    "founded_year": 1975,
    "headquarters": "One Microsoft Way Redmond, Washington 98052-6399",
    "website": "http://www.microsoft.com/",
    "revenue_range": "Over $10B",
    "revenue_code": "RRv1_OVER_10B",
    "employee_range": "10,000+",
    "employee_code": "ERv1_10000_PLUS",
    "rating": 4.2,
    "review_count": 9005,
    "ceo_approval_pct": 62,
    "logo_url": "https://d2q79iu7y748jz.cloudfront.net/s/_squarelogo/64x64/88813b3f866a5b58c9685073e3b87e05",
    "jobs_url": "https://www.indeed.com/cmp/Microsoft/jobs",
    "job_count_hint": 20,
    "is_claimed": true
  },
  "jobs": [
    {
      "job_id": "02ad696e910139d9",
      "url": "https://www.indeed.com/viewjob?jk=02ad696e910139d9",
      "title": "Executive Administrative Assistant (contract)",
      "normalized_title": "Executive Administrative Assistant (contract)",
      "company": "Microsoft",
      "company_rating": 0.0,
      "company_review_count": 0,
      "company_logo": null,
      "company_url": null,
      "company_industry": null,
      "company_employees": null,
      "company_revenue": null,
      "company_description": null,
      "company_website": null,
      "formatted_location": "Remote",
      "city": "Remote",
      "state": null,
      "postal_code": null,
      "country": "US",
      "is_remote": true,
      "location": {
        "formatted": "Remote",
        "city": "Remote",
        "state": null,
        "country": "US",
        "is_remote": true
      },
      "salary_text": "$34.00 - $38.50 an hour",
      "salary_min": 34.0,
      "salary_max": 38.5,
      "salary_period": "HOURLY",
      "salary_currency": "USD",
      "salary_source": "EXTRACTION",
      "salary_yearly_min": 70720.0,
      "salary_yearly_max": 80080.0,
      "salary_range": {
        "text": "$34.00 - $38.50 an hour",
        "min_value": 34.0,
        "max_value": 38.5,
        "period": "HOURLY",
        "currency": "USD",
        "source": "EXTRACTION"
      },
      "posted_relative": "5 days ago",
      "posted_iso": null,
      "posted_epoch_ms": 1797487200000,
      "sponsored": false,
      "urgently_hiring": false,
      "new_job": true,
      "expired": false,
      "indeed_apply": false,
      "apply_url": null,
      "external_apply_url": null,
      "description_html": null,
      "description_text": null,
      "indeed_skills": [],
      "benefits": [],
      "employment_types": [],
      "job_level": null,
      "work_schedule": null
    }
  ]
}
```
