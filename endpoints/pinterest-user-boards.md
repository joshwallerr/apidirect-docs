# Pinterest User Boards

Get a Pinterest user's boards by username. Returns each board's name, description, pin, follower and section counts, cover image and privacy.

## Endpoint

```
GET /v1/pinterest/user/boards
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
| `boards` | array | Array of boards |
| `boards[].board_id` | string | Board ID |
| `boards[].name` | string | Board name |
| `boards[].url` | string | Board URL |
| `boards[].description` | string | Board description |
| `boards[].pin_count` | integer | Number of pins |
| `boards[].followers` | integer | Number of followers |
| `boards[].section_count` | integer | Number of sections |
| `boards[].privacy` | string | Board visibility (e.g. `public`) |
| `boards[].cover_image_url` | string | Cover image URL |
| `boards[].owner_username` | string | Owner's username |
| `username` | string | Username |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/pinterest/user/boards?username=marthastewart" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/pinterest/user/boards",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"username": "marthastewart"}
)
print(response.json())
```

## Example Response

```json
{
  "boards": [
    {
      "board_id": "32088284784058747",
      "name": "#LetsCelebrate Pin Party",
      "url": "https://www.pinterest.com/marthastewart/letscelebrate-pin-party/",
      "description": "Repin your favorite party on this board with #LetsCelebrate in the caption for the chance to win one of 10 celebrations-in-a-box we're giving away. The blogger who is repinned the most will receive a feature on MarthaStewart.com and a $250 JCP gift card.",
      "pin_count": 1156,
      "followers": 1507558,
      "section_count": 0,
      "privacy": "public",
      "cover_image_url": "https://i.pinimg.com/custom_covers/200x150/32088284784058747_1411658070.jpg",
      "owner_username": "marthastewart"
    },
    {
      "board_id": "32088284784029199",
      "name": "American Made",
      "url": "https://www.pinterest.com/marthastewart/american-made/",
      "description": "Inspire. Make. Create. The maker movement starts here: http://Martha.ms/5frS #AmericanMadeAwards\n",
      "pin_count": 299,
      "followers": 1507309,
      "section_count": 0,
      "privacy": "public",
      "cover_image_url": "https://i.pinimg.com/custom_covers/200x150/32088284784029199_1419268822.jpg",
      "owner_username": "marthastewart"
    }
  ],
  "username": "marthastewart",
  "pages": 1,
  "count": 50
}
```
