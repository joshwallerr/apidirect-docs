# Snapchat Trending Spotlight

Get the Spotlight videos trending on Snapchat right now. Returns each video's URL, thumbnail, preview video, creator, views, likes, comments and shares.

## Endpoint

```
GET /v1/snapchat/trending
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

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `videos` | array | Array of trending Spotlight videos |
| `videos[].story_id` | string | Spotlight story ID |
| `videos[].url` | string | Spotlight video URL |
| `videos[].thumbnail` | string | Thumbnail URL |
| `videos[].video_preview_url` | string | Preview video URL |
| `videos[].views` | integer | Number of views |
| `videos[].shares` | integer | Number of shares |
| `videos[].comments` | integer | Number of comments |
| `videos[].likes` | integer | Number of likes |
| `videos[].author` | string | Creator's username |
| `videos[].author_name` | string | Creator's display name |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/snapchat/trending" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/snapchat/trending",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "videos": [
    {
      "story_id": "W7_EDlXWTBiXAEEniNoMPwAAYZGlja2dkbGRiAaJf3VvNAaJf3SYaAAAAAA",
      "url": "https://www.snapchat.com/@jazzpreetbs/spotlight/W7_EDlXWTBiXAEEniNoMPwAAYZGlja2dkbGRiAaJf3VvNAaJf3SYaAAAAAA",
      "thumbnail": "https://bolt-gcdn.sc-cdn.net/4/qUM4OBLTyVIkVhbnE9GZg.256.IRZXSOY?mo=GlIaCTIBflAuYAFoDVCgAVoQRGZMYXJnZVRodW1ibmFpbKIBFgiAAiIRCgRIAmgNEgAqB0lSWlhTT1miARYImgoiEQoESANoDRIAKgdJUlpYU09Z&uc=46",
      "video_preview_url": "https://bolt-gcdn.sc-cdn.net/bk/qUM4OBLTyVIkVhbnE9GZg.27.IRZXSOY?mo=GmMaCzIBV0gCUC5gAWgNUKIBWhBTcG90bGlnaHRTaGFyaW5nogE6CBsSJQojCKHdMSABMJwEOMAHQAFKDgoJUCswLSwwNjMuEPQDUIhAaAIiDwoCaA0SACoHSVJaWFNPWZADiEA%3D&uc=46",
      "views": 13791214,
      "shares": 103932,
      "comments": 3260,
      "likes": 50311,
      "author": "jazzpreetbs",
      "author_name": "Jaspreet Sohi"
    },
    {
      "story_id": "W7_EDlXWTBiXAEEniNoMPwAAYZHljeHp0cXJrAZ5cwvr2AZ5cwq33AAAAAQ",
      "url": "https://www.snapchat.com/@jemmacrawford14/spotlight/W7_EDlXWTBiXAEEniNoMPwAAYZHljeHp0cXJrAZ5cwvr2AZ5cwq33AAAAAQ",
      "thumbnail": "https://bolt-gcdn.sc-cdn.net/y/QkiriG8D2AFACkzg56EVn.256.IRZXSOY?mo=GkYaCTIBeEgCUC5gAVCgAVoQRGZMYXJnZVRodW1ibmFpbKIBEAiAAiILEgAqB0lSWlhTT1miARAImgoiCxIAKgdJUlpYU09Z&uc=46",
      "video_preview_url": "https://bolt-gcdn.sc-cdn.net/y/QkiriG8D2AFACkzg56EVn.27.IRZXSOY?mo=Gl0aCTIBeEgCUC5gAVCiAVoQU3BvdGxpZ2h0U2hhcmluZ6IBNggbEiUKIwiP_kwgATCcBDjAB0ABSg4KCXRMR1BYW0tVUhD0A1CEOWgCIgsSACoHSVJaWFNPWZADhDk%3D&uc=46",
      "views": 32563541,
      "shares": 11309,
      "comments": 3165,
      "likes": 163117,
      "author": "jemmacrawford14",
      "author_name": "Jemma"
    }
  ],
  "count": 23
}
```
