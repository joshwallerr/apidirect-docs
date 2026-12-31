# TikTok Ad Details

Get one of TikTok's top ads by Creative Center URL or ad ID. Returns the caption, likes, comments, shares, click-through rate ranking, budget level, industry, objectives, countries, landing page and video URLs.

## Endpoint

```
GET /v1/tiktok/ad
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
| `url` | Yes | TikTok Creative Center ad URL or ad ID (e.g. `7598882984423931912`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `ad` | object | The ad |
| `ad.ad_id` | string | TikTok ad ID |
| `ad.title` | string | Ad caption |
| `ad.likes` | integer | Number of likes |
| `ad.ctr_top_share` | number | Click-through rate ranking as a fraction from 0 to 1 (e.g. `0.08` is the top 8% of ads) |
| `ad.budget_level` | integer | Budget level: `0` (low), `1` (medium) or `2` (high) |
| `ad.industry_key` | string | TikTok industry code (e.g. `label_14103000000`) |
| `ad.objective_key` | string | Main campaign objective (e.g. `campaign_objective_reach`, `campaign_objective_conversion`) |
| `ad.video_id` | string | ID of the ad's video file |
| `ad.duration` | number | Video duration in seconds |
| `ad.cover` | string | Video cover image URL |
| `ad.video_urls` | object | Video URLs by resolution (`360p`, `480p`, `540p`, `720p`, `1080p`) |
| `ad.width` | integer | Video width in pixels |
| `ad.height` | integer | Video height in pixels |
| `ad.comments` | integer | Number of comments |
| `ad.shares` | integer | Number of shares |
| `ad.countries` | array | Countries the ad is delivered in, as 2-letter codes |
| `ad.objectives` | array | All campaign objectives of the ad (e.g. `campaign_objective_reach`) |
| `ad.landing_page_url` | string | Landing page URL |
| `ad.source` | string | Where the ad was created (e.g. `TikTok Ads Manager`, `Others`) |
| `ad.has_voice_over` | boolean | Whether the video has a voice-over |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tiktok/ad?url=7598882984423931912" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tiktok/ad",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "7598882984423931912"}
)
print(response.json())
```

## Example Response

```json
{
  "ad": {
    "ad_id": "7598882984423931912",
    "title": "colibri skincare ist jetzt bei Rossmann erhältlich.",
    "likes": 803,
    "ctr_top_share": 0.97,
    "budget_level": 2,
    "industry_key": "label_14103000000",
    "objective_key": "campaign_objective_reach",
    "video_id": "v10033g50000d5qarunog65g1243r9e0",
    "duration": 27.969,
    "cover": "https://p16-common-sign.tiktokcdn.com/tos-useast2a-p-0051c799-euttp/ospdjgSWQPK4B7EDI64pWBASDNFfrQfRPgBD3E~tplv-noop.image?dr=18692&refresh_token=f2452371&x-expires=1798617187&x-signature=PFaXMqLQn6AGFNTvBeBQdegCZjw%3D&t=9276707c&ps=14f1eb3e&shp=9e36835a&shcp=317596d8&idc=my&VideoID=v10033g50000d5qarunog65g1243r9e0",
    "video_urls": {
      "1080p": "https://v16m-default.tiktokcdn.com/f7fcfd17b0b5fefd359c631eeefbfd93/6b34b863/video/tos/useast2a/tos-useast2a-ve-0051c799-euttp/o8QiCLNAi0A4aahIX8v5QnBAEYzESXTqgUrIQ/?a=0&bti=NTU4QDM1NGA%3D&&bt=4070&ft=cApXJCz7ThWHLJNk9GZmo0P&mime_type=video_mp4&rc=OmdnOjVnN2czOzhlODQ0OUBpMzw2NWo5cnhkODMzODYzNEA1YDUzY14xNS4xNTAuNS0xYSNibzEuMmRrb25hLS1kMC1zcw%3D%3D&vvpl=1&l=2026123009524071A3F8C8A6B82A041F29&btag=e070b8000",
      "360p": "https://v16m-default.tiktokcdn.com/019147828bd7e586c9a3fbe1da50d811/6b34b863/video/tos/useast2a/tos-useast2a-ve-0051c799-euttp/oIGxgeEIQDASej6fWUFgpFTm0Q6gXGAADCUbgx/?a=0&bti=NTU4QDM1NGA%3D&&bt=991&ft=cApXJCz7ThWHLJNk9GZmo0P&mime_type=video_mp4&rc=Ozg3OmYzNzM3aDk6NTQ8NUBpMzw2NWo5cnhkODMzODYzNEBiYzRfNV5eXzMxLS0tXi1gYSNibzEuMmRrb25hLS1kMC1zcw%3D%3D&vvpl=1&l=2026123009524071A3F8C8A6B82A041F29&btag=e070b8000",
      "480p": "https://v16m-default.tiktokcdn.com/009aec57b36a57a9f39b1cdaa057c31a/6b34b863/video/tos/useast2a/tos-useast2a-ve-0051c799-euttp/ocIgzTyQnBaAwAF4VQZ0vCIQiAXiaEqXUYS1L/?a=0&bti=NTU4QDM1NGA%3D&&bt=1582&ft=cApXJCz7ThWHLJNk9GZmo0P&mime_type=video_mp4&rc=NzZkNzlnPDppODY6OWhpOEBpMzw2NWo5cnhkODMzODYzNEA2X18tNDEzXy0xYzEtNi02YSNibzEuMmRrb25hLS1kMC1zcw%3D%3D&vvpl=1&l=2026123009524071A3F8C8A6B82A041F29&btag=e070b8000",
      "540p": "https://v16m-default.tiktokcdn.com/6f9fb025ff413a72b51d759bf5772b5e/6b34b863/video/tos/useast2a/tos-useast2a-ve-0051c799-euttp/o4AYJvGrTQX4qIH8AnEza0iQBScuLaQUiXvAg/?a=0&bti=NTU4QDM1NGA%3D&&bt=1886&ft=cApXJCz7ThWHLJNk9GZmo0P&mime_type=video_mp4&rc=aDg1Ozk1aWlpZjRoZmhpNEBpMzw2NWo5cnhkODMzODYzNEAtXmE0Mi40Xi4xYTE1NWFgYSNibzEuMmRrb25hLS1kMC1zcw%3D%3D&vvpl=1&l=2026123009524071A3F8C8A6B82A041F29&btag=e070b8000",
      "720p": "https://v16m-default.tiktokcdn.com/ca97dde5d84d245848428d650bdc959f/6b34b863/video/tos/useast2a/tos-useast2a-ve-0051c799-euttp/oIgpRADebUB6AeGSALLLeB6to6iG9IkAgNUSC5/?a=0&bti=NTU4QDM1NGA%3D&&bt=2705&ft=cApXJCz7ThWHLJNk9GZmo0P&mime_type=video_mp4&rc=OzNmMzw0ZTc3Ozo8NmVmOEBpMzw2NWo5cnhkODMzODYzNEBiX2BeXzRgNTMxYzRgNDUuYSNibzEuMmRrb25hLS1kMC1zcw%3D%3D&vvpl=1&l=2026123009524071A3F8C8A6B82A041F29&btag=e070b8000"
    },
    "width": 720,
    "height": 1280,
    "comments": 8,
    "shares": 7,
    "countries": [
      "DE"
    ],
    "objectives": [
      "campaign_objective_reach"
    ],
    "landing_page_url": "",
    "source": "TikTok Ads Manager",
    "has_voice_over": false
  }
}
```
