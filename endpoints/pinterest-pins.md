# Pinterest Pin Search

Search Pinterest pins by keyword. Returns each pin's ID, link, title, description, image, outbound link, board and pinner, up to 25 pins per page.

## Endpoint

```
GET /v1/pinterest/pins
```

**Price:** $0.012 per page
**Free tier:** 20 requests/month

### Volume pricing

| Pages per month | Price per page |
|---|---|
| First 10,000 | $0.012 |
| 10,001 to 50,000 | $0.011 |
| 50,001 to 250,000 | $0.009 |
| 250,001 to 1,000,000 | $0.0075 |
| Over 1,000,000 | $0.005 |

Each page counts as one request. Free pages count toward the first band. Only pages above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `query` | Yes | Keywords to search for |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 25 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `pins` | array | Array of matching pins |
| `pins[].pin_id` | string | Pin ID |
| `pins[].url` | string | Pin URL |
| `pins[].title` | string | Pin title |
| `pins[].grid_title` | string | Short title shown on the pin's tile |
| `pins[].description` | string | Pin description |
| `pins[].alt_text` | string | Alt text of the image |
| `pins[].link` | string | URL the pin links to |
| `pins[].link_domain` | string | Domain of the link, or `Uploaded by user` |
| `pins[].image_url` | string | Image URL (original size) |
| `pins[].image_width` | integer | Image width in pixels |
| `pins[].image_height` | integer | Image height in pixels |
| `pins[].thumbnail_url` | string | Thumbnail image URL |
| `pins[].is_promoted` | boolean | Whether the pin is promoted |
| `pins[].date` | string | Date and time created (UTC) |
| `pins[].board` | object | Board the pin is saved to |
| `pins[].board.board_id` | string | Board ID |
| `pins[].board.name` | string | Board name |
| `pins[].board.url` | string | Board URL |
| `pins[].board.pin_count` | integer | Number of pins |
| `pins[].board.section_count` | integer | Number of sections |
| `pins[].board.is_collaborative` | boolean | Whether the board has collaborators |
| `pins[].board.cover_image_url` | string | Cover image URL |
| `pins[].author` | string | Pinner's username |
| `pins[].author_id` | string | Pinner's user ID |
| `pins[].author_name` | string | Pinner's display name |
| `pins[].author_followers` | integer | Pinner's follower count |
| `pins[].author_is_verified_merchant` | boolean | Whether the pinner is a verified merchant |
| `pins[].author_avatar` | string | Pinner's profile photo URL |
| `query` | string | Echo of the search query |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/pinterest/pins?query=wedding%20dress" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/pinterest/pins",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "wedding dress"}
)
print(response.json())
```

## Example Response

```json
{
  "pins": [
    {
      "pin_id": "4599160460610470528",
      "url": "https://www.pinterest.com/pin/4599160460610470528/",
      "title": "Ezra - French Pearl / 14",
      "grid_title": "Ezra - French Pearl / 14",
      "description": "The Jenny Yoo Ezra gown looks as though she floats on air. The intricate Iris cutwork tulle is laid onto a dramatic crinoline ball skirt that is left diaphanous and light as a feather, while the bodice is fully corseted for an impossibly flattering fit. The matching swags can be worn off the shoulder or detached for a striking transformation.",
      "alt_text": "a woman in a white wedding dress standing next to a wall and looking off into the distance",
      "link": "https://www.jennyyoo.com/products/22442b?variant=44012124733537",
      "link_domain": "jennyyoo.com",
      "image_url": "https://i.pinimg.com/originals/ce/52/f3/ce52f3e38c3762f13b3cbaa7072d44b3.jpg",
      "image_width": 2395,
      "image_height": 3600,
      "thumbnail_url": "https://i.pinimg.com/236x/ce/52/f3/ce52f3e38c3762f13b3cbaa7072d44b3.jpg",
      "is_promoted": false,
      "date": "2026-04-30 16:55:26",
      "board": {
        "board_id": "263531084384686708",
        "name": "Products",
        "url": "https://www.pinterest.com/jennyyoo/_products/",
        "pin_count": 148397,
        "section_count": 0,
        "is_collaborative": false,
        "cover_image_url": "https://i.pinimg.com/474x/ee/db/7a/eedb7a28ffac4ae79039125381445d16.jpg"
      },
      "author": "jennyyoo",
      "author_id": "263531153103784053",
      "author_name": "Jenny Yoo",
      "author_followers": 36652,
      "author_is_verified_merchant": true,
      "author_avatar": "https://i.pinimg.com/75x75_RS/e0/1a/ea/e01aea827f3a9aac3180ad5a3ae3cf0f.jpg"
    }
  ],
  "query": "wedding dress",
  "pages": 1,
  "count": 16
}
```
