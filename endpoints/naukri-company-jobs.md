# Naukri Company Jobs

Get a company's open jobs on Naukri by company ID, company page URL or name. Returns title, experience, salary, skills, location, posting date and openings for each job, plus the number of matching jobs for each filter value. Filters by keyword, location, experience, salary, work mode and department.

## Endpoint

```
GET /v1/naukri/company/jobs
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
| `company` | Yes | Company ID, company page URL or company name (e.g. `13832`) |
| `query` | No | Keyword to search for in the company's jobs, such as a skill or job title |
| `location` | No | City names, comma-separated, up to 5 (e.g. `Pune,Mumbai`) |
| `experience` | No | Years of experience a job's range must include, 0-30 |
| `salary` | No | Annual salary bands in INR lakhs, comma-separated: 0-3, 3-6, 6-10, 10-15, 15-25, 25-50, 50-75, 75-100, 1-5cr, over_5cr |
| `work_mode` | No | Work mode, comma-separated: office, hybrid, remote, temp_wfh |
| `posted_by` | No | Who posted the job: company, consultant |
| `company_type` | No | Company type, comma-separated: foreign_mnc, corporate, indian_mnc, startup, govt_psu, mnc, others |
| `posted_ago` | No | How recently the job was posted: 1d, 3d, 7d, 15d, 30d |
| `city_id` | No | City IDs from `facets.locations`, comma-separated (e.g. `97`) |
| `department_id` | No | Department IDs from `facets.departments`, comma-separated (e.g. `5`) |
| `role_category_id` | No | Role category IDs from `facets.role_categories`, comma-separated (e.g. `1028`) |
| `industry_id` | No | Industry IDs from `facets.industries`, comma-separated (e.g. `109`) |
| `ug_course_id` | No | Graduation course IDs from `facets.ug_courses`, comma-separated (e.g. `12`) |
| `pg_course_id` | No | Post-graduation course IDs from `facets.pg_courses`, comma-separated (e.g. `14`) |
| `stipend` | No | Monthly internship stipend bands in INR, comma-separated: unpaid, 0-10k, 10-20k, 20-30k, 30-40k, 40-50k, over_50k |
| `internship_duration` | No | Internship durations in months, comma-separated: 1, 2, 3, 4, 5, 6, flexible |
| `campus_jobs` | No | Set to true to return only Naukri Campus jobs |
| `sort_by` | No | Sort order: relevance (default), newest |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 100 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `jobs` | array | Array of matching jobs |
| `jobs[].job_id` | string | Naukri job ID |
| `jobs[].url` | string | Job page URL |
| `jobs[].title` | string | Job title |
| `jobs[].company` | string | Name of the company that posted the job |
| `jobs[].company_account_id` | integer | ID of the Naukri account that posted the job |
| `jobs[].company_id` | integer | Naukri company ID |
| `jobs[].company_logo` | string | Company logo URL |
| `jobs[].company_jobs_url` | string | URL of the company's jobs page on Naukri |
| `jobs[].company_rating` | number | Average employee rating of the company, out of 5 |
| `jobs[].company_review_count` | integer | Number of employee reviews of the company |
| `jobs[].company_reviews_url` | string | URL of the company's employee reviews page |
| `jobs[].company_reviews_title` | string | Title of the company's employee reviews page |
| `jobs[].experience_text` | string | Experience required, as displayed (e.g. `5-10 Yrs`) |
| `jobs[].experience_min_years` | integer | Lowest experience required, in years |
| `jobs[].experience_max_years` | integer | Highest experience required, in years |
| `jobs[].salary_text` | string | Salary as displayed (e.g. `10-20 Lacs PA`) |
| `jobs[].is_salary_disclosed` | boolean | Whether the job discloses an annual salary |
| `jobs[].salary_min` | number | Lowest annual salary, in INR |
| `jobs[].salary_max` | number | Highest annual salary, in INR |
| `jobs[].salary_currency` | string | Currency code of the salary |
| `jobs[].is_salary_hidden` | boolean | Whether the salary is marked as hidden |
| `jobs[].location` | string | Job location as displayed (e.g. `Hybrid - Bengaluru`) |
| `jobs[].locations` | array | Locations of the job |
| `jobs[].skills` | array | Skills listed for the job |
| `jobs[].snippet` | string | Extract from the job description |
| `jobs[].date` | string | Date and time posted (UTC) |
| `jobs[].posted_relative` | string | How long ago the job was posted (e.g. `1 Day Ago`) |
| `jobs[].is_posted_today` | boolean | Whether the job was posted today |
| `jobs[].is_walk_in` | boolean | Whether the job has walk-in interviews |
| `jobs[].openings` | integer | Number of openings |
| `jobs[].role_category_id` | integer | ID of the job's role category |
| `jobs[].is_external_apply` | boolean | Whether candidates apply on the company's own site |
| `jobs[].diversity` | string | Candidate group the job is aimed at, as displayed (e.g. `Prefers women`) |
| `jobs[].is_exclusive` | boolean | Whether the job is open only to the group in `diversity` |
| `jobs[].is_promoted` | boolean | Whether the listing is promoted |
| `jobs[].branding_tags` | array | Candidate groups the job is aimed at |
| `jobs[].branding_tags[].tag_id` | string | Candidate group ID |
| `jobs[].branding_tags[].label` | string | Candidate group name (e.g. `women`, `ex-defence personnel`) |
| `facets` | object | Search filters with the number of matching jobs for each value |
| `facets.salary` | object | Jobs by annual salary band, in INR lakhs |
| `facets.salary.param` | string | Request parameter that takes the values |
| `facets.salary.values` | array | Values of the filter |
| `facets.salary.values[].value` | string | Value to pass in the request parameter |
| `facets.salary.values[].label` | string | Name of the value as displayed |
| `facets.salary.values[].count` | integer | Number of matching jobs with the value |
| `facets.departments` | object | Jobs by department |
| `facets.departments.param` | string | Request parameter that takes the values |
| `facets.departments.values` | array | Values of the filter |
| `facets.departments.values[].value` | integer | Value to pass in the request parameter |
| `facets.departments.values[].label` | string | Name of the value as displayed |
| `facets.departments.values[].count` | integer | Number of matching jobs with the value |
| `facets.diversity_category` | object | Jobs by the candidate group they are aimed at |
| `facets.diversity_category.values` | array | Values of the filter |
| `facets.diversity_category.values[].value` | string | Candidate group ID |
| `facets.diversity_category.values[].label` | string | Name of the value as displayed |
| `facets.diversity_category.values[].count` | integer | Number of matching jobs with the value |
| `facets.work_mode` | object | Jobs by work mode |
| `facets.work_mode.param` | string | Request parameter that takes the values |
| `facets.work_mode.values` | array | Values of the filter |
| `facets.work_mode.values[].value` | string | Value to pass in the request parameter |
| `facets.work_mode.values[].label` | string | Name of the value as displayed |
| `facets.work_mode.values[].count` | integer | Number of matching jobs with the value |
| `facets.ug_courses` | object | Jobs by graduation course |
| `facets.ug_courses.param` | string | Request parameter that takes the values |
| `facets.ug_courses.values` | array | Values of the filter |
| `facets.ug_courses.values[].value` | integer | Value to pass in the request parameter |
| `facets.ug_courses.values[].label` | string | Name of the value as displayed |
| `facets.ug_courses.values[].count` | integer | Number of matching jobs with the value |
| `facets.top_companies` | object | Jobs by company, for the top companies in the search |
| `facets.top_companies.param` | string | Request parameter that takes the values |
| `facets.top_companies.values` | array | Values of the filter |
| `facets.top_companies.values[].value` | integer | Value to pass in the request parameter |
| `facets.top_companies.values[].label` | string | Name of the value as displayed |
| `facets.top_companies.values[].count` | integer | Number of matching jobs with the value |
| `facets.posted_by` | object | Jobs by who posted them |
| `facets.posted_by.param` | string | Request parameter that takes the values |
| `facets.posted_by.values` | array | Values of the filter |
| `facets.posted_by.values[].value` | string | Value to pass in the request parameter |
| `facets.posted_by.values[].label` | string | Name of the value as displayed |
| `facets.posted_by.values[].count` | integer | Number of matching jobs with the value |
| `facets.role_categories` | object | Jobs by role category |
| `facets.role_categories.param` | string | Request parameter that takes the values |
| `facets.role_categories.values` | array | Values of the filter |
| `facets.role_categories.values[].value` | integer | Value to pass in the request parameter |
| `facets.role_categories.values[].label` | string | Name of the value as displayed |
| `facets.role_categories.values[].count` | integer | Number of matching jobs with the value |
| `facets.pg_courses` | object | Jobs by post-graduation course |
| `facets.pg_courses.param` | string | Request parameter that takes the values |
| `facets.pg_courses.values` | array | Values of the filter |
| `facets.pg_courses.values[].value` | integer | Value to pass in the request parameter |
| `facets.pg_courses.values[].label` | string | Name of the value as displayed |
| `facets.pg_courses.values[].count` | integer | Number of matching jobs with the value |
| `facets.company_type` | object | Jobs by company type |
| `facets.company_type.param` | string | Request parameter that takes the values |
| `facets.company_type.values` | array | Values of the filter |
| `facets.company_type.values[].value` | string | Value to pass in the request parameter |
| `facets.company_type.values[].label` | string | Name of the value as displayed |
| `facets.company_type.values[].count` | integer | Number of matching jobs with the value |
| `facets.industries` | object | Jobs by industry |
| `facets.industries.param` | string | Request parameter that takes the values |
| `facets.industries.values` | array | Values of the filter |
| `facets.industries.values[].value` | integer | Value to pass in the request parameter |
| `facets.industries.values[].label` | string | Name of the value as displayed |
| `facets.industries.values[].count` | integer | Number of matching jobs with the value |
| `facets.locations` | object | Jobs by location |
| `facets.locations.param` | string | Request parameter that takes the values |
| `facets.locations.values` | array | Values of the filter |
| `facets.locations.values[].value` | integer | Value to pass in the request parameter |
| `facets.locations.values[].label` | string | Name of the value as displayed |
| `facets.locations.values[].count` | integer | Number of matching jobs with the value |
| `related_searches` | array | Links to related searches, grouped by tab |
| `related_searches[].tab` | string | Tab name (e.g. `Bangalore`, `All Jobs`) |
| `related_searches[].links` | array | Links in the tab |
| `related_searches[].links[].text` | string | Link text |
| `related_searches[].links[].url` | string | Link URL |
| `total` | integer | Total number of matching jobs |
| `total_pages` | integer | Total number of result pages |
| `has_next_page` | boolean | Whether more pages are available |
| `is_internship_search` | boolean | Whether Naukri ran the search as an internship search |
| `company_id` | integer | Naukri company ID |
| `company_name` | string | Company name, returned when `company` is given as a name |
| `query` | string | Search keyword |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/naukri/company/jobs?company=13832" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/naukri/company/jobs",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "13832"}
)
print(response.json())
```

