# Bing News Search

Search Bing News by keyword. Returns headline, URL, text excerpt, publication, publish date and thumbnail for each article. Sorts by relevance or newest and filters by time period, country and language.

## Endpoint

```
GET /v1/bing/news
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
| `query` | Yes | Search keyword |
| `pages` | No | Number of pages to fetch, 1-10 (default: 1). Each page returns up to 28 results |
| `country` | No | Country to search in, as a 2-letter code (default: us) |
| `language` | No | Language of the results, as a 2-letter code (default: en) |
| `sort_by` | No | Sort order: relevance (default), newest |
| `time` | No | How far back to search: any (default), hour, day, week, month |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `articles` | array | Array of matching news articles |
| `articles[].title` | string | Article headline |
| `articles[].url` | string | Article URL |
| `articles[].snippet` | string | Text excerpt from the article |
| `articles[].source_name` | string | Name of the publication (e.g. `The Guardian`) |
| `articles[].source_logo_url` | string | Publication logo URL |
| `articles[].thumbnail` | string | Thumbnail URL |
| `articles[].published_date` | string | When the article was published, as displayed (e.g. `2 hours ago`, `10/2/2025`) |
| `articles[].published_datetime_utc` | string | Approximate date and time published (UTC), worked out from the age Bing displays |
| `articles[].position` | integer | Position in the search results |
| `query` | string | Search keyword |
| `sort_by` | string | Sort order used |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/bing/news?query=electric%20cars" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/bing/news",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"query": "electric cars"}
)
print(response.json())
```

## Example Response

```json
{
  "articles": [
    {
      "title": "60 Minutes transcript: The rise of BYD's Chinese electric cars",
      "url": "https://www.msn.com/en-us/news/other/60-minutes-transcript-the-rise-of-byds-chinese-electric-cars/ar-AA2kqPJ7?ocid=BingNewsVerp",
      "snippet": "One of the most popular EVs in the world is unavailable in the United States because of tariffs and restrictions. 60 Minutes ...",
      "source_name": "CBS News on MSN",
      "source_logo_url": "https://www.bing.com/th?id=OJ.8MmhhQ3g034d0g&pid=news&w=87&h=16&rs=2",
      "thumbnail": "https://www.bing.com/th?id=ONUT.-fqCDUv-by1CjW2gJUiXoA&pid=News&w=234&h=132&c=14&rs=2&qlt=90",
      "published_date": "2 days ago",
      "published_datetime_utc": "2026-12-28T01:43:11Z",
      "position": 1
    },
    {
      "title": "Love ESports Expands Electric Vehicle Inventory as Puckipuppy Ebike for Sale Joins a Trending Lineup",
      "url": "https://www.jsonline.com/press-release/story/283515/love-esports-expands-electric-vehicle-inventory-as-puckipuppy-ebike-for-sale-joins-a-trending-lineup/",
      "snippet": "HOMOSASSA, FL - December 29, 2026 - PRESSADVANTAGE - Love ESports, an electric vehicle dealer based in Homosassa, ...",
      "source_name": "Milwaukee Journal Sentinel",
      "source_logo_url": "https://www.bing.com/th?id=OJ.721sTPkstdRg3A&pid=news&w=164&h=12&rs=2",
      "thumbnail": "https://www.bing.com/th?id=ONUT.ymm10dxmMu2X0wcB6_tZag&pid=News&w=234&h=132&c=14&rs=2&qlt=90",
      "published_date": "3 hours ago",
      "published_datetime_utc": "2026-12-29T22:43:11Z",
      "position": 2
    }
  ],
  "query": "electric cars",
  "sort_by": "relevance",
  "pages": 1,
  "count": 10
}
```
