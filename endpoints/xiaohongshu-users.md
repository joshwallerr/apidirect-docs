# Xiaohongshu User Search

Search Xiaohongshu users by keyword. Returns display name, Xiaohongshu ID, follower count, verification, profile picture and profile URL for each user. Filter by follower range and account type.

## Endpoint

```
GET /v1/xiaohongshu/users
```

**Price:** $0.017 per page
**Free tier:** 20 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.017 |
| 10,001 to 50,000 | $0.0145 |
| 50,001 to 250,000 | $0.012 |
| 250,001 to 1,000,000 | $0.01 |
| Over 1,000,000 | $0.007 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | Yes | Search keyword |
| `followers` | No | Follower count range of the users to return: 100_to_1k, 1k_to_10k, 10k_to_100k, over_100k |
| `user_type` | No | Type of account to return: general, verified_individual, business |
| `pages` | No | Number of pages to fetch, 1-15 (default: 1). Each page returns up to 20 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `users` | array | Array of matching users |
| `users[].user_id` | string | User ID |
| `users[].full_name` | string | Display name |
| `users[].username` | string | Xiaohongshu ID |
| `users[].profile_pic_url` | string | Profile picture URL |
| `users[].url` | string | Profile URL |
| `users[].followers` | integer | Number of followers |
| `users[].is_verified` | boolean | Whether the account is verified |
| `users[].verification_type` | string | Type of verification (`individual` or `business`) |
| `has_next_page` | boolean | Whether more results are available |
| `query` | string | Search keyword |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/xiaohongshu/users?query=%E5%92%96%E5%95%A1" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/xiaohongshu/users",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "咖啡"}
)
print(response.json())
```

## Example Response

```json
{
  "users": [
    {
      "user_id": "6372e971000000001f01caed",
      "full_name": "甜心至尊精品咖啡",
      "username": "27760704159",
      "profile_pic_url": "https://sns-avatar-qc.xhscdn.com/avatar/1040g2jo31ohnruq36g005orit5onrindehupf20?imageView2/2/w/360/format/webp",
      "url": "https://www.xiaohongshu.com/user/profile/6372e971000000001f01caed",
      "followers": 19000,
      "is_verified": true,
      "verification_type": "business"
    },
    {
      "user_id": "5b5c2d084eacab026b7143c5",
      "full_name": "白房子咖啡",
      "username": "27762625426",
      "profile_pic_url": "https://sns-avatar-qc.xhscdn.com/avatar/1040g2jo30r3lnv001m004a7jurmgggu573sanqg?imageView2/2/w/360/format/webp",
      "url": "https://www.xiaohongshu.com/user/profile/5b5c2d084eacab026b7143c5",
      "followers": 149000,
      "is_verified": true,
      "verification_type": "business"
    }
  ],
  "has_next_page": true,
  "query": "咖啡",
  "pages": 1,
  "count": 20
}
```
