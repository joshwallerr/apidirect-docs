# Xiaohongshu User Following

Get the accounts a Xiaohongshu user follows, by profile URL or user ID. Returns display name, user ID, profile URL, profile picture, bio and verification for each account.

## Endpoint

```
GET /v1/xiaohongshu/user/following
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
| `url` | Yes | Profile URL or user ID (e.g. `5ca3aa47000000001001bc3d`) |
| `pages` | No | Number of pages to fetch, 1-10 (default: 1). Each page returns up to 20 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `following` | array | Array of accounts the user follows |
| `following[].user_id` | string | User ID |
| `following[].full_name` | string | Display name |
| `following[].profile_pic_url` | string | Profile picture URL |
| `following[].url` | string | Profile URL |
| `following[].biography` | string | Profile bio |
| `following[].is_verified` | boolean | Whether the account is verified |
| `following[].verification_type` | string | Type of verification (`individual` or `business`) |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/xiaohongshu/user/following?url=5ca3aa47000000001001bc3d" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/xiaohongshu/user/following",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "5ca3aa47000000001001bc3d"}
)
print(response.json())
```

## Example Response

```json
{
  "following": [
    {
      "user_id": "67bbeb77000000000d00a479",
      "full_name": "蓝莓爷爷",
      "profile_pic_url": "https://sns-avatar-qc-ae.rednotecdn.com/avatar/1040g2jo328m84kc9ii6g5ptrtdrj993ps25p04g?imageView2/2/w/120/format/jpg",
      "url": "https://www.xiaohongshu.com/user/profile/67bbeb77000000000d00a479",
      "biography": "还没有简介",
      "is_verified": null,
      "verification_type": null
    },
    {
      "user_id": "5da6c41c000000000100b4a0",
      "full_name": "重庆庆游导游瑶瑶",
      "profile_pic_url": "https://sns-avatar-qc-ae.rednotecdn.com/avatar/1040g2jo32852n1c970eg5nd6oge09d50kd8o2ng?imageView2/2/w/120/format/jpg",
      "url": "https://www.xiaohongshu.com/user/profile/5da6c41c000000000100b4a0",
      "biography": "还没有简介",
      "is_verified": true,
      "verification_type": "business"
    }
  ],
  "has_next_page": true,
  "pages": 1,
  "count": 20
}
```
