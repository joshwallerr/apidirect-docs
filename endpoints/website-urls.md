# Website URLs

List up to 1,000 URLs of a website from its sitemaps and homepage links. Returns each URL with its page type, such as docs, blog, product or pricing, plus the sitemaps found and the number of URLs of each type.

## Endpoint

```
GET /v1/website/urls
```

**Price:** $0.005 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.005 |
| 10,001 to 50,000 | $0.004 |
| 50,001 to 250,000 | $0.0035 |
| 250,001 to 1,000,000 | $0.003 |
| Over 1,000,000 | $0.002 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `url` | Yes | Website URL (e.g. `https://docs.python.org`) |
| `query` | No | Text to look for in the URLs, with matching URLs returned at the top of the list (e.g. `/docs`) |
| `include_subdomains` | No | Set to true to include the subdomain URLs listed in the sitemaps |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `urls` | array | Array of URLs found on the website |
| `urls[].url` | string | URL found on the website |
| `urls[].page_type` | string | Type of page: `home`, `pricing`, `docs`, `blog`, `product`, `legal`, `contact`, `about` or `other` |
| `sitemaps` | array | URLs of the sitemaps found |
| `site_url` | string | Root URL of the website |
| `page_type_counts` | object | Number of returned URLs of each page type |
| `has_robots_txt` | boolean | Whether the website has a robots.txt file |
| `sitemap_url_count` | integer | Number of URLs found in the sitemaps |
| `homepage_link_count` | integer | Number of links found on the homepage |
| `query` | string | Value passed as `query` |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/website/urls?url=https%3A%2F%2Fdocs.python.org" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/website/urls",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "https://docs.python.org"}
)
print(response.json())
```

## Example Response

```json
{
  "urls": [
    {
      "url": "https://docs.python.org/3.11/",
      "page_type": "other"
    },
    {
      "url": "https://docs.python.org/3.12/",
      "page_type": "other"
    }
  ],
  "sitemaps": [
    "https://docs.python.org/sitemap.xml"
  ],
  "site_url": "https://docs.python.org",
  "page_type_counts": {
    "about": 1,
    "docs": 4,
    "home": 6,
    "other": 46
  },
  "has_robots_txt": true,
  "sitemap_url_count": 7,
  "homepage_link_count": 56,
  "query": null,
  "count": 57
}
```
