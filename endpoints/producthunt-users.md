# Product Hunt User Search

Search Product Hunt users by keyword. Returns each user's name, username, headline, profile photo, follower and following counts and profile URL.

## Endpoint

```
GET /v1/producthunt/users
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
| `query` | Yes | Search keywords |
| `page` | No | Page number (default: 1) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `users` | array | Array of matching users |
| `users[].user_id` | string | User ID |
| `users[].username` | string | Username |
| `users[].name` | string | Display name |
| `users[].headline` | string | Profile headline |
| `users[].profile_pic_url` | string | Profile photo URL |
| `users[].followers` | integer | Number of followers |
| `users[].followings_count` | integer | Number of users followed |
| `users[].url` | string | Profile URL |
| `has_next_page` | boolean | Whether more results are available |
| `query` | string | Echo of the search query |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/producthunt/users?query=ai" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/producthunt/users",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "ai"}
)
print(response.json())
```

## Example Response

```json
{
  "users": [
    {
      "user_id": "41365",
      "username": "ai",
      "name": "Anand Iyer",
      "headline": "Father, Husband, CEO",
      "profile_pic_url": "https://ph-avatars.imgix.net/41365/original.jpeg",
      "followers": 2806,
      "followings_count": 1163,
      "url": "https://www.producthunt.com/@ai"
    },
    {
      "user_id": "4947791",
      "username": "most_viewed",
      "name": "AI",
      "headline": "Journey of Gemini ♊",
      "profile_pic_url": "https://ph-avatars.imgix.net/4947791/d67d3ea4-97ac-47fe-a42f-cd4a2dd1e9f5.png",
      "followers": 31,
      "followings_count": 1,
      "url": "https://www.producthunt.com/@most_viewed"
    }
  ],
  "has_next_page": true,
  "query": "ai",
  "page": 1,
  "count": 10
}
```
