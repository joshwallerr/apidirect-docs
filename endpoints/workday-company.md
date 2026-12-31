# Workday Company Details

Get a company's Workday career sites with the number of open jobs on each, the categories, locations, countries and job types with the most jobs, and the filters each site offers. Also returns the about text, legal entities, languages and social links.

## Endpoint

```
GET /v1/workday/company
```

**Price:** $0.0075 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.0075 |
| 10,001 to 50,000 | $0.0065 |
| 50,001 to 250,000 | $0.0055 |
| 250,001 to 1,000,000 | $0.0045 |
| Over 1,000,000 | $0.003 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `company` | Yes | Company name, domain, Workday tenant or Workday link (e.g. `Capital One`, `salesforce`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `company` | object | The company |
| `company.tenant` | string | Workday tenant, the company's ID on Workday (e.g. `nvidia`) |
| `company.data_center` | string | Workday data center the career site is on (e.g. `wd5`) |
| `company.host` | string | Hostname of the career site |
| `company.name` | string | Company name |
| `company.about` | string | About text on the career site |
| `company.legal_entities` | array | Legal entities hiring on the career site (e.g. `300 Salesforce Japan Co., Ltd.`) |
| `total_jobs` | integer | Number of open jobs across all of the company's career sites |
| `career_sites` | array | The company's career sites |
| `career_sites[].site_id` | string | Career site ID (e.g. `NVIDIAExternalCareerSite`) |
| `career_sites[].url` | string | Career site URL |
| `career_sites[].is_reachable` | boolean | Whether the career site could be opened |
| `career_sites[].job_count` | integer | Number of open jobs on the career site |
| `career_sites[].total_estimate` | integer | Number of open jobs on the career site, estimated from its filter counts |
| `career_sites[].top` | object | Filter values with the most jobs |
| `career_sites[].top.category` | array | Job categories with the most jobs |
| `career_sites[].top.category[].value_id` | string | Category ID |
| `career_sites[].top.category[].label` | string | Category name (e.g. `Software-Engineering`) |
| `career_sites[].top.category[].count` | integer | Number of jobs in the category |
| `career_sites[].top.location` | array | Locations with the most jobs |
| `career_sites[].top.location[].value_id` | string | Location ID |
| `career_sites[].top.location[].label` | string | Location name (e.g. `McLean, VA`) |
| `career_sites[].top.location[].count` | integer | Number of jobs at the location |
| `career_sites[].top.job_type` | array | Job types with the most jobs |
| `career_sites[].top.job_type[].value_id` | string | Job type ID |
| `career_sites[].top.job_type[].label` | string | Job type name (e.g. `Regular`) |
| `career_sites[].top.job_type[].count` | integer | Number of jobs of the type |
| `career_sites[].top.country` | array | Countries with the most jobs |
| `career_sites[].top.country[].value_id` | string | Workday country ID |
| `career_sites[].top.country[].label` | string | Country name |
| `career_sites[].top.country[].count` | integer | Number of jobs in the country |
| `career_sites[].filters` | array | Filters the career site offers |
| `career_sites[].filters[].param` | string | Workday's own name for the filter (e.g. `timeType`) |
| `career_sites[].filters[].label` | string | Filter name shown on the career site (e.g. `Full/Part-time`) |
| `career_sites[].filters[].value_count` | integer | Number of values the filter has |
| `profile` | object | Profile of the company's main career site |
| `profile.about_title` | string | Heading of the about text (e.g. `About Us`) |
| `profile.languages` | array | Languages the career site is available in |
| `profile.languages[].name` | string | Language name (e.g. `English`) |
| `profile.languages[].code` | string | Language code (e.g. `en_US`) |
| `profile.supported_locales` | array | Locale codes of the career site's languages (e.g. `en-US`) |
| `profile.default_country` | string | Default country of the career site |
| `profile.default_country_id` | string | Workday country ID of the default country |
| `profile.website` | string | Home page URL set on the career site |
| `profile.logo_path` | string | Path of the logo image on the career site's host |
| `profile.banner_path` | string | Path of the banner image on the career site's host |
| `profile.social_links` | array | Social media links on the career site |
| `profile.social_links[].name` | string | Name of the network (e.g. `LinkedIn`) |
| `profile.social_links[].url` | string | Link URL |
| `profile.has_job_alerts` | boolean | Whether the career site offers job alerts |
| `profile.has_candidate_accounts` | boolean | Whether candidates can create an account |
| `profile.has_recommended_jobs` | boolean | Whether the career site recommends jobs |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/workday/company?company=Capital%20One" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/workday/company",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company": "Capital One"}
)
print(response.json())
```

## Example Response

```json
{
  "company": {
    "tenant": "capitalone",
    "data_center": "wd12",
    "host": "capitalone.wd12.myworkdayjobs.com",
    "name": "Capital One",
    "about": "At Capital One, we’re building a leading information-based technology company. Still founder-led by Chairman and Chief Executive Officer Richard Fairbank, Capital One is on a mission to help our customers succeed by bringing ingenuity, simplicity, and humanity to banking. We measure our efforts by the success our customers enjoy and the advocacy they exhibit.",
    "legal_entities": []
  },
  "total_jobs": 1952,
  "career_sites": [
    {
      "site_id": "Capital_One",
      "url": "https://capitalone.wd12.myworkdayjobs.com/Capital_One",
      "is_reachable": true,
      "job_count": 1952,
      "total_estimate": 1952,
      "top": {
        "category": [
          {
            "value_id": "23c40d87cd84100035bd7d9296540000",
            "label": "Software-Engineering",
            "count": 462
          },
          {
            "value_id": "a12c70bf789e105802e9f44b764529b7",
            "label": "Product",
            "count": 293
          }
        ],
        "location": [
          {
            "value_id": "3b0d3024e0af103d6c20cfc6ce1110d2",
            "label": "McLean, VA",
            "count": 1371
          },
          {
            "value_id": "5303cb0ddb47102d5f9e830551de0057",
            "label": "Richmond, VA",
            "count": 780
          }
        ],
        "job_type": [
          {
            "value_id": "a12c70bf789e10572aab8e8909a619ae",
            "label": "Regular",
            "count": 1935
          },
          {
            "value_id": "a12c70bf789e10572aab83c4780919ad",
            "label": "Intern",
            "count": 13
          }
        ],
        "country": []
      },
      "filters": [
        {
          "param": "timeType",
          "label": "Full/Part-time",
          "value_count": 2
        },
        {
          "param": "workerSubType",
          "label": "Job Type",
          "value_count": 4
        }
      ]
    }
  ],
  "profile": {
    "about_title": "About Us",
    "languages": [
      {
        "name": "English",
        "code": "en_US"
      },
      {
        "name": "Français (Canada)",
        "code": "fr_CA"
      }
    ],
    "supported_locales": [
      "en-US",
      "fr-CA"
    ],
    "default_country": "United States of America",
    "default_country_id": "bc33aa3152ec42d4995f4791a106ed09",
    "website": "https://www.capitalonecareers.com/",
    "logo_path": "/Capital_One/assets/logo",
    "banner_path": "/Capital_One/assets/banner",
    "social_links": [
      {
        "name": "Glassdoor",
        "url": "http://www.glassdoor.com/Overview/Working-at-Capital-One-EI_IE3736.11,22.htm"
      },
      {
        "name": "Twitter",
        "url": "https://twitter.com/capitalonejobs"
      }
    ],
    "has_job_alerts": false,
    "has_candidate_accounts": true,
    "has_recommended_jobs": true
  },
  "count": 1
}
```
