# Quora Space People

Get the admins, moderators, contributors or followers of a Quora Space. Returns each person's name, profile link, photo, follower count, role and Space credential.

## Endpoint

```
GET /v1/quora/space/people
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
| `space` | Yes | Space name from the Space link (e.g. pythonprogramming), the Space link or the numeric Space ID |
| `role` | No | Role of the people to return: admins (default), moderators, contributors, followers |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 20 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `space` | object | The Space |
| `space.space_id` | integer | Space ID |
| `people` | array | Array of people with the requested role |
| `people[].user_id` | integer | User ID |
| `people[].name` | string | Display name |
| `people[].url` | string | Profile URL |
| `people[].profile_pic_url` | string | Profile photo URL |
| `people[].is_anonymous` | boolean | Whether the account is anonymous |
| `people[].is_verified` | boolean | Whether the account is verified |
| `people[].is_ai_account` | boolean | Whether it is an AI account |
| `people[].is_machine_answer_bot` | boolean | Whether it is an automated answer bot |
| `people[].followers` | integer | Number of followers |
| `people[].role` | string | Role in the Space, e.g. `admin`, `moderator`, `contributor` or `follower` |
| `people[].space_credential` | object | Credential shown in the Space |
| `people[].space_credential.text` | string | Credential as displayed |
| `people[].space_credential.type` | string | Credential type, e.g. `tribe`, `work`, `school` or `lifeexperience` |
| `people[].space_credential.credential_id` | integer | Credential ID |
| `people[].is_direct_subscriber` | boolean | Whether the person has a direct subscription to the Space |
| `people[].business_status` | string | Business account status, e.g. `verified` or `unverified` |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `role` | string | Role requested |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/space/people?space=quorablog&role=followers" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/space/people",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"space": "quorablog", "role": "followers"}
)
print(response.json())
```

## Example Response

```json
{
  "space": {
    "space_id": 3565
  },
  "people": [
    {
      "user_id": 354,
      "name": "Jeff Hammerbacher",
      "url": "https://www.quora.com/profile/Jeff-Hammerbacher",
      "profile_pic_url": "https://qph.cf2.quoracdn.net/main-thumb-354-200-zzehjpapnhmkhdkhnpwjgmmilysfzpfk.jpeg",
      "is_anonymous": false,
      "is_verified": true,
      "is_ai_account": false,
      "is_machine_answer_bot": false,
      "followers": 45715,
      "role": "follower",
      "space_credential": {
        "text": "Professor at Hammer Lab, founder at Cloudera, investor at Techammer",
        "type": "freeform",
        "credential_id": 750949
      },
      "is_direct_subscriber": false,
      "business_status": null
    },
    {
      "user_id": 379,
      "name": "Sarah Smith",
      "url": "https://www.quora.com/profile/Sarah-Smith",
      "profile_pic_url": "https://qph.cf2.quoracdn.net/main-thumb-379-200-nkwumfasxhknwvoipmiypefbgchybkjf.jpeg",
      "is_anonymous": false,
      "is_verified": true,
      "is_ai_account": false,
      "is_machine_answer_bot": false,
      "followers": 27016,
      "role": "follower",
      "space_credential": {
        "text": "former VP-Advertising Sales & Operations at Quora (2012-2017)",
        "type": "work",
        "credential_id": 68965
      },
      "is_direct_subscriber": false,
      "business_status": null
    }
  ],
  "has_next_page": true,
  "pages": 1,
  "role": "followers",
  "count": 20
}
```
