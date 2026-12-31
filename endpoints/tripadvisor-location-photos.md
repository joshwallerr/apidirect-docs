# Tripadvisor Location Photos

Get the photos of a Tripadvisor location by page URL or location ID. Returns each photo's URL, width, height, caption and author, and whether a traveler or the management added it.

## Endpoint

```
GET /v1/tripadvisor/location/photos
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
| `url` | Yes | Tripadvisor page URL or location ID (e.g. `13402042`) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 51 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `photos` | array | Array of photos |
| `photos[].photo_id` | string | Photo ID |
| `photos[].url` | string | Photo URL |
| `photos[].width` | integer | Photo width in pixels |
| `photos[].height` | integer | Photo height in pixels |
| `photos[].caption` | string | Photo caption |
| `photos[].media_type` | string | Type of media (e.g. `photo`) |
| `photos[].source` | string | Who added the photo: `traveler` or `management` |
| `photos[].author_name` | string | Display name of the traveler who added the photo |
| `photos[].location_id` | string | Tripadvisor ID of the location the photo belongs to |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/tripadvisor/location/photos?url=188151" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/tripadvisor/location/photos",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "188151"}
)
print(response.json())
```

## Example Response

```json
{
  "photos": [
    {
      "photo_id": "446594973",
      "url": "https://dynamic-media-cdn.tripadvisor.com/media/photo-o/1a/9e/7f/9d/eiffeltoren.jpg?w=1172&h=1744&s=1",
      "width": 1172,
      "height": 1744,
      "caption": "Eiffeltoren",
      "media_type": "photo",
      "source": "traveler",
      "author_name": "MichelM_Delft",
      "location_id": "188151"
    },
    {
      "photo_id": "899398960",
      "url": "https://dynamic-media-cdn.tripadvisor.com/media/photo-o/35/9b/bd/30/the-eiffel-tower-seen.jpg?w=4284&h=5712&s=1",
      "width": 4284,
      "height": 5712,
      "caption": "The Eiffel Tower seen across the Seine at dusk, May2026",
      "media_type": "photo",
      "source": "traveler",
      "author_name": "Tetiana S",
      "location_id": "188151"
    }
  ],
  "pages": 1,
  "count": 51
}
```
