# Similarweb Website Competitors

Get a website's closest competitors on Similarweb by domain or URL. Returns each competitor's affinity, global, country and category ranks with their change, bounce rate, pages per visit, visit duration, category and company, plus the same figures for the website itself.

## Endpoint

```
GET /v1/similarweb/website/competitors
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
| `domain` | Yes | Website domain or URL (e.g. `shopify.com`) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `site` | object | The website you passed |
| `site.domain` | string | Website domain |
| `site.description` | string | Website description |
| `site.category_id` | string | Category ID (e.g. `lifestyle/fashion_and_apparel`) |
| `site.global_rank` | integer | Rank among websites worldwide |
| `site.global_rank_change` | integer | Places moved in the global rank since the previous month; positive is up |
| `site.country` | string | 2-letter code of the country the country rank is for |
| `site.country_rank` | integer | Rank among websites in `country` |
| `site.country_rank_change` | integer | Places moved in the country rank since the previous month; positive is up |
| `site.category_rank` | integer | Rank among websites in the same category |
| `site.category_rank_change` | integer | Places moved in the category rank since the previous month; positive is up |
| `site.bounce_rate` | number | Share of visits that view a single page, as a fraction |
| `site.pages_per_visit` | number | Average number of pages viewed per visit |
| `site.average_visit_duration_seconds` | integer | Average visit duration in seconds |
| `site.company_name` | string | Name of the company behind the website |
| `site.company_parent_domain` | string | Domain of the parent company |
| `site.company_category_id` | string | Category ID of the company (e.g. `lifestyle/fashion_and_apparel`) |
| `site.has_google_analytics_data` | boolean | Whether the website shares its Google Analytics data with Similarweb |
| `site.favicon` | string | Favicon URL |
| `site.desktop_screenshot_url` | string | URL of a desktop screenshot of the website |
| `site.mobile_screenshot_url` | string | URL of a mobile screenshot of the website |
| `competitors` | array | Array of competing websites, closest match at the top |
| `competitors[].domain` | string | Website domain |
| `competitors[].description` | string | Website description |
| `competitors[].category_id` | string | Category ID (e.g. `lifestyle/fashion_and_apparel`) |
| `competitors[].global_rank` | integer | Rank among websites worldwide |
| `competitors[].global_rank_change` | integer | Places moved in the global rank since the previous month; positive is up |
| `competitors[].country` | string | 2-letter code of the country the country rank is for |
| `competitors[].country_rank` | integer | Rank among websites in `country` |
| `competitors[].country_rank_change` | integer | Places moved in the country rank since the previous month; positive is up |
| `competitors[].category_rank` | integer | Rank among websites in the same category |
| `competitors[].category_rank_change` | integer | Places moved in the category rank since the previous month; positive is up |
| `competitors[].bounce_rate` | number | Share of visits that view a single page, as a fraction |
| `competitors[].pages_per_visit` | number | Average number of pages viewed per visit |
| `competitors[].average_visit_duration_seconds` | integer | Average visit duration in seconds |
| `competitors[].company_name` | string | Name of the company behind the website |
| `competitors[].company_parent_domain` | string | Domain of the parent company |
| `competitors[].company_category_id` | string | Category ID of the company (e.g. `lifestyle/fashion_and_apparel`) |
| `competitors[].has_google_analytics_data` | boolean | Whether the website shares its Google Analytics data with Similarweb |
| `competitors[].favicon` | string | Favicon URL |
| `competitors[].desktop_screenshot_url` | string | URL of a desktop screenshot of the website |
| `competitors[].mobile_screenshot_url` | string | URL of a mobile screenshot of the website |
| `competitors[].affinity` | number | Similarity to the website, from 0 to 1; the closest competitor is 1 |
| `domain` | string | Website domain |
| `url` | string | Similarweb page URL |
| `snapshot_date` | string | First day of the month the data covers |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/similarweb/website/competitors?domain=allbirds.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/similarweb/website/competitors",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "allbirds.com"}
)
print(response.json())
```

## Example Response

```json
{
  "site": {
    "domain": "allbirds.com",
    "description": "The world’s most comfortable shoes, made with natural materials like merino wool, eucalyptus tree fiber, and sugar cane, Allbirds has created the comfiest shoes on the planet.",
    "category_id": "lifestyle/fashion_and_apparel",
    "global_rank": 29727,
    "global_rank_change": 48379,
    "country": "US",
    "country_rank": 6340,
    "country_rank_change": 10807,
    "category_rank": 342,
    "category_rank_change": 284,
    "bounce_rate": 0.300883,
    "pages_per_visit": 5.706179,
    "average_visit_duration_seconds": 144,
    "company_name": "AllBirds",
    "company_parent_domain": "allbirds.com",
    "company_category_id": "lifestyle/fashion_and_apparel",
    "has_google_analytics_data": false,
    "favicon": "https://site-images.similarcdn.com/image?url=allbirds.com&t=2&s=1&h=eb9bbb9c4dadb0cdcc2a412f288351e48299f630cbff6de2f471e0b4c4bd0e84",
    "desktop_screenshot_url": "https://site-images.similarcdn.com/image?url=allbirds.com&t=1&s=1&h=eb9bbb9c4dadb0cdcc2a412f288351e48299f630cbff6de2f471e0b4c4bd0e84",
    "mobile_screenshot_url": "https://site-images.similarcdn.com/image?url=allbirds.com&t=4&s=1&h=eb9bbb9c4dadb0cdcc2a412f288351e48299f630cbff6de2f471e0b4c4bd0e84"
  },
  "competitors": [
    {
      "domain": "kizik.com",
      "description": "Kizik: The easiest shoe you'll ever put on. No tying, no pulling, no heel crushing, no hands. Never bend down to put on shoes again. Free shipping and returns!",
      "category_id": "news_and_media",
      "global_rank": 16700,
      "global_rank_change": 9875,
      "country": "US",
      "country_rank": 3560,
      "country_rank_change": 2199,
      "category_rank": 166,
      "category_rank_change": 106,
      "bounce_rate": 0.348968,
      "pages_per_visit": 7.104765,
      "average_visit_duration_seconds": 131,
      "company_name": "Kizik",
      "company_parent_domain": "kizik.com",
      "company_category_id": "news_and_media",
      "has_google_analytics_data": false,
      "favicon": "https://site-images.similarcdn.com/image?url=kizik.com&t=2&s=1&h=d5ffb5c23fe263c95c13afc3a6ac68b25933e27725adeb01e520a37bf8a3bd78",
      "desktop_screenshot_url": "https://site-images.similarcdn.com/image?url=kizik.com&t=1&s=1&h=d5ffb5c23fe263c95c13afc3a6ac68b25933e27725adeb01e520a37bf8a3bd78",
      "mobile_screenshot_url": "https://site-images.similarcdn.com/image?url=kizik.com&t=4&s=1&h=d5ffb5c23fe263c95c13afc3a6ac68b25933e27725adeb01e520a37bf8a3bd78",
      "affinity": 1.0
    }
  ],
  "domain": "allbirds.com",
  "url": "https://www.similarweb.com/website/allbirds.com/competitors/",
  "snapshot_date": "2026-11-01",
  "count": 10
}
```
