# Google Trends Trending Now

Get the newest trending searches in a country from Google Trends. Returns each trend's search term, approximate search volume, start time and image, with news articles about it.

## Endpoint

```
GET /v1/googletrends/trending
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
| `country` | No | 2-letter country code (default: us) |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `trends` | array | Array of trending searches, newest first |
| `trends[].query` | string | Trending search term |
| `trends[].traffic_text` | string | Approximate number of searches as displayed (e.g. `1000+`) |
| `trends[].traffic` | integer | Approximate number of searches |
| `trends[].image_url` | string | Image URL of the trend |
| `trends[].started_at` | string | Date and time the trend started (UTC) |
| `trends[].articles` | array | News articles about the trend |
| `trends[].articles[].title` | string | Article title |
| `trends[].articles[].url` | string | Article URL |
| `trends[].articles[].source` | string | Name of the publication |
| `trends[].articles[].image_url` | string | Article image URL |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/googletrends/trending?country=us" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/googletrends/trending",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"country": "us"}
)
print(response.json())
```

## Example Response

```json
{
  "trends": [
    {
      "query": "kyrie irving",
      "traffic_text": "2000+",
      "traffic": 2000,
      "image_url": "https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcTN-USz8F3hqu7jyjI49vWOcm472pylXIdtbUDu_-ZE6flH4mTmZgpN6Q5vdvs",
      "started_at": "2026-12-30 01:30:00",
      "articles": [
        {
          "title": "A New Kyrie Irving Blockbuster NBA Trade Idea",
          "url": "https://bleacherreport.com/articles/25549686-new-kyrie-irving-blockbuster-nba-trade-idea",
          "source": "Bleacher Report",
          "image_url": "https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcTN-USz8F3hqu7jyjI49vWOcm472pylXIdtbUDu_-ZE6flH4mTmZgpN6Q5vdvs"
        },
        {
          "title": "Cooper Flagg’s emergence should change the Mavericks’ Kyrie Irving trade plans",
          "url": "https://thesmokingcuban.com/cooper-flagg-emergence-should-change-mavericks-kyrie-irving-trade-plans",
          "source": "The Smoking Cuban",
          "image_url": "https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcQxZYUMZGO8qCTdhWe6gpfn0pq9e55aTEuipQGqeK3nkxZrpoff-21JoBTDBvk"
        }
      ]
    }
  ],
  "count": 10
}
```
