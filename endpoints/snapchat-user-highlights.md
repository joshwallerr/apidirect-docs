# Snapchat User Highlights

Get the highlights on a public Snapchat profile by username. Returns curated highlights with each snap's media, and Spotlight highlights with views, likes, comments and shares.

## Endpoint

```
GET /v1/snapchat/user/highlights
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
| `username` | Yes | Snapchat username (e.g. kyliejenner) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `username` | string | Snapchat username |
| `curated_highlights` | array | Array of curated highlights on the profile |
| `curated_highlights[].story_id` | string | Story ID of the highlight |
| `curated_highlights[].highlight_id` | string | Highlight ID |
| `curated_highlights[].title` | string | Highlight title |
| `curated_highlights[].thumbnail` | string | Thumbnail URL |
| `curated_highlights[].video_preview_url` | string | Preview video URL |
| `curated_highlights[].url` | string | Highlight URL |
| `curated_highlights[].date` | string | Date and time posted (UTC) |
| `curated_highlights[].snap_count` | integer | Number of snaps |
| `curated_highlights[].snaps` | array | Array of snaps in the highlight |
| `curated_highlights[].snaps[].snap_index` | integer | Position of the snap, from 0 |
| `curated_highlights[].snaps[].snap_id` | string | Snap ID |
| `curated_highlights[].snaps[].media_type` | string | `image` or `video` |
| `curated_highlights[].snaps[].media_url` | string | Media URL |
| `curated_highlights[].snaps[].media_preview_url` | string | Preview image URL |
| `curated_highlights[].snaps[].duration_ms` | integer | Display time in milliseconds, for image snaps |
| `spotlight_highlights` | array | Array of Spotlight highlights on the profile |
| `spotlight_highlights[].story_id` | string | Spotlight story ID |
| `spotlight_highlights[].title` | string | Video title |
| `spotlight_highlights[].thumbnail` | string | Thumbnail URL |
| `spotlight_highlights[].video_preview_url` | string | Preview video URL |
| `spotlight_highlights[].url` | string | Spotlight video URL |
| `spotlight_highlights[].date` | string | Date and time posted (UTC) |
| `spotlight_highlights[].views` | integer | Number of views |
| `spotlight_highlights[].shares` | integer | Number of shares |
| `spotlight_highlights[].comments` | integer | Number of comments |
| `spotlight_highlights[].likes` | integer | Number of likes |
| `spotlight_highlights[].snap_count` | integer | Number of snaps |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/snapchat/user/highlights?username=kyliejenner" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/snapchat/user/highlights",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "kyliejenner"}
)
print(response.json())
```

## Example Response

