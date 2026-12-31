# Similarweb Technology Details

Get Similarweb's data on a web technology by name or slug. Returns its category, description, pricing, number of websites using it and market share, plus the top websites, countries and website categories that use it, and alternatives.

## Endpoint

```
GET /v1/similarweb/technology
```

**Price:** $0.0075 per request
**Free tier:** 50 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.0075 |
| 10,001 to 50,000 | $0.0065 |
| 50,001 to 250,000 | $0.0055 |
| 250,001 to 1,000,000 | $0.0045 |
| Over 1,000,000 | $0.003 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `technology` | Yes | Technology name or slug (e.g. `Shopify`, `google-analytics`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `technology` | object | The technology |
| `technology.slug` | string | Similarweb slug of the technology |
| `technology.name` | string | Technology name |
| `technology.url` | string | Similarweb page URL |
| `technology.category` | string | Technology category (e.g. `Content Management System`) |
| `technology.subcategory` | string | Technology subcategory |
| `technology.website` | string | The technology's own website |
| `technology.description` | string | Description of the technology |
| `technology.pricing` | string | `Free`, `Paid` or `Free/Paid` |
| `technology.logo` | string | Logo URL |
| `technology.implies` | string | Technology or vendor that its use implies (e.g. `Google`) |
| `technology.website_count` | integer | Number of websites that use the technology |
| `technology.market_share` | number | Market share of the technology, as a fraction |
| `technology.snapshot_date` | string | Date of the data |
| `technology.top_websites` | array | Top websites that use the technology |
| `technology.top_websites[].domain` | string | Website domain |
| `technology.top_websites[].share` | number | The website's share of traffic to websites that use the technology, as a fraction |
| `technology.top_websites[].favicon` | string | Favicon URL |
| `technology.top_countries` | array | Top countries of the websites that use the technology |
| `technology.top_countries[].country` | string | 2-letter country code |
| `technology.top_countries[].share` | number | The country's share of the websites that use the technology, as a fraction |
| `technology.top_categories` | array | Top categories of the websites that use the technology |
| `technology.top_categories[].category_id` | string | Category ID (e.g. `lifestyle/fashion_and_apparel`) |
| `technology.top_categories[].share` | number | The category's share of the websites that use the technology, as a fraction |
| `technology.alternatives` | array | Alternative technologies |
| `technology.alternatives[].name` | string | Technology name |
| `technology.alternatives[].category` | string | Technology category (e.g. `Content Management System`) |
| `technology.alternatives[].pricing` | string | `Free`, `Paid` or `Free/Paid` |
| `technology.alternatives[].logo` | string | Logo URL |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/technology?technology=wordpress" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/technology",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"technology": "wordpress"}
)
print(response.json())
```

## Example Response

```json
{
  "technology": {
    "slug": "wordpress",
    "name": "WordPress",
    "url": "https://www.similarweb.com/technology/wordpress/",
    "category": "Content Management System",
    "subcategory": "Content Management System",
    "website": "wordpress.org",
    "description": "A semantic personal publishing platform with a focus on aesthetics, web standards, and usability.",
    "pricing": "Free",
    "logo": "https://s3.amazonaws.com/s3-static-us-east-1.similarweb.com/technographics/id=1148",
    "implies": null,
    "website_count": 57303527,
    "market_share": 0.008034,
    "snapshot_date": "2026-12-28",
    "top_websites": [
      {
        "domain": "canva.com",
        "share": 0.075761,
        "favicon": "https://site-images.similarcdn.com/image?url=canva.com&t=2&s=1&h=76c69b938e0fc8e4bebe1e545dba8f4ad7bd78aec8c65f149f36030ee1036a65"
      },
      {
        "domain": "fandom.com",
        "share": 0.052014,
        "favicon": "https://site-images.similarcdn.com/image?url=fandom.com&t=2&s=1&h=285c419cea12e9eca78123e80a368fd3a390e10303a3c4ffb70447e980df3212"
      }
    ],
    "top_countries": [
      {
        "country": "US",
        "share": 0.404762
      },
      {
        "country": "IN",
        "share": 0.166667
      }
    ],
    "top_categories": [
      {
        "category_id": "news_and_media",
        "share": 0.25
      },
      {
        "category_id": "adult",
        "share": 0.095238
      }
    ],
    "alternatives": [
      {
        "name": "Tumblr",
        "category": "Content Management System",
        "pricing": "Free",
        "logo": "https://s3.amazonaws.com/s3-static-us-east-1.similarweb.com/technographics/id=707"
      },
      {
        "name": "Elementor",
        "category": "Content Management System",
        "pricing": "Free/Paid",
        "logo": "https://s3.amazonaws.com/s3-static-us-east-1.similarweb.com/technographics/id=4498"
      }
    ]
  }
}
```
