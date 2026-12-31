# Douyin User Profile

Get a Douyin user's profile by profile URL or sec_uid. Returns the username, display name, bio, profile picture, followers, following, total likes, number of videos and IP location.

## Endpoint

```
GET /v1/douyin/user
```

**Price:** $0.005 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `url` | Yes | Douyin profile URL or sec_uid (e.g. `MS4wLjABAAAAbmPi7D_jA3RTRXdvcraKs7o6R7iKW6L892ZB8iX91yUKv6hjhLPI_z8Hcr_1LPN_`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `user` | object | The user |
| `user.sec_uid` | string | Douyin secondary user ID (sec_uid) |
| `user.user_id` | string | Douyin user ID |
| `user.username` | string | Douyin username |
| `user.short_id` | string | Numeric Douyin short ID |
| `user.full_name` | string | Display name |
| `user.biography` | string | Profile bio |
| `user.profile_pic_url` | string | URL to profile picture |
| `user.profile_pic_url_hd` | string | URL to high-resolution profile picture |
| `user.followers` | integer | Number of followers |
| `user.following` | integer | Number of accounts followed |
| `user.likes` | integer | Total likes received |
| `user.video_count` | integer | Number of videos posted |
| `user.ip_location` | string | IP location as displayed on the profile |
| `user.age` | integer | Age shown on the profile |
| `user.gender` | integer | Gender on the profile, as a numeric code |
| `user.is_private` | boolean | Whether the account is private |
| `user.is_live` | boolean | Whether the user is live streaming now |
| `user.playlist_count` | integer | Number of playlists on the profile |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/douyin/user?url=MS4wLjABAAAAbmPi7D_jA3RTRXdvcraKs7o6R7iKW6L892ZB8iX91yUKv6hjhLPI_z8Hcr_1LPN_" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/douyin/user",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "MS4wLjABAAAAbmPi7D_jA3RTRXdvcraKs7o6R7iKW6L892ZB8iX91yUKv6hjhLPI_z8Hcr_1LPN_"}
)
print(response.json())
```

## Example Response

```json
{
  "user": {
    "sec_uid": "MS4wLjABAAAAbmPi7D_jA3RTRXdvcraKs7o6R7iKW6L892ZB8iX91yUKv6hjhLPI_z8Hcr_1LPN_",
    "user_id": "1429841744237453",
    "username": "yibei180",
    "short_id": "0",
    "full_name": "一百八一杯",
    "biography": "酒不是什么好东西，但该死的它真迷人……",
    "profile_pic_url": "https://p3-pc.douyinpic.com/aweme/100x100/aweme-avatar/tos-cn-avt-0015_83cb667b9268b7bbb177f0ba33b06dac.jpeg?from=2956013662",
    "profile_pic_url_hd": "https://p3-pc.douyinpic.com/aweme/1080x1080/aweme-avatar/tos-cn-avt-0015_83cb667b9268b7bbb177f0ba33b06dac.jpeg?from=2956013662",
    "followers": 2653349,
    "following": 47,
    "likes": 20948720,
    "video_count": 506,
    "ip_location": "IP属地：北京",
    "age": 44,
    "gender": 0,
    "is_private": false,
    "is_live": false,
    "playlist_count": 1
  }
}
```
