# Naukri Job Details

Get a Naukri job by URL or job ID. Returns the full description, key skills, role, department, industry, education, experience, salary, applicants, views and openings, plus the company's details, employee ratings, reviews and benefits.

## Endpoint

```
GET /v1/naukri/job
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
| `job` | object | The job |
| `job.job_id` | string | Naukri job ID |
| `job.url` | string | Job page URL |
| `job.title` | string | Job title |
| `job.employer_name` | string | Employer name shown under the job title |
| `job.company` | string | Name of the company that posted the job |
| `job.company_account_id` | integer | ID of the Naukri account that posted the job |
| `job.company_id` | integer | Naukri company ID |
| `job.company_description` | string | About text of the company |
| `job.company_address` | string | Company address |
| `job.hiring_for` | string | Who the consultant is hiring for, as displayed |
| `job.company_verified` | boolean | Whether the company is verified on Naukri |
| `job.is_custom_company_name` | boolean | Whether the job uses a custom company name |
| `job.company_logo` | string | Company logo URL |
| `job.company_banner` | string | Company banner image URL |
| `job.company_url` | string | Company page URL on Naukri |
| `job.company_jobs_url` | string | URL of the company's jobs page on Naukri |
| `job.is_top_company` | boolean | Whether Naukri marks the company as a top company |
| `job.locations` | array | Locations of the job |
| `job.locations[].name` | string | Location name |
| `job.locations[].url` | string | URL of the Naukri jobs page for the location |
| `job.locations[].localities` | array | Areas within the location (e.g. `Medavakkam`) |
| `job.experience_text` | string | Experience required, as displayed (e.g. `5-10 Yrs`) |
| `job.experience_min_years` | integer | Lowest experience required, in years |
| `job.experience_max_years` | integer | Highest experience required, in years |
| `job.salary_text` | string | Salary as displayed (e.g. `10-20 Lacs PA`) |
| `job.is_salary_disclosed` | boolean | Whether the job discloses an annual salary |
| `job.salary_min` | number | Lowest annual salary, in INR |
| `job.salary_max` | number | Highest annual salary, in INR |
| `job.salary_currency` | string | Currency code of the salary |
| `job.is_salary_hidden` | boolean | Whether the salary is marked as hidden |
| `job.preferred_skills` | array | Key skills marked as preferred |
| `job.other_skills` | array | Other key skills |
| `job.skills` | array | All key skills, preferred and other |
| `job.role` | string | Role (e.g. `Data Engineer`) |
| `job.role_category` | string | Role category (e.g. `Software Development`) |
| `job.department` | string | Department (e.g. `Engineering - Software & QA`) |
| `job.industry` | string | Industry (e.g. `IT Services & Consulting`) |
| `job.employment_type` | string | Employment type (e.g. `Full Time, Permanent`) |
| `job.job_type` | string | Job type (e.g. `fulltime`, `internship`) |
| `job.work_mode` | string | Work mode (e.g. `office`) |
| `job.education` | object | Education required |
| `job.education.ug` | array | Graduation requirements (e.g. `Any Graduate`) |
| `job.education.pg` | array | Post-graduation requirements (e.g. `Any Postgraduate`) |
| `job.education.combination` | string | Code for how the graduation and post-graduation requirements combine (e.g. `ugorpg`) |
| `job.education.is_school` | boolean | Whether the education required is at school level |
| `job.description_html` | string | Full job description, as HTML |
| `job.description` | string | Full job description, as plain text |
| `job.short_description` | string | Summary of the job, in parts separated by a vertical bar |
| `job.applicants` | integer | Number of applicants |
| `job.views` | integer | Number of views |
| `job.openings` | integer | Number of openings |
| `job.date` | string | Date and time posted (UTC) |
| `job.reference_code` | string | Employer's reference code for the job |
| `job.is_walk_in` | boolean | Whether the job has walk-in interviews |
| `job.is_posted_by_consultant` | boolean | Whether a recruitment consultant posted the job |
| `job.apply_url` | string | URL for applying on the company's own site |
| `job.is_microsite` | boolean | Whether the job has a microsite |
| `job.is_recruiter_shown` | boolean | Whether the job shows its recruiter |
| `job.company_rating` | number | Average employee rating of the company, out of 5 |
| `job.company_review_count` | integer | Number of employee reviews of the company |
| `job.company_reviews_url` | string | URL of the company's employee reviews page |
| `job.company_reviews_title` | string | Title of the company's employee reviews page |
| `job.company_reviews` | array | Employee reviews of the company |
| `job.company_reviews[].title` | string | Reviewer's job title and city (e.g. `Manager in Chennai`) |
| `job.company_reviews[].pros` | string | What the reviewer likes about the company |
| `job.company_reviews[].cons` | string | What the reviewer dislikes about the company |
| `job.company_reviews[].rating` | number | Rating given by the reviewer, out of 5 |
| `job.company_reviews[].review_date` | string | Date the review was published |
| `job.company_reviews[].author_name` | string | Reviewer's display name |
| `job.company_reviews[].review_link` | string | Review URL |
| `job.salary_insight` | object | Typical pay for the job title at the company |
| `job.salary_insight.summary` | string | Headline of the salary insight |
| `job.salary_insight.range_text` | string | Annual salary range as displayed |
| `job.salary_insight.job_title` | string | Job title |
| `job.salary_insight.salary_average_lakhs` | number | Average annual salary, in INR lakhs (1 lakh is 100,000) |
| `job.salary_insight.salary_min_lakhs` | number | Low end of the annual salary range, in INR lakhs (1 lakh is 100,000) |
| `job.salary_insight.salary_max_lakhs` | number | High end of the annual salary range, in INR lakhs (1 lakh is 100,000) |
| `job.salary_insight.url` | string | URL of the salary page |
| `job.company_benefits` | object | Benefits reported by employees of the company |
| `job.company_benefits.reported_count` | integer | Number of employees who reported benefits |
| `job.company_benefits.url` | string | URL of the company's benefits page |
| `job.company_benefits.items` | array | Benefits reported |
| `job.company_benefits.items[].name` | string | Benefit name (e.g. `Health Insurance`) |
| `job.company_benefits.items[].icon_url` | string | Benefit icon URL |
| `job.company_benefits.items[].status` | string | Whether the benefit is offered, as text (e.g. `true`) |
| `job.company_followers` | integer | Number of people following the company on Naukri |
| `job.employer_benefits` | array | Benefits listed by the company |
| `job.employer_benefits[].name` | string | Benefit name |
| `job.employer_benefits[].description` | string | Benefit description |
| `job.company_awards` | array | Awards and recognition the company lists |
| `job.company_awards[].title` | string | Award name |
| `job.company_awards[].year` | integer | Year of the award |
| `job.company_headquarters` | string | Location of the company's headquarters |
| `job.company_website` | string | Company website URL |
| `job.company_rating_highlights` | array | Employee ratings highlighted for the company |
| `job.company_rating_highlights[].rating` | number | Average employee rating of the aspect, out of 5 |
| `job.company_rating_highlights[].label` | string | Aspect rated (e.g. `Job Security`) |
| `job.company_tags` | array | Tags on the company (e.g. `Forbes Global 2000`) |
| `job.client_name` | string | Name of the client the consultant is hiring for |
| `job.client_jobs_url` | string | URL of the client's jobs page on Naukri |
| `job.internship` | object | Internship terms |
| `job.internship.stipend_text` | string | Stipend as displayed (e.g. `15,000/month`, `Unpaid`) |
| `job.internship.duration_text` | string | Duration as displayed (e.g. `6 months duration`) |
| `job.internship.start_text` | string | Start as displayed (e.g. `Starts within 1 month`) |
| `job.internship.currency` | string | Currency code of the stipend |
| `job.walk_in` | object | Walk-in interview details |
| `job.walk_in.start_date` | string | Date and time the walk-in starts (UTC) |
| `job.walk_in.end_date` | string | Date and time the walk-in ends (UTC) |
| `job.walk_in.is_saturday_working` | boolean | Whether interviews are held on Saturdays |
| `job.walk_in.is_sunday_working` | boolean | Whether interviews are held on Sundays |
| `job.walk_in.timing` | string | Interview hours on each day (e.g. `9.30 AM - 5.30 PM`) |
| `job.walk_in.venue` | string | Address of the interview venue |
| `job.walk_in.map_url` | string | Map URL of the interview venue |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/naukri/job?url=221226032024" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/naukri/job",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "221226032024"}
)
print(response.json())
```

