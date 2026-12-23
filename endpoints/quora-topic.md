# Quora Topic Details

Get a Quora topic by name, link or ID. Returns the name, follower count, image and kinds, with its most viewed writers and their answer views and answers in the topic.

## Endpoint

```
GET /v1/quora/topic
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
| `topic` | Yes | Topic name from the topic link (e.g. Machine-Learning), the topic link or the numeric topic ID |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `topic_id` | integer | Topic ID |
| `name` | string | Topic name |
| `url` | string | Topic URL |
| `followers` | integer | Number of followers |
| `image_url` | string | Topic image URL |
| `is_locked` | boolean | Whether it is locked |
| `has_leaderboard` | boolean | Whether the topic shows a most viewed writers list |
| `most_viewed_writers` | array | Writers with the most answer views in the topic |
| `most_viewed_writers[].user_id` | integer | User ID |
| `most_viewed_writers[].name` | string | Display name |
| `most_viewed_writers[].url` | string | Profile URL |
| `most_viewed_writers[].profile_pic_url` | string | Profile photo URL |
| `most_viewed_writers[].is_anonymous` | boolean | Whether the account is anonymous |
| `most_viewed_writers[].is_verified` | boolean | Whether the account is verified |
| `most_viewed_writers[].is_ai_account` | boolean | Whether it is an AI account |
| `most_viewed_writers[].is_machine_answer_bot` | boolean | Whether it is an automated answer bot |
| `most_viewed_writers[].followers` | integer | Number of followers |
| `most_viewed_writers[].credential` | object | Profile credential |
| `most_viewed_writers[].credential.text` | string | Credential as displayed |
| `most_viewed_writers[].credential.type` | string | Credential type, e.g. `work`, `school`, `location`, `lifeexperience` or `freeform` |
| `most_viewed_writers[].credential.credential_id` | integer | Credential ID |
| `most_viewed_writers[].answer_views_in_topic` | integer | Views of the writer's answers in the topic |
| `most_viewed_writers[].answers_in_topic` | integer | Number of answers the writer wrote in the topic |
| `most_viewed_writers[].credential.position` | string | Job title |
| `most_viewed_writers[].credential.company` | string | Company |
| `most_viewed_writers[].credential.start_year` | integer | Start year |
| `most_viewed_writers[].credential.end_year` | integer | End year |
| `most_viewed_writers[].credential.current` | boolean | Whether it is current |
| `most_viewed_writers[].credential.location` | string | Location |
| `kinds` | array | Kinds of topic, e.g. `universal_concept`, `locatable_topic` or `academic_topic` |
| `most_viewed_writers[].business_status` | string | Business account status, e.g. `verified` or `unverified` |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/topic?topic=Machine-Learning" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/topic",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"topic": "Machine-Learning"}
)
print(response.json())
```

## Example Response

```json
{
  "topic_id": 948,
  "name": "Machine Learning",
  "url": "https://www.quora.com/topic/Machine-Learning",
  "followers": 2494528,
  "image_url": "https://qph.cf2.quoracdn.net/main-thumb-t-948-100-kfdrdbxmzmijrndlcvxdftbghuzsjpmc.jpeg",
  "is_locked": true,
  "has_leaderboard": true,
  "most_viewed_writers": [
    {
      "user_id": 229445795,
      "name": "Tomaž Vargazon",
      "url": "https://www.quora.com/profile/Tomaž-Vargazon",
      "profile_pic_url": "https://qph.cf2.quoracdn.net/main-thumb-229445795-200-qtevfuxbowuuaxkrtmjzcjzwbtxhgmqn.jpeg",
      "is_anonymous": false,
      "is_verified": false,
      "is_ai_account": false,
      "is_machine_answer_bot": false,
      "followers": 74500,
      "credential": {
        "text": "Practicing atheist",
        "type": "lifeexperience",
        "credential_id": 89106467,
        "position": null,
        "company": null,
        "start_year": null,
        "end_year": null,
        "current": null,
        "location": null
      },
      "answer_views_in_topic": 109407,
      "answers_in_topic": 12,
      "business_status": null
    },
    {
      "user_id": 195634334,
      "name": "Steve Baker",
      "url": "https://www.quora.com/profile/Steve-Baker-100",
      "profile_pic_url": "https://qph.cf2.quoracdn.net/main-thumb-195634334-200-btyhbjupjzglczcwwynktjgdktzjfcxk.jpeg",
      "is_anonymous": false,
      "is_verified": false,
      "is_ai_account": false,
      "is_machine_answer_bot": false,
      "followers": 88892,
      "credential": {
        "text": "Senior Software Engineer (2013-present)",
        "type": "work",
        "credential_id": 51471796,
        "position": null,
        "company": null,
        "start_year": null,
        "end_year": null,
        "current": null,
        "location": null
      },
      "answer_views_in_topic": 95572,
      "answers_in_topic": 372,
      "business_status": null
    }
  ],
  "kinds": [
    "universal_concept",
    "locatable_topic",
    "academic_topic"
  ]
}
```
