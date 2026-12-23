# Snapchat Lens Details

Get a Snapchat lens by URL or UUID. Returns the name, creator, preview image and video, icon, unlock link, search tags and official flag, plus related lenses.

## Endpoint

```
GET /v1/snapchat/lens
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
| `url` | Yes | Lens URL or lens UUID |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `lens` | object | The lens |
| `lens.lens_id` | string | Lens ID |
| `lens.scannable_uuid` | string | Lens UUID |
| `lens.name` | string | Lens name |
| `lens.author_name` | string | Creator's display name |
| `lens.preview_image_url` | string | Preview image URL |
| `lens.preview_video_url` | string | Preview video URL |
| `lens.icon_url` | string | Lens icon URL |
| `lens.unlock_url` | string | Snapcode link that unlocks the lens in Snapchat |
| `lens.is_official` | boolean | Whether it is an official Snapchat lens |
| `lens.search_tags` | array | Search tags for the lens |
| `lens.last_updated_epoch` | integer | Last update time as a Unix timestamp |
| `lens.more_lenses` | array | Array of related lenses |
| `lens.more_lenses[].lens_id` | string | Lens ID |
| `lens.more_lenses[].scannable_uuid` | string | Lens UUID |
| `lens.more_lenses[].name` | string | Lens name |
| `lens.more_lenses[].author_name` | string | Creator's display name |
| `lens.more_lenses[].preview_image_url` | string | Preview image URL |
| `lens.more_lenses[].preview_video_url` | string | Preview video URL |
| `lens.more_lenses[].icon_url` | string | Lens icon URL |
| `lens.more_lenses[].unlock_url` | string | Snapcode link that unlocks the lens in Snapchat |
| `lens.more_lenses[].is_official` | boolean | Whether it is an official Snapchat lens |
| `lens.more_lenses[].search_tags` | array | Search tags for the lens |
| `lens.more_lenses[].last_updated_epoch` | integer | Last update time as a Unix timestamp |
| `lens.more_lenses[].author` | string | Creator's username |
| `lens.url` | string | Lens URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/snapchat/lens?url=565e7595ec4e4a0da689762b127308ef" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/snapchat/lens",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "565e7595ec4e4a0da689762b127308ef"}
)
print(response.json())
```

## Example Response

```json
{
  "lens": {
    "lens_id": "3411441095283405",
    "scannable_uuid": "565e7595ec4e4a0da689762b127308ef",
    "name": "Imagine",
    "author_name": "Snapchat",
    "preview_image_url": "https://lens-preview-storage.storage.googleapis.com/previewmedia/preview_thumbnail/bd0d2379-023d-48bb-aa3c-da8d316fb57b_360_640.webp",
    "preview_video_url": "https://lens-storage.storage.googleapis.com/previewvideo/0a10d97f-fa83-448a-81ac-ba4b23eab8b4",
    "icon_url": "https://bolt-gcdn.sc-cdn.net/3/umDK71nXih2RWwrx3Rwpj?bo=EhQyAX06AQRCBgjX_IvZBkgCUBJgAQ%3D%3D&uc=18",
    "unlock_url": "https://snapchat.com/unlock/?type=SNAPCODE&uuid=565e7595ec4e4a0da689762b127308ef&metadata=01",
    "is_official": true,
    "search_tags": [
      "ai filter",
      "transform filter",
      "cartoon filter"
    ],
    "last_updated_epoch": 0,
    "more_lenses": [
      {
        "lens_id": "3411441095283405",
        "scannable_uuid": "565e7595ec4e4a0da689762b127308ef",
        "name": "Imagine",
        "author_name": "Snapchat",
        "preview_image_url": "https://lens-preview-storage.storage.googleapis.com/previewmedia/preview_thumbnail/bd0d2379-023d-48bb-aa3c-da8d316fb57b_360_640.webp",
        "preview_video_url": "https://lens-storage.storage.googleapis.com/previewvideo/0a10d97f-fa83-448a-81ac-ba4b23eab8b4",
        "icon_url": "https://bolt-gcdn.sc-cdn.net/3/umDK71nXih2RWwrx3Rwpj?bo=EhQyAX06AQRCBgjX_IvZBkgCUBJgAQ%3D%3D&uc=18",
        "unlock_url": "https://snapchat.com/unlock/?type=SNAPCODE&uuid=565e7595ec4e4a0da689762b127308ef&metadata=01",
        "is_official": true,
        "search_tags": [
          "ai filter",
          "transform filter",
          "cartoon filter"
        ],
        "last_updated_epoch": 0,
        "author": null
      }
    ],
    "url": "https://www.snapchat.com/lens/565e7595ec4e4a0da689762b127308ef"
  }
}
```
