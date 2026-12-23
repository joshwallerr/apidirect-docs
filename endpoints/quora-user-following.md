# Quora User Following

Get the people, topics, Spaces or questions a Quora user follows. Returns names, links and follower counts, with credentials for people, descriptions for Spaces and answer counts for questions.

## Endpoint

```
GET /v1/quora/user/following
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
| `type` | No | Kind of items to return: people (default), topics, spaces, questions |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 10 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `user` | object | The person |
| `user.user_id` | integer | User ID |
| `user.name` | string | Display name |
| `user.url` | string | Profile URL |
| `following` | array | Array of the people, topics, Spaces or questions the person follows |
| `following[].user_id` | integer | User ID of a followed person |
| `following[].name` | string | Name of the followed person, topic or Space |
| `following[].profile_url` | string | Profile URL of a followed person |
| `following[].profile_pic_url` | string | Profile photo URL of a followed person |
| `following[].is_anonymous` | boolean | Whether the followed person is anonymous |
| `following[].is_verified` | boolean | Whether the followed person is verified |
| `following[].is_ai_account` | boolean | Whether the followed account is an AI account |
| `following[].is_machine_answer_bot` | boolean | Whether the followed account is an automated answer bot |
| `following[].followers` | integer | Number of followers |
| `following[].credential` | object | Profile credential of a followed person |
| `following[].credential.text` | string | Credential as displayed |
| `following[].credential.type` | string | Credential type, e.g. `work`, `school`, `location`, `lifeexperience` or `freeform` |
| `following[].credential.credential_id` | integer | Credential ID |
| `following[].credential.position` | string | Job title |
| `following[].credential.company` | string | Company |
| `following[].credential.start_year` | integer | Start year |
| `following[].credential.end_year` | integer | End year |
| `following[].credential.current` | boolean | Whether it is current |
| `following[].credential.school` | string | School |
| `following[].topic_id` | integer | Topic ID of a followed topic |
| `following[].url` | string | URL of the followed topic, Space or question |
| `following[].image_url` | string | Image URL of a followed topic |
| `following[].is_sensitive` | boolean | Whether the followed item is marked sensitive |
| `following[].space_id` | integer | Space ID of a followed Space |
| `following[].description` | string | Description of a followed Space |
| `following[].member_count` | integer | Number of members of a followed Space |
| `following[].icon_url` | string | Icon URL of a followed Space |
| `following[].question_id` | integer | Question ID of a followed question |
| `following[].title` | string | Title of a followed question |
| `following[].slug` | string | Slug of a followed question |
| `following[].answer_count` | integer | Number of answers to a followed question |
| `following[].comments` | integer | Number of comments on a followed question |
| `following[].date` | string | Date and time a followed question was asked (UTC) |
| `following[].last_followed_at` | string | Date and time someone last followed the question (UTC) |
| `following[].is_locked` | boolean | Whether a followed question is locked |
| `following[].space` | object | Space the followed item belongs to |
| `following[].space.space_id` | integer | Space ID |
| `following[].space.name` | string | Space name |
| `has_next_page` | boolean | Whether more results are available |
| `username` | string | Username the request was for |
| `pages` | integer | Number of pages returned |
| `type` | string | Kind of items returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/user/following?username=Adam-DAngelo" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/user/following",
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
  "following": [
    {
      "user_id": 3189700074,
      "name": "John Peacock",
      "profile_url": "https://www.quora.com/profile/John-Peacock-109",
      "profile_pic_url": "https://qph.cf2.quoracdn.net/main-thumb-3189700074-200-lbkzrhteljvziczzepjurhskckrxmefl.jpeg",
      "is_anonymous": false,
      "is_verified": false,
      "is_ai_account": false,
      "is_machine_answer_bot": false,
      "followers": 153,
      "credential": {
        "text": "CEO at Quora (2026-present)",
        "type": "work",
        "credential_id": 210227456,
        "position": null,
        "company": null,
        "start_year": null,
        "end_year": null,
        "current": null,
        "school": null
      },
      "topic_id": null,
      "url": null,
      "image_url": null,
      "is_sensitive": null,
      "space_id": null,
      "description": null,
      "member_count": null,
      "icon_url": null,
      "question_id": null,
      "title": null,
      "slug": null,
      "answer_count": null,
      "comments": null,
      "date": null,
      "last_followed_at": null,
      "is_locked": null,
      "space": null
    },
    {
      "user_id": 960236173,
      "name": "Satoka Sotome",
      "profile_url": "https://www.quora.com/profile/Satoka-Sotome",
      "profile_pic_url": "https://qph.cf2.quoracdn.net/main-thumb-960236173-200-rtuzceighxsagbyhjghrfzuwvbkfesqh.jpeg",
      "is_anonymous": false,
      "is_verified": false,
      "is_ai_account": false,
      "is_machine_answer_bot": false,
      "followers": 4877,
      "credential": {
        "text": "That girl from Tokyo",
        "type": "freeform",
        "credential_id": 163240633,
        "position": null,
        "company": null,
        "start_year": null,
        "end_year": null,
        "current": null,
        "school": null
      },
      "topic_id": null,
      "url": null,
      "image_url": null,
      "is_sensitive": null,
      "space_id": null,
      "description": null,
      "member_count": null,
      "icon_url": null,
      "question_id": null,
      "title": null,
      "slug": null,
      "answer_count": null,
      "comments": null,
      "date": null,
      "last_followed_at": null,
      "is_locked": null,
      "space": null
    }
  ],
  "has_next_page": true,
  "username": "Adam-DAngelo",
  "pages": 1,
  "type": "people",
  "count": 10
}
```
