# Snapchat Lens Directory

Get the lenses featured in Snapchat's lens directory, plus the list of lens categories. Returns each lens's name, creator name, preview image and video, icon and unlock link.

## Endpoint

```
GET /v1/snapchat/lenses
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
| `lenses` | array | Array of featured lenses |
| `lenses[].lens_id` | string | Lens ID |
| `lenses[].scannable_uuid` | string | Lens UUID |
| `lenses[].name` | string | Lens name |
| `lenses[].author_name` | string | Creator's display name |
| `lenses[].preview_image_url` | string | Preview image URL |
| `lenses[].preview_video_url` | string | Preview video URL |
| `lenses[].icon_url` | string | Lens icon URL |
| `lenses[].unlock_url` | string | Snapcode link that unlocks the lens in Snapchat |
| `categories` | array | Array of lens categories |
| `categories[].id` | string | Category ID |
| `categories[].name` | string | Category name |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/snapchat/lenses" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/snapchat/lenses",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "lenses": [
    {
      "lens_id": "3411441095283405",
      "scannable_uuid": "565e7595ec4e4a0da689762b127308ef",
      "name": "Imagine",
      "author_name": "Snapchat",
      "preview_image_url": "https://lens-preview-storage.storage.googleapis.com/previewmedia/preview_thumbnail/bd0d2379-023d-48bb-aa3c-da8d316fb57b_360_640.webp",
      "preview_video_url": "https://lens-storage.storage.googleapis.com/previewvideo/0a10d97f-fa83-448a-81ac-ba4b23eab8b4",
      "icon_url": "https://bolt-gcdn.sc-cdn.net/3/umDK71nXih2RWwrx3Rwpj?bo=EhQyAX06AQRCBgjX_IvZBkgCUBJgAQ%3D%3D&uc=18",
      "unlock_url": "https://snapchat.com/unlock/?type=SNAPCODE&uuid=565e7595ec4e4a0da689762b127308ef&metadata=01"
    },
    {
      "lens_id": "6451403405463552",
      "scannable_uuid": "41b1e6372aa44fb89f903ecd48a4ab8b",
      "name": "Dog",
      "author_name": "Snapchat",
      "preview_image_url": "https://lens-preview-storage.storage.googleapis.com/previewmedia/preview_thumbnail/a98c9eff-c92a-40a9-ae62-fe9717857f73_360_640.webp",
      "preview_video_url": "https://lens-storage.storage.googleapis.com/previewvideo/ad408a10-bbdd-409c-8bec-1300dc6ac880",
      "icon_url": "https://bolt-gcdn.sc-cdn.net/3/Yz0AAdF3wVooCH7TmAO3H?bo=EhgaABoAMgF9OgEEQgYIzcm58AVIAlASYAE%3D&uc=18",
      "unlock_url": "https://snapchat.com/unlock/?type=SNAPCODE&uuid=41b1e6372aa44fb89f903ecd48a4ab8b&metadata=01"
    }
  ],
  "categories": [
    {
      "id": "for_you",
      "name": "For You"
    },
    {
      "id": "trending",
      "name": "Trending"
    }
  ],
  "count": 24
}
```
