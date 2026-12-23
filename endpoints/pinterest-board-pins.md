# Pinterest Board Pins

Get the pins on a Pinterest board by URL. Returns each pin's ID, link, title, description, image, outbound link, saves, reactions, date and pinner.

## Endpoint

```
GET /v1/pinterest/board/pins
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
| `url` | Yes | Board URL (e.g. https://www.pinterest.com/marthastewart/home-decor/) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `pins` | array | Array of pins |
| `pins[].pin_id` | string | Pin ID |
| `pins[].url` | string | Pin URL |
| `pins[].title` | string | Pin title |
| `pins[].description` | string | Pin description |
| `pins[].alt_text` | string | Alt text of the image |
| `pins[].link` | string | URL the pin links to |
| `pins[].link_domain` | string | Domain of the link, or `Uploaded by user` |
| `pins[].image_url` | string | Image URL (original size) |
| `pins[].image_width` | integer | Image width in pixels |
| `pins[].image_height` | integer | Image height in pixels |
| `pins[].thumbnail_url` | string | Thumbnail image URL |
| `pins[].dominant_color` | string | Dominant color of the image as a hex code (e.g. `#141111`) |
| `pins[].is_video` | boolean | Whether the pin is a video |
| `pins[].is_repin` | boolean | Whether the pin was saved from another pin |
| `pins[].saves` | integer | Number of saves |
| `pins[].total_saves` | integer | Number of saves across every copy of the pin |
| `pins[].reaction_counts` | object | Reaction counts, keyed by reaction type number |
| `pins[].date` | string | Date and time created (UTC) |
| `pins[].board` | object | Board the pin is saved to |
| `pins[].board.board_id` | string | Board ID |
| `pins[].board.name` | string | Board name |
| `pins[].board.url` | string | Board URL |
| `pins[].author` | string | Pinner's username |
| `pins[].author_id` | string | Pinner's user ID |
| `pins[].author_name` | string | Pinner's display name |
| `pins[].author_is_verified_merchant` | boolean | Whether the pinner is a verified merchant |
| `pins[].author_avatar` | string | Pinner's profile photo URL |
| `pins[].aggregated_pin_id` | string | Aggregated pin ID |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/pinterest/board/pins?url=https%3A%2F%2Fwww.pinterest.com%2Fnike%2Fnsw%2F" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/pinterest/board/pins",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.pinterest.com/nike/nsw/"}
)
print(response.json())
```

## Example Response

```json
{
  "pins": [
    {
      "pin_id": "516084438595741710",
      "url": "https://www.pinterest.com/pin/516084438595741710/",
      "title": "Nike Sportswear P-6000 Winter Outfit Inspiration",
      "description": "Start with the P-6000 and build an outfit that shines through the season.",
      "alt_text": "Start with the P-6000 and build an outfit that shines through the season. ",
      "link": "https://www.nike.com/sportswear?cp=83078221973_osoc_",
      "link_domain": "nike.com",
      "image_url": "https://i.pinimg.com/originals/5a/91/b5/5a91b5678fbfd0eb0fd1a67b19d3ade4.jpg",
      "image_width": 1000,
      "image_height": 1500,
      "thumbnail_url": "https://i.pinimg.com/236x/5a/91/b5/5a91b5678fbfd0eb0fd1a67b19d3ade4.jpg",
      "dominant_color": "#dfe3e5",
      "is_video": false,
      "is_repin": false,
      "saves": 1,
      "total_saves": 2,
      "reaction_counts": {
        "1": 2
      },
      "date": "2026-12-17 17:14:46",
      "board": {
        "board_id": "516084507239070506",
        "name": "NSW",
        "url": "https://www.pinterest.com/nike/nsw/"
      },
      "author": "nike",
      "author_id": "516084575957422884",
      "author_name": "Nike",
      "author_is_verified_merchant": false,
      "author_avatar": "https://i.pinimg.com/75x75_RS/5f/4f/9e/5f4f9e2ed079e6692451f9d20f6806a1.jpg",
      "aggregated_pin_id": "4130405858700057856"
    }
  ],
  "pages": 1,
  "count": 15
}
```
