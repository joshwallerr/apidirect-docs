# Quora User Followers

Get the people who follow a Quora user. Returns each follower's name, profile link, photo, credential, follower count and verification status.

## Endpoint

```
GET /v1/quora/user/followers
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
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 10 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `user` | object | The person |
| `user.user_id` | integer | User ID |
| `user.name` | string | Display name |
| `user.url` | string | Profile URL |
| `followers` | array | Array of people who follow the person |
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
| `followers[].credential.location` | string | Location |
| `followers[].credential.start_year` | integer | Start year |
| `followers[].credential.end_year` | integer | End year |
| `followers[].credential.current` | boolean | Whether it is current |
| `followers[].credential.position` | string | Job title |
| `followers[].credential.company` | string | Company |
| `has_next_page` | boolean | Whether more results are available |
| `username` | string | Username the request was for |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/user/followers?username=Adam-DAngelo" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/user/followers",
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
    "name": null,
    "url": null
  },
  "followers": [
    {
      "user_id": 3260601773,
      "name": "Michelle Gilbert",
      "url": "https://www.quora.com/profile/Michelle-Gilbert-303",
      "profile_pic_url": "https://qph.cf2.quoracdn.net/main-thumb-3260601773-200-rnnwacogycxvpillqkekyrpetzjdxrew.jpeg",
      "is_anonymous": false,
      "is_verified": false,
      "is_ai_account": false,
      "is_machine_answer_bot": false,
      "followers": 1,
      "credential": {
        "text": "former Self Employed ",
        "type": "work",
        "credential_id": 210760992,
        "location": null,
        "start_year": null,
        "end_year": null,
        "current": null,
        "position": null,
        "company": null
      }
    },
    {
      "user_id": 3257062355,
      "name": "Evolutionary",
      "url": "https://www.quora.com/profile/Evolutionary-6",
      "profile_pic_url": "https://qph.cf2.quoracdn.net/main-thumb-3257062355-200-dgizbohysgqyawaiocvhqajjdiivevrb.jpeg",
      "is_anonymous": false,
      "is_verified": false,
      "is_ai_account": false,
      "is_machine_answer_bot": false,
      "followers": 267,
      "credential": {
        "text": "lives in The United States of America (1900-present)",
        "type": "location",
        "credential_id": 210593242,
        "location": null,
        "start_year": null,
        "end_year": null,
        "current": null,
        "position": null,
        "company": null
      }
    }
  ],
  "has_next_page": true,
  "username": "Adam-DAngelo",
  "pages": 1,
  "count": 10
}
```
