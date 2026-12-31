# Naukri Company Details

Get a company's Naukri profile by company ID, company page URL or name. Returns the about text, size, headquarters, website, followers, employee ratings, benefits, salaries by job title, interview question counts by job title, leaders, awards and similar companies.

## Endpoint

```
GET /v1/naukri/company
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
| `company` | Yes | Company ID, company page URL or company name (e.g. `13832`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `company` | object | The company |
| `company.company_id` | integer | Naukri company ID |
| `company.name` | string | Company name |
| `company.common_name` | string | Name the company is commonly known by |
| `company.url` | string | Company page URL on Naukri |
| `company.logo` | string | Company logo URL |
| `company.banner` | object | Company banner images |
| `company.banner.small` | string | Small banner image URL |
| `company.banner.medium` | string | Medium banner image URL |
| `company.banner.large` | string | Large banner image URL |
| `company.banner.desktop` | string | Desktop banner image URL |
| `company.rating` | number | Average employee rating, out of 5 |
| `company.review_count_text` | string | Number of employee reviews as displayed (e.g. `57.2K`) |
| `company.followers` | integer | Number of people following the company on Naukri |
| `company.motto` | string | Company motto |
| `company.tags` | array | Tags on the company, such as its industries and type (e.g. `Indian MNC`) |
| `company.description` | string | About text of the company |
| `company.type` | string | Company type (e.g. `Public`) |
| `company.year_founded` | integer | Year the company was founded |
| `company.company_size` | string | Number of employees, as a range (e.g. `100001+`) |
| `company.headquarters` | string | Location of the headquarters |
| `company.website` | string | Company website URL |
| `company.detailed_ratings` | array | Employee ratings by aspect |
| `company.detailed_ratings[].label` | string | Aspect rated (e.g. `Job Security`) |
| `company.detailed_ratings[].rating` | number | Average employee rating of the aspect, out of 5 |
| `company.detailed_ratings[].group` | string | Group the aspect is listed under (e.g. `others`) |
| `company.leaders` | array | Company leaders |
| `company.leaders[].name` | string | Leader's name |
| `company.leaders[].title` | string | Leader's job title |
| `company.leaders[].profile_pic_url` | string | Leader's photo URL |
| `company.social` | object | Links to the company's social media pages |
| `company.social.youtube` | string | YouTube channel URL |
| `company.social.twitter` | string | X (Twitter) profile URL |
| `company.social.facebook` | string | Facebook page URL |
| `company.social.instagram` | string | Instagram profile URL |
| `company.reviews_url` | string | URL of the company's employee reviews page |
| `company.is_branded_page` | boolean | Whether the company has a branded page on Naukri |
| `company.benefits` | array | Benefits reported by employees |
| `company.benefits[].name` | string | Benefit name (e.g. `Health Insurance`) |
| `company.benefits[].icon_url` | string | Benefit icon URL |
| `company.benefits[].reported_count_text` | string | Number of employees who reported the benefit, as displayed (e.g. `4.2k`) |
| `company.benefits_url` | string | URL of the company's benefits page |
| `company.about_media` | array | Videos in the company's about section |
| `company.about_media[].video_url` | string | Video URL |
| `company.about_media[].title` | string | Video title |
| `company.interview_questions` | array | Number of interview questions by job title, with a link to them |
| `company.interview_questions[].url` | string | URL of the interview questions for the job title |
| `company.interview_questions[].job_title` | string | Job title |
| `company.interview_questions[].question_count` | integer | Number of interview questions |
| `company.interview_questions_url` | string | URL of the company's interview questions page |
| `company.videos` | array | Groups of videos in the company's gallery |
| `company.videos[].items` | array | Videos in the group |
| `company.videos[].items[].url` | string | Video URL |
| `company.photos` | array | Groups of photos in the company's gallery |
| `company.photos[].items` | array | Photos in the group |
| `company.photos[].items[].small` | string | Small photo URL |
| `company.photos[].items[].large` | string | Large photo URL |
| `company.employer_benefits` | array | Benefits listed by the company |
| `company.employer_benefits[].name` | string | Benefit name |
| `company.employer_benefits[].description` | string | Benefit description |
| `company.reviews_by_job_profile` | array | Employee ratings by job title |
| `company.reviews_by_job_profile[].job_title` | string | Job title |
| `company.reviews_by_job_profile[].url` | string | URL of the reviews from employees with the job title |
| `company.reviews_by_job_profile[].rating` | number | Average rating from employees with the job title, out of 5 |
| `company.reviews_by_job_profile[].review_count` | integer | Number of reviews from employees with the job title |
| `company.awards` | array | Awards and recognition the company lists |
| `company.awards[].title` | string | Award name |
| `company.awards[].year` | integer | Year of the award |
| `company.salaries` | array | Employee salaries by department |
| `company.salaries[].department` | string | Department name |
| `company.salaries[].profiles` | array | Salaries by job title |
| `company.salaries[].profiles[].job_title` | string | Job title |
| `company.salaries[].profiles[].salaries_reported` | string | Number of salaries reported, as displayed (e.g. `106.5k`) |
| `company.salaries[].profiles[].url` | string | URL of the salary page for the job title |
| `company.salaries[].profiles[].experience_min_years` | integer | Lowest experience of the employees covered, in years |
| `company.salaries[].profiles[].experience_max_years` | integer | Highest experience of the employees covered, in years |
| `company.salaries[].profiles[].salary_min_lakhs` | number | Low end of the annual salary range, in INR lakhs (1 lakh is 100,000) |
| `company.salaries[].profiles[].salary_max_lakhs` | number | High end of the annual salary range, in INR lakhs (1 lakh is 100,000) |
| `company.salaries[].profiles[].salary_average_lakhs` | number | Average annual salary, in INR lakhs (1 lakh is 100,000) |
| `company.salaries_url` | string | URL of the company's salaries page |
| `company.similar_companies` | array | Companies similar to this one |
| `company.similar_companies[].name` | string | Company name |
| `company.similar_companies[].rating` | number | Average employee rating, out of 5 |
| `company.similar_companies[].review_count` | integer | Number of employee reviews |
| `company.similar_companies[].company_id` | integer | Naukri company ID |
| `company.similar_companies[].url_path` | string | Path of the company's Naukri page (e.g. `wockhardt-hospital-overview-346366`) |
| `company.similar_companies[].logo` | string | Company logo URL |
| `company.similar_companies[].logo_mobile` | string | Company logo URL, mobile version |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/naukri/company?company=13832" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/naukri/company",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "13832"}
)
print(response.json())
```

