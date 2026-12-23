# Medium User Following

Get the users a Medium user follows, by username. Returns each followed user's user ID, username, display name and bio.

## Endpoint

```
GET /v1/medium/user/following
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
| `following` | array | Array of users the user follows |
| `following[].user_id` | string | User ID |
| `following[].username` | string | Username |
| `following[].name` | string | Display name |
| `following[].biography` | string | Profile bio |
| `has_next_page` | boolean | Whether more results are available |
| `username` | string | Username |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/medium/user/following?username=dhh" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/medium/user/following",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "dhh"}
)
print(response.json())
```

## Example Response

```json
{
  "following": [
    {
      "user_id": "1004446c7fd0",
      "username": "sivers",
      "name": "Derek Sivers",
      "biography": "I've been a musician, producer, circus performer, entrepreneur, TED speaker, and book publisher. See https://sive.rs/"
    },
    {
      "user_id": "14eb1f015a41",
      "username": "mygdal",
      "name": "Thomas Madsen-Mygdal",
      "biography": "i see things, i design things, i start things, i invest in things, i bring people together..."
    }
  ],
  "has_next_page": true,
  "username": "dhh",
  "pages": 1,
  "count": 50
}
```
