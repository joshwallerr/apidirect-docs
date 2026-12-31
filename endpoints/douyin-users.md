# Douyin User Search

Search Douyin users by keyword. Returns each user's display name, profile picture, followers, total likes, number of videos and sec_uid.

## Endpoint

```
GET /v1/douyin/users
```

**Price:** $0.005 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | Yes | Search keyword |
| `pages` | No | Number of pages to fetch, 1-10 (default: 1). Each page returns up to 30 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `users` | array | Array of matching users |
| `users[].sec_uid` | string | Douyin secondary user ID (sec_uid) |
| `users[].full_name` | string | Display name |
| `users[].profile_pic_url` | string | URL to profile picture |
| `users[].followers` | integer | Number of followers |
| `users[].likes` | integer | Total likes received |
| `users[].video_count` | integer | Number of videos posted |
| `has_next_page` | boolean | Whether more results are available |
| `query` | string | Search keyword |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/douyin/users?query=%E5%92%96%E5%95%A1" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/douyin/users",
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
      "sec_uid": "MS4wLjABAAAAstr32_WJilxxlkNdlvt_WowyYp5W0SfORT3dwByTSk4",
      "full_name": "咖啡",
      "profile_pic_url": "https://p3.douyinpic.com/aweme/100x100/aweme-avatar/tos-cn-avt-0015_096235bd21a9ced431dde7cf8ad8210a.jpeg?from=2956013662",
      "followers": 2747487,
      "likes": 20388487,
      "video_count": 381
    },
    {
      "sec_uid": "MS4wLjABAAAAq1VL1oCVXWHd3kVThQQ0XjY4pvAvZymxK__vn1kT8Ao",
      "full_name": "Sharon迪辣",
      "profile_pic_url": "https://p3.douyinpic.com/aweme/100x100/aweme-avatar/tos-cn-avt-0015_663b769ff19b623d9e5d99ec3d4cf4b8.jpeg?from=2956013662",
      "followers": 2012381,
      "likes": 42798196,
      "video_count": 17
    }
  ],
  "has_next_page": true,
  "query": "咖啡",
  "pages": 1,
  "count": 30
}
```