## Example Response

```json
{
  "company": {
    "company_id": 13832,
    "name": "Infosys",
    "common_name": "Infosys",
    "url": "https://www.naukri.com/infosys-overview-13832",
    "logo": "https://img.naukimg.com/logo_images/groups/v1/13832.gif",
    "banner": {
      "small": "https://static.ambitionbox.com/alpha/company/photos/banner/infosys_178x100.jpg",
      "medium": "https://static.ambitionbox.com/alpha/company/photos/banner/infosys_320x190.jpg",
      "large": "https://static.ambitionbox.com/alpha/company/photos/banner/infosys_1920x1080.jpg",
      "desktop": "https://static.ambitionbox.com/alpha/company/photos/banner/desktop/infosys_1920x534.jpg"
    },
    "rating": 3.5,
    "review_count_text": "57.2K",
    "followers": 2663353,
    "motto": "Navigate Your Next",
    "tags": [
      "IT Services & Consulting",
      "Internet",
      "Gaming",
      "FMCG",
      "Public",
      "Indian MNC",
      "B2B"
    ],
    "description": "Infosys is a global leader in next-generation digital services and consulting. Over 328,000 of our people work to amplify human potential and create the next opportunity for people, businesses and communities. We enable clients in 59 countries to navigate their digital transformation.",
    "type": "Public",
    "year_founded": 1981,
    "company_size": "100001+",
    "headquarters": "Bengaluru",
    "website": "https://www.infosys.com/",
    "detailed_ratings": [
      {
        "label": "Job Security",
        "rating": 3.9,
        "group": "others"
      },
      {
        "label": "Company Culture",
        "rating": 3.6,
        "group": "others"
      }
    ],
    "leaders": [
      {
        "name": "Nandan Nilekani",
        "title": "Non Executive Chairman",
        "profile_pic_url": "https://static.ambitionbox.com/alpha/company/photos/company_41/team/41b552c3f5f9c00628c76f6d9d6b8fcb32f67d3a.jpg"
      },
      {
        "name": "Salil Parekh",
        "title": "CEO & MD",
        "profile_pic_url": "https://static.ambitionbox.com/alpha/company/photos/company_41/team/83cf09cbdcdb93a140e9bbc30574c8e33898e298.jpg"
      }
    ],
    "social": {
      "youtube": "https://www.youtube.com/@Infosys",
      "twitter": "https://twitter.com/Infosys",
      "facebook": "https://www.facebook.com/Infosys",
      "instagram": "https://www.instagram.com/infosys/"
    },
    "reviews_url": "https://www.ambitionbox.com/reviews/infosys-reviews",
    "is_branded_page": true,
    "benefits": [
      {
        "name": "Learning & Development Support",
        "icon_url": "https://static.ambitionbox.com/static/naukri-benefits/ProfessionalDegreeAssistance.png",
        "reported_count_text": "4.2k"
      },
      {
        "name": "Health Insurance",
        "icon_url": "https://static.ambitionbox.com/static/naukri-benefits/HealthInsurance.png",
        "reported_count_text": "3.6k"
      }
    ],
    "benefits_url": "https://www.ambitionbox.com/benefits/infosys-benefits",
    "about_media": [
      {
        "video_url": "https://www.youtube.com/watch?v=FlWgMT_LcS4",
        "title": "Inspiration, Opportunity, and Community. Join Infosys for all this and more"
      }
    ],
    "interview_questions": [
      {
        "url": "https://www.ambitionbox.com/interviews/infosys-interview-questions/system-engineer",
        "job_title": "System Engineer",
        "question_count": 1222
      },
      {
        "url": "https://www.ambitionbox.com/interviews/infosys-interview-questions/software-engineer",
        "job_title": "Software Engineer",
        "question_count": 356
      }
    ],
    "interview_questions_url": "https://www.ambitionbox.com/interviews/infosys-interview-questions",
    "videos": [
      {
        "items": [
          {
            "url": "https://www.youtube.com/watch?v=sFROZYrqJxM"
          },
          {
            "url": "https://www.youtube.com/watch?v=7MXCM63GiV0"
          }
        ]
      }
    ],
    "photos": [
      {
        "items": [
          {
            "small": "https://static.ambitionbox.com/api/v2/photo/TkhUYkFuWnZ1cFducGc2ZWdQQlZtQT09?height=300&width=300",
            "large": "https://static.ambitionbox.com/api/v2/photo/TkhUYkFuWnZ1cFducGc2ZWdQQlZtQT09?height=960&width=1280"
          },
          {
            "small": "https://static.ambitionbox.com/api/v2/photo/cTlQV1d2ZS8rR3M1T0R6dklsdG5wUT09?height=300&width=300",
            "large": "https://static.ambitionbox.com/api/v2/photo/cTlQV1d2ZS8rR3M1T0R6dklsdG5wUT09?height=960&width=1280"
          }
        ]
      }
    ],
    "employer_benefits": [
      {
        "name": "Flexible Working Hours",
        "description": "We're strictly lenient about your working hours. We trust you to know how to maximize your productivity."
      },
      {
        "name": "5 Days Working",
        "description": "We believe in the importance of personal space and encourage work-life balance. Keep the weekends for yourself."
      }
    ],
    "reviews_by_job_profile": [
      {
        "job_title": "Housekeeping Supervisor",
        "url": "https://www.ambitionbox.com/reviews/infosys-reviews/housekeeping-supervisor",
        "rating": 5.0,
        "review_count": 7
      },
      {
        "job_title": "Store Manager",
        "url": "https://www.ambitionbox.com/reviews/infosys-reviews/store-manager",
        "rating": 5.0,
        "review_count": 5
      }
    ],
    "awards": [
      {
        "title": "Infosys won the Great Place To Work recognition 2026-27 for the sixth year in a row in India.",
        "year": 2026
      },
      {
        "title": "Infosys has been recognized among India's Best Employers Among Nation Builders by Great Place To Work®",
        "year": 2026
      }
    ],
    "salaries": [],
    "salaries_url": null,
    "similar_companies": []
  }
}
```
