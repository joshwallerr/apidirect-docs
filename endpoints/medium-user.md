# Medium User Profile

Get a Medium user's profile by username. Returns the display name, bio, follower and following counts, number of published articles and the tags they write about.

## Endpoint

```
GET /v1/medium/user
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
| `username` | Yes | Medium username, with or without @ (e.g. dhh) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `user` | object | The user |
| `user.user_id` | string | User ID |
| `user.username` | string | Username |
| `user.name` | string | Display name |
| `user.biography` | string | Profile bio |
| `user.created_at` | string | Date and time the account was created (UTC) |
| `user.twitter_screen_name` | string | X (Twitter) username linked to the profile |
| `user.is_writer_program_enrolled` | boolean | Whether the user is enrolled in Medium's writer program |
| `user.posts_published_count` | integer | Number of articles published |
| `user.followers` | integer | Number of followers |
| `user.following` | integer | Number of accounts the user follows |
| `user.author_tags` | array | Tags the user writes about |
| `user.author_tags[].slug` | string | Tag slug (e.g. `artificial-intelligence`) |
| `user.author_tags[].name` | string | Tag name |
| `user.author_tags[].post_count` | integer | Number of articles on Medium with the tag |
| `user.publication_ids` | array | IDs of publications linked to the user's profile |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/medium/user?username=dhh" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/medium/user",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "dhh"}
)
print(response.json())
```

## Example Response

```json
{
  "user": {
    "user_id": "54bcbf647830",
    "username": "dhh",
    "name": "DHH",
    "biography": "Creator of Ruby on Rails, Founder & CTO at Basecamp (formerly 37signals), NYT Best-selling author of REWORK and REMOTE, and Le Mans class-winning racing driver.",
    "created_at": "2014-01-30 02:26:28",
    "twitter_screen_name": "dhh",
    "is_writer_program_enrolled": true,
    "posts_published_count": 191,
    "followers": 124652,
    "following": 99,
    "author_tags": [
      {
        "slug": "artificial-intelligence",
        "name": "Artificial Intelligence",
        "post_count": 602244
      },
      {
        "slug": "startup",
        "name": "Startup",
        "post_count": 506650
      }
    ],
    "publication_ids": [
      "668e14b18fb1"
    ]
  }
}
```
