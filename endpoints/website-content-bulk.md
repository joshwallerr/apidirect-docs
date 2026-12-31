# Website Bulk Page Content

Get the content of up to 10 web pages in one request. Returns each page as Markdown, plain text or HTML with its title, description, author, dates and language, and shows which URLs were read successfully.

## Endpoint

```
GET /v1/website/content/bulk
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
| `urls` | Yes | 1 to 10 page URLs, comma-separated |
| `formats` | No | Content formats to return, comma-separated: markdown, text, html, raw_html, metadata, links, images, jsonld (default: markdown,metadata) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `results` | array | Array of results, one per page |
| `results[].url` | string | Page URL after redirects |
| `results[].requested_url` | string | URL as passed in `urls` |
| `results[].title` | string | Page title |
| `results[].description` | string | Page description |
| `results[].canonical_url` | string | Canonical URL set by the page |
| `results[].language` | string | Language code of the page (e.g. `en`) |
| `results[].site_name` | string | Name of the website |
| `results[].author_name` | string | Author set by the page, as a name or a profile URL |
| `results[].published_at` | string | Date and time the page was published (UTC) |
| `results[].updated_at` | string | Date and time the page was last updated (UTC) |
| `results[].section` | string | Site section the page belongs to (e.g. `World news`) |
| `results[].keywords` | array | Keywords set by the page |
| `results[].favicon` | string | Favicon URL |
| `results[].open_graph` | object | Open Graph tags as key and value pairs |
| `results[].alternate_languages` | array | Language codes of the page's alternate versions (e.g. `de-CH`) |
| `results[].feeds` | array | URLs of the RSS and Atom feeds the page links to |
| `results[].status_code` | integer | HTTP status code of the response |
| `results[].content_type` | string | Content type of the response (e.g. `text/html`) |
| `results[].robots` | string | Content of the page's robots meta tag (e.g. `index, follow`) |
| `results[].markdown` | string | Main content as Markdown (when `formats` includes `markdown`) |
| `results[].is_success` | boolean | Whether the page was read successfully |
| `results[].twitter_card` | object | Twitter card tags as key and value pairs |
| `results[].links` | array | Links on the page (when `formats` includes `links`) |
| `results[].links[].url` | string | Link URL |
| `results[].links[].text` | string | Link text |
| `results[].links[].rel` | string | Value of the link's `rel` attribute (e.g. `nofollow`) |
| `results[].links[].is_internal` | boolean | Whether the link stays on the same registered domain, subdomains included |
| `results[].error_code` | string | Why a page failed: `not_found`, `invalid_url`, `blocked`, `timeout` or `failed` |
| `results[].error_status_code` | integer | HTTP status code a failed page answered with |
| `results[].text` | string | Main content as plain text (when `formats` includes `text`) |
| `results[].html` | string | Main content as cleaned HTML (when `formats` includes `html`) |
| `results[].raw_html` | string | Full HTML source of the page (when `formats` includes `raw_html`) |
| `results[].images` | array | Images on the page (when `formats` includes `images`) |
| `results[].images[].url` | string | Image URL |
| `results[].images[].alt` | string | Image alt text |
| `results[].images[].is_og_image` | boolean | Whether it is the page's Open Graph image |
| `results[].jsonld` | object | JSON-LD structured data on the page (when `formats` includes `jsonld`) |
| `results[].jsonld.types` | array | Schema.org types in the JSON-LD (e.g. `Product`, `NewsArticle`) |
| `results[].jsonld.objects` | array | The JSON-LD objects as they appear on the page |
| `results[].emails` | array | Email addresses found on the page (when `formats` includes `text`) |
| `success_count` | integer | Number of pages read successfully |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/website/content/bulk?urls=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FLisbon%2Chttps%3A%2F%2Fdocs.python.org%2F3%2Flibrary%2Fjson.html%2Chttps%3A%2F%2Fwww.gymshark.com%2F%2Chttps%3A%2F%2Ftechcrunch.com%2F%2Chttps%3A%2F%2Fdeveloper.mozilla.org%2Fen-US%2Fdocs%2FWeb%2FHTML" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/website/content/bulk",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"urls": "https://en.wikipedia.org/wiki/Lisbon,https://docs.python.org/3/library/json.html,https://www.gymshark.com/,https://techcrunch.com/,https://developer.mozilla.org/en-US/docs/Web/HTML"}
)
print(response.json())
```

## Example Response

```json
{
  "results": [
    {
      "url": "https://www.gymshark.com/",
      "requested_url": "https://www.gymshark.com/",
      "title": "Gymshark Official Store - Gym Clothes & Workout Clothes",
      "description": "Unlock your full potential with our game-changing workout clothes. Shop gym clothing for the gym, running & everything in-between. Free delivery on orders over $75.",
      "canonical_url": "https://www.gymshark.com",
      "language": "en",
      "site_name": "Gymshark",
      "author_name": null,
      "published_at": null,
      "updated_at": null,
      "section": null,
      "keywords": [],
      "favicon": "https://www.gymshark.com/apple-touch-icon.png",
      "open_graph": {
        "description": "Unlock your full potential with our game-changing workout clothes. Shop gym clothing for the gym, running & everything in-between. Free delivery on orders over $75.",
        "image": "http://cdn.shopify.com/s/files/1/0098/8822/files/gymshark_social_banner_1200x1200.jpg?v=1549554764",
        "image:secure_url": "https://cdn.shopify.com/s/files/1/0098/8822/files/gymshark_social_banner_1200x1200.jpg?v=1549554764",
        "site_name": "Gymshark",
        "title": "Gymshark Official Store - Gym Clothes & Workout Clothes",
        "type": "website",
        "url": "https://www.gymshark.com"
      },
      "alternate_languages": [
        "de-CH",
        "de-DE",
        "en-AU",
        "en-BE",
        "en-CA",
        "en-DK",
        "en-ES",
        "en-EU",
        "en-FI",
        "en-GB",
        "en-IE",
        "en-IT"
      ],
      "feeds": [],
      "status_code": 200,
      "content_type": "text/html; charset=utf-8",
      "robots": null,
      "markdown": "## NEW IN: THE GLUTE-SCULPTING COLLECTION\n\nSculpting, shaping and contouring, Lift Seamless 2.0 is our glutiest drop yet.\n\nGrab the bestsellers the community lives in.\n\nEveryone loves them, and so will you.\n\nLifestyle & sportswear fashion collide to create the ultimate rest day uniform.\n\nThe premium lifting collection that's built to build with you.\n\nCheck out these compression tops that’ll make your arms look huge.\n\nFor those headphones on, head down, get it done kinda days.\n\nLift in them. Rest…",
      "is_success": true,
      "twitter_card": {
        "card": "summary_large_image",
        "description": "Unlock your full potential with our game-changing workout clothes. Shop gym clothing for the gym, running & everything in-between. Free delivery on orders over $75.",
        "site": "@",
        "title": "Gymshark Official Store - Gym Clothes & Workout Clothes"
      },
      "links": [],
      "error_code": null,
      "error_status_code": null,
      "text": null,
      "html": null,
      "raw_html": null,
      "images": [],
      "jsonld": null,
      "emails": null
    }
  ],
  "success_count": 5,
  "count": 5
}
```
