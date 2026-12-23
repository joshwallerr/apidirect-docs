# Pinterest User Pins

Get a Pinterest user's pins by username. Returns each pin's title, description, image, video, outbound link, saves, reactions, date and board, up to 50 pins per page.

## Endpoint

```
GET /v1/pinterest/user/pins
```

**Price:** $0.004 per page
**Free tier:** 50 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.004 |
| 10,001 to 50,000 | $0.003 |
| 50,001 to 250,000 | $0.002 |
| 250,001 to 1,000,000 | $0.0015 |
| Over 1,000,000 | $0.001 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `username` | Yes | Pinterest username (e.g. nike) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 50 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `pins` | array | Array of pins |
| `pins[].pin_id` | string | Pin ID |
| `pins[].url` | string | Pin URL |
| `pins[].title` | string | Pin title |
| `pins[].description` | string | Pin description |
| `pins[].link` | string | URL the pin links to |
| `pins[].link_domain` | string | Domain of the link, or `Uploaded by user` |
| `pins[].image_url` | string | Image URL (original size) |
| `pins[].dominant_color` | string | Dominant color of the image as a hex code (e.g. `#141111`) |
| `pins[].is_video` | boolean | Whether the pin is a video |
| `pins[].saves` | integer | Number of saves |
| `pins[].reaction_counts` | object | Reaction counts, keyed by reaction type number |
| `pins[].date` | string | Date and time created (UTC) |
| `pins[].board` | object | Board the pin is saved to |
| `pins[].board.board_id` | string | Board ID |
| `pins[].board.name` | string | Board name |
| `pins[].board.url` | string | Board URL |
| `pins[].author` | string | Pinner's username |
| `pins[].author_name` | string | Pinner's display name |
| `pins[].author_is_verified_merchant` | boolean | Whether the pinner is a verified merchant |
| `pins[].author_avatar` | string | Pinner's profile photo URL |
| `pins[].video_url` | string | Video stream URL (`.m3u8`) |
| `pins[].aggregated_pin_id` | string | Aggregated pin ID |
| `pins[].alt_text` | string | Alt text of the image |
| `username` | string | Username |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/pinterest/user/pins?username=nike" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/pinterest/user/pins",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "nike"}
)
print(response.json())
```

## Example Response

```json
{
  "pins": [
    {
      "pin_id": "516084438595550372",
      "url": "https://www.pinterest.com/pin/516084438595550372/",
      "title": "DCC x Nike Studio Fleece",
      "description": "Everyone wears sweats. The best wear Studio Fleece. ",
      "link": "https://www.nike.com/w/nike-studio-fleece-s531?cp=91505754432_osoc_",
      "link_domain": "nike.com",
      "image_url": "https://i.pinimg.com/originals/71/f8/f9/71f8f97bee94544d819d79abbeac6e86.jpg",
      "dominant_color": "#887d6e",
      "is_video": true,
      "saves": 2,
      "reaction_counts": {
        "1": 4
      },
      "date": "2026-11-19 20:22:32",
      "board": {
        "board_id": "516084507239070506",
        "name": "NSW",
        "url": "https://www.pinterest.com/nike/nsw/"
      },
      "author": "nike",
      "author_name": "Nike",
      "author_is_verified_merchant": false,
      "author_avatar": "https://i.pinimg.com/140x140_RS/5f/4f/9e/5f4f9e2ed079e6692451f9d20f6806a1.jpg",
      "video_url": "https://v1.pinimg.com/videos/iht/hls/fd/fc/a0/fdfca0b51a84a8f53e6a662d7e65d22a.m3u8",
      "aggregated_pin_id": "4049609274808124672",
      "alt_text": null
    }
  ],
  "username": "nike",
  "pages": 1,
  "count": 49
}
```
