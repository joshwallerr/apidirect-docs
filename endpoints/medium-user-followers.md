# Medium User Followers

Get the followers of a Medium user by username. Returns each follower's user ID, username, display name and bio.

## Endpoint

```
GET /v1/medium/user/followers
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
| `username` | Yes | Medium username, with or without @ (e.g. dhh) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 50 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `followers` | array | Array of users who follow the user |
| `followers[].user_id` | string | User ID |
| `followers[].username` | string | Username |
| `followers[].name` | string | Display name |
| `followers[].biography` | string | Profile bio |
| `has_next_page` | boolean | Whether more results are available |
| `username` | string | Username |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/medium/user/followers?username=dhh" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/medium/user/followers",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "dhh"}
)
print(response.json())
```

## Example Response

```json
{
  "followers": [
    {
      "user_id": "04ca33ca0707",
      "username": "paulwjsun",
      "name": "Paul - Entrepreneurial Voyager/Founder-4 startups",
      "biography": "Entrepreneur, storyteller, and relentless seeker of opportunity. Join me on Medium as I unveil the captivating tales of entrepreneurship."
    },
    {
      "user_id": "0977140b6ab8",
      "username": "leontyrone",
      "name": "Leon Tyrone",
      "biography": "Entrepreneur exploring AI, systems design, and long-horizon strategy in technology-driven markets."
    }
  ],
  "has_next_page": true,
  "username": "dhh",
  "pages": 1,
  "count": 50
}
```
