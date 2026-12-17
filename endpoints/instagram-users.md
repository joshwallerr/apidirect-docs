# Instagram Users

Search Instagram users by keyword. Returns username, full name, user ID, verification status, privacy status, and profile picture URL.

## Endpoint

```
GET /v1/instagram/users
```

**Price:** $0.006 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.006 |
| 10,001 to 50,000 | $0.005 |
| 50,001 to 250,000 | $0.004 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | Yes | Search keyword (max 500 characters) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `users` | array | Array of matching user profiles |
| `users[].username` | string | Instagram username |
| `users[].full_name` | string | Display name |
| `users[].user_id` | string | Instagram user ID |
| `users[].is_verified` | boolean | Whether the user is verified (blue checkmark) |
| `users[].is_private` | boolean | Whether the account is private |
| `users[].profile_pic_url` | string | URL to profile picture |
| `users[].is_ai_generated_profile` | boolean | Whether Instagram labels the account as an AI-generated profile |
| `users[].url` | string | Link to the profile |
| `count` | integer | Total results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/instagram/users?query=photography" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/instagram/users",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "photography"}
)
print(response.json())
```

## Example Response

```json
{
  "users": [
    {
      "username": "natgeo",
      "full_name": "National Geographic",
      "user_id": "787132",
      "is_verified": true,
      "is_private": false,
      "profile_pic_url": "https://scontent.cdninstagram.com/.../photo.jpg",
      "is_ai_generated_profile": false,
      "url": "https://instagram.com/natgeo"
    }
  ],
  "count": 50
}
```
