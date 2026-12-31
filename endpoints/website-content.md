# Website Page Content

Get the content of any web page by URL as Markdown, plain text or HTML. Returns the title, description, author, dates, language, Open Graph and Twitter card tags, and on request the page's links, images, JSON-LD and email addresses.

## Endpoint

```
GET /v1/website/content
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
| `url` | Yes | Page URL (e.g. `https://example.com/pricing`) |
| `formats` | No | Content formats to return, comma-separated: markdown, text, html, raw_html, metadata, links, images, jsonld (default: markdown,metadata) |
| `render` | No | When to render the page in a browser: auto (default), never, force |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `url` | string | Page URL after redirects |
| `title` | string | Page title |
| `description` | string | Page description |
| `canonical_url` | string | Canonical URL set by the page |
| `language` | string | Language code of the page (e.g. `en`) |
| `site_name` | string | Name of the website |
| `author_name` | string | Author set by the page, as a name or a profile URL |
| `published_at` | string | Date and time the page was published (UTC) |
| `updated_at` | string | Date and time the page was last updated (UTC) |
| `section` | string | Site section the page belongs to (e.g. `World news`) |
| `keywords` | array | Keywords set by the page |
| `favicon` | string | Favicon URL |
| `open_graph` | object | Open Graph tags as key and value pairs |
| `twitter_card` | object | Twitter card tags as key and value pairs |
| `alternate_languages` | array | Language codes of the page's alternate versions (e.g. `de-CH`) |
| `feeds` | array | URLs of the RSS and Atom feeds the page links to |
| `status_code` | integer | HTTP status code of the response |
| `content_type` | string | Content type of the response (e.g. `text/html`) |
| `robots` | string | Content of the page's robots meta tag (e.g. `index, follow`) |
| `markdown` | string | Main content as Markdown (when `formats` includes `markdown`) |
| `text` | string | Main content as plain text (when `formats` includes `text`) |
| `html` | string | Main content as cleaned HTML (when `formats` includes `html`) |
| `links` | array | Links on the page (when `formats` includes `links`) |
| `links[].url` | string | Link URL |
| `links[].text` | string | Link text |
| `links[].rel` | string | Value of the link's `rel` attribute (e.g. `nofollow`) |
| `links[].is_internal` | boolean | Whether the link stays on the same registered domain, subdomains included |
| `images` | array | Images on the page (when `formats` includes `images`) |
| `images[].url` | string | Image URL |
| `images[].alt` | string | Image alt text |
| `images[].is_og_image` | boolean | Whether it is the page's Open Graph image |
| `jsonld` | object | JSON-LD structured data on the page (when `formats` includes `jsonld`) |
| `jsonld.types` | array | Schema.org types in the JSON-LD (e.g. `Product`, `NewsArticle`) |
| `jsonld.objects` | array | The JSON-LD objects as they appear on the page |
| `emails` | array | Email addresses found on the page (when `formats` includes `text`) |
| `raw_html` | string | Full HTML source of the page (when `formats` includes `raw_html`) |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/website/content?url=https%3A%2F%2Fdeveloper.mozilla.org%2Fen-US%2Fdocs%2FWeb%2FJavaScript%2FGuide%2FIntroduction" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/website/content",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Introduction"}
)
print(response.json())
```

## Example Response

```json
{
  "url": "https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Introduction",
  "title": "Introduction - JavaScript | MDN",
  "description": "This chapter introduces JavaScript and discusses some of its fundamental concepts.",
  "canonical_url": "https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Introduction",
  "language": "en",
  "site_name": "MDN Web Docs",
  "author_name": null,
  "published_at": null,
  "updated_at": null,
  "section": null,
  "keywords": [],
  "favicon": "https://developer.mozilla.org/favicon.ico",
  "open_graph": {
    "description": "This chapter introduces JavaScript and discusses some of its fundamental concepts.",
    "image": "https://developer.mozilla.org/mdn-social-image.46ac2375.png",
    "image:alt": "The MDN logo",
    "image:height": "1024",
    "image:type": "image/png",
    "image:width": "1024",
    "locale": "en_US",
    "site_name": "MDN Web Docs",
    "title": "Introduction - JavaScript | MDN",
    "url": "https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Introduction"
  },
  "twitter_card": {
    "card": "summary",
    "creator": "MozDevNet"
  },
  "alternate_languages": [],
  "feeds": [
    "https://developer.mozilla.org/en-US/blog/rss.xml"
  ],
  "status_code": 206,
  "content_type": "text/html",
  "robots": null,
  "markdown": "This guide assumes you have the following basic background:\n\n- A general understanding of the Internet and the World Wide Web ([WWW](https://developer.mozilla.org/en-US/docs/Glossary/World_Wide_Web)).\n- Good working knowledge of HyperText Markup Language ([HTML](https://developer.mozilla.org/en-US/docs/Glossary/HTML)).\n- Some programming experience. If you are new to programming, try one of the tutorials linked on the main page about [JavaScript](https://developer.mozilla.org/en-US/docs/Web/Java…",
  "text": null,
  "html": null,
  "links": [],
  "images": [],
  "jsonld": null,
  "emails": null,
  "raw_html": null
}
```
