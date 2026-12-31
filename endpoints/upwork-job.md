# Upwork Job Details

Get an Upwork job by URL or job ID. Returns the description, budget or hourly rate, category, skills, requirements, applicants, interviews and hires, plus the client's location, spending, contracts and rating, and similar jobs.

## Endpoint

```
GET /v1/upwork/job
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
| `url` | Yes | Upwork job URL or job ID (e.g. `2136393088683314044`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `job` | object | The job |
| `job.job_id` | string | Upwork job ID |
| `job.cipher_id` | string | Job ID as written in Upwork job URLs (e.g. `~022129660756330049664`) |
| `job.url` | string | Job URL |
| `job.title` | string | Job title |
| `job.description` | string | Job description |
| `job.job_type` | string | Contract type: `hourly` or `fixed` |
| `job.budget` | number | Budget of a fixed-price job |
| `job.currency` | string | Currency code of the budget and hourly rates (e.g. `USD`) |
| `job.is_budget_hidden` | boolean | Whether the client has hidden the budget |
| `job.experience_level` | string | Experience level the client asks for: `entry`, `intermediate` or `expert` |
| `job.duration` | string | Project length: `Less than 1 month`, `1 to 3 months`, `3 to 6 months` or `More than 6 months` |
| `job.duration_weeks` | integer | Project length in weeks |
| `job.workload` | string | Weekly workload (e.g. `more than 30 hrs/week`) |
| `job.subcategory` | string | Upwork subcategory the job is posted in (e.g. `AI & Machine Learning`) |
| `job.category` | string | Top-level Upwork category the job is posted in (e.g. `Data Science & Analytics`) |
| `job.occupation` | string | Occupation the job is posted under (e.g. `Machine Learning`) |
| `job.skills` | array | Names of the skills the job asks for |
| `job.skill_details` | array | Array of the skills the job asks for, with their IDs |
| `job.skill_details[].name` | string | Skill name |
| `job.skill_details[].group` | string | Group the skill belongs to (e.g. `Machine Learning Languages`) |
| `job.skill_details[].relevance` | string | How much the skill matters for the job (e.g. `MANDATORY`) |
| `job.skill_details[].skill_id` | string | Upwork skill ID |
| `job.date` | string | Date and time posted (UTC) |
| `job.date_timestamp` | integer | Time posted, as a Unix timestamp in seconds |
| `job.published_at` | string | Date and time the job was published on Upwork (UTC) |
| `job.published_at_timestamp` | integer | Time the job was published on Upwork, as a Unix timestamp in seconds |
| `job.is_renewed` | boolean | Whether the job post has been renewed |
| `job.positions_to_hire` | integer | Number of freelancers the client plans to hire |
| `job.is_contract_to_hire` | boolean | Whether the job is a contract-to-hire role |
| `job.is_premium` | boolean | Whether the job is marked as premium |
| `job.applicants` | integer | Number of freelancers who have applied |
| `job.hired_count` | integer | Number of freelancers hired for the job |
| `job.interviewing_count` | integer | Number of freelancers the client is interviewing |
| `job.invites_sent` | integer | Number of invitations the client has sent to freelancers |
| `job.unanswered_invites` | integer | Number of sent invitations awaiting a reply |
| `job.last_client_activity_at` | string | Date and time the client was last active on the job (UTC) |
| `job.last_client_activity_at_timestamp` | integer | Time the client was last active on the job, as a Unix timestamp in seconds |
| `job.requirements` | object | What the client asks of applicants |
| `job.requirements.min_job_success_score` | integer | Lowest Job Success Score the client asks for, as a percentage from 0 to 100 |
| `job.requirements.min_hours_worked` | integer | Lowest number of hours worked on Upwork the client asks for |
| `job.requirements.is_rising_talent_only` | boolean | Whether the client asks for Rising Talent freelancers only |
| `job.requirements.is_portfolio_required` | boolean | Whether the client asks for a portfolio |
| `job.requirements.is_local_market` | boolean | Whether the job is marked as a local market job |
| `job.requirements.countries` | array | Countries the freelancer needs to be located in |
| `job.client_payment_verified` | boolean | Whether the client's payment method is verified |
| `job.client_country` | string | Client's country |
| `job.client_city` | string | Client's city |
| `job.client_timezone` | string | Client's timezone (e.g. `Etc/UTC (UTCZ)`) |
| `job.client_total_spent` | number | Total amount the client has spent on Upwork |
| `job.client_total_hires` | integer | Number of hires the client has made on Upwork |
| `job.client_active_contracts` | integer | Number of the client's contracts that are active |
| `job.client_total_contracts` | integer | Total number of contracts the client has had |
| `job.client_hours_billed` | number | Number of hours billed to the client |
| `job.client_review_count` | integer | Number of reviews the client has received |
| `job.client_rating` | number | Client's average rating out of 5 |
| `job.client_member_since` | string | Date and time the client joined Upwork (UTC) |
| `job.client_industry` | string | Client's industry (e.g. `Legal`) |
| `job.client_company_size` | integer | Size of the client's company |
| `job.client_is_enterprise` | boolean | Whether the client is an Upwork Enterprise client |
| `job.is_top_client` | boolean | Whether the client is marked as a top client |
| `job.similar_jobs` | array | Array of similar jobs |
| `job.similar_jobs[].cipher_id` | string | Job ID as written in Upwork job URLs (e.g. `~022129660756330049664`) |
| `job.similar_jobs[].url` | string | Job URL |
| `job.similar_jobs[].title` | string | Job title |
| `job.similar_jobs[].job_type` | string | Contract type: `hourly` or `fixed` |
| `job.similar_jobs[].date` | string | Date and time posted (UTC) |
| `job.hourly_rate_min` | number | Low end of the hourly rate range, for hourly jobs |
| `job.hourly_rate_max` | number | High end of the hourly rate range, for hourly jobs |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/upwork/job?url=2136393088683314044" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/upwork/job",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "2136393088683314044"}
)
print(response.json())
```

