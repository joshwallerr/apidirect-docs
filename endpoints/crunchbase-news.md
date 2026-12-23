# Crunchbase News

Get Crunchbase News articles, newest first. Search by keyword, section and publish date. Returns each article's title, excerpt, URL, dates, author, sections and reading time.

## Endpoint

```
GET /v1/crunchbase/news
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
| `query` | No | Words to search for in the articles (e.g. series A) |
| `section` | No | Section name or slug (e.g. Fintech or venture) |
| `published_after` | No | Published on or after this date (YYYY-MM-DD) |
| `published_before` | No | Published on or before this date (YYYY-MM-DD) |
| `page` | No | Page number (default: 1). Each page returns up to 50 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `articles` | array | Array of articles, newest first |
| `articles[].id` | integer | Article ID |
| `articles[].title` | string | Headline |
| `articles[].snippet` | string | Excerpt |
| `articles[].url` | string | Article URL |
| `articles[].date` | string | Date and time published (UTC) |
| `articles[].updated_at` | string | Date and time last modified (UTC) |
| `articles[].author_name` | string | Author's name |
| `articles[].author_id` | integer | Author ID |
| `articles[].sections` | array | Sections the article is filed under (e.g. `Venture`) |
| `articles[].tag_ids` | array | IDs of the article's tags |
| `articles[].image_url` | string | Featured image URL |
| `articles[].reading_time` | string | Reading time (e.g. `4 minutes`) |
| `total` | integer | Total number of matching results |
| `total_pages` | integer | Total number of pages |
| `has_next_page` | boolean | Whether more results are available |
| `query` | string | Echo of the search query |
| `page` | integer | Current page number |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/crunchbase/news" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/crunchbase/news",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "articles": [
    {
      "id": 94490,
      "title": "Crunchbase Predicts: What Startup Buyers Will Look For In 2027",
      "snippet": "Industry sources who spoke with Crunchbase News expect startup acquisitions to pick up in 2027 as more companies opt to buy AI technology, while Crunchbase predictive intelligence points to generative AI and agentic AI startups as the likeliest targets.",
      "url": "https://news.crunchbase.com/ma/ai-startup-acquisition-predictions-outlook-2027-companies-agentic-genai/",
      "date": "2026-12-08 04:00:07",
      "updated_at": "2026-12-07 13:34:59",
      "author_name": "Mary Ann Azevedo",
      "author_id": 1044,
      "sections": [
        "Artificial intelligence",
        "Business",
        "M&A"
      ],
      "tag_ids": [
        2078,
        141
      ],
      "image_url": "https://news.crunchbase.com/wp-content/uploads/MA-shopping.jpg",
      "reading_time": "9 minutes"
    },
    {
      "id": 94543,
      "title": "Crunchbase Data: Buyers Are Writing Much Bigger Checks For Startups, Especially In AI",
      "snippet": "Startup buyers seem to be increasingly willing to write big checks for sought-after companies.",
      "url": "https://news.crunchbase.com/ma/ai-startup-acquisitions-size-deal-volume-data-2026/",
      "date": "2026-12-21 04:00:37",
      "updated_at": "2026-12-16 11:22:48",
      "author_name": "Mary Ann Azevedo",
      "author_id": 1044,
      "sections": [
        "Artificial intelligence",
        "Business",
        "M&A"
      ],
      "tag_ids": [
        141
      ],
      "image_url": "https://news.crunchbase.com/wp-content/uploads/mergers_and_acquisitions.jpg",
      "reading_time": "3 minutes"
    }
  ],
  "total": 8883,
  "total_pages": 178,
  "has_next_page": true,
  "query": null,
  "page": 1,
  "count": 50
}
```
