# Xiaohongshu Trending Searches

Get the search terms trending on Xiaohongshu now, in ranked order. Returns the term, position, popularity score, badge and search results URL for each.

## Endpoint

```
GET /v1/xiaohongshu/trending/searches
```

**Price:** $0.017 per request
**Free tier:** 20 requests/month

### Volume pricing

| Requests per month | Price per request |
|---|---|
| First 10,000 | $0.017 |
| 10,001 to 50,000 | $0.0145 |
| 50,001 to 250,000 | $0.012 |
| 250,001 to 1,000,000 | $0.01 |
| Over 1,000,000 | $0.007 |

Free requests count toward the first band. Only requests above each threshold get the lower rate. Counts reset on the 1st of each month (UTC). [How it works](/docs/pricing#volume-pricing).

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `trends` | array | Array of trending searches |
| `trends[].query` | string | Trending search term |
| `trends[].position` | integer | Position in the list, starting at 1 |
| `trends[].trend_id` | string | ID of the trending search |
| `trends[].hot_value` | integer | Popularity score of the search term |
| `trends[].is_hot_value_estimated` | boolean | Whether `hot_value` is a rounded figure |
| `trends[].hot_value_text` | string | Popularity score as displayed (e.g. `920.8w`, where `w` is 10,000) |
| `trends[].label` | string | Badge shown next to the term (e.g. `热` for hot) |
| `trends[].label_icon_url` | string | Badge icon URL |
| `trends[].url` | string | URL of the search results page for the term |
| `trends[].updated_at` | string | Date and time of the trending list (UTC) |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/xiaohongshu/trending/searches" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/xiaohongshu/trending/searches",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "trends": [
    {
      "query": "用万能旅行拍照姿势美美出片",
      "position": 1,
      "trend_id": "dora_2178732",
      "hot_value": 9208000,
      "is_hot_value_estimated": true,
      "hot_value_text": "920.8w",
      "label": "热",
      "label_icon_url": "https://picasso-static.xiaohongshu.com/fe-platform/cfd317ff14757c7ede6ef5176ec487589565e49e.png",
      "url": "https://www.xiaohongshu.com/search_result?keyword=%E7%94%A8%E4%B8%87%E8%83%BD%E6%97%85%E8%A1%8C%E6%8B%8D%E7%85%A7%E5%A7%BF%E5%8A%BF%E7%BE%8E%E7%BE%8E%E5%87%BA%E7%89%87",
      "updated_at": "2026-12-30 01:55:43"
    },
    {
      "query": "耗时三年拍下古诗词里的中国",
      "position": 2,
      "trend_id": "dora_2161449",
      "hot_value": 9112000,
      "is_hot_value_estimated": true,
      "hot_value_text": "911.2w",
      "label": "热",
      "label_icon_url": "https://picasso-static.xiaohongshu.com/fe-platform/cfd317ff14757c7ede6ef5176ec487589565e49e.png",
      "url": "https://www.xiaohongshu.com/search_result?keyword=%E8%80%97%E6%97%B6%E4%B8%89%E5%B9%B4%E6%8B%8D%E4%B8%8B%E5%8F%A4%E8%AF%97%E8%AF%8D%E9%87%8C%E7%9A%84%E4%B8%AD%E5%9B%BD",
      "updated_at": "2026-12-30 01:55:43"
    }
  ],
  "count": 20
}
```
