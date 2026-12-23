# Google Play App Permissions

Get the Android permissions a Google Play app asks for, by app ID. Returns the permissions grouped as the store groups them, such as Location, Camera and Storage, with the total count.

## Endpoint

```
GET /v1/googleplay/app/permissions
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
| `app_id` | Yes | App ID, the package name (e.g. com.whatsapp) |
| `language` | No | Language code (e.g. en, de, ja) (default: en) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `app_id` | string | App ID (package name) |
| `count` | integer | Number of permissions across all groups |
| `groups` | array | Permissions the app asks for, by group |
| `groups[].group` | string | Permission group (e.g. `Location`) |
| `groups[].permissions` | array | Permissions in the group |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googleplay/app/permissions?app_id=com.whatsapp" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googleplay/app/permissions",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"app_id": "com.whatsapp"}
)
print(response.json())
```

## Example Response

```json
{
  "app_id": "com.whatsapp",
  "count": 46,
  "groups": [
    {
      "group": "Identity",
      "permissions": [
        "find accounts on the device",
        "add or remove accounts",
        "read your own contact card"
      ]
    },
    {
      "group": "Contacts",
      "permissions": [
        "find accounts on the device",
        "read your contacts",
        "modify your contacts"
      ]
    }
  ]
}
```
