# Snapchat User Profile

Get a public Snapchat profile by username. Returns the display name, subscriber count, bio, website, verification badge, profile and cover images, related accounts, and whether the account has highlights, Spotlight highlights and lenses.

## Endpoint

```
GET /v1/snapchat/user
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
| `user` | object | The profile |
| `user.username` | string | Snapchat username |
| `user.full_name` | string | Display name |
| `user.account_type` | string | `public` or `personal` |
| `user.is_public_profile` | boolean | Whether it is a public profile |
| `user.subscriber_count` | integer | Number of subscribers |
| `user.website` | string | Website on the profile |
| `user.profile_pic_url` | string | Profile photo URL |
| `user.cover_image_url` | string | Cover image URL |
| `user.is_verified` | boolean | Whether the account is verified |
| `user.badge` | string | Badge shown on the profile (e.g. `star`) |
| `user.tier` | integer | Account tier (e.g. `3`) |
| `user.user_id` | string | Snapchat user ID |
| `user.business_profile_id` | string | Business profile ID |
| `user.has_curated_highlights` | boolean | Whether the account has curated highlights |
| `user.has_spotlight_highlights` | boolean | Whether the account has Spotlight highlights |
| `user.has_lenses` | boolean | Whether the account has published lenses |
| `user.age_gated` | boolean | Whether the profile is age-restricted |
| `user.created_at` | string | Date and time the public profile was created (UTC) |
| `user.updated_at` | string | Date and time the profile was last updated (UTC) |
| `user.url` | string | Profile URL |
| `user.related_accounts` | array | Array of related accounts |
| `user.related_accounts[].username` | string | Snapchat username |
| `user.related_accounts[].full_name` | string | Display name |
| `user.related_accounts[].profile_pic_url` | string | Profile photo URL |
| `user.related_accounts[].is_verified` | boolean | Whether the account is verified |
| `user.biography` | string | Profile bio |
| `user.address` | string | Address on the profile |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/snapchat/user?username=kyliejenner" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/snapchat/user",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "kyliejenner"}
)
print(response.json())
```

## Example Response

```json
{
  "user": {
    "username": "kyliejenner",
    "full_name": "King Kylie 👑",
    "account_type": "public",
    "is_public_profile": true,
    "subscriber_count": 28270200,
    "website": "kyliecosmetics.com",
    "profile_pic_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvaEJwN3Z0ZFl5NFVOeFpnWk04dXBYP2JvPUVna3lBUVJJQWxBWllBRSUzRCZ1Yz0yNQ._RS0,90_FMjpeg",
    "cover_image_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvakRGcnNVaW1ta2ZsamFPa1ZUTWVwP2JvPUVna3lBUVJJQWxBWllBRSUzRCZ1Yz0yNQ._RS0,1080_FMjpeg",
    "is_verified": true,
    "badge": "star",
    "tier": 3,
    "user_id": "7f445ef2-e1d3-4ef2-a235-a5aec8159168",
    "business_profile_id": "e9bcdb52-a5cc-4dea-88ac-8baa91a78345",
    "has_curated_highlights": true,
    "has_spotlight_highlights": true,
    "has_lenses": true,
    "age_gated": false,
    "created_at": "2019-05-22 18:01:50",
    "updated_at": "2026-11-11 18:46:02",
    "url": "https://www.snapchat.com/add/kyliejenner",
    "related_accounts": [
      {
        "username": "kimkardashian",
        "full_name": "Kim Kardashian",
        "profile_pic_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvUjlZUUE2a0xHQlV0SHMxSjZhYmZhP2JvPUVnMGFBQm9BTWdFRVNBSlFHV0FCJnVjPTI1._RS0,640_FMjpeg",
        "is_verified": true
      },
      {
        "username": "kendalljenner",
        "full_name": "Kendall Jenner",
        "profile_pic_url": "https://cf-st.sc-cdn.net/aps/bolt/aHR0cHM6Ly9jZi1zdC5zYy1jZG4ubmV0L2QvWW1tSUZkY2JlZTNrZVl5bVlQbEpxP2JvPUVnMGFBQm9BTWdFRVNBSlFDR0FCJnVjPTg._RS0,640_FMpng",
        "is_verified": true
      }
    ],
    "biography": null,
    "address": null
  }
}
```
