# Glassdoor Company Reviews

Get employee reviews of a Glassdoor company by company ID. Returns each review's title, pros, cons, advice, overall and category ratings, job title and location, plus the company's average ratings and star breakdown.

## Endpoint

```
GET /v1/glassdoor/company/reviews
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
| `get_sentiment` | No | Set to true to add AI emotion analysis (+$0.001/request) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `reviews` | array | Array of reviews |
| `reviews[].review_id` | integer | Review ID |
| `reviews[].review_date` | string | Date posted (`YYYY-MM-DD`) |
| `reviews[].title` | string | Review headline |
| `reviews[].pros` | string | What the reviewer likes about the company |
| `reviews[].cons` | string | What the reviewer dislikes about the company |
| `reviews[].advice` | string | Reviewer's advice to management |
| `reviews[].rating` | integer | Overall rating given (1 to 5) |
| `reviews[].work_life_balance` | integer | Work-life balance rating given (1 to 5) |
| `reviews[].compensation_benefits` | integer | Compensation and benefits rating given (1 to 5) |
| `reviews[].career_opportunities` | integer | Career opportunities rating given (1 to 5) |
| `reviews[].senior_management` | integer | Senior management rating given (1 to 5) |
| `reviews[].culture_values` | integer | Culture and values rating given (1 to 5) |
| `reviews[].diversity_inclusion` | integer | Diversity and inclusion rating given (1 to 5) |
| `reviews[].ceo_approval` | string | Reviewer's view of the CEO: `APPROVE`, `DISAPPROVE` or `NO_OPINION` |
| `reviews[].recommend_to_friend` | string | Whether the reviewer would recommend the company to a friend: `POSITIVE` or `NEGATIVE` |
| `reviews[].business_outlook` | string | Reviewer's business outlook: `POSITIVE`, `NEUTRAL` or `NEGATIVE` |
| `reviews[].job_title` | string | Reviewer's job title |
| `reviews[].location` | string | Location of the reviewer's job |
| `reviews[].employment_status` | string | Reviewer's employment type (e.g. `REGULAR`) |
| `reviews[].is_current_job` | boolean | Whether the reviewer was a current employee when posting |
| `reviews[].length_of_employment` | integer | Years the reviewer had worked at the company when posting |
| `reviews[].sentiment` | object | Emotion analysis: `emotions`, `dominant_emotion`, `emotional_intensity`, `polarity` (when `get_sentiment=true`) |
| `aggregate_ratings` | object | The company's average ratings |
| `aggregate_ratings.business_outlook_rating` | number | Share of reviewers with a positive business outlook (0 to 1) |
| `aggregate_ratings.career_opportunities_rating` | number | Career opportunities rating (1 to 5) |
| `aggregate_ratings.ceo_rating` | number | Share of reviewers who approve of the CEO (0 to 1) |
| `aggregate_ratings.compensation_and_benefits_rating` | number | Compensation and benefits rating (1 to 5) |
| `aggregate_ratings.culture_and_values_rating` | number | Culture and values rating (1 to 5) |
| `aggregate_ratings.diversity_and_inclusion_rating` | number | Diversity and inclusion rating (1 to 5) |
| `aggregate_ratings.overall_rating` | number | Overall rating (1 to 5) |
| `aggregate_ratings.rated_ceo` | object | The company's CEO |
| `aggregate_ratings.rated_ceo.name` | string | CEO's name |
| `aggregate_ratings.rated_ceo.regular_photo` | string | CEO's photo URL |
| `aggregate_ratings.rated_ceo.title` | string | CEO's job title |
| `aggregate_ratings.recommend_to_friend_rating` | number | Share of reviewers who would recommend the company to a friend (0 to 1) |
| `aggregate_ratings.review_count` | integer | Total number of reviews |
| `aggregate_ratings.senior_management_rating` | number | Senior management rating (1 to 5) |
| `aggregate_ratings.work_life_balance_rating` | number | Work-life balance rating (1 to 5) |
| `rating_distribution` | object | Breakdown of the company's ratings |
| `rating_distribution.stars_1` | integer | Number of 1-star ratings |
| `rating_distribution.stars_2` | integer | Number of 2-star ratings |
| `rating_distribution.stars_3` | integer | Number of 3-star ratings |
| `rating_distribution.stars_4` | integer | Number of 4-star ratings |
| `rating_distribution.stars_5` | integer | Number of 5-star ratings |
| `rating_distribution.recommend_count` | integer | Number of reviewers who would recommend the company to a friend |
| `rating_distribution.not_recommend_count` | integer | Number of reviewers who would not recommend the company to a friend |
| `rating_distribution.by_dimension` | object | Number of ratings at each star level, by category |
| `rating_distribution.by_dimension.career_opportunities` | object | Career opportunities ratings, by star level |
| `rating_distribution.by_dimension.career_opportunities.1` | integer | Number of 1-star ratings |
| `rating_distribution.by_dimension.career_opportunities.2` | integer | Number of 2-star ratings |
| `rating_distribution.by_dimension.career_opportunities.3` | integer | Number of 3-star ratings |
| `rating_distribution.by_dimension.career_opportunities.4` | integer | Number of 4-star ratings |
| `rating_distribution.by_dimension.career_opportunities.5` | integer | Number of 5-star ratings |
| `rating_distribution.by_dimension.compensation_and_benefits` | object | Compensation and benefits ratings, by star level |
| `rating_distribution.by_dimension.compensation_and_benefits.1` | integer | Number of 1-star ratings |
| `rating_distribution.by_dimension.compensation_and_benefits.2` | integer | Number of 2-star ratings |
| `rating_distribution.by_dimension.compensation_and_benefits.3` | integer | Number of 3-star ratings |
| `rating_distribution.by_dimension.compensation_and_benefits.4` | integer | Number of 4-star ratings |
| `rating_distribution.by_dimension.compensation_and_benefits.5` | integer | Number of 5-star ratings |
| `rating_distribution.by_dimension.culture_and_values` | object | Culture and values ratings, by star level |
| `rating_distribution.by_dimension.culture_and_values.1` | integer | Number of 1-star ratings |
| `rating_distribution.by_dimension.culture_and_values.2` | integer | Number of 2-star ratings |
| `rating_distribution.by_dimension.culture_and_values.3` | integer | Number of 3-star ratings |
| `rating_distribution.by_dimension.culture_and_values.4` | integer | Number of 4-star ratings |
| `rating_distribution.by_dimension.culture_and_values.5` | integer | Number of 5-star ratings |
| `rating_distribution.by_dimension.diversity_and_inclusion` | object | Diversity and inclusion ratings, by star level |
| `rating_distribution.by_dimension.diversity_and_inclusion.1` | integer | Number of 1-star ratings |
| `rating_distribution.by_dimension.diversity_and_inclusion.2` | integer | Number of 2-star ratings |
| `rating_distribution.by_dimension.diversity_and_inclusion.3` | integer | Number of 3-star ratings |
| `rating_distribution.by_dimension.diversity_and_inclusion.4` | integer | Number of 4-star ratings |
| `rating_distribution.by_dimension.diversity_and_inclusion.5` | integer | Number of 5-star ratings |
| `rating_distribution.by_dimension.senior_management` | object | Senior management ratings, by star level |
| `rating_distribution.by_dimension.senior_management.1` | integer | Number of 1-star ratings |
| `rating_distribution.by_dimension.senior_management.2` | integer | Number of 2-star ratings |
| `rating_distribution.by_dimension.senior_management.3` | integer | Number of 3-star ratings |
| `rating_distribution.by_dimension.senior_management.4` | integer | Number of 4-star ratings |
| `rating_distribution.by_dimension.senior_management.5` | integer | Number of 5-star ratings |
| `rating_distribution.by_dimension.work_life_balance` | object | Work-life balance ratings, by star level |
| `rating_distribution.by_dimension.work_life_balance.1` | integer | Number of 1-star ratings |
| `rating_distribution.by_dimension.work_life_balance.2` | integer | Number of 2-star ratings |
| `rating_distribution.by_dimension.work_life_balance.3` | integer | Number of 3-star ratings |
| `rating_distribution.by_dimension.work_life_balance.4` | integer | Number of 4-star ratings |
| `rating_distribution.by_dimension.work_life_balance.5` | integer | Number of 5-star ratings |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/glassdoor/company/reviews?company_id=9079" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/glassdoor/company/reviews",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company_id": "9079"}
)
print(response.json())
```

