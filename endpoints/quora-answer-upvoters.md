# Quora Answer Upvoters

Get the people who upvoted a Quora answer. Returns each upvoter's name, profile link, photo, credential, follower count and verification status.

## Endpoint

```
GET /v1/quora/answer/upvoters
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
| `url` | Yes | Answer link (e.g. https://www.quora.com/What-is-it-like-to-work-at-SpaceX/answer/Josh-Boehm) or numeric answer ID |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 10 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `upvoters` | array | Array of people who upvoted the answer |
| `upvoters[].user_id` | integer | User ID |
| `upvoters[].name` | string | Display name |
| `upvoters[].url` | string | Profile URL |
| `upvoters[].profile_pic_url` | string | Profile photo URL |
| `upvoters[].is_anonymous` | boolean | Whether the account is anonymous |
| `upvoters[].is_verified` | boolean | Whether the account is verified |
| `upvoters[].is_ai_account` | boolean | Whether it is an AI account |
| `upvoters[].is_machine_answer_bot` | boolean | Whether it is an automated answer bot |
| `upvoters[].followers` | integer | Number of followers |
| `upvoters[].credential` | object | Profile credential |
| `upvoters[].credential.text` | string | Credential as displayed |
| `upvoters[].credential.type` | string | Credential type, e.g. `work`, `school`, `location`, `lifeexperience` or `freeform` |
| `upvoters[].credential.credential_id` | integer | Credential ID |
| `upvoters[].credential.position` | string | Job title |
| `upvoters[].credential.company` | string | Company |
| `upvoters[].credential.start_year` | integer | Start year |
| `upvoters[].credential.end_year` | integer | End year |
| `upvoters[].credential.current` | boolean | Whether it is current |
| `upvoters[].credential.location` | string | Location |
| `upvoters[].credential.school` | string | School |
| `answer_id` | integer | Answer ID |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/answer/upvoters?url=15932040" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/answer/upvoters",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "15932040"}
)
print(response.json())
```

## Example Response

```json
{
  "upvoters": [
    {
      "user_id": 426297909,
      "name": "Craig Meierhenry",
      "url": "https://www.quora.com/profile/Craig-Meierhenry",
      "profile_pic_url": "https://qsf.cf2.quoracdn.net/-4-images.new_grid.profile_default.png-26-688c79556f251aa0.png",
      "is_anonymous": false,
      "is_verified": false,
      "is_ai_account": false,
      "is_machine_answer_bot": false,
      "followers": 9,
      "credential": {
        "text": "former Aerospace Engineer at SpaceX (2008-2019)",
        "type": "work",
        "credential_id": 108766700,
        "position": "Aerospace Engineer",
        "company": "SpaceX (company)",
        "start_year": 2008,
        "end_year": 2019,
        "current": false,
        "location": null,
        "school": null
      }
    },
    {
      "user_id": 71680245,
      "name": "Kenneth Hatter",
      "url": "https://www.quora.com/profile/Kenneth-Hatter",
      "profile_pic_url": "https://qph.cf2.quoracdn.net/main-thumb-71680245-200-aenkfdycmaasfkqjcyccqvzfpvkfndzb.jpeg",
      "is_anonymous": false,
      "is_verified": false,
      "is_ai_account": false,
      "is_machine_answer_bot": false,
      "followers": 854,
      "credential": {
        "text": "former Test Director on Delta II & Delta IV at Boeing IDS (1998-2005)",
        "type": "work",
        "credential_id": 103363810,
        "position": "Test Director on Delta II & Delta IV",
        "company": "Boeing IDS",
        "start_year": 1998,
        "end_year": 2005,
        "current": false,
        "location": null,
        "school": null
      }
    }
  ],
  "answer_id": 15932040,
  "has_next_page": true,
  "pages": 1,
  "count": 10
}
```
