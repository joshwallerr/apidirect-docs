# Naukri Similar Jobs

Get the jobs Naukri shows as similar to a job, by job URL or job ID, plus a second list of recommended jobs. Returns title, company, rating, experience, salary, skills, location and posting date for each job.

## Endpoint

```
GET /v1/naukri/job/similar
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
| `url` | Yes | Naukri job URL or job ID (e.g. `221226032024`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `similar_jobs` | array | Array of jobs similar to the job passed |
| `similar_jobs[].job_id` | string | Naukri job ID |
| `similar_jobs[].url` | string | Job page URL |
| `similar_jobs[].title` | string | Job title |
| `similar_jobs[].company` | string | Name of the company that posted the job |
| `similar_jobs[].company_account_id` | integer | ID of the Naukri account that posted the job |
| `similar_jobs[].company_id` | integer | Naukri company ID |
| `similar_jobs[].company_logo` | string | Company logo URL |
| `similar_jobs[].company_jobs_url` | string | URL of the company's jobs page on Naukri |
| `similar_jobs[].company_rating` | number | Average employee rating of the company, out of 5 |
| `similar_jobs[].company_review_count` | integer | Number of employee reviews of the company |
| `similar_jobs[].company_reviews_url` | string | URL of the company's employee reviews page |
| `similar_jobs[].company_reviews_title` | string | Title of the company's employee reviews page |
| `similar_jobs[].experience_text` | string | Experience required, as displayed (e.g. `5-10 Yrs`) |
| `similar_jobs[].experience_min_years` | integer | Lowest experience required, in years |
| `similar_jobs[].experience_max_years` | integer | Highest experience required, in years |
| `similar_jobs[].salary_text` | string | Salary as displayed (e.g. `10-20 Lacs PA`) |
| `similar_jobs[].is_salary_disclosed` | boolean | Whether the job discloses an annual salary |
| `similar_jobs[].salary_min` | number | Lowest annual salary, in INR |
| `similar_jobs[].salary_max` | number | Highest annual salary, in INR |
| `similar_jobs[].salary_currency` | string | Currency code of the salary |
| `similar_jobs[].is_salary_hidden` | boolean | Whether the salary is marked as hidden |
| `similar_jobs[].location` | string | Job location as displayed (e.g. `Hybrid - Bengaluru`) |
| `similar_jobs[].locations` | array | Locations of the job |
| `similar_jobs[].skills` | array | Skills listed for the job |
| `similar_jobs[].snippet` | string | Extract from the job description |
| `similar_jobs[].date` | string | Date and time posted (UTC) |
| `similar_jobs[].posted_relative` | string | How long ago the job was posted (e.g. `1 Day Ago`) |
| `similar_jobs[].is_posted_today` | boolean | Whether the job was posted today |
| `similar_jobs[].is_posted_by_consultant` | boolean | Whether a recruitment consultant posted the job |
| `similar_jobs[].hiring_for` | string | Who the consultant is hiring for, as displayed |
| `similar_jobs[].is_walk_in` | boolean | Whether the job has walk-in interviews |
| `similar_jobs[].openings` | integer | Number of openings |
| `similar_jobs[].job_type` | string | Job type (e.g. `internship`) |
| `similar_jobs[].role_category_id` | integer | ID of the job's role category |
| `similar_jobs[].is_external_apply` | boolean | Whether candidates apply on the company's own site |
| `similar_jobs[].apply_url` | string | URL for applying on the company's own site |
| `similar_jobs[].internship` | object | Internship terms |
| `similar_jobs[].internship.stipend_text` | string | Stipend as displayed (e.g. `15,000/month`, `Unpaid`) |
| `similar_jobs[].internship.duration_text` | string | Duration as displayed (e.g. `6 months duration`) |
| `similar_jobs[].internship.start_text` | string | Start as displayed (e.g. `Starts within 1 month`) |
| `similar_jobs[].internship.tags` | array | Tags on the internship (e.g. `Closing soon`) |
| `similar_jobs[].client_logo` | string | Logo URL shown on a job posted by a consultant |
| `similar_jobs[].is_client_name_hidden` | boolean | Whether the client's name is hidden |
| `recommended_jobs` | array | Array of other jobs recommended with the job passed |
| `recommended_jobs[].job_id` | string | Naukri job ID |
| `recommended_jobs[].url` | string | Job page URL |
| `recommended_jobs[].title` | string | Job title |
| `recommended_jobs[].company` | string | Name of the company that posted the job |
| `recommended_jobs[].company_account_id` | integer | ID of the Naukri account that posted the job |
| `recommended_jobs[].company_id` | integer | Naukri company ID |
| `recommended_jobs[].company_logo` | string | Company logo URL |
| `recommended_jobs[].company_jobs_url` | string | URL of the company's jobs page on Naukri |
| `recommended_jobs[].company_rating` | number | Average employee rating of the company, out of 5 |
| `recommended_jobs[].company_review_count` | integer | Number of employee reviews of the company |
| `recommended_jobs[].company_reviews_url` | string | URL of the company's employee reviews page |
| `recommended_jobs[].company_reviews_title` | string | Title of the company's employee reviews page |
| `recommended_jobs[].experience_text` | string | Experience required, as displayed (e.g. `5-10 Yrs`) |
| `recommended_jobs[].experience_min_years` | integer | Lowest experience required, in years |
| `recommended_jobs[].experience_max_years` | integer | Highest experience required, in years |
| `recommended_jobs[].salary_text` | string | Salary as displayed (e.g. `10-20 Lacs PA`) |
| `recommended_jobs[].is_salary_disclosed` | boolean | Whether the job discloses an annual salary |
| `recommended_jobs[].salary_min` | number | Lowest annual salary, in INR |
| `recommended_jobs[].salary_max` | number | Highest annual salary, in INR |
| `recommended_jobs[].salary_currency` | string | Currency code of the salary |
| `recommended_jobs[].is_salary_hidden` | boolean | Whether the salary is marked as hidden |
| `recommended_jobs[].location` | string | Job location as displayed (e.g. `Hybrid - Bengaluru`) |
| `recommended_jobs[].locations` | array | Locations of the job |
| `recommended_jobs[].skills` | array | Skills listed for the job |
| `recommended_jobs[].snippet` | string | Extract from the job description |
| `recommended_jobs[].date` | string | Date and time posted (UTC) |
| `recommended_jobs[].posted_relative` | string | How long ago the job was posted (e.g. `1 Day Ago`) |
| `recommended_jobs[].is_posted_today` | boolean | Whether the job was posted today |
| `recommended_jobs[].is_posted_by_consultant` | boolean | Whether a recruitment consultant posted the job |
| `recommended_jobs[].hiring_for` | string | Who the consultant is hiring for, as displayed |
| `recommended_jobs[].is_walk_in` | boolean | Whether the job has walk-in interviews |
| `recommended_jobs[].openings` | integer | Number of openings |
| `recommended_jobs[].job_type` | string | Job type (e.g. `internship`) |
| `recommended_jobs[].role_category_id` | integer | ID of the job's role category |
| `recommended_jobs[].is_external_apply` | boolean | Whether candidates apply on the company's own site |
| `recommended_jobs[].apply_url` | string | URL for applying on the company's own site |
| `recommended_jobs[].client_name` | string | Name of the client the consultant is hiring for |
| `recommended_jobs[].client_id` | integer | Naukri company ID of the client |
| `recommended_jobs[].client_jobs_url` | string | URL of the client's jobs page on Naukri |
| `recommended_jobs[].client_logo` | string | Logo URL shown on a job posted by a consultant |
| `recommended_jobs[].client_headline` | string | Consultant's name, shown when the client's name is hidden |
| `recommended_jobs[].is_client_name_hidden` | boolean | Whether the client's name is hidden |
| `recommended_jobs[].internship` | object | Internship terms |
| `recommended_jobs[].internship.stipend_text` | string | Stipend as displayed (e.g. `15,000/month`, `Unpaid`) |
| `recommended_jobs[].internship.duration_text` | string | Duration as displayed (e.g. `6 months duration`) |
| `recommended_jobs[].internship.start_text` | string | Start as displayed (e.g. `Starts within 1 month`) |
| `recommended_jobs[].internship.tags` | array | Tags on the internship (e.g. `Closing soon`) |
| `total` | integer | Total number of similar jobs on Naukri |
| `count` | integer | Number of results returned in `similar_jobs` |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/naukri/job/similar?url=241226923241" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/naukri/job/similar",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "241226923241"}
)
print(response.json())
```

