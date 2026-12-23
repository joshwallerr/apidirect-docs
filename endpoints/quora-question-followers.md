# Quora Question Followers

Get the people who follow a Quora question. Returns each follower's name, profile link, photo, credential, follower count and verification status.

## Endpoint

```
GET /v1/quora/question/followers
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
| `url` | Yes | Question link (e.g. https://www.quora.com/What-is-it-like-to-work-at-SpaceX), slug or numeric question ID |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 10 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `followers` | array | Array of people who follow the question |
| `followers[].user_id` | integer | User ID |
| `followers[].name` | string | Display name |
| `followers[].url` | string | Profile URL |
| `followers[].profile_pic_url` | string | Profile photo URL |
| `followers[].is_anonymous` | boolean | Whether the account is anonymous |
| `followers[].is_verified` | boolean | Whether the account is verified |
| `followers[].is_ai_account` | boolean | Whether it is an AI account |
| `followers[].is_machine_answer_bot` | boolean | Whether it is an automated answer bot |
| `followers[].followers` | integer | Number of followers |
| `followers[].credential` | object | Profile credential |
| `followers[].credential.text` | string | Credential as displayed |
| `followers[].credential.type` | string | Credential type, e.g. `work`, `school`, `location`, `lifeexperience` or `freeform` |
| `followers[].credential.credential_id` | integer | Credential ID |
| `followers[].credential.position` | string | Job title |
| `followers[].credential.company` | string | Company |
| `followers[].credential.start_year` | integer | Start year |
| `followers[].credential.end_year` | integer | End year |
| `followers[].credential.current` | boolean | Whether it is current |
| `followers[].credential.school` | string | School |
| `followers[].credential.location` | string | Location |
| `question_id` | integer | Question ID |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/question/followers?url=414400" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/question/followers",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "414400"}
)
print(response.json())
```

## Example Response

```json
{
  "followers": [
    {
      "user_id": 250531,
      "name": "Eddie Truong-Cao",
      "url": "https://www.quora.com/profile/Eddie-Truong-Cao",
      "profile_pic_url": "https://qph.cf2.quoracdn.net/main-thumb-250531-200-vEaGypCAJtrko5DlXyKfpyTC3sEM07Gt.jpeg",
      "is_anonymous": false,
      "is_verified": false,
      "is_ai_account": false,
      "is_machine_answer_bot": false,
      "followers": 836,
      "credential": {
        "text": "Mechanical Design Engineer at Maxar Technologies (2016-present)",
        "type": "work",
        "credential_id": 993314,
        "position": "Mechanical Design Engineer",
        "company": "Maxar Technologies",
        "start_year": 2016,
        "end_year": null,
        "current": true,
        "school": null,
        "location": null
      }
    },
    {
      "user_id": 2274621,
      "name": "Larry Pieniazek",
      "url": "https://www.quora.com/profile/Larry-Pieniazek",
      "profile_pic_url": "https://qph.cf2.quoracdn.net/main-thumb-2274621-200-WQiR6wZFpiEnNZmgC19IUgnPWEYTsQZL.jpeg",
      "is_anonymous": false,
      "is_verified": false,
      "is_ai_account": false,
      "is_machine_answer_bot": false,
      "followers": 3563,
      "credential": {
        "text": "works at IBM",
        "type": "work",
        "credential_id": 1518364,
        "position": null,
        "company": "IBM (company)",
        "start_year": null,
        "end_year": null,
        "current": true,
        "school": null,
        "location": null
      }
    }
  ],
  "question_id": 414400,
  "has_next_page": true,
  "pages": 1,
  "count": 10
}
```