## Example Response

```json
{
  "jobs": [
    {
      "job_id": "040926000062",
      "url": "https://www.naukri.com/job-listings-api-automation-testing-3-5-yrs-infosys-pune-chennai-bengaluru-3-to-5-years-040926000062",
      "title": "Api Automation Testing- 3-5 yrs",
      "company": "Infosys",
      "company_account_id": 124269780,
      "company_id": 13832,
      "company_logo": "https://img.naukimg.com/logo_images/groups/v1/13832.gif",
      "company_jobs_url": "https://www.naukri.com/infosys-jobs-careers-11244",
      "company_rating": 3.5,
      "company_review_count": 57172,
      "company_reviews_url": "https://www.ambitionbox.com/reviews/infosys-reviews?utm_campaign=srp_ratings&utm_medium=desktop&utm_source=naukri",
      "company_reviews_title": "Infosys Reviews by Employees",
      "experience_text": "3-5 Yrs",
      "experience_min_years": 3,
      "experience_max_years": 5,
      "salary_text": "Not disclosed",
      "is_salary_disclosed": false,
      "salary_min": null,
      "salary_max": null,
      "salary_currency": "INR",
      "is_salary_hidden": true,
      "location": "Hybrid - Pune, Chennai, Bengaluru",
      "locations": [
        "Pune",
        "Chennai",
        "Bengaluru"
      ],
      "skills": [
        "Rest Assured",
        "API Testing",
        "Postman",
        "Swagger",
        "API Automation",
        "Automation testing",
        "Automation",
        "Software testing"
      ],
      "snippet": "Required Skills\n\nExperience: 3 to 5Years\n\n3-5 years of experience in software testing with strong expertise in API Automation Testing\n\nHands-on experience in API automation using Rest Assured,Postman\n\nExperience in testing and automating RESTful APIs,Web Services,JSON,and XML payloads\n\nGood understanding of TestNG,JUnit,Maven,Gradle,and Git",
      "date": "2026-12-25 14:28:34",
      "posted_relative": "4 Days Ago",
      "is_posted_today": false,
      "is_walk_in": false,
      "openings": 50,
      "role_category_id": 1027,
      "is_external_apply": false,
      "diversity": "Prefers women",
      "is_exclusive": false,
      "is_promoted": false,
      "branding_tags": [
        {
          "tag_id": "1",
          "label": "women"
        },
        {
          "tag_id": "3",
          "label": "ex-defence personnel"
        }
      ]
    }
  ],
  "facets": {
    "salary": {
      "param": "salary",
      "values": [
        {
          "value": "0-3",
          "label": "0-3 Lakhs",
          "count": 392
        },
        {
          "value": "3-6",
          "label": "3-6 Lakhs",
          "count": 1433
        }
      ]
    },
    "departments": {
      "param": "department_id",
      "values": [
        {
          "value": 5,
          "label": "Engineering - Software & QA",
          "count": 2202
        },
        {
          "value": 19,
          "label": "Consulting",
          "count": 445
        }
      ]
    },
    "diversity_category": {
      "values": [
        {
          "value": "1",
          "label": "Prefers women candidates",
          "count": 599
        },
        {
          "value": "6",
          "label": "Exclusive for women candidates",
          "count": 106
        }
      ]
    },
    "work_mode": {
      "param": "work_mode",
      "values": [
        {
          "value": "office",
          "label": "Work from office",
          "count": 1874
        },
        {
          "value": "hybrid",
          "label": "Hybrid",
          "count": 1538
        }
      ]
    },
    "ug_courses": {
      "param": "ug_course_id",
      "values": [
        {
          "value": 12,
          "label": "B.Tech / B.E.",
          "count": 1967
        },
        {
          "value": 9502,
          "label": "Any Graduate",
          "count": 1516
        }
      ]
    },
    "top_companies": {
      "param": "company",
      "values": [
        {
          "value": 13832,
          "label": "Infosys",
          "count": 3412
        }
      ]
    },
    "posted_by": {
      "param": "posted_by",
      "values": [
        {
          "value": "company",
          "label": "Company Jobs",
          "count": 3412
        }
      ]
    },
    "role_categories": {
      "param": "role_category_id",
      "values": [
        {
          "value": 1028,
          "label": "Software Development",
          "count": 1504
        },
        {
          "value": 1027,
          "label": "Quality Assurance and Testing",
          "count": 387
        }
      ]
    },
    "pg_courses": {
      "param": "pg_course_id",
      "values": [
        {
          "value": 9511,
          "label": "Any Postgraduate",
          "count": 1489
        },
        {
          "value": 14,
          "label": "MCA",
          "count": 1336
        }
      ]
    },
    "company_type": {
      "param": "company_type",
      "values": [
        {
          "value": "indian_mnc",
          "label": "Indian MNC",
          "count": 3410
        },
        {
          "value": "corporate",
          "label": "Corporate",
          "count": 2
        }
      ]
    },
    "industries": {
      "param": "industry_id",
      "values": [
        {
          "value": 109,
          "label": "IT Services & Consulting",
          "count": 3411
        },
        {
          "value": 115,
          "label": "Insurance",
          "count": 1
        }
      ]
    },
    "locations": {
      "param": "city_id",
      "values": [
        {
          "value": 97,
          "label": "Bengaluru",
          "count": 2069
        },
        {
          "value": 17,
          "label": "Hyderabad",
          "count": 1776
        }
      ]
    }
  },
  "related_searches": [],
  "total": 3412,
  "total_pages": 35,
  "has_next_page": true,
  "is_internship_search": false,
  "company_id": 13832,
  "company_name": null,
  "query": null,
  "sort_by": "relevance",
  "pages": 1,
  "count": 100
}
```
