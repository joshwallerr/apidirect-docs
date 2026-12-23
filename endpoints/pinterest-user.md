# Pinterest User Profile

Get a Pinterest user's profile by username. Returns the display name, bio, website, follower, following, board and pin counts, profile photo and verified merchant status.

## Endpoint

```
GET /v1/pinterest/user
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
| `username` | Yes | Pinterest username (e.g. nike) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `user` | object | The user |
| `user.user_id` | string | User ID |
| `user.username` | string | Username |
| `user.full_name` | string | Display name |
| `user.biography` | string | Profile bio |
| `user.followers` | integer | Number of followers |
| `user.following` | integer | Number of accounts followed |
| `user.board_count` | integer | Number of boards |
| `user.pin_count` | integer | Number of pins |
| `user.profile_pic_url` | string | Profile photo URL |
| `user.is_verified_merchant` | boolean | Whether the user is a verified merchant |
| `user.website` | string | Website on the profile |
| `user.url` | string | Profile URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/pinterest/user?username=nike" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/pinterest/user",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "nike"}
)
print(response.json())
```

## Example Response

```json
{
  "user": {
    "user_id": "516084575957422884",
    "username": "nike",
    "full_name": "Nike",
    "biography": "Inspired by athletes*, styled by you.",
    "followers": 1086784,
    "following": 5,
    "board_count": 10,
    "pin_count": 0,
    "profile_pic_url": "https://i.pinimg.com/280x280_RS/5f/4f/9e/5f4f9e2ed079e6692451f9d20f6806a1.jpg",
    "is_verified_merchant": false,
    "website": "http://www.nike.com",
    "url": "https://www.pinterest.com/nike"
  }
}
```
