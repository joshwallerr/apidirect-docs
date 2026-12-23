# Pinterest Pin Comments

Get the comments on a Pinterest pin by URL or ID. Returns each comment's text, author, date, reply and helpful counts and whether the pin owner highlighted it, plus the total number of comments.

## Endpoint

```
GET /v1/pinterest/pin/comments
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
| `url` | Yes | Pin URL or numeric pin ID (e.g. https://www.pinterest.com/pin/99360735500167749/) |
| `pages` | No | Number of pages to fetch, 1-20 (default: 1). Each page returns up to 50 results |

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `comments` | array | Array of comments |
| `comments[].comment_id` | string | Comment ID |
| `comments[].text` | string | Comment text |
| `comments[].type` | string | Comment type (e.g. `aggregatedcomment`) |
| `comments[].replies` | integer | Number of replies |
| `comments[].helpful_count` | integer | Number of times marked helpful |
| `comments[].highlighted_by_pin_owner` | boolean | Whether the pin's owner highlighted the comment |
| `comments[].date` | string | Date and time created (UTC) |
| `comments[].author` | string | Commenter's username |
| `comments[].author_name` | string | Commenter's display name |
| `comments[].author_avatar` | string | Commenter's profile photo URL |
| `aggregated_pin_id` | string | Aggregated pin ID |
| `comments_disabled` | boolean | Whether comments are turned off for the pin |
| `total` | integer | Total number of comments on the pin |
| `pages` | integer | Number of pages returned |
| `count` | integer | Number of results returned |

## Example Request

### cURL

```bash
curl "https://apidirect.io/v1/pinterest/pin/comments?url=1970393584947423" \
  -H "X-API-Key: YOUR_API_KEY"
```

### Python

```python
import requests

response = requests.get(
    "https://apidirect.io/v1/pinterest/pin/comments",
    headers={"X-API-Key": "YOUR_API_KEY"},
    params={"url": "1970393584947423"}
)
print(response.json())
```

## Example Response

```json
{
  "comments": [
    {
      "comment_id": "4141854225158501952",
      "text": "Blackened steak bites with a cool, tangy blue cheese sauce is such a great appetizer pairing. That crust from the cast iron skillet looks perfect for dipping!",
      "type": "aggregatedcomment",
      "replies": 0,
      "helpful_count": 0,
      "highlighted_by_pin_owner": false,
      "date": "2026-12-21 16:01:14",
      "author": "prepmetrics",
      "author_name": "PrepMetrics",
      "author_avatar": "https://i.pinimg.com/75x75_RS/05/9a/91/059a91a07c893088a0a437a5048829d0.jpg"
    }
  ],
  "aggregated_pin_id": "4140402805452605120",
  "comments_disabled": false,
  "total": 1,
  "pages": 1,
  "count": 1
}
```