```json
{
  "username": "kyliejenner",
  "curated_highlights": [
    {
      "story_id": "67a0cfc6-75e3-4bfb-b45e-952229bf4150",
      "highlight_id": "67a0cfc6-75e3-4bfb-b45e-952229bf4150",
      "title": "summer ☀️",
      "thumbnail": "https://cf-st.sc-cdn.net/d/8GPPhGGZ3UdpHSukk2ytV.410?mo=GjcaFjIBBDoBfUIGCPbHsc0GSAJQXmABcAFQxQFaEERmTGFyZ2VUaHVtYm5haWyiAQcImgMiAhIA&uc=94",
      "video_preview_url": null,
      "url": "https://www.snapchat.com/@kyliejenner/highlight/67a0cfc6-75e3-4bfb-b45e-952229bf4150",
      "date": "2026-03-07 17:43:53",
      "snap_count": 56,
      "snaps": [
        {
          "snap_index": 1,
          "snap_id": "2c09f9d9-e21d-48af-8ff8-f4acadd68499",
          "media_type": "image",
          "media_url": "https://cf-st.sc-cdn.net/d/8H6YG7KAVHsBzuq39f3tN.400?mo=Gk0aDjIBBDoBfUgCUF5gAXABUMEBWhBQdWJsaWNJbWFnZVN0b3J5ogERCJADIgwKCEIGCPXHsc0GEgCiAREI5wciDAoIQgYI88exzQYSAA%3D%3D&uc=94",
          "media_preview_url": null,
          "duration_ms": 7000
        },
        {
          "snap_index": 2,
          "snap_id": "71cc95db-909c-4510-98f4-8f1fef8d0105",
          "media_type": "image",
          "media_url": "https://cf-st.sc-cdn.net/d/UDZCIiikdhUHflzrhS84G.400?mo=Gk8aDDIBBDoBfVBeYAFwAVDBAVoQUHVibGljSW1hZ2VTdG9yeaIBEwiQAyIOCgpCBgj0x7HNBkgCEgCiARMI5wciDgoKQgYI88exzQZIAxIA&uc=94",
          "media_preview_url": null,
          "duration_ms": 7000
        }
      ]
    }
  ],
  "spotlight_highlights": [
    {
      "story_id": "W7_EDlXWTBiXAEEniNoMPwAAYcWVmcHNqb2p5AaEEYCyMAaEEX5T1AAAAAQ",
      "title": "King Kylie's Morning Wake-Up Call with Megaphone & Music",
      "thumbnail": "https://cf-st.sc-cdn.net/a/lBE4oMN8tLXU6nrzydPz5.256.IRZXSOY?mo=GkYaCTIBAUgCUC5gAVCgAVoQRGZMYXJnZVRodW1ibmFpbKIBEAiAAiILEgAqB0lSWlhTT1miARAImgoiCxIAKgdJUlpYU09Z&uc=46",
      "video_preview_url": "https://cf-st.sc-cdn.net/d/fP2DrQyUjHVZgWhE7sNy8.27.IRZXSOY?mo=GmAaCTIBBEgCUC5gAVCiAVoQU3BvdGxpZ2h0U2hhcmluZ6IBOAgbEicKJQjQvucBIAEwnAQ4wAdAAUoOCgl-KiMgHx4jLSoQ9ANQ3tECaAIiCxIAKgdJUlpYU09ZkAPe0QI%3D&uc=46",
      "url": "https://www.snapchat.com/@kyliejenner/spotlight/W7_EDlXWTBiXAEEniNoMPwAAYcWVmcHNqb2p5AaEEYCyMAaEEX5T1AAAAAQ",
      "date": "2026-10-04 00:45:35",
      "views": 96864,
      "shares": 68,
      "comments": 341,
      "likes": 3949,
      "snap_count": 0
    },
    {
      "story_id": "W7_EDlXWTBiXAEEniNoMPwAAYZWlsa25xZHJpAaDReu8GAaDReozIAAAAAQ",
      "title": "Kylie Jenner & Daughter's Cozy Nighttime Routine | Get Ready With Us",
      "thumbnail": "https://cf-st.sc-cdn.net/d/kZfX0TMVEFNAuPlye1Fst.1400.IRZXSOY?mo=GkYaCTIBBEgEUC5gAVClAloQRGZMYXJnZVRodW1ibmFpbKIBEAj4CiILEgAqB0lSWlhTT1miARAIlgsiCxIAKgdJUlpYU09Z&uc=46",
      "video_preview_url": "https://cf-st.sc-cdn.net/d/kZfX0TMVEFNAuPlye1Fst.27.IRZXSOY?mo=GmEaCTIBBEgCUC5gAVCiAVoQU3BvdGxpZ2h0U2hhcmluZ6IBOQgbEigKJgj1xrQDIAEwnAQ4wAdAAUoPCgrNAVtbV2tCNDA0EPQDUJD6AmgCIgsSACoHSVJaWFNPWZADkPoC&uc=46",
      "url": "https://www.snapchat.com/@kyliejenner/spotlight/W7_EDlXWTBiXAEEniNoMPwAAYZWlsa25xZHJpAaDReu8GAaDReozIAAAAAQ",
      "date": "2026-09-24 03:34:24",
      "views": 244434,
      "shares": 288,
      "comments": 420,
      "likes": 6669,
      "snap_count": 0
    }
  ]
}
```
