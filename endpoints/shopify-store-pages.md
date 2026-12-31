# Shopify Store Pages

Get the pages a Shopify store has published, such as About and size guide pages, by domain. Returns each page's title, handle, URL, content as HTML and plain text, and the dates it was published, created and last updated.

## Endpoint

```
GET /v1/shopify/store/pages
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
| `domain` | Yes | Store domain (e.g. `allbirds.com`) |
| `pages` | No | Number of pages to fetch, 1-100 (default: 1). Each page returns up to 250 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `store_pages` | array | Array of the store's published pages |
| `store_pages[].page_id` | string | Page ID |
| `store_pages[].title` | string | Page title |
| `store_pages[].handle` | string | Page handle, the last part of its URL path |
| `store_pages[].url` | string | Page URL |
| `store_pages[].body_html` | string | Page content as HTML |
| `store_pages[].body_text` | string | Page content as plain text |
| `store_pages[].published_at` | string | Date and time published (UTC) |
| `store_pages[].created_at` | string | Date and time created (UTC) |
| `store_pages[].updated_at` | string | Date and time last updated (UTC) |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/shopify/store/pages?domain=kith.com" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/shopify/store/pages",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"domain": "kith.com"}
)
print(response.json())
```

## Example Response

```json
{
  "store_pages": [
    {
      "page_id": "79175024768",
      "title": "Europe",
      "handle": "0dc2370319552de37b020d92e0cdb21a",
      "url": "https://kith.com/pages/0dc2370319552de37b020d92e0cdb21a",
      "body_html": "<a href=\"http://eu.kith.com/\">Refer</a>",
      "body_text": "Refer",
      "published_at": "2021-03-02 19:14:51",
      "created_at": "2021-02-26 23:16:23",
      "updated_at": "2026-07-01 21:00:45"
    },
    {
      "page_id": "647528455",
      "title": "About Kith Treats",
      "handle": "about-treats",
      "url": "https://kith.com/pages/about-treats",
      "body_html": "<p style=\"text-align: center;\"><img alt=\"\" src=\"//cdn.shopify.com/s/files/1/0094/2252/files/DSC_5657_copy.jpg?v=1519148284\" style=\"float: none;\"></p>\r\n<p>Before building his footwear and apparel empire, fashion and retail force Ronnie Fieg’s first foray into entrepreneurship was with something far more palatable. Being that his parents didn’t allow him to eat sugary cereals at home, he would sell the school lunch they would pack for him each morning and use the money to buy himself his favorite…",
      "body_text": "Before building his footwear and apparel empire, fashion and retail force Ronnie Fieg’s first foray into entrepreneurship was with something far more palatable. Being that his parents didn’t allow him to eat sugary cereals at home, he would sell the school lunch they would pack for him each morning and use the money to buy himself his favorite cereals, turning his profits into a daily indulgence. Since then, he dreamed of opening New York’s first dedicated cereal bar. He held onto, developed, an…",
      "published_at": "2018-02-20 17:22:00",
      "created_at": "2018-02-20 17:25:41",
      "updated_at": "2026-07-01 21:00:45"
    }
  ],
  "has_next_page": true,
  "pages": 1,
  "count": 250
}
```
