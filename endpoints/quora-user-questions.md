# Quora User Questions

Get the questions a Quora user has asked. Returns each question's title, link, answer count, follower count, comment count and date asked.

## Endpoint

```
GET /v1/quora/user/questions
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
| `username` | Yes | Profile name from the profile link (e.g. Adam-DAngelo), the profile link or the numeric user ID |
| `pages` | No | Number of pages to fetch, 1-2 (default: 1). Each page returns up to 20 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `user` | object | The person |
| `user.user_id` | integer | User ID |
| `user.name` | string | Display name |
| `user.url` | string | Profile URL |
| `questions` | array | Array of questions the person asked |
| `questions[].question_id` | integer | Question ID |
| `questions[].title` | string | Question title |
| `questions[].url` | string | Question URL |
| `questions[].slug` | string | Question slug, the part of its URL after quora.com/ |
| `questions[].answer_count` | integer | Number of answers |
| `questions[].followers` | integer | Number of followers |
| `questions[].comments` | integer | Number of comments |
| `questions[].date` | string | Date and time asked (UTC) |
| `questions[].last_followed_at` | string | Date and time someone last followed the question (UTC) |
| `questions[].is_locked` | boolean | Whether it is locked |
| `has_next_page` | boolean | Whether more results are available |
| `username` | string | Username the request was for |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/user/questions?username=Adam-DAngelo" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/user/questions",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "Adam-DAngelo"}
)
print(response.json())
```

## Example Response

```json
{
  "user": {
    "user_id": 335,
    "name": "Adam D'Angelo",
    "url": "https://www.quora.com/profile/Adam-DAngelo"
  },
  "questions": [
    {
      "question_id": 109732063,
      "title": "What are the strongest noise cancelling headphones?",
      "url": "https://www.quora.com/What-are-the-strongest-noise-cancelling-headphones",
      "slug": "What-are-the-strongest-noise-cancelling-headphones",
      "answer_count": 3,
      "followers": 3,
      "comments": 2,
      "date": "2022-01-27 19:35:05",
      "last_followed_at": "2026-11-26 06:56:50",
      "is_locked": false
    },
    {
      "question_id": 39696035,
      "title": "Who are the best machine learning professors to have as an advisor as of 2018?",
      "url": "https://www.quora.com/Who-are-the-best-machine-learning-professors-to-have-as-an-advisor-as-of-2018",
      "slug": "Who-are-the-best-machine-learning-professors-to-have-as-an-advisor-as-of-2018",
      "answer_count": 2,
      "followers": 133,
      "comments": 1,
      "date": "2018-12-29 01:02:02",
      "last_followed_at": "2021-08-07 08:53:55",
      "is_locked": false
    }
  ],
  "has_next_page": true,
  "username": "Adam-DAngelo",
  "pages": 1,
  "count": 20
}
```