## Example Response

```json
{
  "reviews": [
    {
      "review_id": 106679998,
      "review_date": "2026-12-20",
      "title": "Salary but very demanding work environment",
      "pros": "Salary is great and fulfilling work",
      "cons": "Demanding and work life balance is harder",
      "advice": "Keep guiding employees",
      "rating": 5,
      "work_life_balance": 5,
      "compensation_benefits": 5,
      "career_opportunities": 5,
      "senior_management": 5,
      "culture_values": 5,
      "diversity_inclusion": 5,
      "ceo_approval": "APPROVE",
      "recommend_to_friend": "POSITIVE",
      "business_outlook": "POSITIVE",
      "job_title": "Project Manager",
      "location": "San Francisco, CA",
      "employment_status": "REGULAR",
      "is_current_job": true,
      "length_of_employment": 2
    },
    {
      "review_id": 106465633,
      "review_date": "2026-11-28",
      "title": "Free snacks can't overshadow constant layoffs",
      "pros": "Free snacks during the workday.",
      "cons": "Layoffs are a constant factor and it's disheartening.",
      "advice": "Stop hiring if you can't support the teams you have.",
      "rating": 1,
      "work_life_balance": 1,
      "compensation_benefits": 1,
      "career_opportunities": 1,
      "senior_management": 1,
      "culture_values": 1,
      "diversity_inclusion": 1,
      "ceo_approval": "DISAPPROVE",
      "recommend_to_friend": "NEGATIVE",
      "business_outlook": "NEGATIVE",
      "job_title": "Marketing Manager",
      "location": "San Francisco, CA",
      "employment_status": "REGULAR",
      "is_current_job": true,
      "length_of_employment": 2
    }
  ],
  "aggregate_ratings": {
    "business_outlook_rating": 0.82,
    "career_opportunities_rating": 4.2,
    "ceo_rating": 0.83,
    "compensation_and_benefits_rating": 4.5,
    "culture_and_values_rating": 4.2,
    "diversity_and_inclusion_rating": 4.3,
    "overall_rating": 4.3,
    "rated_ceo": {
      "name": "Sundar Pichai",
      "regular_photo": "https://media.glassdoor.com/people/sql/9079/google-sundar-pichai.png",
      "title": "CEO"
    },
    "recommend_to_friend_rating": 0.87,
    "review_count": 55368,
    "senior_management_rating": 3.8,
    "work_life_balance_rating": 4.2
  },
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
  "count": 12
}
```
