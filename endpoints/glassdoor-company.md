# Glassdoor Company Details

Get a Glassdoor company's profile by company ID. Returns size, industry, revenue, headquarters, CEO, overall and category ratings, the star breakdown and the industry's average ratings.

## Endpoint

```
GET /v1/glassdoor/company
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
| `company_id` | Yes | Numeric Glassdoor company ID (e.g. 9079), as returned by Company Search |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `company` | object | The company |
| `company.company_id` | integer | Glassdoor company ID |
| `company.name` | string | Company name |
| `company.short_name` | string | Short company name |
| `company.website` | string | Company website URL |
| `company.headquarters` | string | Headquarters location |
| `company.size` | string | Number of employees, as a range (e.g. `10000+ Employees`) |
| `company.industry` | string | Industry |
| `company.sector` | string | Sector |
| `company.description` | string | Company description |
| `company.logo_url` | string | Company logo URL |
| `company.review_count` | integer | Total number of reviews |
| `company.salary_count` | integer | Total number of salaries reported |
| `company.rating` | number | Overall rating (1 to 5) |
| `company.ratings` | object | Average ratings by category |
| `company.ratings.work_life_balance` | number | Work-life balance rating (1 to 5) |
| `company.ratings.compensation_benefits` | number | Compensation and benefits rating (1 to 5) |
| `company.ratings.career_opportunities` | number | Career opportunities rating (1 to 5) |
| `company.ratings.senior_management` | number | Senior management rating (1 to 5) |
| `company.ratings.culture_values` | number | Culture and values rating (1 to 5) |
| `company.ratings.diversity_inclusion` | number | Diversity and inclusion rating (1 to 5) |
| `company.ratings.ceo_approval` | number | Share of reviewers who approve of the CEO (0 to 1) |
| `company.ratings.recommend_to_friend` | number | Share of reviewers who would recommend the company to a friend (0 to 1) |
| `company.ratings.business_outlook` | number | Share of reviewers with a positive business outlook (0 to 1) |
| `company.ceo` | object | The company's CEO |
| `company.ceo.name` | string | CEO's name |
| `company.ceo.title` | string | CEO's job title |
| `company.ceo.photo_url` | string | CEO's photo URL |
| `company.dynamic_profile_id` | integer | Glassdoor ID of the company's profile |
| `company.mission` | string | Mission statement |
| `company.revenue` | string | Annual revenue range, as displayed |
| `company.company_type` | string | Company type (e.g. `Company - Public`) |
| `company.stock_symbol` | string | Stock ticker symbol |
| `company.year_founded` | integer | Year founded |
| `company.rating_distribution` | object | Breakdown of the company's ratings |
| `company.rating_distribution.stars_1` | integer | Number of 1-star ratings |
| `company.rating_distribution.stars_2` | integer | Number of 2-star ratings |
| `company.rating_distribution.stars_3` | integer | Number of 3-star ratings |
| `company.rating_distribution.stars_4` | integer | Number of 4-star ratings |
| `company.rating_distribution.stars_5` | integer | Number of 5-star ratings |
| `company.rating_distribution.recommend_count` | integer | Number of reviewers who would recommend the company to a friend |
| `company.rating_distribution.not_recommend_count` | integer | Number of reviewers who would not recommend the company to a friend |
| `company.rating_distribution.by_dimension` | object | Number of ratings at each star level, by category |
| `company.rating_distribution.by_dimension.career_opportunities` | object | Career opportunities ratings, by star level |
| `company.rating_distribution.by_dimension.career_opportunities.1` | integer | Number of 1-star ratings |
| `company.rating_distribution.by_dimension.career_opportunities.2` | integer | Number of 2-star ratings |
| `company.rating_distribution.by_dimension.career_opportunities.3` | integer | Number of 3-star ratings |
| `company.rating_distribution.by_dimension.career_opportunities.4` | integer | Number of 4-star ratings |
| `company.rating_distribution.by_dimension.career_opportunities.5` | integer | Number of 5-star ratings |
| `company.rating_distribution.by_dimension.compensation_and_benefits` | object | Compensation and benefits ratings, by star level |
| `company.rating_distribution.by_dimension.compensation_and_benefits.1` | integer | Number of 1-star ratings |
| `company.rating_distribution.by_dimension.compensation_and_benefits.2` | integer | Number of 2-star ratings |
| `company.rating_distribution.by_dimension.compensation_and_benefits.3` | integer | Number of 3-star ratings |
| `company.rating_distribution.by_dimension.compensation_and_benefits.4` | integer | Number of 4-star ratings |
| `company.rating_distribution.by_dimension.compensation_and_benefits.5` | integer | Number of 5-star ratings |
| `company.rating_distribution.by_dimension.culture_and_values` | object | Culture and values ratings, by star level |
| `company.rating_distribution.by_dimension.culture_and_values.1` | integer | Number of 1-star ratings |
| `company.rating_distribution.by_dimension.culture_and_values.2` | integer | Number of 2-star ratings |
| `company.rating_distribution.by_dimension.culture_and_values.3` | integer | Number of 3-star ratings |
| `company.rating_distribution.by_dimension.culture_and_values.4` | integer | Number of 4-star ratings |
| `company.rating_distribution.by_dimension.culture_and_values.5` | integer | Number of 5-star ratings |
| `company.rating_distribution.by_dimension.diversity_and_inclusion` | object | Diversity and inclusion ratings, by star level |
| `company.rating_distribution.by_dimension.diversity_and_inclusion.1` | integer | Number of 1-star ratings |
| `company.rating_distribution.by_dimension.diversity_and_inclusion.2` | integer | Number of 2-star ratings |
| `company.rating_distribution.by_dimension.diversity_and_inclusion.3` | integer | Number of 3-star ratings |
| `company.rating_distribution.by_dimension.diversity_and_inclusion.4` | integer | Number of 4-star ratings |
| `company.rating_distribution.by_dimension.diversity_and_inclusion.5` | integer | Number of 5-star ratings |
| `company.rating_distribution.by_dimension.senior_management` | object | Senior management ratings, by star level |
| `company.rating_distribution.by_dimension.senior_management.1` | integer | Number of 1-star ratings |
| `company.rating_distribution.by_dimension.senior_management.2` | integer | Number of 2-star ratings |
| `company.rating_distribution.by_dimension.senior_management.3` | integer | Number of 3-star ratings |
| `company.rating_distribution.by_dimension.senior_management.4` | integer | Number of 4-star ratings |
| `company.rating_distribution.by_dimension.senior_management.5` | integer | Number of 5-star ratings |
| `company.rating_distribution.by_dimension.work_life_balance` | object | Work-life balance ratings, by star level |
| `company.rating_distribution.by_dimension.work_life_balance.1` | integer | Number of 1-star ratings |
| `company.rating_distribution.by_dimension.work_life_balance.2` | integer | Number of 2-star ratings |
| `company.rating_distribution.by_dimension.work_life_balance.3` | integer | Number of 3-star ratings |
| `company.rating_distribution.by_dimension.work_life_balance.4` | integer | Number of 4-star ratings |
| `company.rating_distribution.by_dimension.work_life_balance.5` | integer | Number of 5-star ratings |
| `company.industry_benchmark_ratings` | object | Average ratings across the company's industry |
| `company.industry_benchmark_ratings.business_outlook_rating` | number | Industry share of reviewers with a positive business outlook (0 to 1) |
| `company.industry_benchmark_ratings.career_opportunities_rating` | number | Industry average career opportunities rating (1 to 5) |
| `company.industry_benchmark_ratings.ceo_rating` | number | Industry share of reviewers who approve of their CEO (0 to 1) |
| `company.industry_benchmark_ratings.compensation_and_benefits_rating` | number | Industry average compensation and benefits rating (1 to 5) |
| `company.industry_benchmark_ratings.culture_and_values_rating` | number | Industry average culture and values rating (1 to 5) |
| `company.industry_benchmark_ratings.diversity_and_inclusion_rating` | number | Industry average diversity and inclusion rating (1 to 5) |
| `company.industry_benchmark_ratings.overall_rating` | number | Industry average overall rating (1 to 5) |
| `company.industry_benchmark_ratings.recommend_to_friend_rating` | number | Industry share of reviewers who would recommend their company to a friend (0 to 1) |
| `company.industry_benchmark_ratings.senior_management_rating` | number | Industry average senior management rating (1 to 5) |
| `company.industry_benchmark_ratings.work_life_balance_rating` | number | Industry average work-life balance rating (1 to 5) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/glassdoor/company?company_id=9079" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/glassdoor/company",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company_id": "9079"}
)
print(response.json())
```

