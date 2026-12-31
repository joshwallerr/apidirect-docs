# Xiaohongshu User Profile

Get a Xiaohongshu user by profile URL or user ID. Returns display name, bio, followers, following, likes and saves received, number of notes, IP location and verification.

## Endpoint

```
GET /v1/xiaohongshu/user
```

**Price:** $0.017 per request
**Free tier:** 20 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.017 |
| 10,001 to 50,000 | $0.0145 |
| 50,001 to 250,000 | $0.012 |
| 250,001 to 1,000,000 | $0.01 |
| Over 1,000,000 | $0.007 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `url` | Yes | Profile URL or user ID (e.g. `5c65661700000000100130cf`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `user` | object | The user |
| `user.user_id` | string | User ID |
| `user.full_name` | string | Display name |
| `user.username` | string | Xiaohongshu ID |
| `user.url` | string | Profile URL |
| `user.biography` | string | Profile bio |
| `user.followers` | integer | Number of followers |
| `user.following` | integer | Number of accounts the user follows |
| `user.likes_and_saves` | integer | Total likes and saves the user's notes have received |
| `user.note_count` | integer | Number of notes published |
| `user.gender` | integer | Gender code (`0`, `1` or `2`) |
| `user.ip_location` | string | IP location, as a province or city in China, or a country |
| `user.profile_pic_url` | string | Profile picture URL |
| `user.is_verified` | boolean | Whether the account is verified |
| `user.likes` | integer | Number of likes the user's notes have received |
| `user.saves` | integer | Number of saves the user's notes have received |
| `user.verification_type` | string | Type of verification (`individual` or `business`) |
| `user.verification_description` | string | Verification text on the profile, such as a company name |
| `user.tags` | array | Labels shown on the profile |
| `user.real_name_info` | string | Real-name information shown on the profile |
| `user.location` | string | Location shown on the profile |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/xiaohongshu/user?url=5c65661700000000100130cf" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/xiaohongshu/user",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "5c65661700000000100130cf"}
)
print(response.json())
```

## Example Response

```json
{
  "user": {
    "user_id": "5c65661700000000100130cf",
    "full_name": "NIKE",
    "username": "",
    "url": "https://www.xiaohongshu.com/user/profile/5c65661700000000100130cf?xsec_token=YBX5ms6Hs_2CiJTgZj_9XcYKftdvw7Bdmw_7qWY6AIfD4%3D",
    "biography": "💁🏻‍♀️分享各种运动体验\n💓一起享受健康生活\n\n🏃‍♀️跑步｜🏋️‍♀️健身｜🧘‍♀️瑜伽｜💃街舞｜💅好物｜⛺️户外",
    "followers": 323148,
    "following": 37,
    "likes_and_saves": 1494109,
    "note_count": 1786,
    "gender": 2,
    "ip_location": "上海",
    "profile_pic_url": "https://sns-avatar-qc.xhscdn.com/avatar/1040g2jo317afvkjmka005n35cobk2c6fblabqa8?imageView2/2/w/540/format/webp",
    "is_verified": true,
    "likes": 1247860,
    "saves": 246249,
    "verification_type": "business",
    "verification_description": "耐克体育（中国）有限公司",
    "tags": null,
    "real_name_info": null,
    "location": null
  }
}
```
