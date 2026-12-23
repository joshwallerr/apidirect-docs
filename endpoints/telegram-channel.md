# Telegram Channel Details

Get a public Telegram channel by username or t.me link. Returns the title, description, exact subscriber count, verification status and media counters.

## Endpoint

```
GET /v1/telegram/channel
```

**Price:** $0.0075 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.0075 |
| 10,001 to 50,000 | $0.0065 |
| 50,001 to 250,000 | $0.0055 |
| 250,001 to 1,000,000 | $0.0045 |
| Over 1,000,000 | $0.003 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `channel` | Yes | Public channel username (with or without @) or t.me link |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `channel` | object | The channel |
| `channel.username` | string | Channel username |
| `channel.type` | string | `channel`, `group`, `user` or `bot` |
| `channel.title` | string | Channel title |
| `channel.description` | string | Channel description |
| `channel.description_links` | array | Links in the description |
| `channel.profile_pic_url` | string | Channel photo URL |
| `channel.is_verified` | boolean | Whether the channel is verified |
| `channel.is_scam` | boolean | Whether Telegram marks the channel as a scam |
| `channel.subscriber_count` | integer | Exact subscriber count |
| `channel.subscriber_count_approx` | integer | Rounded subscriber count |
| `channel.subscriber_count_label` | string | Subscriber count as displayed (e.g. `8.92M`) |
| `channel.counters` | object | Number of items the channel has shared, by type |
| `channel.counters.photos` | integer | Photos shared |
| `channel.counters.videos` | integer | Videos shared |
| `channel.counters.files` | integer | Files shared |
| `channel.counters.links` | integer | Links shared |
| `channel.url` | string | Channel URL |
| `channel.preview_url` | string | URL of the channel's web preview |
| `channel.preview_available` | boolean | Whether the channel has a public web preview |
| `channel.region_withheld` | boolean | Whether Telegram withholds the content in some regions |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/telegram/channel?channel=telegram" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/telegram/channel",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"channel": "telegram"}
)
print(response.json())
```

## Example Response

```json
{
  "channel": {
    "username": "telegram",
    "type": "channel",
    "title": "Telegram News ✔",
    "description": "The official Telegram on Telegram. Much recursion. Very Telegram. Wow.",
    "description_links": [],
    "profile_pic_url": "https://cdn1.telesco.pe/file/B6jx30apB-PfMp8xY6lgMXkTA2BX9lI3fTSqqwzDKtzJdStOE630foZpeSh988-xx3u8yuCFDN0OnnTHgzgv-aEhsUbbCzrWb2pOrFK4malp_NgE6s4wtEs93mLZ3MEicgheJd9D75jm97aJ4FZsMlSImpdpDcEcIsYZjCC-CRUnB2tJuJ65xXAnMjoV0t88dg5o9uN99YeO2PQTjm4oi3QVqFterS43Cx3naufHGeriBRLV3WqubkC15f5db313ukT2LEb04aukyhik8MbGM-M9UOHow7DVoO5Y8cNTO5wx7vQEbSZXalEZ-C7dW9mvYBheq1RjANv-7hK2jazX2Q.jpg",
    "is_verified": true,
    "is_scam": false,
    "subscriber_count": 8909748,
    "subscriber_count_approx": 8910000,
    "subscriber_count_label": "8.91M",
    "counters": {
      "photos": 16,
      "videos": 228,
      "files": null,
      "links": 378
    },
    "url": "https://t.me/telegram",
    "preview_url": "https://t.me/s/telegram",
    "preview_available": true,
    "region_withheld": false
  }
}
```
