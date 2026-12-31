# Google Image Search

Search Google Images by keyword. Returns image links with their sizes, the title, the page each image is on, and copyright, credit and license details. Filters by size, color, kind of image, shape, file format, usage rights, time period and country.

## Endpoint

```
GET /v1/web/images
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
| `query` | Yes | Search keyword |
| `country` | No | Country to search in, as a 2-letter code (default: us) |
| `size` | No | Size of the image: any (default), large, medium, icon |
| `color` | No | Main color of the image: any (default), red, orange, yellow, green, teal, blue, purple, pink, white, gray, black, brown |
| `type` | No | Kind of image: any (default), face, photo, clipart, lineart, animated |
| `time` | No | How far back to search: any (default), day, week, month, year |
| `usage_rights` | No | Usage rights of the image: any (default), creative_commons, commercial |
| `file_type` | No | File format of the image: any (default), jpg, jpeg, png, gif, svg, webp, ico, raw |
| `aspect_ratio` | No | Shape of the image: any (default), tall, square, wide, panoramic |
| `safe_search` | No | SafeSearch level: off, blur (default), on |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `images` | array | Array of matching images |
| `images[].image_id` | string | Google's ID for the image |
| `images[].title` | string | Title of the image |
| `images[].url` | string | URL of the image |
| `images[].width` | integer | Width of the image in pixels |
| `images[].height` | integer | Height of the image in pixels |
| `images[].file_size` | string | File size of the image (e.g. `522KB`) |
| `images[].background_color` | string | Background color of the image tile, as an RGB value (e.g. `rgb(89,124,121)`) |
| `images[].thumbnail` | string | URL of the small copy of the image hosted by Google |
| `images[].thumbnail_width` | integer | Width of the thumbnail in pixels |
| `images[].thumbnail_height` | integer | Height of the thumbnail in pixels |
| `images[].source` | string | Name of the website the image is on (e.g. `Wikipedia`) |
| `images[].source_url` | string | URL of the page the image is on |
| `images[].source_domain` | string | Domain of the page the image is on (e.g. `en.wikipedia.org`) |
| `images[].position` | integer | Position on the result page |
| `images[].rank` | integer | Overall rank in the results |
| `images[].snippet` | string | Description shown with the image |
| `images[].rating` | number | Average rating of the item sold on the page |
| `images[].review_count` | integer | Number of reviews of the item sold on the page |
| `images[].price` | number | Price of the item sold on the page |
| `images[].currency` | string | Currency code of the price (e.g. `USD`) |
| `images[].copyright` | string | Copyright notice of the image |
| `images[].credits` | string | Credit line of the image (e.g. `Tracy Allard`) |
| `images[].license_link` | string | URL of the image's licensing page |
| `query` | string | Search keyword |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/web/images?query=golden%20retriever" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/web/images",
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
      "image_id": "P5G3_cRBvnfzWM",
      "title": "Golden Retriever Puppy Photo, High Resolution Ultra Realistic (Digital  Download)",
      "url": "https://i.etsystatic.com/56474150/r/il/8f0048/6925160437/il_fullxfull.6925160437_g4ss.jpg",
      "width": 3000,
      "height": 3000,
      "file_size": "407KB",
      "background_color": "rgb(112,80,48)",
      "thumbnail": "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRJkX_AV5KK_gZQSE3zhWtf-gA592_Ct0mTzmIbHLjStA&s=10",
      "thumbnail_width": 554,
      "thumbnail_height": 554,
      "source": "Etsy",
      "source_url": "https://www.etsy.com/listing/4308437729/golden-retriever-puppies-cute-adorable",
      "source_domain": "www.etsy.com",
      "position": 4,
      "rank": 4,
      "snippet": "Golden Retriever Puppies Cute Adorable Dogs Beautiful baby - Digital Image  Download Print, High Resolution Ultra Realistic PNG Photo Pic, What You ...",
      "rating": 5,
      "review_count": 12,
      "price": 5,
      "currency": "USD",
      "copyright": null,
      "credits": null,
      "license_link": null
    }
  ],
  "query": "golden retriever",
  "count": 100
}
```
