# Pinterest Pin Details

Get a single Pinterest pin by URL or ID. Returns the title, description, image, outbound link, save, comment and share counts, reactions, board, rich pin details and pinner.

## Endpoint

```
GET /v1/pinterest/pin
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
| `url` | Yes | Pin URL or numeric pin ID (e.g. https://www.pinterest.com/pin/99360735500167749/) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `pin` | object | The pin |
| `pin.pin_id` | string | Pin ID |
| `pin.url` | string | Pin URL |
| `pin.title` | string | Pin title |
| `pin.description` | string | Pin description |
| `pin.link` | string | URL the pin links to |
| `pin.link_domain` | string | Domain of the link, or `Uploaded by user` |
| `pin.image_url` | string | Image URL (original size) |
| `pin.dominant_color` | string | Dominant color of the image as a hex code (e.g. `#141111`) |
| `pin.is_video` | boolean | Whether the pin is a video |
| `pin.saves` | integer | Number of saves |
| `pin.comments` | integer | Number of comments |
| `pin.shares` | integer | Number of shares |
| `pin.reaction_counts` | object | Reaction counts, keyed by reaction type number |
| `pin.date` | string | Date and time created (UTC) |
| `pin.board` | object | Board the pin is saved to |
| `pin.board.board_id` | string | Board ID |
| `pin.board.name` | string | Board name |
| `pin.board.url` | string | Board URL |
| `pin.rich_metadata` | object | Rich pin details of the linked page |
| `pin.rich_metadata.title` | string | Title of the linked page |
| `pin.rich_metadata.site_name` | string | Site name of the linked page |
| `pin.rich_metadata.type` | string | Rich pin data type (e.g. `richpindataview`) |
| `pin.author` | string | Pinner's username |
| `pin.author_name` | string | Pinner's display name |
| `pin.author_followers` | integer | Pinner's follower count |
| `pin.author_is_verified_merchant` | boolean | Whether the pinner is a verified merchant |
| `pin.author_avatar` | string | Pinner's profile photo URL |
| `pin.aggregated_pin_id` | string | Aggregated pin ID |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/pinterest/pin?url=https%3A%2F%2Fwww.pinterest.com%2Fpin%2F99360735500167749%2F" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/pinterest/pin",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://www.pinterest.com/pin/99360735500167749/"}
)
print(response.json())
```

## Example Response

```json
{
  "pin": {
    "pin_id": "99360735500167749",
    "url": "https://www.pinterest.com/pin/99360735500167749/",
    "title": "Next stop: Pinterest!",
    "description": "Love my Pinterest t-shirt!",
    "link": "http://www.flickr.com/photos/kentbrew/6851755809/",
    "link_domain": "flickr.com",
    "image_url": "https://i.pinimg.com/originals/a7/66/56/a76656e966b1958f568d63c3f1c05aec.jpg",
    "dominant_color": "#e77b60",
    "is_video": false,
    "saves": 4828,
    "comments": 35,
    "shares": 24,
    "reaction_counts": {
      "1": 4
    },
    "date": "2012-10-04 21:50:37",
    "board": {
      "board_id": "99360804217844427",
      "name": "Adventures at Pinterest",
      "url": "https://www.pinterest.com/kentbrew/adventures-at-pinterest/"
    },
    "rich_metadata": {
      "title": "Next stop: Pinterest!",
      "site_name": "Flickr",
      "type": "richpindataview"
    },
    "author": "kentbrew",
    "author_name": "Kent Brewster",
    "author_followers": 4583,
    "author_is_verified_merchant": false,
    "author_avatar": "https://i.pinimg.com/75x75_RS/dc/24/76/dc2476722ee6e8c12b6a93d8ac5b6a4d.jpg",
    "aggregated_pin_id": "4793404135709870511"
  }
}
```
