# Glassdoor Company Jobs

Get the open jobs at a Glassdoor company by company ID. Returns each job's title, location, salary range, days since posting, Easy Apply flag and link, plus the total number of open jobs.

## Endpoint

```
GET /v1/glassdoor/company/jobs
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
| `company_id` | Yes | Numeric Glassdoor company ID (e.g. 9079), as returned by Company Search |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 100 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `jobs` | array | Array of open jobs |
| `jobs[].title` | string | Job title |
| `jobs[].company_id` | integer | Glassdoor company ID |
| `jobs[].company_name` | string | Company name |
| `jobs[].location` | string | Job location |
| `jobs[].salary_min` | integer | Lower end of the salary range |
| `jobs[].salary_max` | integer | Upper end of the salary range |
| `jobs[].salary_currency` | string | Currency of the salary range (e.g. `USD`) |
| `jobs[].salary_period` | string | Pay period of the salary range (e.g. `ANNUAL`, `HOURLY`) |
| `jobs[].posted_age_days` | integer | Days since the job was posted |
| `jobs[].is_easy_apply` | boolean | Whether the job has Easy Apply |
| `jobs[].company_rating` | number | Company's overall rating (1 to 5) |
| `jobs[].url` | string | Job listing URL |
| `jobs[].goc` | string | Occupation the job is classed under (e.g. `software engineer`) |
| `total` | integer | Total number of open jobs at the company |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/glassdoor/company/jobs?company_id=9079" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/glassdoor/company/jobs",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company_id": "9079"}
)
print(response.json())
```

## Example Response

```json
{
  "jobs": [
    {
      "title": "Property Manager",
      "company_id": 9079,
      "company_name": "Google Inc.",
      "location": "Montesano, WA",
      "salary_min": 25,
      "salary_max": 35,
      "salary_currency": "USD",
      "salary_period": "HOURLY",
      "posted_age_days": 4,
      "is_easy_apply": true,
      "company_rating": 4.3,
      "url": "https://www.glassdoor.com/partner/jobListing.htm?pos=153&ao=1136043&s=58&guid=000001a2a001c145a3d5e82d5e110bf7&src=GD_JOB_AD&t=SR&vt=w&ea=1&cs=1_2eec5545&cb=1797980799868&jobListingId=1010357439781&jrtk=5-yul1-0-1kag03gcdlvv3800-b62b4433a46a87a6--cYMVdVe2fh22BygkzFUrYCwZgRFg8tNLvxSBusrMDmWMIcUPuLr5j1n8DdsIFmFKdn4kbez37OtKktLds_2D1GiHy51-9C6jTrZWyKvi-Tl32LJjbJmU1pAUrvBhtLfQk9AC1EfpF-esPhdRuSL_zj6D7ryKzH8vYdRND-1KztvasC-0ThgRsClyTaKJgq52V2-LNaTLorZrE8MhpMAIiQ%3D%3D",
      "goc": "property manager"
    },
    {
      "title": "Administrative Business Partner III",
      "company_id": 9079,
      "company_name": "Google Inc.",
      "location": "Washington, DC",
      "salary_min": 96000,
      "salary_max": 137000,
      "salary_currency": "USD",
      "salary_period": "ANNUAL",
      "posted_age_days": 13,
      "is_easy_apply": false,
      "company_rating": 4.3,
      "url": "https://www.glassdoor.com/partner/jobListing.htm?pos=101&ao=1136043&s=58&guid=000001a2a001c145a3d5e82d5e110bf7&src=GD_JOB_AD&t=SR&vt=w&cs=1_764e6113&cb=1797980799853&jobListingId=1010349306433&jrtk=5-yul1-0-1kag03gcdlvv3800-bc0fa7c1a1bfab34--cYMVdVe2fh22BygkzFUrYCwZgRFg8tNLoDOAVPbNqpZE_E5FfC1ARPGBDlK9oZQTUFX6fJwRWG4wgRppw_KHFW-h2s4lyHxb7HgVLm3vnH00zczwlRJeNFtHr-x3AuYQ9UpC3GEN1im7Q601bsBS9s3b_NIVmDRreXkF-Yr-EERjO0pjddgPUccS7bk9TIPhUrWCcYd_sZqxqxdZvbEJMg%3D%3D",
      "goc": "hr business partner"
    }
  ],
  "total": 2418,
  "pages": 1,
  "count": 100
}
```
