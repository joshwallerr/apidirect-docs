# Xiaohongshu User Followers

Get the followers of a Xiaohongshu user by profile URL or user ID. Returns display name, user ID, profile URL, profile picture, follower count and number of notes for each follower.

## Endpoint

```
GET /v1/xiaohongshu/user/followers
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
| `url` | Yes | Profile URL or user ID (e.g. `5c65661700000000100130cf`) |
| `pages` | No | Number of pages to fetch, 1-16 (default: 1). Each page returns up to 20 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `followers` | array | Array of the user's followers |
| `followers[].user_id` | string | User ID |
| `followers[].full_name` | string | Display name |
| `followers[].profile_pic_url` | string | Profile picture URL |
| `followers[].url` | string | Profile URL |
| `followers[].followers` | integer | Number of followers the follower has |
| `followers[].note_count` | integer | Number of notes published |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/xiaohongshu/user/followers?url=5c65661700000000100130cf" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/xiaohongshu/user/followers",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "5c65661700000000100130cf"}
)
print(response.json())
```

## Example Response

```json
{
  "followers": [
    {
      "user_id": "5fbc81ff0000000001003479",
      "full_name": "小红薯5FBD8152",
      "profile_pic_url": "https://sns-avatar-qc-ae.rednotecdn.com/avatar/5fbc83396fc7700001fbab84.jpg?imageView2/2/w/80/format/jpg",
      "url": "https://www.xiaohongshu.com/user/profile/5fbc81ff0000000001003479",
      "followers": 5,
      "note_count": 2
    },
    {
      "user_id": "66ed9a6c000000001d021d55",
      "full_name": "尔观晨寂",
      "profile_pic_url": "https://sns-avatar-qc-ae.rednotecdn.com/avatar/1040g2jo328ssrj6dic005pndj9m7c7al5vrplqo?imageView2/2/w/80/format/jpg",
      "url": "https://www.xiaohongshu.com/user/profile/66ed9a6c000000001d021d55",
      "followers": 474,
      "note_count": 30
    }
  ],
  "has_next_page": true,
  "pages": 1,
  "count": 20
}
```
