# TikTok Top Ads Search

Search the top ads in the TikTok Creative Center by keyword and time period. Returns each ad's caption, brand, likes, click-through rate ranking, budget level, industry, objective, cover image and video URLs.

## Endpoint

```
GET /v1/tiktok/ads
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
| `query` | No | Search keyword |
| `period` | No | Time period in days: 7, 30, 180 (default) |
| `pages` | No | Number of pages to fetch, 1-16 (default: 1). Each page returns up to 20 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `ads` | array | Array of matching ads |
| `ads[].ad_id` | string | TikTok ad ID |
| `ads[].title` | string | Ad caption |
| `ads[].brand_name` | string | Brand name |
| `ads[].likes` | integer | Number of likes |
| `ads[].ctr_top_share` | number | Click-through rate ranking as a fraction from 0 to 1 (e.g. `0.08` is the top 8% of ads) |
| `ads[].budget_level` | integer | Budget level: `0` (low), `1` (medium) or `2` (high) |
| `ads[].industry_key` | string | TikTok industry code (e.g. `label_14103000000`) |
| `ads[].objective_key` | string | Main campaign objective (e.g. `campaign_objective_reach`, `campaign_objective_conversion`) |
| `ads[].video_id` | string | ID of the ad's video file |
| `ads[].duration` | number | Video duration in seconds |
| `ads[].cover` | string | Video cover image URL |
| `ads[].video_urls` | object | Video URLs by resolution (`360p`, `480p`, `540p`, `720p`, `1080p`) |
| `ads[].width` | integer | Video width in pixels |
| `ads[].height` | integer | Video height in pixels |
| `total` | integer | Total number of matching ads |
| `has_next_page` | boolean | Whether more results are available |
| `query` | string | Echo of the search query |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tiktok/ads?query=skincare&period=180" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tiktok/ads",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "skincare", "period": "180"}
)
print(response.json())
```

## Example Response

```json
{
  "ads": [
    {
      "ad_id": "7672376342286483477",
      "title": "Microneedling at Home: Start Skincare Journey Now",
      "brand_name": "Qure Skincare",
      "likes": 14,
      "ctr_top_share": 0.01,
      "budget_level": 1,
      "industry_key": "label_14109000000",
      "objective_key": "campaign_objective_conversion",
      "video_id": "v14033g50000d9ss4lvog65u49q4qh3g",
      "duration": 57.445,
      "cover": "https://p16-common-sign.tiktokcdn.com/tos-alisg-p-0051c001-sg/oUGdcI4ESgC8vLCGEoee3EeV61TcCbAinUQ4AD~tplv-noop.image?dr=18692&refresh_token=47c4ade2&x-expires=1798617216&x-signature=yJd%2FBcxOCS0SRZcD4ZXE76yiljw%3D&t=9276707c&ps=14f1eb3e&shp=9e36835a&shcp=317596d8&idc=my&VideoID=v14033g50000d9ss4lvog65u49q4qh3g",
      "video_urls": {
        "1080p": "https://v16m-default.tiktokcdn.com/403c09d3ba6f03050c6543557db8bfee/6b34b880/video/tos/alisg/tos-alisg-ve-0051c001-sg/okwO1AE9EQBnwkAFItZBAcM5toijmPAiHcb3fN/?a=0&bti=NTU4QDM1NGA%3D&&bt=4022&ft=cApXJCz7ThWHCJNk9GZmo0P&mime_type=video_mp4&rc=OGY7NzUzZ2g0NWdmM2g5NEBpams3PHg5cm92PDMzODYzNEBfNGIuNS0wXjYxMTFgLTMyYSMwbm4xMmRzMXBhLS1kMDFzcw%3D%3D&vvpl=1&l=20261230095237C68F7D2C41CB5994158F&btag=e07088000",
        "360p": "https://v16m-default.tiktokcdn.com/c9fb3597005950179316dfa59e03b9bb/6b34b880/video/tos/alisg/tos-alisg-ve-51c799-sg/oM4EIot3FBAhwME1WOi9Am1QFBnwAAIPEkf85i/?a=0&bti=NTU4QDM1NGA%3D&&bt=619&ft=cApXJCz7ThWHCJNk9GZmo0P&mime_type=video_mp4&rc=NGY7Omg4PDNoOjdlaDw2OkBpams3PHg5cm92PDMzODYzNEBhYGM0LzReNjExY2FjMGA1YSMwbm4xMmRzMXBhLS1kMDFzcw%3D%3D&vvpl=1&l=20261230095237C68F7D2C41CB5994158F&btag=e07088000",
        "480p": "https://v16m-default.tiktokcdn.com/c766c5b5b60886bfdf2093c6f4dbe177/6b34b880/video/tos/alisg/tos-alisg-ve-0051c001-sg/oQFmBiwkI31QnsBiEA5xAoiGMPt6wAfO92ABEF/?a=0&bti=NTU4QDM1NGA%3D&&bt=964&ft=cApXJCz7ThWHCJNk9GZmo0P&mime_type=video_mp4&rc=ODVmaDU6Z2ZnODk8ZWg6M0Bpams3PHg5cm92PDMzODYzNEAxYWJeYDUuXi0xMmIuLS8uYSMwbm4xMmRzMXBhLS1kMDFzcw%3D%3D&vvpl=1&l=20261230095237C68F7D2C41CB5994158F&btag=e07088000",
        "540p": "https://v16m-default.tiktokcdn.com/01f180558c30e711323f838d5aa1ad4f/6b34b880/video/tos/alisg/tos-alisg-ve-0051c001-sg/ogA9w1qNfAAAQMBFBho5E3Ewkim7OPCJnoiIAt/?a=0&bti=NTU4QDM1NGA%3D&&bt=1377&ft=cApXJCz7ThWHCJNk9GZmo0P&mime_type=video_mp4&rc=M2Y8Njw5Mzs0ZTw7aDc3OEBpams3PHg5cm92PDMzODYzNEAxLV8uL2E1XjAxLy1hNWAyYSMwbm4xMmRzMXBhLS1kMDFzcw%3D%3D&vvpl=1&l=20261230095237C68F7D2C41CB5994158F&btag=e07088000",
        "720p": "https://v16m-default.tiktokcdn.com/78228783c54b4d53143a21a2c7e2e5fc/6b34b880/video/tos/alisg/tos-alisg-ve-0051c001-sg/oIwBJitBwAOAkEnifq1mAQA9I35MiPEIOFFV5o/?a=0&bti=NTU4QDM1NGA%3D&&bt=2090&ft=cApXJCz7ThWHCJNk9GZmo0P&mime_type=video_mp4&rc=ZGhlaWg2ZzMzPDc8ODo5ZkBpams3PHg5cm92PDMzODYzNEBjMDE0MGIzXzQxYmEwXmA2YSMwbm4xMmRzMXBhLS1kMDFzcw%3D%3D&vvpl=1&l=20261230095237C68F7D2C41CB5994158F&btag=e07088000"
      },
      "width": 720,
      "height": 1280
    }
  ],
  "total": 319,
  "has_next_page": true,
  "query": "skincare",
  "pages": 1,
  "count": 11
}
```
