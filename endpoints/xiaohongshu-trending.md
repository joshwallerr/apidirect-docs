# Xiaohongshu Trending Notes

Get the notes trending on Xiaohongshu now. Returns title, author, note URL, cover image and whether each note is a video.

## Endpoint

```
GET /v1/xiaohongshu/trending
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
| `pages` | No | Number of pages to fetch, 1-2 (default: 1). Each page returns up to 20 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `notes` | array | Array of notes |
| `notes[].note_id` | string | Note ID |
| `notes[].url` | string | Note URL |
| `notes[].title` | string | Note title |
| `notes[].author_name` | string | Author's display name |
| `notes[].is_video` | boolean | Whether the note is a video |
| `notes[].cover_image_url` | string | Cover image URL |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/xiaohongshu/trending" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/xiaohongshu/trending",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "notes": [
    {
      "note_id": "627b8dc70000000001026d9b",
      "url": "https://www.xiaohongshu.com/explore/627b8dc70000000001026d9b?xsec_token=ABa5IxEByyJh8NuudmY4dKOQwyybKMgZ-yxk_RK8H7xWU%3D&xsec_source=pc_feed",
      "title": "30min欢乐健身操➕附带拉伸｜收藏跟练",
      "author_name": "刘畊宏",
      "is_video": true,
      "cover_image_url": "https://sns-i27.rednotecdn.com/72f322a3-0845-3afe-aa12-54a0fd16c632?imageView2/2/w/540/format/jpg/q/75%7CimageMogr2/strip&redImage/frame/0"
    },
    {
      "note_id": "696f062f000000001a023ce4",
      "url": "https://www.xiaohongshu.com/explore/696f062f000000001a023ce4?xsec_token=ABVYsCPH6nDSzfPMkzJ9LhO6lk6DUUchCv-gjmGVMHe4s%3D&xsec_source=pc_feed",
      "title": "不是我说！唇釉届一物多用的神来了……",
      "author_name": "睡个回笼觉（穷鬼版）",
      "is_video": true,
      "cover_image_url": "https://sns-i27.rednotecdn.com/61bfd44a-f844-722e-5ec2-3d920b942a24?imageView2/2/w/540/format/jpg/q/75%7CimageMogr2/strip&redImage/frame/0"
    }
  ],
  "has_next_page": true,
  "pages": 1,
  "count": 20
}
```
