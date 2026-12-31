# Naukri Job Search

Search Naukri jobs by keyword, city or Naukri search URL. Returns title, company, experience, salary, skills, location and posting date for each job, plus the number of matching jobs for each filter value. Filters by experience, salary, work mode, company type, department, industry, education and posting date.

## Endpoint

```
GET /v1/naukri/jobs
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
| `query` | One required | Search keyword, such as a skill, job title or company |
| `url` | One required | Naukri search URL whose keyword, location and filters are used (e.g. `https://www.naukri.com/python-jobs-in-pune`) |
| `location` | One required | City names, comma-separated, up to 5 (e.g. `Pune,Mumbai`) |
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
| `company` | No | Company IDs or names, comma-separated (e.g. `13832`) |
| `page` | No | Page number, 1-100 (default: 1). Each page returns up to 100 results |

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
| `jobs[].salary_min_monthly` | number | Lowest monthly salary, in INR |
| `jobs[].salary_max_monthly` | number | Highest monthly salary, in INR |
| `jobs[].salary_currency` | string | Currency code of the salary |
| `jobs[].is_salary_hidden` | boolean | Whether the salary is marked as hidden |
| `jobs[].location` | string | Job location as displayed (e.g. `Hybrid - Bengaluru`) |
| `jobs[].locations` | array | Locations of the job |
| `jobs[].skills` | array | Skills listed for the job |
| `jobs[].snippet` | string | Extract from the job description |
| `jobs[].date` | string | Date and time posted (UTC) |
| `jobs[].posted_relative` | string | How long ago the job was posted (e.g. `1 Day Ago`) |
| `jobs[].is_posted_today` | boolean | Whether the job was posted today |
| `jobs[].is_posted_by_consultant` | boolean | Whether a recruitment consultant posted the job |
| `jobs[].hiring_for` | string | Who the consultant is hiring for, as displayed |
| `jobs[].is_walk_in` | boolean | Whether the job has walk-in interviews |
| `jobs[].openings` | integer | Number of openings |
| `jobs[].job_type` | string | Job type (e.g. `internship`) |
| `jobs[].role_category_id` | integer | ID of the job's role category |
| `jobs[].is_external_apply` | boolean | Whether candidates apply on the company's own site |
| `jobs[].apply_url` | string | URL for applying on the company's own site |
| `jobs[].diversity` | string | Candidate group the job is aimed at, as displayed (e.g. `Prefers women`) |
| `jobs[].is_exclusive` | boolean | Whether the job is open only to the group in `diversity` |
| `jobs[].is_promoted` | boolean | Whether the listing is promoted |
| `jobs[].client_name` | string | Name of the client the consultant is hiring for |
| `jobs[].client_id` | integer | Naukri company ID of the client |
| `jobs[].client_jobs_url` | string | URL of the client's jobs page on Naukri |
| `jobs[].client_logo` | string | Logo URL shown on a job posted by a consultant |
| `jobs[].client_headline` | string | Consultant's name, shown when the client's name is hidden |
| `jobs[].is_client_name_hidden` | boolean | Whether the client's name is hidden |
| `jobs[].internship` | object | Internship terms |
| `jobs[].internship.stipend_text` | string | Stipend as displayed (e.g. `15,000/month`, `Unpaid`) |
| `jobs[].internship.duration_text` | string | Duration as displayed (e.g. `6 months duration`) |
| `jobs[].internship.start_text` | string | Start as displayed (e.g. `Starts within 1 month`) |
| `jobs[].internship.tags` | array | Tags on the internship (e.g. `Closing soon`) |
| `jobs[].branding_tags` | array | Candidate groups the job is aimed at |
| `jobs[].branding_tags[].tag_id` | string | Candidate group ID |
| `jobs[].branding_tags[].label` | string | Candidate group name (e.g. `women`, `ex-defence personnel`) |
| `jobs[].walk_in` | object | Walk-in interview details |
| `jobs[].walk_in.is_saturday_working` | boolean | Whether interviews are held on Saturdays |
| `jobs[].walk_in.contact_name` | string | Name of the contact person |
| `jobs[].walk_in.end_date` | string | Date and time the walk-in ends (UTC) |
| `jobs[].walk_in.start_date` | string | Date and time the walk-in starts (UTC) |
| `jobs[].walk_in.map_url` | string | Map URL of the interview venue |
| `jobs[].walk_in.contact_phone` | string | Phone number of the contact person |
| `jobs[].walk_in.timing` | string | Interview hours on each day (e.g. `9.30 AM - 5.30 PM`) |
| `jobs[].walk_in.venue` | string | Address of the interview venue |
| `jobs[].walk_in.is_sunday_working` | boolean | Whether interviews are held on Sundays |
| `jobs[].salary_fixed_min` | number | Lowest fixed part of the annual salary, in INR |
| `jobs[].salary_fixed_max` | number | Highest fixed part of the annual salary, in INR |
| `facets` | object | Search filters with the number of matching jobs for each value |
| `facets.salary` | object | Jobs by annual salary band, in INR lakhs |
| `facets.salary.param` | string | Request parameter that takes the values |
| `facets.salary.values` | array | Values of the filter |
| `facets.salary.values[].value` | string | Value to pass in the request parameter |
| `facets.salary.values[].label` | string | Name of the value as displayed |
| `facets.salary.values[].count` | integer | Number of matching jobs with the value |
| `facets.work_mode` | object | Jobs by work mode |
| `facets.work_mode.param` | string | Request parameter that takes the values |
| `facets.work_mode.values` | array | Values of the filter |
| `facets.work_mode.values[].value` | string | Value to pass in the request parameter |
| `facets.work_mode.values[].label` | string | Name of the value as displayed |
| `facets.work_mode.values[].count` | integer | Number of matching jobs with the value |
| `facets.top_companies` | object | Jobs by company, for the top companies in the search |
| `facets.top_companies.param` | string | Request parameter that takes the values |
| `facets.top_companies.values` | array | Values of the filter |
| `facets.top_companies.values[].value` | integer | Value to pass in the request parameter |
| `facets.top_companies.values[].label` | string | Name of the value as displayed |
| `facets.top_companies.values[].count` | integer | Number of matching jobs with the value |
| `facets.stipend` | object | Jobs by monthly internship stipend band, in INR |
| `facets.stipend.param` | string | Request parameter that takes the values |
| `facets.stipend.values` | array | Values of the filter |
| `facets.stipend.values[].value` | string | Value to pass in the request parameter |
| `facets.stipend.values[].label` | string | Name of the value as displayed |
| `facets.stipend.values[].count` | integer | Number of matching jobs with the value |
| `facets.posted_by` | object | Jobs by who posted them |
| `facets.posted_by.param` | string | Request parameter that takes the values |
| `facets.posted_by.values` | array | Values of the filter |
| `facets.posted_by.values[].value` | string | Value to pass in the request parameter |
| `facets.posted_by.values[].label` | string | Name of the value as displayed |
| `facets.posted_by.values[].count` | integer | Number of matching jobs with the value |
| `facets.featured_companies` | object | Jobs by company, for the featured companies in the search |
| `facets.featured_companies.param` | string | Request parameter that takes the values |
| `facets.featured_companies.values` | array | Values of the filter |
| `facets.featured_companies.values[].value` | integer | Value to pass in the request parameter |
| `facets.featured_companies.values[].label` | string | Name of the value as displayed |
| `facets.featured_companies.values[].count` | integer | Number of matching jobs with the value |
| `facets.company_type` | object | Jobs by company type |
| `facets.company_type.param` | string | Request parameter that takes the values |
| `facets.company_type.values` | array | Values of the filter |
| `facets.company_type.values[].value` | string | Value to pass in the request parameter |
| `facets.company_type.values[].label` | string | Name of the value as displayed |
| `facets.company_type.values[].count` | integer | Number of matching jobs with the value |
| `facets.locations` | object | Jobs by location |
| `facets.locations.param` | string | Request parameter that takes the values |
| `facets.locations.values` | array | Values of the filter |
| `facets.locations.values[].value` | integer | Value to pass in the request parameter |
| `facets.locations.values[].label` | string | Name of the value as displayed |
| `facets.locations.values[].count` | integer | Number of matching jobs with the value |
| `facets.departments` | object | Jobs by department |
| `facets.departments.param` | string | Request parameter that takes the values |
| `facets.departments.values` | array | Values of the filter |
| `facets.departments.values[].value` | integer | Value to pass in the request parameter |
| `facets.departments.values[].label` | string | Name of the value as displayed |
| `facets.departments.values[].count` | integer | Number of matching jobs with the value |
| `facets.internship_duration` | object | Jobs by internship duration |
| `facets.internship_duration.param` | string | Request parameter that takes the values |
| `facets.internship_duration.values` | array | Values of the filter |
| `facets.internship_duration.values[].value` | string | Value to pass in the request parameter |
| `facets.internship_duration.values[].label` | string | Name of the value as displayed |
| `facets.internship_duration.values[].count` | integer | Number of matching jobs with the value |
| `facets.ug_courses` | object | Jobs by graduation course |
| `facets.ug_courses.param` | string | Request parameter that takes the values |
| `facets.ug_courses.values` | array | Values of the filter |
| `facets.ug_courses.values[].value` | integer | Value to pass in the request parameter |
| `facets.ug_courses.values[].label` | string | Name of the value as displayed |
| `facets.ug_courses.values[].count` | integer | Number of matching jobs with the value |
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
| `facets.industries` | object | Jobs by industry |
| `facets.industries.param` | string | Request parameter that takes the values |
| `facets.industries.values` | array | Values of the filter |
| `facets.industries.values[].value` | integer | Value to pass in the request parameter |
| `facets.industries.values[].label` | string | Name of the value as displayed |
| `facets.industries.values[].count` | integer | Number of matching jobs with the value |
| `related_searches` | array | Links to related searches, grouped by tab |
| `related_searches[].tab` | string | Tab name (e.g. `Bangalore`, `All Jobs`) |
| `related_searches[].links` | array | Links in the tab |
| `related_searches[].links[].text` | string | Link text |
| `related_searches[].links[].url` | string | Link URL |
| `rewritten_search` | object | The search Naukri ran in place of the keyword passed |
| `rewritten_search.query` | string | Keyword searched |
| `rewritten_search.location` | string | Location searched |
| `rewritten_search.url` | string | URL of the search on Naukri |
| `total` | integer | Total number of matching jobs |
| `total_pages` | integer | Total number of result pages |
| `has_next_page` | boolean | Whether more pages are available |
| `is_internship_search` | boolean | Whether Naukri ran the search as an internship search |
| `query` | string | Search keyword |
| `sort_by` | string | Sort order used |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/naukri/jobs?query=python&location=Bangalore" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/naukri/jobs",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "python", "location": "Bangalore"}
)
print(response.json())
```

## Example Response

```json
{
  "jobs": [
    {
      "job_id": "241226027956",
      "url": "https://www.naukri.com/job-listings-data-engineer-databricks-genie-python-6-yrs-gsn-consulting-pune-chennai-bengaluru-6-to-11-years-241226027956",
      "title": "Data Engineer - Databricks ,Genie,Python -6+ Yrs",
      "company": "GSN Consulting",
      "company_account_id": 574521,
      "company_id": 13920,
      "company_logo": "https://img.naukimg.com/logo_images/groups/v1/13920.gif",
      "company_jobs_url": "https://www.naukri.com/gsn-consulting-jobs-careers-574521",
      "company_rating": null,
      "company_review_count": null,
      "company_reviews_url": null,
      "company_reviews_title": null,
      "experience_text": "6-11 Yrs",
      "experience_min_years": 6,
      "experience_max_years": 11,
      "salary_text": "15-30 Lacs PA",
      "is_salary_disclosed": true,
      "salary_min": 1500000.0,
      "salary_max": 3000000.0,
      "salary_min_monthly": null,
      "salary_max_monthly": null,
      "salary_currency": "INR",
      "is_salary_hidden": false,
      "location": "Hybrid - Pune, Chennai, Bengaluru",
      "locations": [
        "Pune",
        "Chennai",
        "Bengaluru"
      ],
      "skills": [
        "Data Bricks",
        "Pyspark",
        "Spark",
        "Data Engineering",
        "Bricks",
        "SQL",
        "Data",
        "Python"
      ],
      "snippet": "Experience developing enterprise-grade batch and / or streaming data pipelines\n\nKey Skills : . Role Summary: . We are looking for an experienced Databricks Data Engineering Lead with 8+ years of overall data engineering experience and strong hands-on expertise in building scalable data solutions using Databricks,Python,PySpark,Delta Lake,and Databricks Genie",
      "date": "2026-12-24 13:51:19",
      "posted_relative": "5 Days Ago",
      "is_posted_today": false,
      "is_posted_by_consultant": true,
      "hiring_for": "A MNC Client of GSN",
      "is_walk_in": false,
      "openings": 10,
      "job_type": null,
      "role_category_id": 1028,
      "is_external_apply": false,
      "apply_url": null,
      "diversity": null,
      "is_exclusive": null,
      "is_promoted": true,
      "client_name": "A MNC Client of GSN",
      "client_id": 13920,
      "client_jobs_url": "https://www.naukri.com/a-mnc-client-of-gsn-jobs-careers-574521",
      "client_logo": "https://img.naukimg.com/logo_images/groups/v1/13920.gif",
      "client_headline": null,
      "is_client_name_hidden": false,
      "internship": null,
      "branding_tags": [],
      "walk_in": null,
      "salary_fixed_min": null,
      "salary_fixed_max": null
    }
  ],
  "facets": {
    "salary": {
      "param": "salary",
      "values": [
        {
          "value": "0-3",
          "label": "0-3 Lakhs",
          "count": 4114
        },
        {
          "value": "3-6",
          "label": "3-6 Lakhs",
          "count": 13856
        }
      ]
    },
    "work_mode": {
      "param": "work_mode",
      "values": [
        {
          "value": "office",
          "label": "Work from office",
          "count": 40042
        },
        {
          "value": "hybrid",
          "label": "Hybrid",
          "count": 4429
        }
      ]
    },
    "top_companies": {
      "param": "company",
      "values": [
        {
          "value": 10476,
          "label": "Accenture",
          "count": 3689
        },
        {
          "value": 13832,
          "label": "Infosys",
          "count": 1010
        }
      ]
    },
    "stipend": {
      "param": "stipend",
      "values": [
        {
          "value": "unpaid",
          "label": "Unpaid",
          "count": 346
        },
        {
          "value": "0-10k",
          "label": "0-10k",
          "count": 1
        }
      ]
    },
    "posted_by": {
      "param": "posted_by",
      "values": [
        {
          "value": "company",
          "label": "Company Jobs",
          "count": 39208
        },
        {
          "value": "consultant",
          "label": "Consultant Jobs",
          "count": 5661
        }
      ]
    },
    "featured_companies": {
      "param": "company",
      "values": [
        {
          "value": 29679,
          "label": "Fiserv",
          "count": 11
        },
        {
          "value": 479215,
          "label": "Opentext",
          "count": 4
        }
      ]
    },
    "company_type": {
      "param": "company_type",
      "values": [
        {
          "value": "foreign_mnc",
          "label": "Foreign MNC",
          "count": 14620
        },
        {
          "value": "corporate",
          "label": "Corporate",
          "count": 8063
        }
      ]
    },
    "locations": {
      "param": "city_id",
      "values": [
        {
          "value": 97,
          "label": "Bengaluru",
          "count": 44706
        },
        {
          "value": 17,
          "label": "Hyderabad",
          "count": 4784
        }
      ]
    },
    "departments": {
      "param": "department_id",
      "values": [
        {
          "value": 5,
          "label": "Engineering - Software & QA",
          "count": 25675
        },
        {
          "value": 3,
          "label": "Data Science & Analytics",
          "count": 3626
        }
      ]
    },
    "internship_duration": {
      "param": "internship_duration",
      "values": [
        {
          "value": "1",
          "label": "1 Month",
          "count": 5
        },
        {
          "value": "2",
          "label": "2 Months",
          "count": 5
        }
      ]
    },
    "ug_courses": {
      "param": "ug_course_id",
      "values": [
        {
          "value": 9502,
          "label": "Any Graduate",
          "count": 36553
        },
        {
          "value": 12,
          "label": "B.Tech / B.E.",
          "count": 7653
        }
      ]
    },
    "role_categories": {
      "param": "role_category_id",
      "values": [
        {
          "value": 1028,
          "label": "Software Development",
          "count": 17813
        },
        {
          "value": 1027,
          "label": "Quality Assurance and Testing",
          "count": 4572
        }
      ]
    },
    "pg_courses": {
      "param": "pg_course_id",
      "values": [
        {
          "value": 9511,
          "label": "Any Postgraduate",
          "count": 30354
        },
        {
          "value": 12,
          "label": "M.Tech",
          "count": 2192
        }
      ]
    },
    "industries": {
      "param": "industry_id",
      "values": [
        {
          "value": 109,
          "label": "IT Services & Consulting",
          "count": 23463
        },
        {
          "value": 103,
          "label": "Electronic Components / Semiconductors",
          "count": 2007
        }
      ]
    }
  },
  "related_searches": [
    {
      "tab": "Bangalore",
      "links": [
        {
          "text": "Python Testing Jobs In Bangalore",
          "url": "https://www.naukri.com/python-testing-jobs-in-bangalore"
        },
        {
          "text": "Python Test Jobs In Bangalore",
          "url": "https://www.naukri.com/python-test-jobs-in-bangalore"
        }
      ]
    }
  ],
  "rewritten_search": null,
  "total": 44869,
  "total_pages": 150,
  "has_next_page": true,
  "is_internship_search": false,
  "query": "python",
  "sort_by": "relevance",
  "page": 1,
  "count": 100
}
```
