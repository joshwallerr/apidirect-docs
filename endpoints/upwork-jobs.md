# Upwork Job Search

Search Upwork jobs by keyword. Returns each job's title, description, budget or hourly rate, experience level, project length, workload, skills and posting date. Filters by category, contract type, experience level, project length, workload, skill, posting age, and the client's location, timezone and past hires.

## Endpoint

```
GET /v1/upwork/jobs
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
| `query` | No | Search keyword |
| `category` | No | Category name or ID from `/v1/upwork/filters` (e.g. `531770282584862721`) |
| `subcategory` | No | Subcategory name or ID from `/v1/upwork/filters` (e.g. `531770282601639943`) |
| `job_type` | No | Contract type, comma-separated: hourly, fixed |
| `experience_level` | No | Experience level the client asks for, comma-separated: entry, intermediate, expert |
| `duration` | No | Project length of hourly jobs: `week` (under 1 month), `month` (1 to 3 months), `semester` (3 to 6 months) or `ongoing` (over 6 months) |
| `workload` | No | Weekly workload of hourly jobs: `part_time` (less than 30 hours) or `full_time` (more than 30 hours) |
| `client_location` | No | Client's country, region or subregion, as named in `/v1/upwork/filters` (e.g. `Germany`) |
| `client_hires` | No | Number of freelancers the client has hired: 0, 1-9, 10_or_more |
| `client_timezone` | No | Client's timezone, as an IANA name from `/v1/upwork/filters` (e.g. `America/Los_Angeles`) |
| `skill_id` | No | Upwork skill IDs from `skill_details[].skill_id`, comma-separated (e.g. `996364628025274386`) |
| `posted_ago` | No | How recently the job was posted: 1h, 24h, 3d, 7d, 14d, 30d |
| `sort_by` | No | Sort order: relevance (default), newest |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 50 results. `sort_by=relevance` returns 1 page |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `jobs` | array | Array of matching jobs |
| `jobs[].job_id` | string | Upwork job ID |
| `jobs[].cipher_id` | string | Job ID as written in Upwork job URLs (e.g. `~022129660756330049664`) |
| `jobs[].url` | string | Job URL |
| `jobs[].title` | string | Job title |
| `jobs[].description` | string | Job description |
| `jobs[].job_type` | string | Contract type: `hourly` or `fixed` |
| `jobs[].hourly_rate_min` | number | Low end of the hourly rate range, for hourly jobs |
| `jobs[].hourly_rate_max` | number | High end of the hourly rate range, for hourly jobs |
| `jobs[].currency` | string | Currency code of the budget and hourly rates (e.g. `USD`) |
| `jobs[].experience_level` | string | Experience level the client asks for: `entry`, `intermediate` or `expert` |
| `jobs[].duration` | string | Project length: `Less than 1 month`, `1 to 3 months`, `3 to 6 months` or `More than 6 months` |
| `jobs[].workload` | string | Weekly workload (e.g. `part_time`, `full_time`) |
| `jobs[].skills` | array | Names of the skills the job asks for |
| `jobs[].skill_details` | array | Array of the skills the job asks for, with their IDs |
| `jobs[].skill_details[].name` | string | Skill name |
| `jobs[].skill_details[].skill_id` | string | Upwork skill ID |
| `jobs[].skill_details[].is_query_match` | boolean | Whether the skill matches the search keyword |
| `jobs[].date` | string | Date and time posted (UTC) |
| `jobs[].date_timestamp` | integer | Time posted, as a Unix timestamp in seconds |
| `jobs[].published_at` | string | Date and time the job was published on Upwork (UTC) |
| `jobs[].published_at_timestamp` | integer | Time the job was published on Upwork, as a Unix timestamp in seconds |
| `jobs[].renewed_at` | string | Date and time the job post was renewed (UTC) |
| `jobs[].budget` | number | Budget of a fixed-price job |
| `total` | integer | Total number of matching jobs |
| `query` | string | Search keyword |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/upwork/jobs?query=python" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/upwork/jobs",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "python"}
)
print(response.json())
```

## Example Response

```json
{
  "jobs": [
    {
      "job_id": "2129660756330049664",
      "cipher_id": "~022129660756330049664",
      "url": "https://www.upwork.com/jobs/~022129660756330049664",
      "title": "Python refactoring code",
      "description": "Hi Mrityunjay, I’m Zanele, co-founder of Educase Tools. I’m looking for eight weeks of hands-on mentoring on our Python, Django and Celery backend. Could we review the architecture and security, prioritise improvements and refactor the code together? What would you charge for one live hour a week, including prep and code review?",
      "job_type": "hourly",
      "hourly_rate_min": 12,
      "hourly_rate_max": 24,
      "currency": "USD",
      "experience_level": "intermediate",
      "duration": "Less than 1 month",
      "workload": "part_time",
      "skills": [
        "Python",
        "Native App Development",
        "Kotlin",
        "Mobile App Development",
        "Flutter",
        "Android App Development",
        "React Native",
        "Swift",
        "iOS Development",
        "Django",
        "Artificial Intelligence",
        "ChatGPT"
      ],
      "skill_details": [
        {
          "name": "Python",
          "skill_id": "996364628025274386",
          "is_query_match": true
        },
        {
          "name": "Native App Development",
          "skill_id": "1052162209007587328",
          "is_query_match": false
        }
      ],
      "date": "2026-12-06 19:34:26",
      "date_timestamp": 1796585666,
      "published_at": "2026-12-06 19:34:47",
      "published_at_timestamp": 1796585687,
      "renewed_at": null,
      "budget": null
    }
  ],
  "total": 814,
  "query": "python",
  "sort_by": "relevance",
  "pages": 1,
  "count": 50
}
```
