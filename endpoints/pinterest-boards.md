# Pinterest Board Search

Search Pinterest boards by keyword. Returns each board's name, description, pin and section counts, cover image, privacy and owner's username.

## Endpoint

```
GET /v1/pinterest/boards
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
| `query` | Yes | Keywords to search for |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 50 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `boards` | array | Array of matching boards |
| `boards[].board_id` | string | Board ID |
| `boards[].name` | string | Board name |
| `boards[].url` | string | Board URL |
| `boards[].description` | string | Board description |
| `boards[].pin_count` | integer | Number of pins |
| `boards[].section_count` | integer | Number of sections |
| `boards[].privacy` | string | Board visibility (e.g. `public`) |
| `boards[].cover_image_url` | string | Cover image URL |
| `boards[].owner_username` | string | Owner's username |
| `query` | string | Echo of the search query |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/pinterest/boards?query=home%20decor" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/pinterest/boards",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "home decor"}
)
print(response.json())
```

## Example Response

```json
{
  "boards": [
    {
      "board_id": "77757599755641930",
      "name": "Home Decor",
      "url": "https://www.pinterest.com/kellywearstler/home-decor/",
      "description": "Kelly Wearstler's approach to home decor — layered, considered, and always unexpected. Home decor ideas, home decor design, home decoration ideas, and interior inspiration for creating spaces that feel genuinely, unmistakably alive.",
      "pin_count": 180,
      "section_count": 5,
      "privacy": "public",
      "cover_image_url": "https://i.pinimg.com/custom_covers/200x150/77757599755641930_1712683838.jpg",
      "owner_username": "kellywearstler"
    },
    {
      "board_id": "276338195824641185",
      "name": "Home Decor",
      "url": "https://www.pinterest.com/SugarAndCloth/home-decor/",
      "description": "Home decor inspiration from artwork to accessories, furniture, and more! You'll find our favorite items and DIY projects that will make your house feel like a home that reflects your personal style. These ideas work great for your bedroom, living room, kitchen and more!",
      "pin_count": 6301,
      "section_count": 1,
      "privacy": "public",
      "cover_image_url": "https://i.pinimg.com/custom_covers/200x150/276338195824641185_1567046131.jpg",
      "owner_username": "SugarAndCloth"
    }
  ],
  "query": "home decor",
  "pages": 1,
  "count": 50
}
```