## Example Response

```json
{
  "similar_jobs": [
    {
      "job_id": "071226002697",
      "url": "https://www.naukri.com/job-listings-python-fullstack-developer-now100-hyderabad-pune-bengaluru-5-to-10-years-071226002697",
      "title": "Python Fullstack Developer",
      "company": "Now100",
      "company_account_id": 6770687,
      "company_id": 6178709,
      "company_logo": "https://img.naukimg.com/logo_images/groups/v1/6178709.gif",
      "company_jobs_url": "https://www.naukri.com/now100-jobs-careers-6770687",
      "company_rating": 3.6,
      "company_review_count": 15,
      "company_reviews_url": "https://www.ambitionbox.com/reviews/now100-reviews?utm_campaign=srp_ratings&utm_medium=desktop&utm_source=naukri",
      "company_reviews_title": "Now100 Reviews by Employees",
      "experience_text": "5-10 Yrs",
      "experience_min_years": 5,
      "experience_max_years": 10,
      "salary_text": "5-15 Lacs PA",
      "is_salary_disclosed": true,
      "salary_min": 500000.0,
      "salary_max": 1500000.0,
      "salary_currency": "INR",
      "is_salary_hidden": false,
      "location": "Hyderabad, Pune, Bengaluru",
      "locations": [
        "Hyderabad",
        "Pune",
        "Bengaluru"
      ],
      "skills": [
        "Python",
        "Full Stack",
        "SQL",
        "Development",
        "Django"
      ],
      "snippet": "The candidate should have experience in developing scalable web applications,REST APIs,database management,and cloud-based solutions.",
      "date": "2026-12-07 05:01:43",
      "posted_relative": "22 Days Ago",
      "is_posted_today": false,
      "is_posted_by_consultant": null,
      "hiring_for": null,
      "is_walk_in": false,
      "openings": null,
      "job_type": null,
      "role_category_id": 1028,
      "is_external_apply": false,
      "apply_url": null,
      "internship": null,
      "client_logo": null,
      "is_client_name_hidden": null
    }
  ],
  "recommended_jobs": [
    {
      "job_id": "021226030658",
      "url": "https://www.naukri.com/job-listings-full-stack-developer-python-developer-kochi-vesat-management-kochi-2-to-6-years-021226030658",
      "title": "Full Stack Developer / Python Developer - Kochi",
      "company": "Vesat Management",
      "company_account_id": 15203,
      "company_id": 4816661,
      "company_logo": "https://img.naukimg.com/logo_images/groups/v1/4816661.gif",
      "company_jobs_url": "https://www.naukri.com/vesat-management-jobs-careers-15203",
      "company_rating": null,
      "company_review_count": null,
      "company_reviews_url": null,
      "company_reviews_title": null,
      "experience_text": "2-6 Yrs",
      "experience_min_years": 2,
      "experience_max_years": 6,
      "salary_text": "5-10 Lacs PA",
      "is_salary_disclosed": true,
      "salary_min": 500000.0,
      "salary_max": 1000000.0,
      "salary_currency": "INR",
      "is_salary_hidden": false,
      "location": "Kochi",
      "locations": [
        "Kochi"
      ],
      "skills": [
        "CSS",
        "PHP",
        "Python Development",
        "ASP",
        "Python",
        "Fullstack Development",
        "SQL",
        "Javascript"
      ],
      "snippet": "Collaborate with cross-functional teams for requirement analysis and implementation\n\nPreferred candidate profile\n\nGood communication and teamwork abilities",
      "date": "2026-12-02 10:54:01",
      "posted_relative": "27 Days Ago",
      "is_posted_today": false,
      "is_posted_by_consultant": true,
      "hiring_for": "Reputed Medical Device Company",
      "is_walk_in": false,
      "openings": 5,
      "job_type": null,
      "role_category_id": 1028,
      "is_external_apply": false,
      "apply_url": null,
      "client_name": "Reputed Medical Device Company",
      "client_id": 4816661,
      "client_jobs_url": "https://www.naukri.com/reputed-medical-device-jobs-careers-15203",
      "client_logo": "https://img.naukimg.com/logo_images/groups/v1/4816661.gif",
      "client_headline": null,
      "is_client_name_hidden": false,
      "internship": null
    }
  ],
  "total": 1949,
  "count": 25
}
```
