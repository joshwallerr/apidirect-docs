# Pinterest Board Details

Get a Pinterest board by URL. Returns the name, description, pin, follower and section counts, cover image, privacy and owner's username.

## Endpoint

```
GET /v1/pinterest/board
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
| `url` | Yes | Board URL (e.g. https://www.pinterest.com/marthastewart/home-decor/) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `board` | object | The board |
| `board.board_id` | string | Board ID |
| `board.name` | string | Board name |
| `board.url` | string | Board URL |
| `board.description` | string | Board description |
| `board.pin_count` | integer | Number of pins |
| `board.followers` | integer | Number of followers |
| `board.section_count` | integer | Number of sections |
| `board.privacy` | string | Board visibility (e.g. `public`) |
| `board.cover_image_url` | string | Cover image URL |
| `board.owner_username` | string | Owner's username |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/pinterest/board?url=https%3A%2F%2Fwww.pinterest.com%2Fmarthastewart%2Fhome-decor%2F" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/pinterest/board",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.pinterest.com/marthastewart/home-decor/"}
)
print(response.json())
```

## Example Response

```json
{
  "board": {
    "board_id": "32088284783970716",
    "name": "Home Decor",
    "url": "https://www.pinterest.com/marthastewart/home-decor/",
    "description": "Give your home decor an upgrade with these tips and tricks.",
    "pin_count": 3312,
    "followers": 1533023,
    "section_count": 0,
    "privacy": "public",
    "cover_image_url": "https://i.pinimg.com/custom_covers/200x150/32088284783970716_1455144245.jpg",
    "owner_username": "marthastewart"
  }
}
```
