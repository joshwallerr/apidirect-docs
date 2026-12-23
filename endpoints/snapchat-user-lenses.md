# Snapchat User Lenses

Get the AR lenses a Snapchat account has published, by username. Returns each lens's ID, UUID, name, creator name, preview image, icon and unlock link.

## Endpoint

```
GET /v1/snapchat/user/lenses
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
| `lenses` | array | Array of the account's lenses |
| `lenses[].lens_id` | string | Lens ID |
| `lenses[].scannable_uuid` | string | Lens UUID |
| `lenses[].name` | string | Lens name |
| `lenses[].author_name` | string | Creator's display name |
| `lenses[].preview_image_url` | string | Preview image URL |
| `lenses[].icon_url` | string | Lens icon URL |
| `lenses[].unlock_url` | string | Snapcode link that unlocks the lens in Snapchat |
| `username` | string | Snapchat username |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/snapchat/user/lenses?username=nfl" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/snapchat/user/lenses",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "nfl"}
)
print(response.json())
```

## Example Response

```json
{
  "lenses": [
    {
      "lens_id": "63555221023",
      "scannable_uuid": "1eb6f9c47fc744b18ea2b11df8c0a720",
      "name": "Super Bowl 2024",
      "author_name": "NFL Official",
      "preview_image_url": "https://lens-preview-storage.storage.googleapis.com/previewmedia/preview_thumbnail/7fe2c6dd-8807-4524-b86d-fef15c91c998_360_640.webp",
      "icon_url": "https://bolt-gcdn.sc-cdn.net/3/cpZw4pP0n8mWL0g2DGhPF?bo=EhgaABoAMgF9OgEEQgYI0NH9rQZIAlASYAE%3D&uc=18",
      "unlock_url": "https://www.snapchat.com/unlock/?type=SNAPCODE&uuid=1eb6f9c47fc744b18ea2b11df8c0a720&metadata=01"
    },
    {
      "lens_id": "62102190892",
      "scannable_uuid": "bca84fe6ea264175ab0c4dfce11f28ff",
      "name": "NFL Draft 2023",
      "author_name": "NFL Official",
      "preview_image_url": "https://lens-preview-storage.storage.googleapis.com/previewmedia/preview_thumbnail/851c28e6-2273-428c-bd8a-500c2e906590_360_640.webp",
      "icon_url": "https://bolt-gcdn.sc-cdn.net/3/cUQWLJAOvWLEX2zoSoeis?bo=EhgaABoAMgF9OgEEQgYIweueogZIAlASYAE%3D&uc=18",
      "unlock_url": "https://www.snapchat.com/unlock/?type=SNAPCODE&uuid=bca84fe6ea264175ab0c4dfce11f28ff&metadata=01"
    }
  ],
  "username": "nfl",
  "count": 16
}
```
