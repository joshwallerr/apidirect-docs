# Bing Web Search

Search the web on Bing by keyword. Returns title, URL, snippet, website name, domain, date and position for each result, plus Bing's estimate of the total number of results. Filters by country, language, time period and SafeSearch level.

## Endpoint

```
GET /v1/bing/search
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
| `query` | Yes | Search keyword |
| `country` | No | Country to search in, as a 2-letter code (default: us) |
| `language` | No | Language of the results, as a 2-letter code (default: en) |
| `time` | No | How far back to search: any (default), day, week, month, year |
| `safe_search` | No | SafeSearch level: off (default), moderate, strict |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `results` | array | Array of web results |
| `results[].title` | string | Title of the page |
| `results[].url` | string | URL of the page |
| `results[].displayed_link` | string | URL as displayed with the result, in breadcrumb form |
| `results[].source` | string | Name of the website (e.g. `WIRED`) |
| `results[].domain` | string | Domain of the website (e.g. `www.wired.com`) |
| `results[].snippet` | string | Text excerpt shown with the result |
| `results[].date` | string | Date shown with the result (e.g. `Dec 8, 2026`) |
| `results[].position` | integer | Position in the search results |
| `total` | integer | Bing's estimate of the total number of results |
| `query` | string | Search keyword |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/bing/search?query=best%20running%20shoes" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/bing/search",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "best running shoes"}
)
print(response.json())
```

## Example Response

```json
{
  "results": [
    {
      "title": "The 15 Best Running Shoes of 2026, Tested by Runner’s World",
      "url": "https://www.runnersworld.com/gear/a19663621/best-running-shoes/",
      "displayed_link": "https://www.runnersworld.com › gear › best-running-shoes",
      "source": "Runner's World",
      "domain": "www.runnersworld.com",
      "snippet": "Find the best running shoes of 2026, including Runner’s World–tested picks from …",
      "date": "Dec 8, 2026",
      "position": 1
    },
    {
      "title": "Best Running Shoes Of 2026 - RunToTheFinish",
      "url": "https://runtothefinish.com/best-running-shoes/",
      "displayed_link": "https://runtothefinish.com › best-running-shoes",
      "source": "RunToTheFinish",
      "domain": "runtothefinish.com",
      "snippet": "The best running shoes right now after thousands of miles of testing from our team. We've got options for every …",
      "date": "Nov 11, 2026",
      "position": 3
    }
  ],
  "total": 1140000,
  "query": "best running shoes",
  "count": 10
}
```