## Example Response

```json
{
  "job": {
    "job_id": "2136393088683314044",
    "cipher_id": "~022136393088683314044",
    "url": "https://www.upwork.com/jobs/~022136393088683314044",
    "title": "Build a Python + Streamlit Clinical Manuscript Finder & AI Summarizer (PubMed API + LLM)",
    "description": "I am looking for a Python developer with experience in LLM APIs and Streamlit to build a clean, lightweight MVP web app that searches PubMed for specific biomedical manuscripts and generates structured clinical/statistical summaries.\nScope of Work:\n1. PubMed Integration (Finder):\n • Use Python (Biopython or PubMed E-utilities REST API) to query and fetch recent papers based on pre-set and user-editable search terms (e.g., noninvasive prenatal testing, single-gene cfDNA, fetal RhD).\n • Filter res…",
    "job_type": "fixed",
    "budget": 100,
    "currency": "USD",
    "is_budget_hidden": false,
    "experience_level": "intermediate",
    "duration": "Less than 1 month",
    "duration_weeks": 3,
    "workload": null,
    "subcategory": "AI & Machine Learning",
    "category": "Data Science & Analytics",
    "occupation": "Machine Learning",
    "skills": [
      "R",
      "Python",
      "Artificial Intelligence",
      "AI Agent Development",
      "Natural Language Processing",
      "Data Science"
    ],
    "skill_details": [
      {
        "name": "R",
        "group": "Machine Learning Languages",
        "relevance": "MANDATORY",
        "skill_id": "1031626773103099904"
      },
      {
        "name": "Python",
        "group": null,
        "relevance": "MANDATORY",
        "skill_id": "996364628025274386"
      }
    ],
    "date": "2026-12-25 09:26:19",
    "date_timestamp": 1798190779,
    "published_at": "2026-12-25 09:26:23",
    "published_at_timestamp": 1798190783,
    "is_renewed": false,
    "positions_to_hire": 1,
    "is_contract_to_hire": true,
    "is_premium": false,
    "applicants": 101,
    "hired_count": 1,
    "interviewing_count": 0,
    "invites_sent": 0,
    "unanswered_invites": 0,
    "last_client_activity_at": "2026-12-26 13:54:50",
    "last_client_activity_at_timestamp": 1798293290,
    "requirements": {
      "min_job_success_score": 0,
      "min_hours_worked": 0,
      "is_rising_talent_only": false,
      "is_portfolio_required": false,
      "is_local_market": false,
      "countries": null
    },
    "client_payment_verified": true,
    "client_country": "Serbia",
    "client_city": "Belgrade",
    "client_timezone": "Etc/UTC (UTCZ)",
    "client_total_spent": 343.14,
    "client_total_hires": 10,
    "client_active_contracts": 2,
    "client_total_contracts": 11,
    "client_hours_billed": 1,
    "client_review_count": 8,
    "client_rating": 5,
    "client_member_since": "2023-09-16 00:00:00",
    "client_industry": null,
    "client_company_size": null,
    "client_is_enterprise": false,
    "is_top_client": false,
    "similar_jobs": [
      {
        "cipher_id": "~022127450057565617528",
        "url": "https://www.upwork.com/jobs/~022127450057565617528",
        "title": "AI/ML Researcher Required for Poster Presentation at Florence, Italy",
        "job_type": "fixed",
        "date": "2026-11-30 17:09:54"
      },
      {
        "cipher_id": "~022131085740501369049",
        "url": "https://www.upwork.com/jobs/~022131085740501369049",
        "title": "AI Training and Data Annotation Partner",
        "job_type": "fixed",
        "date": "2026-12-10 17:56:49"
      }
    ],
    "hourly_rate_min": null,
    "hourly_rate_max": null
  }
}
```
