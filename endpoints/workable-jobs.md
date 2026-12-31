# Workable Job Search

Search Workable jobs across companies by keyword. Returns each job's title, company, locations, department, employment type, workplace type, posting date, salary range, description and link. Filters by city, workplace type and posting age.

## Endpoint

```
GET /v1/workable/jobs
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
| `query` | Yes | Job title, skill or other keyword |
| `location` | No | City name (e.g. `London`) |
| `workplace_type` | No | Workplace type: remote, hybrid, onsite |
| `posted_ago` | No | Maximum age of the posting: 1d, 3d, 7d, 14d, 30d |
| `pages` | No | Number of pages to fetch, 1-25 (default: 1). Each page returns up to 20 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `jobs` | array | Array of matching jobs |
| `jobs[].listing_id` | string | Listing ID on jobs.workable.com |
| `jobs[].title` | string | Job title |
| `jobs[].url` | string | Job page URL on jobs.workable.com |
| `jobs[].company` | string | Company name |
| `jobs[].location` | string | Main location of the job |
| `jobs[].locations` | array | All locations of the job, with `TELECOMMUTE` on remote jobs |
| `jobs[].department` | string | Department the job is in |
| `jobs[].job_type` | string | Employment type (e.g. `full_time`, `part_time`, `contract`, `temporary`) |
| `jobs[].is_remote` | boolean | Whether the job is remote |
| `jobs[].workplace_type` | string | Workplace type: `remote`, `hybrid` or `onsite` |
| `jobs[].date` | string | Date and time posted (UTC) |
| `jobs[].description_html` | string | Job description, as HTML |
| `jobs[].description` | string | Job description, as plain text |
| `jobs[].company_slug` | string | Company name as used in Workable links |
| `jobs[].is_new` | boolean | Whether the job was posted in the last 15 days |
| `jobs[].salary_min` | number | Lower end of the salary range, in `salary_currency` |
| `jobs[].salary_max` | number | Upper end of the salary range, in `salary_currency` |
| `jobs[].salary_currency` | string | Currency code of the salary (e.g. `USD`) |
| `jobs[].salary_source` | string | Part of the posting the salary was read from (e.g. `description`) |
| `total` | integer | Number of jobs matching `query`, `location` and `workplace_type` |
| `query` | string | Search keyword |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/workable/jobs?query=python%20engineer" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/workable/jobs",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "python engineer"}
)
print(response.json())
```

## Example Response

```json
{
  "jobs": [
    {
      "listing_id": "2Cam6pGSJ2fijDGpHRXb8w",
      "title": "AI Engineer",
      "url": "https://jobs.workable.com/view/2Cam6pGSJ2fijDGpHRXb8w/remote-ai-engineer-in-poland-at-netguru",
      "company": "Netguru",
      "location": "Poland",
      "locations": [
        "TELECOMMUTE",
        "Poland"
      ],
      "department": "Netguru",
      "job_type": "full_time",
      "is_remote": true,
      "workplace_type": "remote",
      "date": "2026-12-30 08:10:23",
      "description_html": "<p>Netguru is a trusted partner in digital commerce. The company helps leading brands modernize B2B solutions, marketplaces, and retail ecosystems. Since 2008, it has empowered businesses with cutting-edge technology, AI-powered personalization, and world-class engineering and design teams. A certified B Corporation®, Netguru is trusted by major brands including VW, OLX, IKEA, Delivery Hero, Żabka, Wolt, Careem, and Vinted.</p><p></p><p>As an<strong> AI Engineer at Netguru</strong>, you will be:…",
      "description": "Netguru is a trusted partner in digital commerce. The company helps leading brands modernize B2B solutions, marketplaces, and retail ecosystems. Since 2008, it has empowered businesses with cutting-edge technology, AI-powered personalization, and world-class engineering and design teams. A certified B Corporation®, Netguru is trusted by major brands including VW, OLX, IKEA, Delivery Hero, Żabka, Wolt, Careem, and Vinted.\n\nAs an AI Engineer at Netguru, you will be:\nImplementing Azure OpenAI API f…",
      "company_slug": "netguru",
      "is_new": true,
      "salary_min": null,
      "salary_max": null,
      "salary_currency": null,
      "salary_source": null
    }
  ],
  "total": 1759,
  "query": "python engineer",
  "pages": 1,
  "count": 20
}
```
