# Glassdoor Company Interviews

Get interview reports for a Glassdoor company by company ID. Returns each interview's job title, location, date, difficulty, experience, outcome, process description and the questions asked, plus counts by experience and by how candidates got the interview.

## Endpoint

```
GET /v1/glassdoor/company/interviews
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
| `pages` | No | Number of pages to fetch, 1-10 (default: 1). Each page returns up to 5 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `interviews` | array | Array of interview reports |
| `interviews[].interview_id` | integer | Interview report ID |
| `interviews[].date` | string | Date of the report (YYYY-MM-DD) |
| `interviews[].job_title` | string | Job title interviewed for |
| `interviews[].location` | string | Interview location |
| `interviews[].difficulty` | string | Difficulty: `VERY_EASY`, `EASY`, `AVERAGE`, `DIFFICULT` or `VERY_DIFFICULT` |
| `interviews[].experience` | string | Experience: `POSITIVE`, `NEUTRAL` or `NEGATIVE` |
| `interviews[].outcome` | string | Outcome (e.g. `ACCEPT_OFFER`, `NO_OFFER`) |
| `interviews[].source` | string | How the candidate got the interview (e.g. `APPLIED_ONLINE`, `RECRUITER`, `EMPLOYEE_REFERRAL`) |
| `interviews[].process_description` | string | The candidate's description of the interview process |
| `interviews[].questions` | array | Array of questions the candidate was asked |
| `summary` | object | Totals across the company's interview reports |
| `summary.difficulty_submission_count` | integer | Number of reports that rate difficulty |
| `summary.experience_counts` | array | Number of reports for each experience |
| `summary.experience_counts[].count` | integer | Number of reports |
| `summary.experience_counts[].type` | string | Experience: `POSITIVE`, `NEUTRAL` or `NEGATIVE` |
| `summary.channel_counts` | array | Number of reports for each way of getting the interview |
| `summary.channel_counts[].count` | integer | Number of reports |
| `summary.channel_counts[].type` | string | How the candidate got the interview (e.g. `APPLIED_ONLINE`, `RECRUITER`) |
| `total_pages` | integer | Total number of pages |
| `total` | integer | Total number of interview reports |
| `total_interview_count` | integer | Total number of interview reports for the company |
| `interview_question_count` | integer | Total number of interview questions reported for the company |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/glassdoor/company/interviews?company_id=9079" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/glassdoor/company/interviews",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"company_id": "9079"}
)
print(response.json())
```

## Example Response

```json
{
  "interviews": [
    {
      "interview_id": 106264056,
      "date": "2026-11-09",
      "job_title": "Software Engineer",
      "location": "San Jose, CA",
      "difficulty": "AVERAGE",
      "experience": "POSITIVE",
      "outcome": "NO_OFFER",
      "source": "EMPLOYEE_REFERRAL",
      "process_description": "Two virtual coding interviews, 45 minutes each. The first interviewer skipped the introduction, went straight into the question, and was very relaxed and friendly, so it felt more like a conversation. The second interviewer was more formal and professional. He asked for my introduction, then went deep on my background and projects, including what inspired each one and what real-world use cases it has. After that he moved on to the coding question. He gave little feedback when I asked clarifying questions, so I had to rely on my own assumptions. He seemed to follow a structured rubric closely.",
      "questions": [
        "Given a parsed chat log where each message has a username and a word count, return the top N users with the highest total word count, in descending order.",
        "Given a graph as an adjacency list that represents a single ring, return all the nodes in the order they appear on the ring, starting from any node and going in either direction."
      ]
    }
  ],
  "summary": {
    "difficulty_submission_count": 26225,
    "experience_counts": [
      {
        "count": 16825,
        "type": "POSITIVE"
      },
      {
        "count": 3285,
        "type": "NEGATIVE"
      }
    ],
    "channel_counts": [
      {
        "count": 3473,
        "type": "RECRUITER"
      },
      {
        "count": 409,
        "type": "OTHER"
      }
    ]
  },
  "total_pages": 5403,
  "total": 27011,
  "total_interview_count": 27007,
  "interview_question_count": 26900,
  "pages": 1,
  "count": 5
}
```
