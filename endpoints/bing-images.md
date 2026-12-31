# Bing Image Search

Search Bing Images by keyword. Returns the original image URL and size, a thumbnail, the title and the page each image is on. Filters by size, color, kind of image, shape, people, time period, usage rights, country and language.

## Endpoint

```
GET /v1/bing/images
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
| `query` | Yes | Search keyword |
| `pages` | No | Number of pages to fetch, 1-10 (default: 1). Each page returns up to 35 results |
| `country` | No | Country to search in, as a 2-letter code (default: us) |
| `language` | No | Language of the results, as a 2-letter code (default: en) |
| `size` | No | Size of the image: any (default), small, medium, large, wallpaper |
| `color` | No | Color of the image: any (default), full, grayscale, red, orange, yellow, green, teal, blue, purple, pink, brown |
| `type` | No | Kind of image: any (default), photo, clipart, lineart, animated, transparent |
| `aspect_ratio` | No | Shape of the image: any (default), square, wide, tall |
| `people` | No | How people appear in the image: any (default), face, portrait |
| `time` | No | How far back to search: any (default), day, week, month, year |
| `usage_rights` | No | Usage rights of the image: any (default), creative_commons, public_domain, free_to_share |
| `safe_search` | No | SafeSearch level: off (default), moderate, strict |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `images` | array | Array of matching images |
| `images[].image_id` | string | Bing's ID for the image |
| `images[].title` | string | Title of the image |
| `images[].url` | string | URL of the original image |
| `images[].width` | integer | Width of the original image in pixels |
| `images[].height` | integer | Height of the original image in pixels |
| `images[].background_color` | string | Background color of the image tile, as a hex code (e.g. `#b67715`) |
| `images[].thumbnail` | string | Thumbnail URL |
| `images[].thumbnail_width` | integer | Width of the thumbnail in pixels |
| `images[].thumbnail_height` | integer | Height of the thumbnail in pixels |
| `images[].source` | string | Website the image is on (e.g. `petmd.com`) |
| `images[].source_url` | string | URL of the page the image is on |
| `images[].source_domain` | string | Domain of the page the image is on (e.g. `www.petmd.com`) |
| `images[].position` | integer | Position in the search results |
| `query` | string | Search keyword |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/bing/images?query=golden%20retriever" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/bing/images",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "golden retriever"}
)
print(response.json())
```

## Example Response

```json
{
  "images": [
    {
      "image_id": "31C70BB415A5DB22D88A232F3BEF44BE41C27F8A",
      "title": "Golden Retriever Dog Breed Health and Care | PetMD",
      "url": "https://image.petmd.com/files/inline-images/golden-retriever-2.jpg?VersionId=9HAclc1bWh8XvyNoGi2.UxpdEp1gygb_",
      "width": 5000,
      "height": 3337,
      "background_color": "#b67715",
      "thumbnail": "https://th.bing.com/th/id/OIP.4TENfHLjfn9H0oqVG_wu_QHaE8?w=223&h=180&c=7&r=0&o=7&pid=1.7&rm=3",
      "thumbnail_width": 223,
      "thumbnail_height": 180,
      "source": "petmd.com",
      "source_url": "https://www.petmd.com/dog/breeds/golden-retriever",
      "source_domain": "www.petmd.com",
      "position": 1
    },
    {
      "image_id": "606AD2B16CC04893E46A2C062AB8BB93E30E7A3A",
      "title": "6 Golden Retriever Colors Explained (With Pictures)",
      "url": "https://happydogbreeds.com/wp-content/uploads/2023/05/Six-Golden-Retrievers-in-different-shades-of-color.jpg",
      "width": 2400,
      "height": 1600,
      "background_color": "#af6b1c",
      "thumbnail": "https://th.bing.com/th/id/OIP.ANMBbMOjfWs9Q2KosyVbnQHaE8?w=223&h=180&c=7&r=0&o=7&pid=1.7&rm=3",
      "thumbnail_width": 223,
      "thumbnail_height": 180,
      "source": "happydogbreeds.com",
      "source_url": "https://happydogbreeds.com/golden-retriever-colors/",
      "source_domain": "happydogbreeds.com",
      "position": 2
    }
  ],
  "query": "golden retriever",
  "pages": 1,
  "count": 35
}
```
