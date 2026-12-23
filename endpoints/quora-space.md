# Quora Space Details

Get a Quora Space by name, link or ID. Returns the name, description, rules, follower and member counts, admin, moderator and contributor counts, subscription prices, icon, cover and the people shown on its page.

## Endpoint

```
GET /v1/quora/space
```

**Price:** $0.005 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `space` | Yes | Space name from the Space link (e.g. pythonprogramming), the Space link or the numeric Space ID |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `space_id` | integer | Space ID |
| `name` | string | Space name |
| `url` | string | Space URL |
| `description` | string | Space description |
| `followers` | integer | Number of followers |
| `member_count` | integer | Number of members |
| `icon_url` | string | Space icon URL |
| `is_sensitive` | boolean | Whether it is marked sensitive |
| `admin_count` | integer | Number of admins |
| `moderator_count` | integer | Number of moderators |
| `contributor_count` | integer | Number of contributors |
| `active_subscribers` | integer | Number of active subscribers |
| `cover_image_url` | string | Cover image URL |
| `color` | string | Space's theme hex code (e.g. `#D17078`) |
| `rules` | string | Space rules |
| `subscription_monthly_usd` | number | Monthly subscription price in US dollars |
| `subscription_yearly_usd` | number | Yearly subscription price in US dollars |
| `subscription_status` | string | Subscription status, e.g. `disabled` |
| `items_last_month` | integer | Number of items posted in the last month |
| `tabs` | array | Tabs on the Space page, e.g. `about`, `main` or `questions` |
| `people_preview` | array | People shown on the Space page |
| `people_preview[].user_id` | integer | User ID |
| `people_preview[].name` | string | Display name |
| `people_preview[].url` | string | Profile URL |
| `people_preview[].profile_pic_url` | string | Profile photo URL |
| `people_preview[].is_anonymous` | boolean | Whether the account is anonymous |
| `people_preview[].is_verified` | boolean | Whether the account is verified |
| `people_preview[].is_ai_account` | boolean | Whether it is an AI account |
| `people_preview[].is_machine_answer_bot` | boolean | Whether it is an automated answer bot |
| `people_preview[].role` | string | Role in the Space, e.g. `admin`, `moderator`, `contributor` or `follower` |
| `people_preview[].space_credential` | object | Credential shown in the Space |
| `people_preview[].space_credential.text` | string | Credential as displayed |
| `people_preview[].space_credential.type` | string | Credential type, e.g. `tribe`, `work`, `school` or `lifeexperience` |
| `people_preview[].space_credential.credential_id` | integer | Credential ID |
| `people_preview[].business_status` | string | Business account status, e.g. `verified` or `unverified` |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/quora/space?space=pythonprogramming" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/quora/space",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"space": "pythonprogramming"}
)
print(response.json())
```

## Example Response

```json
{
  "space_id": 1838371,
  "name": "Python programming.",
  "url": "https://pythonprogramming.quora.com",
  "description": "Python programming",
  "followers": 1,
  "member_count": 2,
  "icon_url": "https://qsf.cf2.quoracdn.net/-4-ans_frontend_assets.images.tribes.defaults.space_icon_pink.png-26-b775bb30fc463837.png",
  "is_sensitive": false,
  "admin_count": 1,
  "moderator_count": 0,
  "contributor_count": 0,
  "active_subscribers": 0,
  "cover_image_url": "https://qsf.cf2.quoracdn.net/-4-ans_frontend_assets.images.tribes.defaults.space_banner_pink.png-26-f43043a77377c880.png",
  "color": "#D17078",
  "rules": null,
  "subscription_monthly_usd": 4.99,
  "subscription_yearly_usd": 49.99,
  "subscription_status": "disabled",
  "items_last_month": 0,
  "tabs": [
    "about",
    "main",
    "questions"
  ],
  "people_preview": [
    {
      "user_id": 840222334,
      "name": "Vishal Naik",
      "url": "https://www.quora.com/profile/Vishal-Naik-242",
      "profile_pic_url": "https://qph.cf2.quoracdn.net/main-thumb-840222334-200-tcqcmalgzazpmnvhshsndfrgxgzzdjip.jpeg",
      "is_anonymous": false,
      "is_verified": false,
      "is_ai_account": false,
      "is_machine_answer_bot": false,
      "role": "admin",
      "space_credential": {
        "text": "Ethical hacker",
        "type": "tribe",
        "credential_id": 159642449
      },
      "business_status": null
    }
  ]
}
```
