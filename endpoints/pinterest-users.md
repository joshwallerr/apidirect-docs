# Pinterest User Search

Search Pinterest users by name or keyword. Returns each account's username, display name, follower, board and pin counts, profile photo and verified merchant status.

## Endpoint

```
GET /v1/pinterest/users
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
| `query` | Yes | Keywords to search for |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 50 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `users` | array | Array of matching users |
| `users[].user_id` | string | User ID |
| `users[].username` | string | Username |
| `users[].full_name` | string | Display name |
| `users[].followers` | integer | Number of followers |
| `users[].board_count` | integer | Number of boards |
| `users[].pin_count` | integer | Number of pins |
| `users[].profile_pic_url` | string | Profile photo URL |
| `users[].is_verified_merchant` | boolean | Whether the user is a verified merchant |
| `users[].url` | string | Profile URL |
| `query` | string | Echo of the search query |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/pinterest/users?query=home%20decor" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/pinterest/users",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "home decor"}
)
print(response.json())
```

## Example Response

```json
{
  "users": [
    {
      "user_id": "288160213565964558",
      "username": "cuttingedgestencils",
      "full_name": "Cutting Edge Stencils | DIY HOME DECOR",
      "followers": 163467,
      "board_count": 114,
      "pin_count": 108572,
      "profile_pic_url": "https://i.pinimg.com/280x280_RS/40/ae/da/40aeda85560f7b2993c629e20e34ce7b.jpg",
      "is_verified_merchant": true,
      "url": "https://www.pinterest.com/cuttingedgestencils"
    },
    {
      "user_id": "830632862431587952",
      "username": "handmadehavenn",
      "full_name": "Handmade Haven | Woodworking + DIY + Home Decor",
      "followers": 74694,
      "board_count": 44,
      "pin_count": 39062,
      "profile_pic_url": "https://i.pinimg.com/280x280_RS/6e/f7/43/6ef743910eba4a4891c9a61467a05ebe.jpg",
      "is_verified_merchant": true,
      "url": "https://www.pinterest.com/handmadehavenn"
    }
  ],
  "query": "home decor",
  "pages": 1,
  "count": 50
}
```