## Example Response

```json
{
  "job": {
    "job_id": "221226032024",
    "url": "https://www.naukri.com/job-listings-senior-aws-data-engineer-golang-python-kafka-tata-consultancy-services-hyderabad-bengaluru-6-to-10-years-221226032024",
    "title": "Senior AWS Data Engineer (Golang, Python & Kafka)",
    "employer_name": "Tata Consultancy Services",
    "company": "Tata Consultancy Services",
    "company_account_id": 892542,
    "company_id": 223346,
    "company_description": "About TCS A global IT and business solutions leader, TCS has an employee strength of 612K+ with global presence in 55 countries and a revenue of USD 29.08 billion (2023-24). TCS offers services across service lines Cloud Infrastructure, Cognitive Business Operations, Cybersecurity, Consulting, Enterprise solutions, Internet of Things / Digital engineering, Data and Analytics, etc.TCS is one of the country's largest equal opportunity employer with more than one-lakh female associates and is a continuously ranked a leader in the 'India's Most Respected Companies' survey",
    "company_address": "Premises 2-56-1-36, CMC Centre, Gachibowli, Serilingamaplly, Rangareddy Hyderabad, India Telangana, , , Hyderabad, Telangana, India",
    "hiring_for": null,
    "company_verified": true,
    "is_custom_company_name": false,
    "company_logo": "https://img.naukimg.com/logo_images/groups/v1/223346.gif",
    "company_banner": "https://img.naukimg.com/logo_images/groups/v1/223346.gif",
    "company_url": "https://www.naukri.com/tata-consultancy-services-overview-223346",
    "company_jobs_url": "https://www.naukri.com/tata-consultancy-services-jobs-careers-13542",
    "is_top_company": false,
    "locations": [
      {
        "name": "Hyderabad",
        "url": "https://www.naukri.com/jobs-in-hyderabad-secunderabad",
        "localities": []
      },
      {
        "name": "Bengaluru",
        "url": "https://www.naukri.com/jobs-in-bangalore",
        "localities": []
      }
    ],
    "experience_text": "6-10 Yrs",
    "experience_min_years": 6,
    "experience_max_years": 10,
    "salary_text": "Not Disclosed",
    "is_salary_disclosed": false,
    "salary_min": null,
    "salary_max": null,
    "salary_currency": "INR",
    "is_salary_hidden": true,
    "preferred_skills": [
      "AWS",
      "Golang",
      "Python",
      "Kafka",
      "Data Engineering"
    ],
    "other_skills": [
      "Microservices"
    ],
    "skills": [
      "AWS",
      "Golang",
      "Python",
      "Kafka",
      "Data Engineering",
      "Microservices"
    ],
    "role": "Data Engineer",
    "role_category": "Software Development",
    "department": "Engineering - Software & QA",
    "industry": "IT Services & Consulting",
    "employment_type": "Full Time, Permanent",
    "job_type": "fulltime",
    "work_mode": "office",
    "education": {
      "ug": [
        "Any Graduate"
      ],
      "pg": [],
      "combination": null,
      "is_school": null
    },
    "description_html": "<p><strong>Job Description Role Overview:</strong></p><p>We are looking for a strong, hands-on, highly autonomous Senior Data Engineer to design, build, and operate the enterprise integration platform supporting Quote-to-Cash (QTC), customer lifecycle, and finance integrations across strategic enterprise applications. </p><p>You will be instrumental in building and evolving a cloud-native, event-driven integration platform based on AWS, Kafka, Go and Python, leveraging canonical data models, asy…",
    "description": "Job Description Role Overview:\nWe are looking for a strong, hands-on, highly autonomous Senior Data Engineer to design, build, and operate the enterprise integration platform supporting Quote-to-Cash (QTC), customer lifecycle, and finance integrations across strategic enterprise applications.\nYou will be instrumental in building and evolving a cloud-native, event-driven integration platform based on AWS, Kafka, Go and Python, leveraging canonical data models, asynchronous messaging, observabilit…",
    "short_description": "7+ years software engineering with 3+ years in data engineering, Golang, Python, AWS, Kafka expertise|Design, build, and operate cloud-native event-driven integration platform; develop scalable Kafka event processing; implement canonical data models and secure REST APIs; ensure observability and operational support",
    "applicants": 325,
    "views": 1223,
    "openings": 5,
    "date": "2026-12-22 13:35:43",
    "reference_code": null,
    "is_walk_in": false,
    "is_posted_by_consultant": false,
    "apply_url": null,
    "is_microsite": false,
    "is_recruiter_shown": false,
    "company_rating": 3.2,
    "company_review_count": 133141,
    "company_reviews_url": "https://www.ambitionbox.com/reviews/tcs-reviews?jobId=naukri_221226032024&utm_source=naukri&utm_campaign=jd_ratings",
    "company_reviews_title": "TCS Reviews by Employees",
    "company_reviews": [
      {
        "title": "Manager in Chennai",
        "pros": "TCS has provided me with valuable experience, exposure, and opportunities to expand my knowledge across multiple domains. Over the years, I have learned how to work professionally, collaborate with different stakeholders, manage responsibilities, and continuously improve my skills. The organization has helped me to develop both professionally and personally, while building a strong understanding of the difference between domain and the process.",
        "cons": "Salary increment and compensation are major areas of the concern at TCS, particularly when compared with industry standard and current market rates. Despite of having extensive experience, domain expertise and strong track record of contribution, my compensation does not adequate reflect my experience, responsibilities or value of my organization.",
        "rating": 4.0,
        "review_date": "2026-10-20",
        "author_name": "Anonymous",
        "review_link": "https://www.ambitionbox.com/reviews/tcs-reviews?rid=82489053&utm_source=naukri&utm_campaign=jd_reviews"
      }
    ],
    "salary_insight": {
      "summary": "Senior AWS Data Engineer in TCS typically earns between",
      "range_text": "₹9.1L – ₹13.4L/yr",
      "job_title": "Senior AWS Data Engineer",
      "salary_average_lakhs": 11.3,
      "salary_min_lakhs": 9.1,
      "salary_max_lakhs": 13.4,
      "url": "https://www.ambitionbox.com/salaries/tcs-salaries/senior-aws-data-engineer?utm_source=naukri&utm_campaign=jd_salaries"
    },
    "company_benefits": {
      "reported_count": 13252,
      "url": "https://www.ambitionbox.com/benefits/tcs-benefits?jobId=naukri_221226032024&utm_source=naukri&utm_campaign=jd_benefits",
      "items": [
        {
          "name": "Health Insurance",
          "icon_url": "https://static.ambitionbox.com/static/naukri-benefits/HealthInsurance.png",
          "status": "true"
        },
        {
          "name": "Learning & Development Support",
          "icon_url": "https://static.ambitionbox.com/static/naukri-benefits/ProfessionalDegreeAssistance.png",
          "status": "true"
        }
      ]
    },
    "company_followers": 2779530,
    "employer_benefits": [
      {
        "name": "Celebrating diversity, strengthening inclusion",
        "description": "Our diversity is an asset. It enriches us, strengthens us and inspires fresh thinking. We nurture an inclusive and equitable culture where every individual feels seen and heard, and every contribution is respected and valued."
      },
      {
        "name": "Fueling a culture of innovation",
        "description": "From online courses to personalised mentorship programmes, we create opportunities for our people to keep learning and expanding their capabilities. With new technologies to explore and new ideas to master, continuous learning is part of how we grow at TCS."
      }
    ],
    "company_awards": [
      {
        "title": "One of the World's Top 50 Brands 2026 - Kantar BrandZ",
        "year": 2026
      },
      {
        "title": "Global Top Employer for 2026 - Enterprise-Wide Top Employer Certification from the Top Employers Institute",
        "year": 2026
      }
    ],
    "company_headquarters": "Mumbai, Maharashtra",
    "company_website": "https://www.tcs.com/",
    "company_rating_highlights": [
      {
        "rating": 3.6,
        "label": "Job Security"
      }
    ],
    "company_tags": [
      "Forbes Global 2000",
      "Fortune India 500 (2019)",
      "IT Services & Consulting",
      "Financial Services",
      "Job Security"
    ],
    "client_name": null,
    "client_jobs_url": null,
    "internship": null,
    "walk_in": null
  }
}
```
