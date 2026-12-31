# Website Crawl

Crawl a website from a start page and get the content of up to 25 pages. Returns each page as Markdown, plain text or HTML with its title, description, dates, page type and depth. Filters by link depth, domain and URL patterns.

## Endpoint

```
GET /v1/website/crawl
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
| `url` | Yes | URL of the page to start from (e.g. `https://react.dev/learn`) |
| `max_pages` | No | Maximum number of pages to return, 1-25 (default: 25) |
| `max_depth` | No | How many links deep to go from the start page, 0-5 (default: 2) |
| `same_domain_only` | No | Set to false to also follow links to other domains (default: true) |
| `include_patterns` | No | Regular expressions for the URL paths to follow, comma-separated (e.g. `/docs/`) |
| `exclude_patterns` | No | Regular expressions for the URL paths to skip, comma-separated (e.g. `/blog/`) |
| `formats` | No | Content formats to return, comma-separated: markdown, text, html, raw_html, metadata, links, images, jsonld (default: markdown,metadata) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `results` | array | Array of results, one per page |
| `results[].url` | string | Page URL after redirects |
| `results[].title` | string | Page title |
| `results[].description` | string | Page description |
| `results[].canonical_url` | string | Canonical URL set by the page |
| `results[].language` | string | Language code of the page (e.g. `en`) |
| `results[].site_name` | string | Name of the website |
| `results[].author_name` | string | Author set by the page, as a name or a profile URL |
| `results[].published_at` | string | Date and time the page was published (UTC) |
| `results[].updated_at` | string | Date and time the page was last updated (UTC) |
| `results[].section` | string | Site section the page belongs to (e.g. `World news`) |
| `results[].favicon` | string | Favicon URL |
| `results[].open_graph` | object | Open Graph tags as key and value pairs |
| `results[].twitter_card` | object | Twitter card tags as key and value pairs |
| `results[].alternate_languages` | array | Language codes of the page's alternate versions (e.g. `de-CH`) |
| `results[].feeds` | array | URLs of the RSS and Atom feeds the page links to |
| `results[].status_code` | integer | HTTP status code of the response |
| `results[].content_type` | string | Content type of the response (e.g. `text/html`) |
| `results[].robots` | string | Content of the page's robots meta tag (e.g. `index, follow`) |
| `results[].markdown` | string | Main content as Markdown (when `formats` includes `markdown`) |
| `results[].depth` | integer | Number of links between the start page and this page, `0` for the start page |
| `results[].page_type` | string | Type of page: `home`, `pricing`, `docs`, `blog`, `product`, `legal`, `contact`, `about` or `other` |
| `results[].links` | array | Links on the page (when `formats` includes `links`) |
| `results[].links[].url` | string | Link URL |
| `results[].links[].text` | string | Link text |
| `results[].links[].rel` | string | Value of the link's `rel` attribute (e.g. `nofollow`) |
| `results[].links[].is_internal` | boolean | Whether the link stays on the same registered domain, subdomains included |
| `results[].text` | string | Main content as plain text (when `formats` includes `text`) |
| `results[].images` | array | Images on the page (when `formats` includes `images`) |
| `results[].images[].url` | string | Image URL |
| `results[].images[].alt` | string | Image alt text |
| `results[].images[].is_og_image` | boolean | Whether it is the page's Open Graph image |
| `results[].emails` | array | Email addresses found on the page (when `formats` includes `text`) |
| `results[].html` | string | Main content as cleaned HTML (when `formats` includes `html`) |
| `results[].raw_html` | string | Full HTML source of the page (when `formats` includes `raw_html`) |
| `results[].jsonld` | object | JSON-LD structured data on the page (when `formats` includes `jsonld`) |
| `results[].jsonld.types` | array | Schema.org types in the JSON-LD (e.g. `Product`, `NewsArticle`) |
| `results[].jsonld.objects` | array | The JSON-LD objects as they appear on the page |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/website/crawl?max_pages=25&url=https%3A%2F%2Freact.dev%2Flearn" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/website/crawl",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"max_pages": "25", "url": "https://react.dev/learn"}
)
print(response.json())
```

## Example Response

```json
{
  "results": [
    {
      "url": "https://react.dev/",
      "title": "React",
      "description": "React is the library for web and native user interfaces. Build user interfaces out of individual pieces called components written in JavaScript. React is designed to let you seamlessly combine components written by independent people, teams, and organizations.",
      "canonical_url": "https://react.dev/",
      "language": "en",
      "site_name": "react.dev",
      "author_name": null,
      "published_at": null,
      "updated_at": null,
      "section": null,
      "favicon": "https://react.dev/apple-touch-icon.png",
      "open_graph": {
        "description": "React is the library for web and native user interfaces. Build user interfaces out of individual pieces called components written in JavaScript. React is designed to let you seamlessly combine components written by independent people, teams, and organizations.",
        "image": "https://react.dev/images/og-home.png",
        "title": "React",
        "type": "website",
        "url": "https://react.dev/"
      },
      "twitter_card": {
        "card": "summary_large_image",
        "creator": "@reactjs",
        "description": "React is the library for web and native user interfaces. Build user interfaces out of individual pieces called components written in JavaScript. React is designed to let you seamlessly combine components written by independent people, teams, and organizations.",
        "image": "https://react.dev/images/og-home.png",
        "site": "@reactjs",
        "title": "React"
      },
      "alternate_languages": [
        "en",
        "es",
        "fr",
        "ja",
        "ko",
        "tr",
        "x-default",
        "zh-hans"
      ],
      "feeds": [
        "https://react.dev/rss.xml"
      ],
      "status_code": 206,
      "content_type": "text/html; charset=utf-8",
      "robots": null,
      "markdown": "![logo by @sawaratsuki1004 logo by @sawaratsuki1004](https://react.dev/_next/image?url=%2Fimages%2Fuwu.png&w=640&q=75)\n\n# React\n\nThe library for web and native user interfaces\n\n## Create user interfaces from components\n\nReact lets you build user interfaces out of individual pieces called components. Create your own React components like `Thumbnail`, `LikeButton`, and `Video`. Then combine them into entire screens, pages, and apps.\n\nWhether you work on your own or with thousands of other develope…",
      "depth": 1,
      "page_type": "home",
      "links": [],
      "text": null,
      "images": [],
      "emails": null,
      "html": null,
      "raw_html": null,
      "jsonld": null
    }
  ],
  "count": 25
}
```
