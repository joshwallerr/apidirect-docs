# Snapchat Spotlight Details

Get a Snapchat Spotlight video by URL or story ID. Returns the title, description, video file URL, thumbnail, dimensions, date posted, creator, views, likes, comments and shares.

## Endpoint

```
GET /v1/snapchat/spotlight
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
| `url` | Yes | Spotlight video URL or story ID |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `video` | object | The Spotlight video |
| `video.title` | string | Video title |
| `video.description` | string | Video description |
| `video.thumbnail` | string | Thumbnail URL |
| `video.video_url` | string | Video file URL |
| `video.date` | string | Date and time posted (UTC) |
| `video.width` | integer | Video width in pixels |
| `video.height` | integer | Video height in pixels |
| `video.author` | string | Creator's username |
| `video.author_name` | string | Creator's display name |
| `video.author_url` | string | Creator's profile URL |
| `video.views` | integer | Number of views |
| `video.shares` | integer | Number of shares |
| `video.comments` | integer | Number of comments |
| `video.likes` | integer | Number of likes |
| `video.story_id` | string | Spotlight story ID |
| `video.url` | string | Spotlight video URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/snapchat/spotlight?url=W7_EDlXWTBiXAEEniNoMPwAAYdGJjcGZyaW9xAaHTA7RKAaHTA7QtAAAAAA" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/snapchat/spotlight",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "W7_EDlXWTBiXAEEniNoMPwAAYdGJjcGZyaW9xAaHTA7RKAaHTA7QtAAAAAA"}
)
print(response.json())
```

## Example Response

```json
{
  "video": {
    "title": "Iva Renee Shares a Playful Moment with Her Dog",
    "description": "In this candid and heartwarming clip, Iva Renee is seen sharing a lighthearted moment with her dog. The playful interaction captures a genuine bond between pet and owner, set against the cozy backdrop of a home interior.",
    "thumbnail": "https://cf-st.sc-cdn.net/c/AFeXl5Gc6frTfr3OHPGgO.256.IRZXSOY?mo=GkYaCTIBA0gCUC5gAVCgAVoQRGZMYXJnZVRodW1ibmFpbKIBEAiAAiILEgAqB0lSWlhTT1miARAImgoiCxIAKgdJUlpYU09Z&uc=46",
    "video_url": "https://cf-st.sc-cdn.net/c/AFeXl5Gc6frTfr3OHPGgO.27.IRZXSOY?mo=Gl0aCTIBA0gCUC5gAVCiAVoQU3BvdGxpZ2h0U2hhcmluZ6IBNggbEiUKIwjP2CEgATCcBDjAB0ABSg4KCT8qMy8mIjI4NhD0A1CALWgCIgsSACoHSVJaWFNPWZADgC0%3D&uc=46",
    "date": "2026-11-13 03:46:37",
    "width": 540,
    "height": 960,
    "author": "ivastewart_2022",
    "author_name": "Iva Renee",
    "author_url": "https://www.snapchat.com/@ivastewart_2022",
    "views": 890212,
    "shares": 2959,
    "comments": 95,
    "likes": 5248,
    "story_id": "W7_EDlXWTBiXAEEniNoMPwAAYdGJjcGZyaW9xAaHTA7RKAaHTA7QtAAAAAA",
    "url": "https://www.snapchat.com/@ivastewart_2022/spotlight/W7_EDlXWTBiXAEEniNoMPwAAYdGJjcGZyaW9xAaHTA7RKAaHTA7QtAAAAAA"
  }
}
```
