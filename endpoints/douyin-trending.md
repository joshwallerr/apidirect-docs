# Douyin Trending Searches

Get the searches trending on Douyin now. Returns each search term with its position, popularity score, views, highest position reached, start time and cover image, plus the time the list was updated.

## Endpoint

```
GET /v1/douyin/trending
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

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `trends` | array | Array of trending searches |
| `trends[].query` | string | Trending search term |
| `trends[].position` | integer | Current position in the list, starting at 1 |
| `trends[].hot_value` | integer | Douyin's popularity score for the search |
| `trends[].views` | integer | Number of views |
| `trends[].video_count` | integer | Number of videos Douyin lists for the search |
| `trends[].discuss_video_count` | integer | Number of discussion videos Douyin lists for the search |
| `trends[].max_rank` | integer | Highest position the search has reached |
| `trends[].label` | integer | Numeric code of the label Douyin shows next to the search |
| `trends[].word_type` | integer | Numeric code of the entry's type |
| `trends[].trend_id` | string | Trend ID |
| `trends[].date` | string | Date and time the search started trending (UTC) |
| `trends[].cover` | string | Cover image URL |
| `updated_at` | string | Date and time the list was updated (UTC) |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/douyin/trending" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/douyin/trending",
    headers={"X-API-Key": "YOUR_API_KEY"}
)
print(response.json())
```

## Example Response

```json
{
  "trends": [
    {
      "query": "浓眉加盟勇士",
      "position": 1,
      "hot_value": 12164097,
      "views": 68018384,
      "video_count": 12,
      "discuss_video_count": 1,
      "max_rank": 1,
      "label": 1,
      "word_type": 1,
      "trend_id": "2844498",
      "date": "2026-12-29 22:56:43",
      "cover": "https://p5-ex-gddgtc-sign.douyinpic.com/tos-cn-p-0015c000-ce/oARmBf8CAiPoIPCclC1wiBJ0IPegAyxwQE7wzL~noop.jpeg?lk3s=bfd515bb&x-expires=1798614000&x-signature=dQUgZeK74gfT6UJYqfipO7KlbYI%3D&from=3218412987"
    },
    {
      "query": "年末将至请健康请幸福请顺利",
      "position": 2,
      "hot_value": 11205088,
      "views": 64921988,
      "video_count": 3,
      "discuss_video_count": 1,
      "max_rank": 2,
      "label": 3,
      "word_type": 1,
      "trend_id": "2843933",
      "date": "2026-12-29 10:58:43",
      "cover": "https://p26-sign.douyinpic.com/tos-cn-i-0813c000-ce/oMXffAZsyAb5TizAQf1SB2lJ4kk8QYfADPcAIM~noop.jpeg?lk3s=bfd515bb&x-expires=1798614000&x-signature=p71kvwvSC6jPDWtqXImQT8porpk%3D&from=3218412987"
    }
  ],
  "updated_at": "2026-12-30 01:44:22",
  "count": 51
}
```
