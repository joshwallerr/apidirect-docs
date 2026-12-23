# Medium Tag Articles

Get the latest Medium articles under a tag, newest first. Returns 25 articles per page with title, author name, publish date, URL and an HTML preview.

## Endpoint

```
GET /v1/medium/tag/articles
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
| `tag` | Yes | Tag slug (e.g. python or machine-learning) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 25 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `articles` | array | Array of the tag's latest articles, newest first |
| `articles[].id` | string | Article ID |
| `articles[].title` | string | Article title |
| `articles[].url` | string | Article URL |
| `articles[].date` | string | Date and time published (UTC) |
| `articles[].creator` | string | Author's display name |
| `articles[].description` | string | HTML preview with the cover image, opening text and article link |
| `tag` | string | Echo of the tag |
| `has_next_page` | boolean | Whether more results are available |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/medium/tag/articles?tag=python" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/medium/tag/articles",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"tag": "python"}
)
print(response.json())
```

## Example Response

```json
{
  "articles": [
    {
      "id": "c21847546c73",
      "title": "Yolo ｜ Object Detection",
      "url": "https://medium.com/@mikecode/yolo-object-detection-c21847546c73",
      "date": "2026-12-22 21:49:27",
      "creator": "Mike Code",
      "description": "<div class=\"medium-feed-item\"><p class=\"medium-feed-snippet\">We will use yolo to detect object</p><p class=\"medium-feed-link\"><a href=\"https://medium.com/@mikecode/yolo-object-detection-c21847546c73\">Continue reading on Medium »</a></p></div>"
    },
    {
      "id": "7ece46aaf88c",
      "title": "My Pipeline Passed Every Check, Then Reported a Rating of 1,605 out of 10",
      "url": "https://medium.com/@aminatitich/my-pipeline-passed-every-check-then-reported-a-rating-of-1-605-out-of-10-7ece46aaf88c",
      "date": "2026-12-22 21:32:21",
      "creator": "Amina Titich",
      "description": "<div class=\"medium-feed-item\"><p class=\"medium-feed-image\"><a href=\"https://medium.com/@aminatitich/my-pipeline-passed-every-check-then-reported-a-rating-of-1-605-out-of-10-7ece46aaf88c\"><img src=\"https://cdn-images-1.medium.com/max/1024/1*5KHpGR7foeEiRo8SpEI2aw.png\"></a></p><p class=\"medium-feed-snippet\">Local-first agentic ETL with DuckDB, Medallion layers and an LLM that doesn’t write the aggregation SQL</p><p class=\"medium-feed-link\"><a href=\"https://medium.com/@aminatitich/my-pipeline-passe…"
    }
  ],
  "tag": "python",
  "has_next_page": true,
  "pages": 1,
  "count": 25
}
```