## Example Response

```json
{
  "company": {
    "company_id": 9079,
    "name": "Google Inc.",
    "short_name": "Google",
    "website": "https://goo.gle/4ehVuXi",
    "headquarters": "Mountain View, CA",
    "size": "10000+ Employees",
    "industry": "Internet & Web Services",
    "sector": "Information Technology",
    "description": "Since our founding in 1998, Google has grown by leaps and bounds. Starting from two computer science students in a university dorm room, we now have over a hundred thousand employees and over one hundred offices around the world. These Googlers build products that help create opportunities for everyone, whether down the street or across the globe. So whether you want to be a part of developing innovative technology, campaigns, products or partnerships, your work here is a chance to accomplish th…",
    "logo_url": "https://media.glassdoor.com/sql/9079/google-squarelogo-1441130773284.png",
    "review_count": 55368,
    "salary_count": 197721,
    "rating": 4.3,
    "ratings": {
      "work_life_balance": 4.2,
      "compensation_benefits": 4.5,
      "career_opportunities": 4.2,
      "senior_management": 3.8,
      "culture_values": 4.2,
      "diversity_inclusion": 4.3,
      "ceo_approval": 0.83,
      "recommend_to_friend": 0.87,
      "business_outlook": 0.82
    },
    "ceo": {
      "name": "Sundar Pichai",
      "title": "CEO",
      "photo_url": "https://media.glassdoor.com/people/sql/9079/google-sundar-pichai.png"
    },
    "dynamic_profile_id": 9158,
    "mission": "Organize the world’s information and make it universally accessible and useful.",
    "revenue": "$$10+ billion (USD)",
    "company_type": "Company - Public",
    "stock_symbol": "GOOG",
    "year_founded": 1998,
    "rating_distribution": {
      "stars_1": 451,
      "stars_2": 501,
      "stars_3": 2059,
      "stars_4": 5756,
      "stars_5": 10473,
      "recommend_count": 7001,
      "not_recommend_count": 1224,
      "by_dimension": {
        "career_opportunities": {
          "1": 413,
          "2": 588,
          "3": 1671,
          "4": 2797,
          "5": 5220
        },
        "compensation_and_benefits": {
          "1": 201,
          "2": 189,
          "3": 871,
          "4": 2592,
          "5": 6607
        },
        "culture_and_values": {
          "1": 465,
          "2": 520,
          "3": 1408,
          "4": 2516,
          "5": 5431
        },
        "diversity_and_inclusion": {
          "1": 377,
          "2": 389,
          "3": 1117,
          "4": 2314,
          "5": 6017
        },
        "senior_management": {
          "1": 837,
          "2": 853,
          "3": 1877,
          "4": 2563,
          "5": 4066
        },
        "work_life_balance": {
          "1": 414,
          "2": 532,
          "3": 1487,
          "4": 2509,
          "5": 5299
        }
      }
    },
    "industry_benchmark_ratings": {
      "business_outlook_rating": 0.56,
      "career_opportunities_rating": 3.42,
      "ceo_rating": 0.72,
      "compensation_and_benefits_rating": 3.45,
      "culture_and_values_rating": 3.56,
      "diversity_and_inclusion_rating": 3.8,
      "overall_rating": 3.63,
      "recommend_to_friend_rating": 0.66,
      "senior_management_rating": 3.23,
      "work_life_balance_rating": 3.67
    }
  }
}
```
